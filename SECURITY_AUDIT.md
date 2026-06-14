# Security Audit — Odysseus

Independent review of this fork's source (branch `dev`). Scope: command execution,
path handling, authentication/authorization, CORS/CSRF, SSRF, SQL injection,
secret handling, and the agent tool sandbox. Method: source review.

**Overall:** Odysseus is **more security-conscious than typical** self-hosted apps.
No SQL injection, no `eval`/`exec`/`pickle`/unsafe-YAML, no disabled TLS
verification, CORS defaults to loopback only, session/API/webhook tokens use
`secrets` with strong entropy, owner-scoped DB queries, a nonce-based CSP, and an
auth middleware that correctly resists the "reverse proxy connects from loopback"
trust trap. The findings below are real but mostly require specific preconditions;
the headline one (F1) is the exception and deserves a fix.

Severity scale: Critical / High / Medium / Low / Info.

---

## F1 — Agent file tools can read & write Odysseus's own secret store  ·  **High**

**Where:** `src/tool_execution.py` (`_tool_path_roots`, `_resolve_tool_path`,
`_SENSITIVE_BASENAMES`), `src/agent_tools/filesystem_tools.py` (`read_file` /
`write_file`).

**What.** The agent's `read_file`/`write_file` tools confine model-supplied paths
to a set of allowed roots. `DATA_DIR` (the app's `data/` directory) is an allowed
root. A sensitive-path deny-list blocks external secrets — `.ssh`, `.gnupg`,
`.env`, `.netrc`, `id_rsa`, `authorized_keys`, shell rc files — **but not
Odysseus's own secret files**, which live in `data/`:

| File | Contents |
|---|---|
| `data/sessions.json` | **live session tokens** (incl. admin) |
| `data/auth.json` | admin password hash |
| `data/.app_key` | Fernet key that encrypts all stored provider API keys |
| `data/app.db` | sessions, messages, documents, encrypted API keys |
| `data/scheduled_emails.db` | queued mail |

Because `data/` is an allowed root and these basenames are not on the deny-list,
`read_file("sessions.json")` (etc.) succeeds.

**Impact.**
- Read `sessions.json` → steal a valid admin session token → **full account
  takeover without the password**.
- Read `.app_key` + `app.db` → **decrypt every stored provider API key**.
- Read `auth.json` → offline-crack the admin password.
- `write_file` uses the same resolver → overwrite `auth.json` with an
  attacker-known hash, or plant a shell-executing scheduled task = **persistence /
  privilege escalation**.

**Trigger.** Prompt injection. Odysseus's agent ingests untrusted content by
design — IMAP email triage, web search/fetch, uploaded documents, MCP tool
output. Any of these can carry instructions that steer the agent into reading and
exfiltrating the files above. The codebase already recognises this class of
attack (`tool_execution.py` comment: *"Prompt-injection in an admin's chat can
weaponise 'read /etc/shadow'"*) — the gap is that the defense covers external
secrets but not the app's own.

**Why it's not "just by design".** The product intends the agent to have a
workspace. It does **not** intend the agent to read its own auth/session/key
material — that's an authz boundary, and the deny-list shows the authors meant to
enforce one. The data dir was simply omitted.

**Remediation (cheap, high value).**
1. Add Odysseus's own secret files to `_SENSITIVE_BASENAMES` /
   `_SENSITIVE_FILE_PATTERNS`: `auth.json`, `sessions.json`, `app.db`,
   `scheduled_emails.db`, `.app_key` (and any `*.db`/`*.key` under `data/`).
2. Better: stop using `DATA_DIR` itself as the agent root. Point file tools at a
   dedicated `data/workspace/` subfolder and keep secrets a level up, outside any
   allowed root.
3. Defense in depth: store `.app_key` outside `DATA_DIR`, or derive it from an
   env/OS keychain secret so reading the file alone isn't enough.

---

## F2 — Unsandboxed agent shell amplifies any prompt injection  ·  **High (by design, under-guarded)**

**Where:** `src/builtin_actions.py` (`action_ssh_command`, `action_run_local`,
`action_run_script` — all `subprocess.run(..., shell=True)`),
`src/agent_tools/filesystem_tools.py:383` (*"the shell … is NOT sandboxed and can
reach outside it"*).

**What.** While file tools are path-confined, the shell tool is explicitly not.
Combined with the same prompt-injection surface as F1, a successful injection
yields arbitrary command execution as the Odysseus process user — the file-tool
confinement in F1 is moot once the shell is reachable.

**Mitigating factors.** Shell/Python/file tools are admin-gated for non-admin
users (per README). So this needs either an admin-driven agent session or a
triggered/automation run that has tool access.

**Remediation.** Default-deny shell for autonomous/triggered (scheduled, webhook,
email-triage) runs; require explicit per-session opt-in; offer a command
allowlist and an OS sandbox (sandbox-exec / bubblewrap / container) for the shell
action; gate shell behind an interactive confirmation when the turn was initiated
by ingested content rather than a human prompt.

---

## F3 — `LOCALHOST_BYPASS` trust depends on the proxy adding forwarding headers  ·  **Medium**

**Where:** `app.py` `_is_trusted_loopback` + `AuthMiddleware`.

**What.** Loopback trust is granted when `client.host` is `127.0.0.1`/`::1` and no
proxy-forwarding headers are present. This is a thoughtful check, but if Odysseus
is fronted by a reverse proxy that does **not** add any of the recognised headers
(`x-forwarded-for`, `cf-connecting-ip`, …), remote visitors arrive as bare
loopback and, with `LOCALHOST_BYPASS=true`, **bypass auth entirely**.

**Mitigating factors.** Requires `LOCALHOST_BYPASS=true` (default `false`) and a
misconfigured proxy. The README already says to keep it false behind proxies.

**Remediation.** Prefer binding to a UNIX domain socket for "local only", or
require an explicit `TRUSTED_PROXY` allowlist rather than inferring trust from the
absence of headers (absence is attacker-controllable).

---

## F4 — `/api/models` ignores `LOCALHOST_BYPASS`  ·  **Low (consistency)**

`routes/model_routes.py` `api_models` 401s loopback callers even when
`LOCALHOST_BYPASS=true`, unlike `require_user` everywhere else. Functional
inconsistency, not a security hole. (Surfaced while debugging the model picker.)

---

## F5 — Webhook token compared with non-constant-time DB equality  ·  **Low (hardening)**

`routes/task_routes.py` `webhook_trigger` matches `webhook_token` via a SQL `==`.
The token is `secrets.token_urlsafe(32)` (256-bit), so a timing oracle is not
practically exploitable; noted only for defense-in-depth (constant-time compare).

---

## F6 — CSP allows `style-src 'unsafe-inline'`  ·  **Low (acknowledged in-code)**

`core/middleware.py` retains `'unsafe-inline'` for styles (documented as a
visual-only risk, since inline styles don't execute script). Noted for
completeness.

---

## Checked and found solid (no action)
- **SQL injection:** ORM/parameterized throughout. The one raw f-string query
  (`routes/email_pollers.py:996`) interpolates only schema-derived column names,
  never user input; the value is bound with `?`.
- **Path traversal (HTTP routes):** `upload_routes` validates the file ID and
  checks ownership; file resolvers use `realpath` + `commonpath` containment.
- **CORS:** defaults to `http://localhost,http://127.0.0.1`; the `'*'` warning at
  boot comes from the bundled SearXNG, not Odysseus.
- **Auth middleware:** correct CORS-preflight handling, narrow exemptions,
  `compare_digest` on the internal-tool token, tunnel-aware loopback detection.
- **Secrets:** session/API/webhook tokens use `secrets`; provider keys are
  Fernet-encrypted at rest (see F1 for the key-file caveat).
- **No** `eval`/`exec`/`pickle`/`yaml.load`/`verify=False`.

---

*Disclosure note:* findings are reported constructively to help the maintainer
harden the project. F1–F3 are worth an upstream issue/PR. No working exploit code
is included.
