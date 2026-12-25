# ISETAG — Production runbook (deploy, restore, operate)

Last updated: **2026-12-20**, after production was rebuilt on a new VPS.

The previous VPS (`31.207.34.25`) was suspended for non-payment (LWS notice of
2026-08-27) and lost with all its data. This document replaces the version written
for it, and supersedes `ISETAG_manual_deploy_runbook.txt`.

**Never commit real secrets** (passwords, private keys, API tokens). Secrets live
only in `/opt/isetag/.env.prod` on the server (mode 600), in GitHub Actions
repository secrets, and in a password manager.

## 0. Three things that must never lapse

1. **VPS payment.** Keep automatic renewal on in the LWS panel.
2. **Off-server backups.** Copy `/opt/isetag/backups` to another machine weekly (§4.4).
3. **The SSH key** `~/.ssh/isetag_vps_ed25519` on the admin PC. Keep a private copy.

---

## 1. Current state

| Item | Value |
|---|---|
| Provider / plan | LWS, VPS S (unmanaged — *infogérance* turned off) |
| IP / hostname | `78.24.248.110` / `vps127210.serveur-vps.net` |
| OS | Ubuntu 24.04 LTS, 2 vCPU, 4 GB RAM, 100 GB |
| Stack | Docker + Compose; Directus 11.17.4, PostgreSQL 16, Nginx 1.27 |
| Project folder | `/opt/isetag` (only the files the server runs, see §3.3; **not** a git clone) |
| Repos | backend: `josephgounde/isetag-directus-backend`; frontend: `warEnd237/ISETAG-frontend` |
| Website | Live at `https://isetag-univ.net` since 2026-12-20, open to search engines. `www.isetag-univ.net` and plain `http` redirect (301) to it; canonical, sitemap and robots use the same address (set in the frontend's `environment.ts`, `domaineCanonique`) |
| Publishing | A push to the frontend's `main`, or **Run workflow** in its Actions tab, builds and uploads the site |
| Content edits | A save in Directus starts a build; the change is live about a minute later (§6) |

```
isetag-univ.net, www, preview ─┐
                               ├─▶ isetag-nginx-prod ─▶ static files /opt/isetag/frontend/dist
cms.isetag-univ.net ───────────┘          └───────────▶ isetag-directus-prod ─▶ isetag-postgres-prod
```

- The frontend is pure static (Angular SSG). There is no frontend container.
- Only Nginx publishes ports (80, 443). Directus and PostgreSQL publish none.
- **DNS** (LWS zone): `A @`, `A cms`, `A preview` → `78.24.248.110`; `www` is a
  CNAME to `@`. No `AAAA` records. Mail (`MX`, `mail.`) stays on LWS mail servers
  and must not be changed.

## 2. Access

```bash
ssh -i $HOME/.ssh/isetag_vps_ed25519 root@78.24.248.110
```

- Password login is **also enabled**, protected by `fail2ban` (5 failures in
  10 minutes = 1 hour ban, longer for repeat offenders, up to 1 day). Keep the root
  password long, random and used nowhere else.
- Locked out or key lost: LWS panel → **Clés SSH** (add a key) or **Terminal SSH**.
- Unban an address: `fail2ban-client set sshd unbanip <IP>`
- Directus admin: `https://cms.isetag-univ.net`, user `admin@isetag-univ.net`,
  password in `.env.prod` (`DIRECTUS_ADMIN_PASSWORD`). If you change it in
  Directus, update `.env.prod` too.

---

## 3. Rebuild on a new server

`SERVER` below is the new IP. Commands run on the server unless marked **PC**.

### 3.1 LWS panel

1. **Infogérance** → turn it off. LWS says this is permanent. Without it there is no root access.
2. **Réinstallation OS** → `Ubuntu 24.04 LTS + SSH` (no ISPConfig: it takes ports 80/443). This erases the server.
3. **Clés SSH** → add `isetag_vps_ed25519.pub`.

### 3.2 System and Docker

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update && apt-get -y upgrade
apt-get -y install ca-certificates curl git ufw fail2ban python3-systemd
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
. /etc/os-release
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $VERSION_CODENAME stable" > /etc/apt/sources.list.d/docker.list
apt-get update
apt-get -y install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 3.3 Project files

Copy only what the server uses. Never copy the whole repository: project notes,
documentation and dev files have no place on the server.

**PC**, from the repo root:

```bash
git archive --format=tar HEAD cms docker/prod nginx-prod scripts/backup.sh scripts/server | ssh -i ~/.ssh/isetag_vps_ed25519 root@SERVER "mkdir -p /opt/isetag && tar -x -C /opt/isetag"
```

`scripts/server/` is needed only for setup (§3.4 and §3.9) and is removed afterwards.

### 3.4 Firewall and fail2ban

Allow SSH **before** enabling the firewall.

```bash
ufw default deny incoming && ufw default allow outgoing
ufw allow 22/tcp && ufw allow 80/tcp && ufw allow 443/tcp
ufw --force enable
cp /opt/isetag/scripts/server/isetag-sshd.local /etc/fail2ban/jail.d/
systemctl enable fail2ban && systemctl restart fail2ban
```

`ufw` does not filter ports published by Docker. Publish only 80 and 443.

### 3.5 Secrets

```bash
cd /opt/isetag && umask 077
cat > .env.prod <<EOF
DB_DATABASE=isetag
DB_USER=isetag
DB_PASSWORD=$(openssl rand -hex 24)
DIRECTUS_KEY=$(openssl rand -hex 32)
DIRECTUS_SECRET=$(openssl rand -hex 32)
DIRECTUS_ADMIN_EMAIL=admin@isetag-univ.net
DIRECTUS_ADMIN_PASSWORD=$(openssl rand -hex 16)
DIRECTUS_PUBLIC_URL=https://cms.isetag-univ.net
SMTP_HOST=mail.isetag-univ.net
SMTP_PORT=587
SMTP_USER=contact@isetag-univ.net
SMTP_PASSWORD=
SMTP_FROM=contact@isetag-univ.net
ADMISSIONS_EMAIL=pre-inscription@isetag-univ.net
CONTACT_EMAIL=contact@isetag-univ.net
EOF
```

`SMTP_FROM` must be a bare address (no `Name <address>` form) matching `SMTP_USER`.

```bash
docker network create isetag_edge
mkdir -p cms/uploads cms/extensions cms/snapshots frontend/dist restore
chmod 700 restore
C="docker compose -f docker/prod/docker-compose.yml --env-file .env.prod"
$C up -d --wait postgres
```

### 3.6 Restore the content

#### A. From a server backup (preferred)

Copy `db-<stamp>.sql.gz` and `uploads-<stamp>.tar.gz` into `/opt/isetag/restore/`, then:

```bash
gunzip -c restore/db-<stamp>.sql.gz | docker exec -i isetag-postgres-prod psql -U isetag -d isetag -q -v ON_ERROR_STOP=1
tar --no-same-owner -xzf restore/uploads-<stamp>.tar.gz      # archive contains cms/uploads/
chown -R 1000:1000 cms/uploads cms/extensions
$C up -d directus
docker exec isetag-directus-prod sh -c 'node /directus/cli.js users passwd --email "$ADMIN_EMAIL" --password "$ADMIN_PASSWORD"'
```

The last command replaces the old admin password with the one in the new `.env.prod`.
Nothing else needs repairing.

#### B. From a dev dump (only if no server backup exists)

```bash
docker exec -i isetag-postgres-prod pg_restore -U isetag -d isetag --no-owner --no-privileges --exit-on-error < restore/dev_db.dump
tar --no-same-owner -xzf restore/dev_uploads.tar.gz -C cms/  # archive contains uploads/
chown -R 1000:1000 cms/uploads cms/extensions
$C up -d directus
docker exec isetag-directus-prod sh -c 'node /directus/cli.js users passwd --email "$ADMIN_EMAIL" --password "$ADMIN_PASSWORD"'
```

Then repair, because dev differs from production:

1. **Suspend test accounts** (`admissions.test@`, `communication.test@`) and delete test applications and their files.
2. **Flow IDs.** The frontend calls the production IDs. Run in `psql`, after checking the dev IDs with `select id, name from directus_flows;`, then restart Directus:

   ```sql
   BEGIN;
   CREATE TEMP TABLE m(old uuid, new uuid) ON COMMIT DROP;
   INSERT INTO m VALUES
     ('<dev pre-registration id>', '1d4d0057-0dd0-4b3f-bf6c-3095daa35d00'),
     ('<dev contact id>',          'c699e7a4-8a61-4395-baf2-f4643d5cfe81');
   CREATE TEMP TABLE f ON COMMIT DROP AS SELECT * FROM directus_flows WHERE id IN (SELECT old FROM m);
   UPDATE directus_flows SET operation = NULL WHERE id IN (SELECT old FROM m);
   UPDATE f SET id = m.new FROM m WHERE f.id = m.old;
   INSERT INTO directus_flows SELECT * FROM f;
   UPDATE directus_operations o SET flow = m.new FROM m WHERE o.flow = m.old;
   DELETE FROM directus_flows WHERE id IN (SELECT old FROM m);
   COMMIT;
   ```

3. **Only for dumps taken before 2026-12-20** (includes the 2026-11-07 backup): deleting an application fails until this is run.

   ```sql
   ALTER TABLE admission_applications_files DROP CONSTRAINT IF EXISTS admission_applications_files_admission_app__1579d058_foreign;
   ALTER TABLE admission_applications_files ADD CONSTRAINT admission_applications_files_admission_app__1579d058_foreign
     FOREIGN KEY (admission_applications_id) REFERENCES admission_applications(id) ON DELETE CASCADE;
   UPDATE directus_relations SET one_deselect_action='delete'
     WHERE many_collection='admission_applications_files' AND many_field='admission_applications_id';
   ```

4. **Legacy collections** (delete in Directus, `vie_campus_sections` last): `vie_campus_clubs`, `vie_campus_service_details`, `vie_campus_services_overview`, `vie_campus_staff`, `vie_campus_residence`, `vie_campus_sections`.
5. **Public files.** Anonymous visitors only see files in the `Public` folder. Move in the Vie Campus hero image and the admissions brochure if they are outside it.
6. **Large images** (§5).

### 3.7 DNS

Point `@`, `cms` and `preview` to `SERVER`; keep `www` as CNAME to `@`; no `AAAA`;
leave mail records alone. Check with an outside resolver:

```bash
curl -s "https://dns.google/resolve?name=cms.isetag-univ.net&type=A"
```

### 3.8 Nginx and certificates

Nginx will not start if a config points to a certificate that does not exist yet,
so hold the three site configs back first.

```bash
cd /opt/isetag/nginx-prod/conf.d
for f in cms frontend-preview isetag-univ; do mv $f.conf $f.conf.pending; done
cd /opt/isetag && $C up -d

CB="$C --profile certbot run --rm certbot certonly --webroot -w /var/www/certbot --agree-tos --no-eff-email -m admin@isetag-univ.net"
$CB -d cms.isetag-univ.net
$CB -d preview.isetag-univ.net
$CB -d isetag-univ.net -d www.isetag-univ.net

cd nginx-prod/conf.d
for f in cms frontend-preview isetag-univ; do mv $f.conf.pending $f.conf; done
docker exec isetag-nginx-prod nginx -t && docker exec isetag-nginx-prod nginx -s reload
```

`--agree-tos` accepts the Let's Encrypt terms.

### 3.9 Schedules and helper scripts

See `scripts/server/README.md` in the repo.

```bash
cd /opt/isetag/scripts/server
install -m 644 cron-isetag-backup   /etc/cron.d/isetag-backup
install -m 644 cron-isetag-certbot  /etc/cron.d/isetag-certbot
install -m 755 isetag-certbot-renew     /usr/local/sbin/
install -m 700 isetag-set-smtp-password /usr/local/sbin/
install -m 700 isetag-set-github-token  /usr/local/sbin/
/usr/local/sbin/isetag-certbot-renew && echo renewal OK
```

Once these and the fail2ban file (§3.4) are installed, remove the setup copies:

```bash
cd /opt/isetag && rm -r scripts/server
```

### 3.10 Deploy user for GitHub Actions

It can only upload into the site folder, and cannot delete or run commands.

```bash
useradd -m -s /bin/bash deploy
chown -R deploy:deploy /opt/isetag/frontend
mkdir -p /home/deploy/.ssh
echo 'command="/usr/bin/rrsync -no-del /opt/isetag/frontend/dist/",no-agent-forwarding,no-X11-forwarding,no-port-forwarding,no-pty ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIHpuMUbaLWOP7JjEDl+B+29HgGu2OIjP4qWHXehZyZG4 github-actions-frontend-deploy' > /home/deploy/.ssh/authorized_keys
chmod 700 /home/deploy/.ssh && chmod 600 /home/deploy/.ssh/authorized_keys
chown -R deploy:deploy /home/deploy/.ssh
```

This reuses the key already stored in GitHub. If that secret is lost, generate a
new pair (`ssh-keygen -t ed25519 -N "" -f deploy_key`), install its public half
here, and store `base64 -w0 deploy_key` as the secret.

### 3.11 Publish the frontend

In the frontend repository (owner only): Settings → Secrets and variables → Actions.

| Secret | Value |
|---|---|
| `DEPLOY_HOST` | the server IP |
| `DEPLOY_USER` | `deploy` |
| `DEPLOY_SSH_KEY` | private key, base64 on one line (raw keys get corrupted on paste) |

Then Actions → **Build and deploy frontend** → **Run workflow**. Deploy the
backend first: the build reads its content from `cms.isetag-univ.net`.

### 3.12 SMTP password

**PC** (typed hidden, then Directus restarts):

```bash
ssh -t -i $HOME/.ssh/isetag_vps_ed25519 root@SERVER isetag-set-smtp-password
```

### 3.13 Verify

```bash
curl -s https://cms.isetag-univ.net/server/ping                       # pong
curl -s -o /dev/null -w "%{http_code}\n" https://isetag-univ.net/      # 200 after the frontend deploy
curl -s -o /dev/null -w "%{http_code}\n" https://cms.isetag-univ.net/items/admission_applications   # 403
```

Then submit both forms once, check both mailboxes, and delete the test entries.

---

## 4. Day-to-day operations

All from `/opt/isetag`, with `C` defined as in §3.5.

### 4.1 Status and logs

```bash
docker ps
docker logs --tail 50 isetag-directus-prod
docker logs --tail 50 isetag-nginx-prod
```

### 4.2 Change Directus settings

Edit `.env.prod` or the compose file, then `$C up -d directus`.

### 4.3 Change Nginx config

Edit in `nginx-prod/conf.d/`, then:

```bash
docker exec isetag-nginx-prod nginx -t && docker exec isetag-nginx-prod nginx -s reload
```

The server is not a git checkout: copy changed files from the PC (`scp`, or
repeat §3.3, which leaves `.env.prod`, uploads and backups untouched, then remove
`scripts/server/` again), and commit them in the repo.

### 4.4 Backups

`scripts/backup.sh prod` runs nightly at 02:30 (server time), keeps about a week in
`backups/prod/`, readable by root only (they contain applicants' personal data).
Log: `/var/log/isetag-backup.log`. `.env.prod` is not included.

**PC**, weekly and after large content changes (PowerShell):

```powershell
scp -r -i $HOME\.ssh\isetag_vps_ed25519 root@78.24.248.110:/opt/isetag/backups/prod $HOME\Documents\isetag-backup-$(Get-Date -Format yyyy-MM-dd)
```

### 4.5 Roll back content to a backup

This **replaces** the current database. Take a fresh backup first.

```bash
bash scripts/backup.sh prod
$C stop directus
docker exec isetag-postgres-prod dropdb -U isetag isetag
docker exec isetag-postgres-prod createdb -U isetag isetag
gunzip -c backups/prod/db-<stamp>.sql.gz | docker exec -i isetag-postgres-prod psql -U isetag -d isetag -q -v ON_ERROR_STOP=1
$C up -d directus
```

### 4.6 Certificates

Renewal is attempted twice a day. Check expiry with
`$C --profile certbot run --rm certbot certificates`. Log: `/var/log/isetag-certbot.log`.

---

## 5. Content rules

- Public files go in the `Public` folder; anything else returns 403 to visitors.
- Images over 1 MB must be converted to WebP (longest side 1920 px, quality ~82)
  before or right after upload. To fix an existing file without breaking links,
  replace it in place (same file ID) with `PATCH /files/<id>` as multipart.
- Form submissions are in `admission_applications` and `contact_messages`.

| Form | Flow ID (used by the frontend) | Notification to |
|---|---|---|
| Pre-registration | `1d4d0057-0dd0-4b3f-bf6c-3095daa35d00` | `pre-inscription@isetag-univ.net` |
| Contact | `c699e7a4-8a61-4395-baf2-f4643d5cfe81` | `contact@isetag-univ.net` |

A submission is saved even if its email fails. A full mailbox rejects the
notification (`over quota` in the Directus log).

---

## 6. Automatic rebuild on content change

The site is static, so content edits appear only after a build. The Directus Flow
**Rebuild website on content change** starts one by itself, about a minute after a save.

- **Trigger:** Event Hook, *action (non-blocking)*, `items.create`, `items.update`,
  `items.delete`, on every content collection **except** `admission_applications`,
  `admission_applications_files` and `contact_messages` (55 of 58). Activity and
  log tracking is off.
- **Operation:** Request URL, `POST`
  `https://api.github.com/repos/warEnd237/ISETAG-frontend/actions/workflows/deployWebhook.yml/dispatches`,
  body `{"ref":"main"}`, header `Authorization: Bearer {{$env.GITHUB_DISPATCH_TOKEN}}`.
- **Token:** fine-grained, created by the **repo owner**: repository `ISETAG-frontend`
  only, permission **Actions: Read and write**. It lives in `.env.prod`
  (`GITHUB_DISPATCH_TOKEN`), not in the database.

**When the token expires** (builds stop starting, edits no longer appear), get a new
one and run from a PC:

```bash
ssh -t -i $HOME/.ssh/isetag_vps_ed25519 root@78.24.248.110 isetag-set-github-token
```

A restore from a server backup brings the Flow back. On a rebuild from a dev dump it
must be created again with the settings above. A collection added later must be added
to the trigger.

Each save asks for a build. The frontend workflow runs one at a time (`concurrency`):
the running build finishes, and only the latest waiting request runs after it.

---

## 7. Known traps

| Symptom | Cause and fix |
|---|---|
| `backup.sh` or another script fails oddly | Windows line endings. `.gitattributes` forces LF; otherwise `sed -i 's/\r$//' file` |
| `tar: Cannot change ownership` | Archive made on Windows: add `--no-same-owner` |
| Nginx will not start on a new server | A config references a missing certificate (§3.8) |
| Forms answer 403, log says flow not found | Flow IDs differ from the frontend's (§3.6 B) |
| A relation constraint vanished after an API edit | `PATCH /relations` with a `schema` object dropped it once. Verify with `\d <table>` in `psql`, or change constraints in SQL |
| Directus shows stale fields or random 403s | Keep `CACHE_ENABLED=false` (two PM2 workers, separate memory caches) |
| Mail settings ignored | `.env.prod` uses `SMTP_*`, not `EMAIL_SMTP_*` |
| Old site still shown after a DNS change | Local DNS cache (`ipconfig /flushdns`) |

**Accepted risk:** the pre-registration form needs anonymous uploads to `/files`.
Uploaded files are not publicly readable, but the only size limit is Nginx's 50 MB
and there is no rate limit, so someone could fill the disk.

---

## 8. Open items (2026-12-20)

**Server and accounts**

- [ ] Note the expiry date of the rebuild token (§6).
- [ ] Free space in the `pre-inscription@` mailbox (it rejected the notification when over quota), then test a pre-registration.
- [x] Copy the server backups to another machine (§4.4), then remove the initial dev dump from `/opt/isetag/restore/` (done 2026-12-20; repeat the copy weekly).
- [ ] Create ISETAG staff accounts in Directus.

**Waiting on the school**

- [ ] New admission dates (the site still shows 11 and 16 September 2026, both past).
- [ ] List of Master programmes (the tab is empty).
- [ ] Real teaching staff (four identical cards are shown).
- [ ] Contacts and timetables still marked "à communiquer" or "à publier" on Vie campus.
- [ ] Social media addresses, privacy policy and legal notice.
- [ ] Whether health programmes are offered (the search description mentions them; no pôle does).
- [ ] Recent news articles (all are dated February 2026).

**Frontend**

- [ ] The scholarships "En savoir plus" link leads nowhere.
- [ ] No French/English switch, and the English pages are largely in French.

## Related files

- `docker/prod/docker-compose.yml` — the stack.
- `nginx-prod/conf.d/` — live Nginx configs (`00-default`, `cms`, `frontend-preview`, `isetag-univ`).
- `scripts/server/` — files installed outside `/opt/isetag`.
- `scripts/backup.sh` — backup job.
- `nginx/`, `nginx-temp/`, `scripts/deploy.sh` — earlier setups, not used in production.
