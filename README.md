# yoshik-proxy

The front door for `yoshik.xyz`. This Vercel project contains no code: [`vercel.json`](vercel.json) rewrites each path to the project that serves it, so separate deployments appear under one domain.

## Routing

| Request | Served by |
| --- | --- |
| `yoshik.xyz/lyrics/*` | [lyrics](https://github.com/yoshik08/lyrics) |
| `yoshik.xyz/attenly/*` | [attenly](https://github.com/yoshik08/attenly) |
| `yoshik.xyz/notes/*` | [yoshik-notes](https://github.com/yoshik08/yoshik-notes) |
| `yoshik.xyz/val/*` | [sexyval](https://github.com/yoshik08/sexyval) web build (Cloudflare Worker) |
| `yoshik.xyz/gba/*` | [gba](https://github.com/yoshik08/gba) |
| `yoshik.xyz/*` (everything else) | [personal](https://github.com/yoshik08/personal) |
| `play.yoshik.xyz/*` | `personal`, under `/play` |

Rewrites are matched top to bottom. The `play.yoshik.xyz` host rules come first, so that subdomain never reaches the other projects.

`/lyrics` and `/val` permanently redirect to their trailing-slash form so the apps' relative asset and API URLs resolve. `/play/`, `/engagement/`, `/type/` and `/sportsphere/` redirect the other way, matching the `personal` project.

## Adding a project

1. Deploy the app so that it serves under its own base path (for example `/newapp`).
2. Add rewrites for `/newapp`, `/newapp/` and `/newapp/:path*` above the final catch-all `/:path*` rule.
3. Push. Vercel redeploys this project.
