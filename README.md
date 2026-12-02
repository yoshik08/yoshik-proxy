<h1 align="center">yoshik-proxy</h1>

<p align="center">
  <img alt="Vercel rewrites" src="https://img.shields.io/badge/Vercel-rewrites-f5f5f7?style=for-the-badge&labelColor=1c1c1e">
  <img alt="No code" src="https://img.shields.io/badge/code-none-f5f5f7?style=for-the-badge&labelColor=1c1c1e">
  <img alt="Routes 6 projects" src="https://img.shields.io/badge/routes-6%20projects-f5f5f7?style=for-the-badge&labelColor=1c1c1e">
</p>

<p align="center">
  <a href="https://yoshik.xyz"><b>yoshik.xyz</b></a>
  &nbsp;·&nbsp;
  <a href="#routing">Routing</a>
  &nbsp;·&nbsp;
  <a href="#adding-a-project">Adding a project</a>
  &nbsp;·&nbsp;
  <a href="vercel.json">vercel.json</a>
</p>

**yoshik-proxy is the front door for `yoshik.xyz`.** This Vercel project contains no code. Its [`vercel.json`](vercel.json) rewrites each path to the project that serves it, so separate deployments on Vercel and Cloudflare appear under one domain.

<table>
  <tr><td><b>What</b></td><td>One <code>vercel.json</code> of rewrites and redirects</td></tr>
  <tr><td><b>Serves</b></td><td><code>yoshik.xyz</code> and <code>play.yoshik.xyz</code></td></tr>
  <tr><td><b>Deploys</b></td><td>On every push, through Vercel</td></tr>
</table>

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
