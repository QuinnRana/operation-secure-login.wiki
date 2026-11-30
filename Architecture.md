# Architecture

> Technical reference copied from [`docs/ARCHITECTURE.md`](https://github.com/QuinnRana/operation-secure-login/blob/main/docs/ARCHITECTURE.md) on `main` (release version, commit `e996295`, 2026-11-23). The repository file is the source of truth; evidence files live in the repository at the linked paths.

How a browser request reaches each database, and where the trust boundaries are. Based on `codex/development` `af8dbec` (2026-11-18). Part of [issue #12](https://github.com/QuinnRana/operation-secure-login/issues/12).

## Architecture image

![Operation Secure Login architecture: browser, application server and separate secure and lab databases](https://raw.githubusercontent.com/wiki/QuinnRana/operation-secure-login/images/architecture.png)

[Open full-size architecture image](https://raw.githubusercontent.com/wiki/QuinnRana/operation-secure-login/images/architecture.png)

## Architecture in plain language

Operation Secure Login has **three logical layers inside one web application**. These layers separate the interface, security decisions and stored data; they are not three separate servers or microservices.

| Layer | Role in this project | Technology |
|---|---|---|
| Frontend / presentation | Shows the login form, account page, lab forms and results. Collects input and sends it to the server. | React, TypeScript and Tailwind CSS |
| Backend / application | Validates input, queries accounts, checks password hashes, limits login attempts, manages sessions and handles logout. The server decides whether access is allowed. | vinext server actions on the Cloudflare Workers runtime |
| Data / storage | Stores account records, password hashes, session-token digests and attempt limits. Uses separate database bindings for normal login and the classroom lab. | Cloudflare D1, based on SQLite |

```mermaid
flowchart TD
  Browser["Browser: React interface"] --> Server["Server actions: validation and security checks"]
  Server --> Normal["Normal login and account routes"]
  Server --> Labs["Attack and defended lab routes"]
  Normal --> DB[("DB: users, sessions and attempt limits")]
  Labs --> Guard{"Separate LAB_DB available?"}
  Guard -->|Yes| LabDB[("LAB_DB: fictional lab accounts and attempt limits")]
  Guard -->|No| Unavailable["Return unavailable"]
```

### Example: a normal login

1. The user enters a username and password in the browser.
2. The form sends a POST to a server action; the browser does not connect directly to the database.
3. The server validates the fields and checks the account's login-attempt limit.
4. It finds the account with a bound SQL parameter and verifies the password against its salted hash.
5. If the credentials are valid, the server creates a session, sets an HttpOnly cookie and redirects to `/account`.
6. The account page checks the session on each request. Logout invalidates the stored session and clears the cookie.

### Why the two databases matter

The normal login uses `DB`. The classroom Attack Lab and Defended Lab both use `LAB_DB`, containing fictional training records. The lab helper refuses to use a missing lab binding or the same binding object as `DB`; actual isolation also requires distinct databases in the configuration.

The Attack Lab deliberately demonstrates unsafe SQL construction. The Defended Lab demonstrates bound parameters, salted password hashes, generic failure messages and rate limiting. **The two labs share the lab database**, so the vulnerable example must be treated as able to read other lab tables. Their database is separate from normal account and session storage.

The repository's production configuration omits `LAB_DB`, disabling both lab routes there. This describes the configuration in source; it does not certify the settings of every running deployment.

### Short explanation for the presentation

> Our project separates the user interface, server security logic and database storage. The browser collects input, but the server decides whether access is allowed. We keep fictional training records in a separate lab database so we can compare an intentionally vulnerable login with a defended version while keeping normal account data outside that lab database.

The technical diagram and file references below give the implementation details behind this overview.

## Components

| Component | What it is |
|---|---|
| Browser | Any modern browser. Pages are React; forms submit to server actions with a normal `POST`. |
| App | One vinext (Next.js-compatible) app running on the Cloudflare Workers runtime: locally through `pnpm dev`, in production on the hosting platform. |
| Secure database `DB` | A Cloudflare D1 (SQLite) database. Holds the secure login's data. Present locally and in production. |
| Lab database `LAB_DB` | A second, separate D1 database holding only fictional lab data. **Only the local development server provides it**; production builds omit it, so both labs return "unavailable" there. |

## Diagram

```mermaid
flowchart LR
  B["Browser"]

  subgraph APP["App (Workers runtime)"]
    H["Every app page response:<br/>CSP frame-ancestors 'none',<br/>X-Frame-Options DENY,<br/>nosniff, Referrer-Policy"]
    S["/ and /account<br/>signIn → login, signOut,<br/>readSession"]
    V["/attack-lab<br/>vulnerableLogin, resetLab<br/>(string-built SQL, on purpose)"]
    D["/defended-lab<br/>defendedLogin, resetDefendedLab<br/>(bound SQL, hashed passwords)"]
    G{"isolatedLabDb()<br/>LAB_DB present and<br/>not the same as DB?"}
  end

  subgraph SEC["Secure data — DB"]
    U[("users")]
    SS[("sessions<br/>(token digests only)")]
    L1[("login_attempt_limits")]
  end

  subgraph LAB["Lab data — LAB_DB (local dev only)"]
    LA[("lab_accounts<br/>fictional, plaintext")]
    DA[("defended_lab_accounts<br/>salted PBKDF2 hashes")]
    L2[("login_attempt_limits")]
  end

  B -- "POST form, osl_session cookie" --> S
  B -- "POST form" --> V
  B -- "POST form" --> D
  S -- "bound SQL" --> U
  S --> SS
  S --> L1
  V --> G
  D --> G
  G -- "yes" --> LA
  G -- "yes" --> DA
  G -- "yes (defended lab only)" --> L2
  G -- "no: 'unavailable', no database access" --> B
  H -. "added to page responses (not redirects)" .-> B
```

The two subgraphs are the **trust boundary**. Nothing in the lab pages can reach `DB`: every lab action gets its database only through `isolatedLabDb()` (`lib/lab-db.ts`), which returns nothing when `LAB_DB` is missing or is the same binding object as `DB`. That is why an injection on `/attack-lab` can read the lab tables but not `users` or `sessions`. This is a code-level guarantee: the check compares bindings, so physical separation relies on the two databases having distinct local IDs (`db/local-bindings.ts`).

## Request flows

**Secure login (`/`)**
1. The form posts to `signIn` (`app/session-actions.ts`), which calls `login` (`app/actions.ts`).
2. `login` checks the input (one string username of up to 256 characters and one password of up to 1,024), then reserves a rate-limit attempt in `DB` (`lib/login-security.ts`; 5 per account per minute).
3. It looks up the user with a **bound parameter**, hashes the attempt with **PBKDF2-SHA-256** (`lib/password.ts`) and compares the hashes without stopping at the first differing character (`safeEqual`; this is not a guaranteed constant-time comparison).
4. On success, `signIn` creates a session (`lib/session.ts`): a random 32-byte token in an `osl_session` cookie that is `HttpOnly`, `SameSite=Lax`, `Path=/`, lasts 30 minutes, and is `Secure` except on plain-http localhost, with only its SHA-256 digest stored in `sessions`. The browser is redirected to `/account`.

**Account (`/account`)**: reads the cookie and checks the session in `DB` on every request (30-minute absolute expiry); without a valid session it redirects to `/`. **Log out** deletes the session row and the cookie.

**Attack Lab (`/attack-lab`)**: `vulnerableLogin` pastes the form fields into the SQL text, which is the intentional baseline (see the [baseline evidence](https://github.com/QuinnRana/operation-secure-login/blob/main/docs/evidence/attack-baseline-2026-11-11.md)). Its query targets `lab_accounts`; an injection can read any `LAB_DB` table, but not `DB`. **Reset lab data** re-seeds that table in one transaction.

**Defended lab (`/defended-lab`)**: the same accounts, defended: bound username, salted PBKDF2 hashes, one generic message for a wrong username or password, and its own rate limit in `LAB_DB`. See [DEFENDED-LAB.md](https://github.com/QuinnRana/operation-secure-login/blob/main/docs/DEFENDED-LAB.md).

**Every app page response** gets the anti-framing and hardening headers from `next.config.ts`. Redirect responses do not, and static files in `public/` were not checked; see [SESSIONS.md](https://github.com/QuinnRana/operation-secure-login/blob/main/docs/SESSIONS.md).

## Where each table is created

Tables are created lazily on first use, not by a migration step.

| Table | Database | Created in |
|---|---|---|
| `users` | `DB` | `app/actions.ts` (`prepareDatabase`) |
| `sessions` | `DB` | `lib/session.ts` |
| `login_attempt_limits` | `DB` and `LAB_DB` | `lib/login-security.ts` |
| `lab_accounts` | `LAB_DB` | `app/attack-lab/actions.ts` |
| `defended_lab_accounts` | `LAB_DB` | `app/defended-lab/actions.ts` |

Only `users` is also described in `db/schema.ts` and `drizzle/`.

## Not shown

- The diagram covers the application only, not the hosting platform's own network or access controls.
- Production has no `LAB_DB` according to the repository's configuration (`db/local-bindings.ts` adds it only for the dev server; what the host injects was not checked), so the lab half of the diagram exists only on a local development server.
- The rubric's "VMs or virtual networks" environment is not part of this architecture; whether a local web app satisfies it is for the team to confirm with the instructor.
