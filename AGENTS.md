<!-- Guidance for AI coding agents. Patterns adopted (written fresh, not copied):
     - authority/boundaries + progressive disclosure: agentskills/agentskills (Apache-2.0) AGENTS.md, commit 83021e2be457a9b6679148719c1f6074f0ad975e
     - nested AGENTS.md, closest file wins: code-yeongyu/pi-nested-agents-md (MIT), commit 2b2652f0123b36450150e9a653f4f23ed9223228
     See CREDITS.md. -->
# AGENTS.md — ceilinggate

CeilingGate checks a money claim against a public receipt and returns GRANT or REFUSE. It has a React + Vite front end (`src/`), a Convex backend (`convex/`), and node scripts (`scripts/`). The default branch is `master`.

## Authority
- `README.md` holds the product rule and the live URLs. `STATUS.md` and `BLOCKERS.md` hold current state. Read them there instead of copying them here.
- Other automations deploy this repo. A push to `master` runs `lesson-card`. It also runs `convex-deploy` when that workflow is enabled (it was manually disabled as of 2026-12-15). The static site is served from the `gh-pages` branch. Don't push to `gh-pages`, and don't edit workflows or build config unless the task says so.
- If a subfolder gets its own `AGENTS.md`, read it as well (closest file wins).

## Commands (Node 24, npm 11)
All of these were run on 2026-12-15 CT after `npm ci`.

| Purpose | Command | Exit |
|---|---|---|
| Install | `npm ci` | 0 |
| Unit + gate tests (vitest 10/10, then `scripts/test-gate.mjs`) | `npm test` | 0 |
| Gate test only | `npm run test:gate` | 0 |
| Type check + production build | `npm run build` | 0 |
| Lint app code | `npx oxlint src convex scripts` | 0 (3 warnings) |
| Lint whole repo | `npm run lint` | **1**: oxlint tries to parse the binary HLS segments in `public/hls/*.ts` as TypeScript. Use the scoped command above. |

Don't run `convex:deploy` or `convex dev` locally. Deploys go through CI with its own key.

## Before you commit
1. `npm test` and `npm run build` both exit 0.
2. `npx oxlint src convex scripts` exits 0 with no new warnings.
3. Commit no `dist/` and no `node_modules/`.

## Rules
- Never open, read, or commit `.env` files, `.env.*` files, or any file named `SECRETS.md`. Only `.env.example` is tracked. No keys or tokens in code, docs, or logs.
- Two-host rule: the static site is on GitHub Pages and the Convex API is on `.convex.cloud`. Never point `VITE_CONVEX_URL` at `.site`.
- Keep claims measured. Don't claim a submission, award, or live status that you haven't checked.
