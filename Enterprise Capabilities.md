# Enterprise Capabilities (Phase 1)

AIRM's enterprise foundation: seven capabilities covering dependency management, OS-level supervision, security, and configuration lifecycle. All are available from the `Manage.bat` / `manage.sh` CLI and (where noted) the loopback REST API on `http://127.0.0.1:8500`.

---

## 1. Enterprise Dependency Discovery

Machine-readable inventory of everything the AI stack depends on: runtimes (git, python, node, npm, uv, java, docker, ollama) with versions and paths, GPU driver and SDK stacks (NVIDIA driver, CUDA, ROCm), platform features (WSL, hardware virtualization), hardware specs, and detected GPU vendors.

```powershell
Manage.bat inventory        # console summary + generated/dependency-inventory.json
```
Also exposed as `GET /api/inventory` (cached 5 minutes).

## 2. Intelligent Dependency Repair

The inventory drives remediation. `Manage.bat repair` audits missing dependencies and — with your explicit per-package consent — installs them via the platform package manager (winget / Homebrew), validates the install (PATH refresh + version re-probe), and writes an audit report to `generated/repair-report.json`. Heavy or privileged dependencies (Docker, CUDA, ROCm, drivers, WSL) get guided instructions instead of silent installs. The dashboard's repair endpoint is plan-only: installs never happen without console consent.

## 3. OS Service Integration

Run the self-healing watchdog as a **Windows Service** (delayed auto-start, `sc failure` recovery policy, Event Log integration) or a **systemd user unit** on Linux (`Restart=on-failure`, enabled at boot). Two-tier supervision: the OS restarts the watchdog; the watchdog restarts the daemons. See [[Installation]] for setup and the LocalSystem credential note.

```powershell
Manage.bat service install|uninstall|start|stop|status
```

## 4. Secure Credential Management

Secrets live in the native OS credential store — Windows Credential Manager (DPAPI encryption at rest), macOS Keychain, or Linux Secret Service — with optional read-through to HashiCorp Vault, Azure Key Vault, or AWS Secrets Manager via their official CLIs (`secrets:` section in `settings.yaml`). Keys found in legacy plaintext locations are automatically promoted. Every write, rotation, and deletion is audit-logged to `logs/audit.log` (names only, never values).

```powershell
Manage.bat secret list                    # where each provider key resolves from
Manage.bat secret set GEMINI_API_KEY      # store/rotate (input hidden)
Manage.bat secret delete GEMINI_API_KEY
```

## 5. Authentication & Authorization

Role-based access control on the control plane with three credential types:

* **Session token** — printed at dashboard start; full admin (legacy behavior preserved).
* **Local users** — PBKDF2-hashed passwords; log in via `POST /api/auth/login` to receive a 12-hour HS256 JWT carrying the user's role.
* **API keys** — `airm_…` tokens shown once and stored as SHA-256 digests; can be scoped to a subset of their role's permissions and marked as **service identities** for machine callers.

Roles: `admin` (everything) · `operator` (read + control) · `viewer` (read). State-changing endpoints enforce `configure` or `control` permissions — missing credential → `401`, insufficient role → `403`. Auth events land in the audit log.

```powershell
Manage.bat user add|remove|list <name>
Manage.bat apikey create|revoke|list <name>
```

> OAuth2 / OIDC / SAML / LDAP federation arrives with the Enterprise Security Integration capability and will plug into this same identity model.

## 6. Version Migration Framework

Ordered, versioned migrations for configuration and runtime artifacts, applied automatically at startup with a pre-migration backup as the rollback point, per-step downgrades where reversible, persisted history, and a compatibility gate: a schema newer than the installed build refuses to start. See [[Troubleshooting]] for commands.

## 7. Configuration Versioning

Every managed change to `settings.yaml`, `providers.yaml`, or `models.yaml` snapshots the prior version: numbered history, unified diffs, reversible rollback, tags, and detection of out-of-band hand-edits (flagged as conflicts and preserved). See [[Troubleshooting]] for commands.

---

**Audit trail:** capabilities 4–7 share a JSONL audit log at `logs/audit.log` recording secret access, auth events, migrations, and configuration changes — names and outcomes only, never secret values.
