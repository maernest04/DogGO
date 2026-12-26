# DogGO CLI architecture and implementation plan

**Proposed high-level architecture (HLA) · Awaiting approval**

The goal is to let a developer sign in once, manage their own monitors from the
terminal and see the same changes in the dashboard. Build authentication first.
Prove it with a read-only command before enabling any writes.

## MVP command contract

The first seven commands cover login, logout and monitor CRUD. Finish the
nine-command MVP with identity lookup and key rotation in a separate phase.
Each row is a command under `doggo`.

| Phase | Command | HTTP operation | Expected result |
| --- | --- | --- | --- |
| 2 | `login` | Device flow below | Save the session's token pair in the OS keyring |
| 2 | `logout` | `POST /api/cli/logout` | Revoke this device's session and clear both tokens locally |
| 3 | `monitor list` | `GET /api/servers` | Show full IDs, names, intervals, grace and status |
| 3 | `monitor get <id>` | `GET /api/servers/{id}` | Show configuration and last heartbeat |
| 4 | `monitor create` | `POST /api/servers` | Show ID and one-time heartbeat key |
| 4 | `monitor edit <id>` | `GET` then conditional `PUT /api/servers/{id}?view=config` | Change only specified fields or report a conflict |
| 4 | `monitor delete <id>` | `DELETE /api/servers/{id}` | Confirm, then delete |
| 5 | `whoami` | `GET /api/me` | Show the current account name and email |
| 5 | `monitor rotate-key <id>` | `POST /api/servers/{id}/rotate` | Confirm, invalidate old key and show replacement once |

```sh
doggo login
doggo monitor list
doggo monitor create --name "Database Backup" --interval 5m --grace 3 --notify email
read -r MONITOR_ID  # Paste the full UUID returned by create
doggo monitor edit "$MONITOR_ID" --interval 10m
doggo monitor get "$MONITOR_ID"
doggo logout
```

### Command behavior

- **List** supports `--search` and `--sort` (`created`, `name`, `status`). Follow
  `page`, `per_page` and `total` until complete or an empty page. The API currently
  returns five monitors per page.
- **Create** requires `--name`, `--interval` (whole seconds, 10s to 24h) and
  `--grace` (1–100 missed heartbeats). Convert the interval to `interval_sec`.
  Omit `notify_channels` when `--notify` is absent to use the server default.
  Accept comma-separated `email,discord,slack` and the corresponding
  `--discord-channel`, `--slack-workspace` and `--slack-channel` IDs. Slack needs both IDs.
  Users connect providers on the website. Offer only channels enabled by
  `GET /api/config`. [Slack is currently disabled](../../backend_go/features/features.go).
- **Edit** requires at least one changed flag. Rebuild the full PUT body from the
  current monitor, then apply supplied flags. Map `notify_*` booleans back to
  `notify_channels` using `GET /api/config` features, preserving enabled channel IDs
  as the [web form](../../frontend/src/components/modals/MonitorForm.tsx) does.
  An explicit `--notify` replaces the channel selection. Phase 4 adds a
  configuration view and conditional writes to protect concurrent edits.
- **Delete and rotate** default to cancellation. Require `--yes` / `-y` when
  noninteractive. Warn that rotation breaks senders still using the previous key.
- Provide `--help` / `-h`, `--version` / `-v` and `--json` for monitor commands
  and `whoami`. Send results to stdout, prompts and errors to stderr. Return
  nonzero on failure. Never automatically retry writes after a timeout.
- **One-time heartbeat keys** appear once in an interactive terminal. For
  `--json`, piped or noninteractive use, require `--show-key` **before** sending
  create or rotate. Otherwise exit with instructions and make no change.
  `--yes` confirms an action but never authorizes secret output. Keep keys out
  of diagnostics and warn users to protect redirected output. No flag reveals
  login credentials.

## Architecture

```text
React dashboard ── session cookie + CSRF ──┐
                                          ├─ HTTPS → nginx → Go API → PostgreSQL
Go CLI ─────────── scoped bearer token ────┘
```

Build a standalone Go module in `cli/` with Cobra commands, one HTTP client and
OS keyring storage. Keep validation, limits and ownership in the existing
[monitor handlers](../../backend_go/handlers/servers.go) and
[SQL queries](../../backend_go/db/queries/monitors.sql). The CLI has no database
access. New endpoints handle device login, renewal and session management.
Monitor operations reuse the existing routes. Phase 4 extends the edit contract
and adds server-side destination checks for both clients.

