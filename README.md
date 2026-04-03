# Penpot — Zeabur Template

[![Deploy on Zeabur](https://zeabur.com/button.svg)](https://zeabur.com/templates/penpot)

One-click deployment of [Penpot](https://penpot.app), the open-source design and prototyping platform, on [Zeabur](https://zeabur.com).

## Services Included

| Service | Image | Description |
|---------|-------|-------------|
| **penpot-frontend** | `penpotapp/frontend:latest` | Nginx-based web UI (port 8080) |
| **penpot-backend** | `penpotapp/backend:latest` | JVM application server (port 6060) |
| **penpot-exporter** | `penpotapp/exporter:latest` | Headless Chrome export service (port 6061) |
| **penpot-postgres** | `postgres:15` | PostgreSQL database |
| **penpot-valkey** | `valkey/valkey:8.1` | Redis-compatible cache (Valkey) |

## Deployment

### Quick Start

1. Click the **Deploy on Zeabur** button above, or use the Zeabur CLI:
   ```bash
   npx zeabur template deploy
   ```
2. Bind a domain to the **penpot-frontend** service.
3. Set `PENPOT_PUBLIC_URI` on the **penpot-backend**, **penpot-frontend**, and **penpot-exporter** services to match your domain (e.g., `https://your-domain.zeabur.app`).
4. Restart all Penpot services.
5. Open your domain and register.

### Template Variables

| Variable | Type | Description |
|----------|------|-------------|
| `PUBLIC_DOMAIN` | Domain | The domain bound to penpot-frontend |
| `PENPOT_SECRET_KEY` | String | Shared secret for token signing |

## Configuration

### Feature Flags (`PENPOT_FLAGS`)

Default flags applied:

- `disable-email-verification` — skip email verification on signup
- `enable-smtp` — enable SMTP email support
- `enable-prepl-server` — enable the pREPL server for backend debugging
- `disable-secure-session-cookies` — allow cookies over HTTP (remove this if using HTTPS)

To modify, update the `PENPOT_FLAGS` environment variable on both `penpot-backend` and `penpot-frontend`.

### SMTP (Email)

To enable email notifications, set these on `penpot-backend`:

| Variable | Example |
|----------|---------|
| `PENPOT_SMTP_HOST` | `smtp.example.com` |
| `PENPOT_SMTP_PORT` | `587` |
| `PENPOT_SMTP_USERNAME` | `user@example.com` |
| `PENPOT_SMTP_PASSWORD` | `password` |
| `PENPOT_SMTP_TLS` | `true` |
| `PENPOT_SMTP_DEFAULT_FROM` | `no-reply@example.com` |
| `PENPOT_SMTP_DEFAULT_REPLY_TO` | `no-reply@example.com` |

### Production Hardening

For production use, update `PENPOT_FLAGS` to:
- Remove `disable-email-verification` (require email verification)
- Remove `disable-secure-session-cookies` (enforce HTTPS-only cookies)
- Change `PENPOT_SECRET_KEY` to a strong random value

## Persistent Storage

| Volume | Service | Path | Purpose |
|--------|---------|------|---------|
| `pgdata` | penpot-postgres | `/var/lib/postgresql/data` | Database |
| `valkey-data` | penpot-valkey | `/data` | Cache |
| `penpot-assets` | penpot-backend | `/opt/data/assets` | Uploaded assets |
| `penpot-assets-fe` | penpot-frontend | `/opt/data/assets` | Asset serving |

## References

- [Penpot Documentation](https://help.penpot.app)
- [Penpot GitHub](https://github.com/penpot/penpot)
- [Penpot Docker Compose](https://github.com/penpot/penpot/tree/main/docker/images)
- [Zeabur Template Docs](https://zeabur.com/docs/template/template-in-code)

## License

Penpot is licensed under the [MPL-2.0 License](https://github.com/penpot/penpot/blob/main/LICENSE).
