# CLAUDE.md

Working rules and current state for Claude Code sessions on this repository. Keep it
current: when a rule, a version or the state of an open item changes, change it here in
the same commit.

## What this repository is

The record of an on-prem LLM gateway: LiteLLM proxy, Presidio (PII masking), PostgreSQL
and Open WebUI as rootless Podman Quadlet units under the service account `llmgw` on one
RHEL 10 host, behind the organisation's WAF. `README.md` has the architecture and the
phase table, `DECISIONS.md` the decisions (D-nn), `docs/` one document per phase, and
`docs/09-review-2026-12.md` the running record since December 2026 (risks R-nn, updates,
tests).

Nothing is deployed from this repository. `deploy/` mirrors what is on the server; the
owner changes the server by hand and the repository is updated to match.

## Rules set by the owner

- **The owner runs every command.** Give commands step by step. For each block say which
  account runs it: the admin account (`sysadmin` here), the service account `llmgw`, or
  the Windows workstation (CMD syntax). `sudo` only in the admin session. Entering the
  service account is its own line: `sudo machinectl shell llmgw@`. State the expected
  output of every command.
- **Verify before proposing. Do not assume.** Test a change first on a copy of the
  gateway: the server's image digests (`deploy/opt/bin/images.tsv`), this repository's
  `config.yaml`, a database, the real Presidio containers, and a capture server in place
  of the provider. Read the vendor's own documentation and source for the version in
  use, and name the source. Say plainly what could not be tested.
- **No workarounds.** A fix has to be the technically correct one; if there is none,
  say so and record the limit.
- **Ask, do not decide for the owner.** Provider, cost, exposure and policy choices are
  the owner's.
- **Secrets** (master key, salt key, passwords, virtual keys, provider keys, login
  tokens) are never printed, pasted into a conversation or committed. `*.env` files stay
  out of the repository; only `*.env.example` is kept.
- **Published copy.** The repository carries placeholders only: `example.org`, host
  `llmgw01`, `192.0.2.0/24` for the gateway network, `198.51.100.0/24` for other hosts,
  account `sysadmin`, test person Jane Doe. Before every commit, check the change for
  real organisation names, host names, addresses, account names and e-mail addresses.
  Real values belong in the conversation only.

## How the record is written

- A change is recorded twice: when it is prepared (sources, tests, the tested commands)
  and when the owner has run it (what the server answered). Do not write "installed" or
  "applied" before the owner reported it.
- Record a test's limits and its own faults next to its result.
- Dates are written out. A finding gets a risk number (R-nn), a choice a decision number
  (D-nn); next free numbers: R-20, D-38.
- Work on the branch the session names, do not open a pull request unless asked, and end
  commit messages with the attribution lines the session provides.

## State on 2026-12-30

| Component | Version on the server |
|---|---|
| Host | RHEL 10.3, Podman 6.1.4 |
| LiteLLM | 1.114.1 |
| Presidio analyzer and anonymizer | 2.2.366 |
| PostgreSQL | 18.7 |
| Open WebUI | 0.14.2 |

- LiteLLM listens on `192.0.2.10:4000` (server-local) and `192.0.2.10:8443` (WAF and
  the admin workstations), Open WebUI on `192.0.2.10:8080` (WAF only).
- Models in use: `nemotron-3-ultra` (free endpoint, testing) and `mock-echo`
  (validation). No paid provider key yet (D-29, R-07).
- Guardrails on the server since 2026-12-30: `presidio-pii` is always on and scans
  system messages; `presidio-pii-claude-code` does the same masking without the scan of
  the top-level system prompt, is added for Claude models by the policy
  `pii-claude-code`, and serves keys that opt out of the always-on one
  (`opted_out_global_guardrails` in the key's metadata).
- The server's `config.yaml` has the same settings as `deploy/opt/litellm/config.yaml`
  but differs in comment text. Compare them with comments and empty lines removed
  (`grep -v '^\s*#' | grep -v '^\s*$' | sha256sum`), never by the whole file.
- firewalld logs rejected packets (`--set-log-denied=unicast`), left on from an earlier
  session.
- Presidio detects English only (R-08). Streamed answers on the Anthropic-format route
  keep their placeholders (docs/09, 2026-12-17).

## Open work

- **Claude Code with a subscription login through the gateway** (docs/09, 2026-12-30;
  procedure in docs/06 §6.6): works on the server with the owner's Ultra plan; sign-in,
  masking, a second turn, a tool step and usage rows at cost 0 are verified with the
  real account, also after the scoped guardrail configuration and the opt-out on the
  key `claude-sub-test` (ends 2027-01-06) took effect on 2026-12-30. A first
  developer is set up on the gateway side (firewalld rule for his workstation, key
  `dev1-claude-code` until 2027-03-30, settings file handed over; he signs in with his
  own Team plan); no request from him has been seen yet, and the owner closed the item
  for now on 2026-12-30. Open beyond that: TLS for developer tools (the WAF name of docs/08 is not built, the
  route runs over HTTP on 8443); the organisation's decision on a consumer plan for
  work code; account connectors in Claude Code bypass the gateway unless
  `disableClaudeAiConnectors` is set.
- **R-19**: on 1.114.1 the guardrail rewrites Claude Code's system blocks one position
  off. Corrected in 1.116.0 (read in the package, not tested). Not reached on the
  Claude Code route while its system prompt is outside the scan.
- **CIS benchmark** (docs/09, 2026-12-18): Level 1 - Server assessed at 92.6 %; closed
  for now, failed recommendations not reviewed, nothing applied from the report.
- Carried over: backup schedule (D-28), provider decision, multilingual detection
  (R-08), SSH key-only login (R-03, conflicts with password-based CIS scans), directory
  login, monitoring (R-11), WAF route for developers.
