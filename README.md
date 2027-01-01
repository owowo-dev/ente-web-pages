# ente-web-pages

Automated GitHub Actions workflow that pulls `ghcr.io/ente/web:latest`, runs Ente's built-in `90-replace-ente-env.sh` placeholder replacement, extracts all 10 static web apps, and deploys them to Cloudflare Pages.

## Required Repository Secrets

- `CLOUDFLARE_API_TOKEN` — Cloudflare API Token with `Account → Cloudflare Pages → Edit` permission
- `CLOUDFLARE_ACCOUNT_ID` — Cloudflare Account ID

## Deployed Projects & Custom Domains

| Cloudflare Pages Project | Custom Domain |
| :--- | :--- |
| `ente-photos` | `photos.ente.owowo.dev` |
| `ente-accounts` | `accounts.ente.owowo.dev` |
| `ente-albums` | `albums.ente.owowo.dev` |
| `ente-auth` | `auth.ente.owowo.dev` |
| `ente-cast` | `cast.ente.owowo.dev` |
| `ente-share` | `share.ente.owowo.dev` |
| `ente-embed` | `embed.ente.owowo.dev` |
| `ente-paste` | `paste.ente.owowo.dev` |
| `ente-locker` | `locker.ente.owowo.dev` |
| `ente-memories` | `memories.ente.owowo.dev` |
