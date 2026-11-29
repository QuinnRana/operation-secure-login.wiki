# Setup

A runbook for rebuilding the project from scratch on a new computer, with the reason behind each choice. Based on [`docs/LOCAL-SETUP.md`](https://github.com/QuinnRana/operation-secure-login/blob/main/docs/LOCAL-SETUP.md) and the [README](https://github.com/QuinnRana/operation-secure-login/blob/main/README.md) on `main` (commit `e996295`, 2026-11-23).

## 1. Install the tools

| Tool | Version | Why |
|---|---|---|
| Git | any recent | To clone the repository |
| Node.js | 22.13 or later (Node 24 recommended) | The tests use Node's built-in SQLite and test runner, which need 22.13+ (`package.json` `engines`) |
| pnpm | 11.25.0 (`npm install --global pnpm@11.25.0`) | The lockfile was made with pnpm; `--frozen-lockfile` installs exactly the tested dependency versions |

Check with `git --version`, `node --version` and `pnpm --version`.

## 2. Get the code and start it

```sh
git clone https://github.com/QuinnRana/operation-secure-login.git
cd operation-secure-login
pnpm install --frozen-lockfile
pnpm dev --host 127.0.0.1
```

Open the URL the server prints (for example `http://localhost:3000/`). Stop it with Ctrl+C.

**Why `--host 127.0.0.1`:** the Attack Lab is deliberately vulnerable. Binding to the local machine keeps it off the network, so only the person running it can reach it. Each teammate runs their own copy instead of sharing one.

## 3. What the databases are, and why there are two

Local development creates two separate SQLite-compatible (Cloudflare D1) databases under `.wrangler/`:

- **`DB`**: the secure login's users, sessions and rate-limit counters.
- **`LAB_DB`**: only fictional lab data, for `/attack-lab` and `/defended-lab`.

**Why:** so that a successful SQL injection on the Attack Lab cannot reach real login data. Production builds do not get `LAB_DB` at all, so the labs show "unavailable" there. See [Architecture](Architecture).

Tables and fictional records are created the first time each login runs, not when a page opens.

## 4. Check that it works

| Step | Expected result |
|---|---|
| On `/`, log in as `student` / `Training123!` | Redirected to `/account`, which shows "Signed in as student" |
| Log in with a wrong password | "The username or password is incorrect." |
| On `/attack-lab`, press **Reset lab data**, then enter username `' OR 1=1 --` and any password | "Login bypassed. 3 fictional records exposed." This is the intended vulnerable baseline. |
| On `/defended-lab`, enter the same payload | "The username or password is incorrect." |
| Restart the server and log in again | Still works; the local data is kept |

## 5. Reset the lab

Use **Reset lab data** on `/attack-lab` and **Reset defended lab** on `/defended-lab`. Each reset restores only the three fictional lab accounts, in one transaction.

**Do not delete `.wrangler/`** to reset: that also erases the secure login's data. See [database isolation](https://github.com/QuinnRana/operation-secure-login/blob/main/docs/DATABASE-ISOLATION.md).

## 6. Run the automated checks

```sh
pnpm test
pnpm lint
pnpm typecheck
pnpm build
```

**Why these:** `pnpm test` runs the Node/SQLite tests and the local Workers/D1 runtime tests with throwaway fictional data. Lint, typecheck and build catch code and build errors. GitHub Actions runs the same checks on every push and pull request, and `main` requires its `checks` job to pass before merging (enforced for non-admins).

**Recorded results:** [PR #44](https://github.com/QuinnRana/operation-secure-login/pull/44) reports, for the submitted source on `main`, a fresh frozen-lockfile install, **43 tests passed**, and lint, typecheck and production build passed (not re-run for this page). Before that merge, `codex/development` `caba9c6` gave 39 passed and 0 failed on 2026-11-18 (macOS 14.5, Node v24.22.1, pnpm 11.25.0).

## 7. Repeat the evidence runs

| What | How |
|---|---|
| SQL-injection baseline | `node scripts/attack-baseline-log.mjs <printed URL>` ([evidence](https://github.com/QuinnRana/operation-secure-login/blob/main/docs/evidence/attack-baseline-2026-11-11.md)) |
| Session and CSRF checks | `node scripts/session-csrf-check.mjs <printed URL>` ([SESSIONS.md](https://github.com/QuinnRana/operation-secure-login/blob/main/docs/SESSIONS.md)) |
| Security headers (Windows) | `powershell.exe -NoProfile -File .\scripts\check-security-headers.ps1 -BaseUrl <printed URL>` (as in `docs/LOCAL-SETUP.md`) |

All three scripts refuse to run against anything except a local server.

## Troubleshooting

See the troubleshooting section of [`docs/LOCAL-SETUP.md`](https://github.com/QuinnRana/operation-secure-login/blob/main/docs/LOCAL-SETUP.md#troubleshooting). In short: use the port the server prints, and never delete the lockfile or use `--host 0.0.0.0` to get around an error.
