# UjCampus for Cloudflare

This project is separate from the Netlify portal. It starts without school data. Keep .dev.vars, .local-admin, .wrangler and any private keys out of shared files.

With Node.js 24, run npm ci and npm run build. Run npm start for a local, empty copy. The initial local key printed by init.mjs is only for local use. Open /#manage and change that key. Run npm test, npm run burst and npm run photos for isolated checks. regression.jsonc is for local tests only.

The production configuration is wrangler.jsonc. It uses a Worker, static assets, a SQLite-backed Durable Object for the school and a separate private Durable Object for each attachment. No R2 subscription or Netlify connection is used. Never deploy the regression entry. For a fresh installation set INITIAL_OWNER_HASH as a Worker secret containing the lowercase SHA-256 hex of a strong, random uppercase initial management key. Never use the local test key in production. After first login change the password in Settings. Later builds for that installation must retain the same Cloudflare account, Worker name, bindings and migration history.

Backup downloads cover the database, not the uploaded files, security key or settings. The old Netlify backup is tied to that site's key. Local load tests do not predict production quotas or real-world latency. The database snapshot is still rewritten on updates. Monitor storage and requests before school-wide use.

## School tools release
See GUIDE-HI.md. The production Worker has a Workers AI binding. The feature is opt-in. Regression checks use local synthetic data and a mock AI and message transport, never real recipients. Run npm test for the eight test suites. The production deployment needs the original Worker name and secret; do not upload local test credentials. Full per-session archives include referenced files and profile settings and restore under the same installation, school and session. They are not independent cross-account backups. The 32 MiB decompressed limit applies per encrypted part, including the database manifest. No payment gateway or recurring charges are configured. Keep authenticated management access private.
