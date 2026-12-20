# Server files (outside /opt/isetag)

Copies of the files installed by hand on the VPS, so a rebuild does not depend on the old server.

| File | Install as | Mode |
|---|---|---|
| `cron-isetag-backup` | `/etc/cron.d/isetag-backup` | 644 |
| `cron-isetag-certbot` | `/etc/cron.d/isetag-certbot` | 644 |
| `isetag-certbot-renew` | `/usr/local/sbin/isetag-certbot-renew` | 755 |
| `isetag-set-smtp-password` | `/usr/local/sbin/isetag-set-smtp-password` | 700 |
| `isetag-set-github-token` | `/usr/local/sbin/isetag-set-github-token` | 700 |
| `isetag-sshd.local` | `/etc/fail2ban/jail.d/isetag-sshd.local` | 644 |

Also set on the server: `ufw` allows only 22, 80 and 443; the restricted `deploy` user
(see `ISETAG_frontend_deploy_and_domain_cutover_runbook.md`, procedure B).
