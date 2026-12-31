# Audit execution evidence — SmartFarm V3 Software Engineering

**Run date:** 2027-01-01 (Asia/Bangkok)  
**Workspace:** `/home/ubuntu/smartfarm`  
**Baseline branch:** `coord/smartfarm/integration`  
**Baseline HEAD:** `564629bcd1126c4424dbbc1eaacf7a7203ab48bd`

## Pre-existing Git state

- Branch tracked `origin/coord/smartfarm/integration`; workspace was already dirty.
- At task start: 11 tracked files modified and 94 untracked files, including Phase A source/docs and Phase B/B.1/B.2 documents/evidence.
- `firmware/src/main.cpp` was already modified before this audit. It was inspected only; not edited by this task.
- No merge, rebase, cherry-pick or revert marker was present.
- No pull, branch switch, reset, checkout, restore, commit, push, merge or deploy was performed.

## Commands and actual results

| Command | Result | Notes |
|---|---|---|
| `pnpm check` | Exit 0 / PASS | TypeScript check. |
| `pnpm test` | Exit 0 / PASS | 7 test files, 123 tests. Existing config includes server test paths only. |
| `pnpm build:static` | Exit 0 / PASS | Vite build succeeded; warning: `/api/platform/config.js` script lacks `type="module"`. |
| `/tmp/smartfarm-pio-venv/bin/pio run` in `firmware/` | Exit 0 / PASS | NodeMCU V2 target; RAM 30,320/81,920 (37.0%); flash 425,743/1,044,464 (40.8%). |
| `git diff --check` | Exit 0 / PASS | Run against pre-existing tracked diff before documentation writes. |
| Dashboard-specific test discovery | None found in current checkout | No `dashboard*.test.*` or `dashboard*.spec.*` files present. |
| `.github/workflows` discovery | None found | No repository GitHub Actions workflow directory. |

## Scope of evidence

Results above validate repository checks and compilation only. No firmware simulation, hardware input/output, E-stop, overload, relay, pump, AP command, MQTT broker, SmartFarm API integration, database migration, production deployment or field operation was tested. Compile success is not safety approval. The PlatformIO-generated `firmware/.pio/` directory was removed after the check because it was created by this audit and was absent at baseline.

## Reviewed source paths

`firmware/src/main.cpp`, `firmware/device.example.json`, `client/src/pages/Home.tsx`, `vitest.config.ts`, `package.json`, `server/routers.ts`, `drizzle/schema.ts`, `server/db.ts`, `architecture.md`, `requirements.md`, current MQTT/firmware/dashboard/security/test docs and Phase B.2 owner-data status.
