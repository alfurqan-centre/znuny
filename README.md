# znuny-docker
Znuny (OTRS) Helpdesk inside docker

Edit the database details in config.pm and docker-compose.yaml

Once compose is up go to <URL>/otrs/installer.pl

Portainer deployment
--------------------

Use the provided `.env.example` as a starting point. Copy it to `.env` and set secure passwords. The compose file uses environment variables so you can edit them in Portainer's Stack editor or import this repo as a stack.

Quick deploy commands (CLI):

```bash
cp .env.example .env
# edit .env to set strong passwords
docker compose up -d
```

Important recommendations before deploying in Portainer
-----------------------------------------------------

- Set `ZNUNY_FQDN` in `.env` or via Portainer env so Znuny generates correct links (installer uses this).
- Persist Znuny application data: `docker-compose.yaml` now mounts `znuny_var` at `/opt/otrs/var` for attachments and site data.
- Configure SMTP either via the `.env` SMTP_* variables or in the Znuny web installer/SysConfig after deployment.
- For production, use Portainer Secrets for `ZNUNY_DB_PASS` and `POSTGRES_PASSWORD` instead of plain env variables.
- If using TLS, update `nginx.conf` `server_name` to your domain or use an external reverse proxy (Traefik/nginx-proxy) and provide certificates there.

Gmail SMTP notes
----------------

- If you use Gmail for SMTP, enable 2-Step Verification for the account and create an App Password. Use that App Password as `SMTP_PASS`.
- Set `SMTP_USER` to your Gmail address (for example `your-account@gmail.com`).
- Example entries are included in `.env.example`.

Using Nginx Proxy Manager
-------------------------

- This compose maps host port `8081` to the Znuny container's `80`. In Nginx Proxy Manager create a Proxy Host for `support.alfurqancentre.co.uk` and point it to the host running Portainer on port `8081`.
- Enable SSL in Nginx Proxy Manager (Let's Encrypt) and forward requests to `http://<host-ip>:8081`.