### Sign-in and credential lifecycle

Follow the [device authorization flow](https://www.rfc-editor.org/rfc/rfc8628.html).
The following paths and timings are proposed DogGO defaults.

1. `POST /api/cli/device` returns a random private `device_code`, a short
   `user_code`, `verification_uri`, `expires_in` (600 seconds) and `interval`
   (5 seconds). Display the URL and user code. Try opening the URL locally.
   The user can also visit it on another device.
2. Add `/cli/authorize` to the [React router](../../frontend/src/App.tsx).
   Reuse the current session or sign in with an existing provider. The
   [OAuth callback](../../backend_go/main.go) currently returns to `/`. Preserve
   a one-time return to the fixed approval page across sign-in. Show the account
   and permissions, ask for the code and require explicit approval or denial.
   Warn users to enter only a code from a login they started on their own device
   ([device authorization guidance](https://www.rfc-editor.org/rfc/rfc8628.html#section-5.4)).
   On approval, let the user label the device for later revocation.
   `POST /api/cli/authorize` requires a browser session and CSRF validation.
3. The CLI polls `POST /api/cli/token` with the private device code. Continue on
   `authorization_pending`, add five seconds to the interval on `slow_down` and
   stop on denial, expiry or cancellation. Atomically consume an approved code
   and create one session for this device. Return `session_id`, `access_token`, `refresh_token`,
   `token_type` (`Bearer`) and `expires_in` (access lifetime in seconds) to the
   polling CLI. Never return either token to the browser.
4. Save the session ID, both tokens and access expiry in one OS keyring entry per
   DogGO origin. If storage fails, attempt session revocation and report the
   failure without writing a plaintext file. Use HTTPS. Keep tokens out of URLs,
   logs, command arguments and terminal output.

### Session policy and automatic renewal

| Credential or limit | Proposed lifetime | Behavior |
| --- | --- | --- |
| Access token | 15 minutes | Send in the [Authorization header](https://www.rfc-editor.org/rfc/rfc6750.html) on authenticated API calls. |
| Refresh token | 90 days of inactivity | Send only to `POST /api/cli/refresh`. Each successful rotation resets the idle timer. |
| Device session | 1 year from browser approval | Cap both token lifetimes at this deadline. Renewal never extends it. |

Bind each command to its starting session ID. Before each authenticated request,
stop if that session has changed. When the access token expires, acquire a
cross-process lock for the keyring entry and re-read it. If another command
already renewed it, use that pair. Otherwise post the refresh token in the
request body, save the replacement pair before unlocking, then run the command.
Coordinate login and logout with the same lock. No background process is needed.

Follow [refresh token rotation](https://www.rfc-editor.org/rfc/rfc9700.html#section-4.14).
In one transaction, lock the session, check expiry and revocation, mark the
current refresh token used and issue a new pair with the same permissions.
Keep used digests until the session ends. Reuse of a spent refresh token
revokes that entire session, including outstanding access tokens. Commit the
revocation before returning an error. Other devices stay signed in.

On confirmed expiry of the session, revocation or an invalid refresh token,
clear the stale credentials and prompt for `doggo login`. A network outage
alone does not establish revocation. Never automatically resend a refresh after
an ambiguous timeout. If the refresh may have committed, mark the pair unusable
across restarts, require a fresh login and direct the user to revoke the stranded
session in website settings.

### Logout and lost devices

- `doggo logout` uses a valid access token, renewing first if needed. Revoke the
  associated session and clear the keyring entry on success or confirmed session
  invalidation. If logout fails, report that revocation is unconfirmed. Retain
  usable credentials for retry or direct the user to revoke through the website.
- **Website settings are part of the MVP.** List the signed-in user's active
  devices via `GET /api/cli/sessions`. Show a device label, approval time and
  last renewal time. Use `DELETE /api/cli/sessions/{id}` to revoke a lost device.
  Both routes require a browser session. Require CSRF validation on delete and
  enforce ownership in SQL. Return no token material. Check session revocation on
  every API call so the next request fails even during the 15-minute window.

### Storage

Add migrations and sqlc queries under [backend_go/db](../../backend_go/db).

| Table | Minimum stored state |
| --- | --- |
| `cli_device_codes` | Unique digests for both codes, pending/approved/denied state, expiry and polling time. Record user ID, approval time and device label on approval. Delete on successful exchange. |
| `cli_sessions` | Session ID, user ID, device label, approval and last renewal times, absolute expiry and optional revocation time. |
| `cli_tokens` | Unique digest of a random 256-bit token, session ID, kind (access or refresh), expiry and refresh consumption time. |

Use a keyed digest for short user codes. Only pending, unexpired requests can
be approved or denied. Limit issuance and approval attempts per IP, enforce the
polling interval per device and rate-limit authenticated calls per token.
Keep both nginx configurations in sync if limits change there. Expire stale
rows and cascade credentials on account deletion. Return `Cache-Control: no-store`
on secret responses.

### Authorization on every request

- Allow access tokens only for logout, identity lookup and the exact monitor
  methods and paths in the command table. Enable each route when its phase
  ships. Keep [RequireUser](../../backend_go/auth/middleware.go)
  cookie-only for account management and provider routes. Heartbeat keys remain
  exclusively for `POST /api/heartbeat`.
- On shared routes, verify the access token type, digest, expiry and active session, then use
  `auth.ContextWithUser` to pass the associated user to the same handler. Derive
  the owner from that identity. The existing queries filter by user ID and
  return no matching row for another account's monitor.
- [CSRF protection](../../backend_go/auth/csrf.go) currently wraps the entire
  mux. Select the authentication path before checking CSRF on shared routes.
  Preserve existing heartbeat and OAuth behavior. For the CLI, bypass CSRF
  only for verified bearer requests and the cookie-independent device start,
  poll and refresh endpoints. Keep cookie writes protected. Never exempt
  `/api/servers` wholesale or fall back to cookies after a failed bearer attempt.
- On monitor routes, return `401` for invalid credentials, `403` for monitor
  limits and `404` for missing or unowned monitors. Restrict CLI tokens to their
  [minimum permissions](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.3).

## Build and test in phases

Each row is an acceptance test. Advance when the phase passes and retain its
tests in later phases. All changes below are proposed.

### Phase 0 · HLA review

Record a reviewer and approval date against the [approval checklist](#hla-approval)
before implementation. Agree on the API changes and release names with both
dashboard and CLI maintainers.

### Phase 1 · Backend authentication

Build device authorization, session storage, renewal, revocation and access
middleware. Use a test clock and real transactions in an isolated PostgreSQL
database.

| Case | Required behavior | Test |
| --- | --- | --- |
| Device approval and polling | Enforce expiry, denial, throttling and one-time exchange. | Poll too early, deny a request, expire another and race two exchanges of one approved code. Only the last scenario issues a pair, exactly once. |
| Expiry and replay | Identify expired access tokens with a distinct `401` error code (`access_token_expired`) before handler execution. Reject swapped token types. Reuse of a spent refresh token revokes its session. | Advance past 15 minutes, 90 idle days and one year in separate cases. Rotate near the cap. Replay an old refresh token and verify the new pair fails while a second device still works. |
| Authentication boundaries | Keep cookie writes CSRF-protected and enforce the route allowlist. Reject invalid bearer credentials even with a valid cookie. | Exercise the full HTTP middleware with both credentials, missing CSRF and swapped access, refresh and heartbeat keys. Assert no unauthorized handler runs. Run existing browser and heartbeat tests. |
| Account isolation | Limit session listing and revocation to the browser account. Invalidate both tokens on logout, remote revocation or account deletion. | With two users and two devices, verify list isolation, reject another user's delete, bearer-only management and missing CSRF. Check both tokens immediately after revocation and all sessions after account deletion. |

### Phase 2 · Login, logout and the shared HTTP client

Build the CLI entry point, OS keyring integration, browser approval and website
device settings. Add CLI tests to CI. Use a fake HTTP server to count requests
and a test keyring shared across processes.

| Case | Required behavior | Test |
| --- | --- | --- |
| Already logged in | Ask before replacing a session. Preserve it through cancellation or failed login. After saving the new pair, revoke the previous session. Warn if remote cleanup fails. | Sign in as A, cancel a switch to B, then complete it. Verify A's old pair still works after cancellation and fails after successful replacement. Simulate failed cleanup. |
| Wrong account or unsolicited code | Show the approving account and phishing warning. Allow cancellation or sign-out before switching accounts. If the browser account changes mid-approval, require fresh confirmation. Keep CLI sign-in separate from [provider linking](../../backend_go/main.go). | Start signed out and signed in. Switch accounts in another tab before approval. Verify no silent approval, unexpected provider link or arbitrary redirect. Confirm the chosen account owns the session. |
| Headless machine or interruption | Print the URL and code when a browser cannot open. Stop polling on Ctrl+C, denial or expiry. Fail early if no secure keyring is available. | Disable browser launch, cancel during polling and verify no further polls. Simulate missing keyring and failed writes. Check revocation attempts and absence of plaintext files. |
| Expiry during a command | On `access_token_expired`, renew once under the lock and retry the rejected request once. Stop if the session changed. Only retry a write after explicit rejection before execution. Never refresh on generic errors. | Expire between requests. Run two CLI processes and count one refresh. Test a second expiry, a generic `401`, a `403` and an account switch. Verify bounded attempts and no duplicate or wrong-account mutation. |
| Outage or lost response | Preserve credentials on connection failure before sending. Follow the session policy for uncertain refresh or logout results. | Fail the connection, then drop a response after rotation commits. Restart the CLI and verify no spent token is resent. Verify successful logout persists and failed logout never reports success. |
| Redirects | Use the configured HTTPS origin for credentials and verification URLs. Reject API redirects, including redirects that preserve the request body. Browser OAuth redirects remain separate. | Return 301, 302, 307 and 308 to a second test server. Verify zero forwarded requests. Reject a foreign verification URL before opening it. |

### Phase 3 · Read-only commands and response handling

Implement `monitor list` first, then `monitor get`. Apply the HTTP and output
rules below to subsequent commands too.

| Case | Required behavior | Test |
| --- | --- | --- |
| Empty or paginated results | Return a helpful empty message or JSON `[]` with exit code zero. Preserve filters and sorting across pages. | Compare zero, five and six monitors with the dashboard. Verify full IDs, account isolation, ordering, search and absence of heartbeat keys. |
| Bad or missing ID | Validate UUIDs locally on every ID command. Give the same `404` message for missing and unowned monitors. | Count zero requests for malformed IDs. Delete a monitor in the dashboard, then request it and another user's ID. Compare the responses. |
| Offline, slow or throttled API | Bound requests with a timeout and support cancellation. On `429`, report `Retry-After` when present and exit without an automatic retry. | Simulate offline, stalled and throttled requests with and without a retry hint. Verify timely nonzero exits and unchanged credentials. |
| Unexpected payload or incompatible API | Check status before decoding. Handle known text errors and empty `204` responses. Reject HTML, invalid JSON and missing required fields. Suggest checking versions for incompatible schemas. | Return a proxy error page, malformed body and incompatible response. Expect a safe message and no partial success. Accept additive fields. |
| Terminal and piped output | Escape terminal control characters in untrusted display text. Keep JSON parseable and diagnostics on stderr. | Use names containing escapes, newlines and tabs. Capture both streams and verify no terminal actions, prompt text in JSON or raw error bodies. |

### Phase 4 · Create, edit and delete

Ship in that order. Test through the CLI and directly over HTTP so the server
enforces every permission independently of client validation.

For safe edits, propose a configuration-only representation on the existing
monitor route (`?view=config`). Return a strong ETag for that representation.
Both clients must retain the tag from the configuration they actually edited
and submit it with [If-Match](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.1).
Check ownership and the version atomically with the write. Exclude live heartbeat
state from this representation so a ping alone cannot invalidate an edit.
Deploy the server support first, migrate the dashboard and CLI, then require
the precondition on all monitor configuration updates.

| Case | Required behavior | Test |
| --- | --- | --- |
| Creation and limits | Show the new ID and key once. Explain the account limit on the existing limit-specific `403`. | Verify dashboard visibility and a test heartbeat. Race two creates for one remaining slot. Exactly one succeeds. |
| Lost create response | Report that creation may have succeeded. Direct users to `monitor list` before retrying and to rotate the key if lost. Never replay a POST with an unknown outcome. | Drop the response after commit. Assert one request, one monitor and actionable recovery instructions. |
| Disabled or disconnected destination | Check enabled channels, linked accounts and authorization for selected workspaces and channels on the server. Reject unusable new targets before saving. If verification is unavailable, report the temporary failure. Preserve unrelated settings. | Test unlinked Discord, disabled Slack, a disconnected installation, an unauthorized target and provider timeout. Verify no invalid write. Test a valid destination and an interval-only edit with existing channels. |
| Concurrent edits | Reject a stale tag with `412` and ask the user to reload. Reject missing preconditions after migration. Never silently overwrite a newer setting. | Change notifications in the dashboard between CLI GET and PUT, then reverse the order. Check the first change survives. Repeat with only a heartbeat and expect success. Test a missing tag and deletion during edit. |
| Input and permissions | Enforce schedule bounds and ownership even on direct HTTP calls. Do not trust a client-supplied owner. | Test both interval and grace boundaries and values just outside them. Create as A and confirm B cannot read, edit, delete or see the monitor in their list. |
| Delete and ownership | Default to cancellation. Require `--yes` without a terminal. Accept empty `204` as success. For uncertain edits or deletes, inspect current state before retrying. | Cancel and verify zero deletes. Confirm and check dashboard removal. Drop a response after commit. Verify cross-account edit and delete leave the owner's monitor unchanged. |
| Secret output | Enforce the one-time key policy before creating a monitor. | Capture terminal, redirected and JSON output with and without `--show-key`. Verify rejected commands send no POST and keys never appear in stderr or logs. |

### Phase 5 · Identity and key rotation

| Case | Required behavior | Test |
| --- | --- | --- |
| Identity and permissions | `whoami` shows the current account after login, renewal and switching. Keep CLI access restricted. | Compare with the dashboard. Reject cross-account rotation, account deletion and heartbeat submission using the CLI access token. |
| Rotation | Warn that existing senders will stop working. Apply both confirmation and secret-output rules. | Cancel, then try piped output with only `--yes`. Neither changes the key. Confirm with appropriate flags and verify the old key fails and the new key works. |
| Lost rotation response | Warn that the old key may already be invalid. Do not retry automatically. Explain how to deliberately rotate again, update senders and verify a heartbeat. | Drop the response after commit. Assert one rotation request and no secret in the error. Complete recovery and confirm a successful heartbeat. |

### Phase 6 · Release verification

- Install the versioned Homebrew build on a clean machine and check the naming
  conflict with the DNS client. Confirm help and version output identify DogGO.
- With real OAuth over HTTPS, run login → whoami → create → list → edit → get → rotate-key
  → delete → logout. Verify the dashboard, heartbeat delivery and rejection of
  the revoked session. Repeat remote revocation from a different device.
- Run the packaged CLI with redirected output and simulated network failures.
  Search captured logs, stderr and debug output for test credentials. Only the
  intended secret result may contain a heartbeat key. No login token may appear.

Use the [repository verification checklist](../development.md#verification-checklist)
and run `go test -race ./...` separately from `cli/` once it exists. Use a
**throwaway PostgreSQL database** for database suites because they truncate tables.
Mock mode covers the demo account only. Use two separate test identities to prove
isolation. Update [API documentation](../api-design.md) as endpoints ship.

## Future work outside the MVP

| Area | Deferred commands or features |
| --- | --- |
| Reporting | `monitor events <id>`, `monitor uptime <id>` |
| Sharing | `monitor share <id>`, `monitor unshare <id>` |
| Heartbeats | `heartbeat` with a separate monitor key |
| Device management from the terminal | `auth sessions`, `auth revoke <id>`. Website controls ship in the MVP. |
| Create retries | Server-side idempotency keys for safe retries after a lost response. The MVP requires checking the monitor list first. |
| Distribution | npm packaging and additional installation channels |

## HLA approval

- [ ] Approve the nine-command scope and phased rollout.
- [ ] Approve 15-minute access tokens, refresh rotation with a 90-day idle
      timeout, a one-year session cap and remote revocation in website settings.
- [ ] Approve conditional edits in both clients and server-side notification
      destination checks. Confirm the dashboard migration precedes enforcement.
- [ ] Approve explicit `--show-key` for JSON or noninteractive secret output
      and manual recovery after uncertain writes.
- [ ] Confirm package and executable names. [Homebrew's existing doggo formula](https://formulae.brew.sh/formula/doggo)
      installs a DNS client. Use a [fully qualified tap](https://docs.brew.sh/Taps)
      with a distinct formula such as `doggo-monitor`. Keeping the executable
      `doggo` still conflicts if both tools are installed. Test that case before release.

**Reviewer** ____________________  **Approval date** ____________________
