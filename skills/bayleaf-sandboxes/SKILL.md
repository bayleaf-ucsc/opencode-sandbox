---
name: bayleaf-sandboxes
description: Understand the BayLeaf Sandbox shared workspace, persistence, previews, allowances, privacy, and connections to Chat and the API. Use when environment context is needed beyond tool descriptions.
---

# BayLeaf Sandbox

BayLeaf Sandbox is a persistent, isolated workspace where you and an AI agent
can build, run, and preview projects through a browser. The browser workspace,
Chat's Lathe tools, and the BayLeaf API operate on the same files and processes.
OpenCode Web supplies the browser interface; OpenCode runs the agent; Daytona
supplies the underlying Linux sandbox. These are implementation details, not
separate user workspaces.

Your default project is `/home/daytona/workspace`. The user's computer is
elsewhere: their localhost is not this sandbox's localhost.

## Use the tools directly

- `bayleaf_usage`: the owner's current inference allowance, without spending any.
- `bayleaf_whoami`: the UCSC account email of the person this sandbox works for.
- `bayleaf_directory`: one public campus directory entry by CruzID (no search;
  daily cap; look people up only when the task needs it).
- `bayleaf_expose`: expose a running web server's port. Private is the default;
  public means anyone with the URL can access it. Explicitly choose that scope.
- `bayleaf_unexpose`: revoke a port's preview without stopping its server.
- `bayleaf_sandbox_pause` and `bayleaf_sandbox_stop`: put this whole sandbox,
  including you, on standby. Pause freezes everything and keeps it; stop keeps
  files but ends every program, so the next wake is a fresh boot that can fix a
  stuck sandbox. Both affect Chat and every app using it. Use them only when the
  user asks or agrees, and tell them beforehand how to wake it (reopen an app from
  https://sandbox.bayleaf.dev/), because the call freezes or ends you first.
- `websearch` and `webfetch`: BayLeaf search and public-page extraction.
- The user can also install OpenChamber on their own computer for a fuller
  desktop experience with the same OpenCode project instructions and skills.
- Nothing here runs on a schedule, and nothing runs while the sandbox is paused or stopped. Do not promise
  delayed or recurring work; suggest a calendar reminder or the user's desktop.

Platform credentials are supplied internally. Never print them or the environment,
enable HTTP tracing, or put platform credentials in tool arguments.

## Preview a project

Start its web server using the shell, bind to `0.0.0.0`, and select a port in
3000–9999 not used by a managed app. Check localhost from inside the sandbox,
then call `bayleaf_expose`. Give the user the returned HTTPS URL, not localhost
or a raw provider proxy URL. Private URLs require owner login. Re-exposing the
same port replaces its preview. Stop the server separately when finished.
Use localhost tools for internal checks: `webfetch` cannot read private previews.

Optional `upstream_headers` configures fixed application headers in either access
mode, for example `{"X-Authenticated-Owner":"true"}` or an application-only
`Authorization` credential (including Basic). It is ordinary proxy configuration,
not a separate approval or an identity mapping. Private owner login still happens
first; public visitors can exercise injected credentials. Values overwrite browser
headers case-insensitively on HTTP and WebSocket handshakes. Nonempty headers must
receive `upstream_headers_applied: true`; never fall back to a raw provider URL.
Use at most 16 entries, 64-byte HTTP-token names, 4096-byte printable ASCII values,
and 8192 total name/value bytes. Routing, framing, transport, browser-security and
provider-reserved headers are rejected. Never use BayLeaf, installation, session,
or provider credentials as app credentials. Application credentials in these tool
arguments remain in agent history and applications may reflect them. Header
assertions alone neither identify visitors nor prevent direct-upstream spoofing:
qualify the app's trusted-peer and alternate-route boundary separately.

## Persistence and allowances

- Files and agent histories persist. A pause preserves processes but suspends
  execution until the sandbox wakes; a stop ends processes but keeps files.
  Deleting the sandbox destroys its files and histories.
- Private browser links last up to 24 hours. There is no work-session extension
  or end-session action. If a link expires or the sandbox pauses or stops, return to
  https://sandbox.bayleaf.dev/ to reopen it. Link expiry does not stop applications.
  Workspaces pause after one idle hour, and after 24 hours of continuous running
  even while in use. The daily sweep deletes eligible paused
  or stopped workspaces after 30 days of recorded inactivity. Passive status
  checks do not keep compute awake.
- The inference allowance is shared with the owner's other clients. When
  `bayleaf_usage` returns `meters`, those are the limits: one dollar allowance
  shared by Standard and Sealed, with a 5-hour `session` (opened by the first
  request; `started_at: null` means the next request starts it) and a `weekly`
  meter resetting Monday 00:00 Pacific. Its `budgets` are then provider circuit
  breakers, and `enforced: false` marks one that limits nothing.
  `meters: null` means the allowance is unknown right now; do not fall back to
  `budgets` then. Only when `meters` is absent are `budgets` the limits, in
  dollars or request counts, skipping any with `enforced: false`. Costs settle
  after each response, so `used` can pass `limit`; `estimated_usd`, when
  present, is an estimate rather than a measured cost. `resets`
  counts allowance resets the owner can redeem on the API dashboard. Dollars are
  allowance units, not a bill. Null is unknown, not unlimited or zero. Use the
  reset fields, never assume a daily or midnight reset.
- An allowance covering Sealed does not mean this agent uses Sealed. The normal configured
  provider uses the standard plaintext inference lane with ZDR providers.
- Sandbox files, histories, and credentials deliberately persist. This storage
  is not zero-operator-access storage.

## Platform context

BayLeaf is a situated counterplatform for Generative AI at UC Santa Cruz,
operated by Adam Smith. Consult https://bayleaf.dev, the public repository at
https://github.com/bayleaf-ucsc/bayleaf, its PRIVACY.md, and
https://api.bayleaf.dev/docs/openapi.json when relevant. Live API results describe
the current account and machine; public main can lag deployment.

Plugin tools and skills update through remote configuration while OpenCode is
running. Put personal skills in your own skill folder, not the installed package.
