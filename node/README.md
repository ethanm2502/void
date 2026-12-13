# MonoBlox Node.js web migration

This folder is the first Node.js deployment target for MonoBlox.

## Run locally

```bash
cd node
npm install
npm start
```

The app listens on `PORT` (default `3000`) and exposes:

- `/` — MonoBlox landing page
- `/api/health` — runtime health check

## Render

Create a Web Service from this repository and use:

- Branch: `node-port`
- Root Directory: `node`
- Runtime: Node
- Build Command: `npm install`
- Start Command: `npm start`

## Migration status

This is the first deployment slice, not a completed conversion of the legacy PHP platform. The existing PHP pages and endpoints are still in the repository and are not executed by this Node server. Authentication, profiles, games, catalog, assets, moderation, and database operations must be ported route-by-route before those features work in the Node deployment.

Do not copy legacy database credentials into this application. Configure any future database connection using Render environment variables and rotate any credentials that were committed to a public repository.

The upstream MIT license notice is retained at the repository root. Do not redistribute third-party Roblox client binaries, proprietary assets, or trademarks as part of MonoBlox.
