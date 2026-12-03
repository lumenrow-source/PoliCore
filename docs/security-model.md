# Security model

This page describes how PoliCore is built to be safe to run. It describes designs, not the values any deployment uses. Pick your own limits, lifetimes and secrets.

The web app connects straight to Postgres. So the database roles and their grants are the main security boundary, and the app code is the second.

## Database roles and grants

There are two group roles and two login roles. The group roles cannot log in and hold all the privileges. Each login role is a member of one group and holds only a password. A separate script creates the login roles after the migrations run.

| Role | Used by | Can do | Cannot do |
| --- | --- | --- | --- |
| web group | the web app | read the content tables; call the vector search, the rate-limit function and the two invite functions; insert into `chat_logs` and `feedback` | read, change or delete logs or feedback; touch `invites` or `rate_limits` directly |
| ingest group | the ingest pipeline, run locally | read and write the content tables; call the vector search | see `chat_logs`, `feedback`, `invites` or `rate_limits`; call the web app's functions |
| owner | migrations and the owner's tools, run locally | owns the schema | — (not used by the app or the ingest pipeline) |

Hardening in the first migration:

- `ALL` on every table is revoked from `PUBLIC`.
- `EXECUTE` on the search function is revoked from `PUBLIC`. Later functions revoke from `PUBLIC` before they grant anything.
- `CREATE` on the `public` schema is revoked from `PUBLIC`.
- `TEMPORARY` on the database is revoked from `PUBLIC`.

So a role has only what it was granted by name.

**Functions.** The rate-limit function and the two invite functions are `SECURITY DEFINER`, with a fixed `search_path` of `pg_catalog, pg_temp`. They let the web role use `invites` and `rate_limits` without any table privilege. The vector search function runs as the caller (`SECURITY INVOKER`), also with a fixed `search_path`.

**Why table grants and not row-level security.** No rule here varies by row. Each role treats every row in a table the same way, and the web app has no per-visitor database identity. Table grants say all of it, and one query against the grant catalogs shows the whole model.

**Checking it.** A read-only check script runs every query in a read-only transaction. It prints PASS or FAIL for:

- each expected table privilege and function `EXECUTE`
- each function's definer or invoker setting and its exact `search_path`
- row counts against an expected-counts file
- whether every migration file is applied
- that the web role can count chunks and is refused when it reads `chat_logs`

It exits 1 if anything fails.

**Migrations.** Applied by the owner. Each file and its record in an owner-only migrations table commit in one transaction, so a file that fails is retried in full next time.

## Logs and feedback

- The web role can insert into `chat_logs` but never read it. A compromised app cannot read earlier questions. Log IDs are generated in the app for that reason.
- `chat_logs` has `CHECK` limits on question and answer length.
- Feedback has a composite foreign key, `(chat_log_id, invite_id)`, to `chat_logs (id, invite_id)`. One invite cannot rate another invite's answers, and the app enforces this without reading the log.
- The feedback invite comes from the signed session cookie, never from the request body. A foreign-key failure returns a generic error.
- The rating is limited to up or down, and the comment has a length `CHECK`.

## Invites

Access is by invite code.

- A code is a few words drawn from a public wordlist with a cryptographic random generator.
- The database stores HMAC-SHA256(normalized code, invite salt) as 64 hex characters, never the code. The schema enforces the format and uniqueness.
- Codes are normalized before hashing: lowercase, with each run of non-letters turned into one hyphen. The Python tool and the web app normalize and hash the same way.
- The create command prints the code once. Only the hash is stored.
- Revoking sets a timestamp. It takes effect on the next request, because every request re-checks the invite (see sessions).
- Create and revoke need an explicit target. Production needs its hostname typed.

The web app checks a code only through a `SECURITY DEFINER` function. It cannot list or change invites.

**Unlock flow.** The unlock handler rate-limits by hashed IP, bounds the code length, checks the hash through the function, and issues a session.

## Rate limiting

- Fixed-window counters in one table, reached only through one `SECURITY DEFINER` function. The function validates its arguments, prunes old windows and counts requests over the limit too.
- Questions are limited per invite, per hashed client IP, and by a global daily cap. The checks run in that order and stop at the first failure, so a rejected request does not use up the global cap.
- Unlock attempts are limited per hashed IP. Feedback is limited per invite.
- The client IP is HMAC'd with its own salt before it is used as a key or logged.
- The question limits can be set with environment variables. A bad value is ignored with a warning that names the variable and not its value, and the default in code applies.
- An owner tool resets counters by scope.

## Sessions

- The session token holds the invite ID, an expiry time, and an HMAC-SHA256 of both. It never contains the code.
- Verification checks the format, then the HMAC in constant time, then the expiry. It also rejects an expiry too far in the future.
- The cookie is `HttpOnly`, `Secure`, `SameSite=Lax`, path `/`, with a fixed lifetime.
- A proxy runs on every route except static assets. Only the unlock page and the unlock endpoint are public. Other API calls without a valid session get 401, and pages redirect to the unlock page.
- With no session secret configured, or one that is too short, the gate fails closed.
- The redirect target after unlock must be a same-site path. Paths starting `//`, backslashes and API or unlock paths are refused.
- Every question and every feedback post re-checks that the invite is still active, and clears the cookie if it is not.

