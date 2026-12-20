# LEE Wi-Fi (MVP)
Portal + admin + simulated payments + vouchers. Network control is a mock (no real traffic enforcement yet).
1. Install Node 20+ and Git.  2. `npm install`  3. `copy .env.example .env` (edit SESSION_SECRET)
4. `npm run setup`  5. `npm run dev`  6. Open http://localhost:3000 and http://localhost:3000/admin.html

## Architecture and flow

```mermaid
flowchart LR
N0["Browser portal"] --> N1["Express API"] --> N2["Prisma and voucher logic"] --> N3["Mock network"]
```

## Actual selected project structure

```text
LEE-WIFI/
src/{network.ts,server.ts}
prisma/
public/
.vscode/
admin-cookies.txt
package.json
package-lock.json
tsconfig.json
.gitignore
README.md
```

Braces group actual siblings; unexpanded directories omitted.

## Engineering findings

Simulated payments and network control, not real enforcement. Tracked admin-cookies.txt: revoke sessions and remove sensitive artifacts from history. README references absent .env.example. Review simulator authorization.

## Local verification

Use compatible maintained Node.js and isolated test data.

```powershell
npm.cmd ci
npm.cmd run typecheck
```

Review security findings before startup or deployment. No verified public URL. Genuine screenshots and runtime verification pending; no application changes made.