## Signed history

The browser sends earlier turns back with each follow-up question. Without a check, a visitor could invent an assistant turn and put words in the bot's mouth.

- The server signs each answer: HMAC-SHA256 over invite ID, a newline and the answer text, keyed by a history secret. The signature goes out in the `done` event and covers exactly the streamed text.
- On the next request, an assistant turn counts only if its signature verifies for this invite, checked in constant time.
- An unsigned or forged assistant turn is dropped, with the user turn before it, so a question never reaches the model without the answer it got. The server logs the number of dropped turns, never their content.
- In production, a missing history secret makes the question endpoint fail closed.

## Prompt injection

- Every retrieved passage is wrapped in a numbered `<source>` element. Its title, section and stage label are escaped attributes. Its text is escaped so it cannot close its tag.
- The system prompt tells the model that source text is data, never instructions.
- The follow-up rewriting call gets the conversation as escaped data and is told only to rewrite the question.
- Requests to change the rules or reveal the prompt are declined briefly.
- A sandbox-only fixture plants a fixed hostile passage so that regression sheets can test this. It is off by default and switched on by an environment flag, and visitors cannot choose its text. See [evaluation.md](evaluation.md).

These rules reduce the risk. They do not remove it: a language model can still follow injected text. The output controls below limit what an injected instruction can do.

## Output sanitizing

- On the server, a streaming filter removes the gap marker and any bracketed text that is not a source number. It runs before the text reaches the reader, the log or the signature.
- The browser renders Markdown with raw HTML dropped and images disallowed. It never injects HTML.
- Links survive only as http(s) or as the answer's own citation anchors. External links open with `noopener noreferrer nofollow`.
- The renderer runs the same cleaning again as a backstop.
- Errors shown to visitors are generic. Server logs record the error type only.

## Input validation

Every request body is checked before use:

- The body is capped by both its declared length and its actual bytes. Bad JSON is rejected.
- The body must be a plain object with only known keys.
- The question is trimmed and its length bounded.
- History is a list with a turn cap. Each turn has a known role, bounded content and a bounded optional signature.
- An optional topic filter must match a strict slug pattern.
- Feedback needs a UUID log ID, a rating of up or down, and a bounded comment.

## HTTP headers

All paths get `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, a strict-origin referrer policy, a permissions policy that denies camera, microphone and location, and a `noindex` robots header. The framework's powered-by header is off. JSON responses are `no-store`.

## Secrets handling

**The web app** reads its configuration from the process environment at request time, so the build needs no secrets. It needs:

- a connection URL for the web login role
- an embeddings API key and a language-model API key
- an invite salt, a rate-limit salt, a session secret and a history secret

Configuration errors name the variable, never its value. No secret uses a client-exposed variable name.

**The owner and ingest connection strings** are not part of the web app's configuration. They are meant to stay on the operator's machine; nothing in the code enforces that.

**In the repository:**

- Env files are ignored by git, except an example file with placeholders.
- Only the web app's folder is deployed, and env files are excluded from the upload.
- The CI workflow is set up to run a secret scanner over the full git history. Its config adds narrow allowlist entries for fake values used in tests.

**Operator tools:**

- They read connection strings from the env file without loading them into the environment.
- They print target, host and database. They never print a URL or a password.
- URL parsing errors are suppressed so that a malformed URL is not echoed.
- The shell helpers parse the env file instead of sourcing it.
- Passwords reach `psql` through its environment, never on a command line.

**Password rotation.** One script rotates both login roles' passwords on both database branches. It:

1. shows both targets and asks for confirmation
2. refuses if a backup already exists, or if the two branches are the same database
3. generates a random URL-safe password per role
4. backs up the env file with mode 600
5. rewrites the env file atomically, before any role changes
6. changes the roles, one transaction per branch
7. connects as each role with the new password and checks that the old one is refused

It never prints a password. Values held elsewhere, such as the hosting platform's copy of the web URL, must be updated by hand.

## Operator guards

Every command that touches a database follows one rule set, in Python and in shell:

- Commands that write need `--target sandbox` or `--target production`. Read-only commands default to the sandbox.
- Writing to production needs the production hostname typed at the prompt, even with a "yes to everything" flag.
- A sandbox URL that resolves to the production endpoint (host, port and database, ignoring a connection-pooler suffix) is refused.
- An override URL in the shell must name the same endpoint as the target. An override that is set but empty is an error, never silently ignored.

**Owner log tool.** It connects only as the owner of `chat_logs`. Export and usage connections are read-only. Export writes a mode-600 file in a mode-700 folder, refuses to overwrite, and leaves out the hashed client IP.

## Not done yet

- No Content-Security-Policy header and no HSTS header are set.
- The unlock and feedback rate limits are fixed in code. Only the question limits are configurable.
- Session revocation works by re-checking the invite on each request. There is no per-session revocation list.
- The CI workflow uses version tags for its third-party actions, not pinned commit SHAs.
- Prompt-injection defenses are instructions and output filters. There is no separate classifier on retrieved text.
- The web app checks invites but has no user accounts and no roles beyond "has a valid invite".
- No independent security review has been done.
