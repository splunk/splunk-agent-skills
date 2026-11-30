---
name: security
description: Splunk credential store (passwords.conf / StoragePasswords), app-scoped permissions, capability gating, sensitive-field masking, HTTPS/cert handling, and splunklib.ai security — a complete guide so vibe-coders don't accidentally ship insecure apps.
---

# Splunk App Security

## 1. Never hardcode credentials

The following patterns will be flagged by AppInspect and are security risks:

- Cleartext stanzas in `inputs.conf`: `api_key = sk-abc123`
- Environment variables accessed at module load time and baked into conf files
- Hardcoded strings in Python: `api_key = "sk-abc123"`

Splunk provides a built-in encrypted credential store. Use it.

---

## 2. Encrypted credential store (`passwords.conf` / `StoragePasswords`)

Credentials are identified by a **realm + username** pair. The value is the password/secret.

### Store and retrieve with the SDK

```python
import os
import getpass
from splunklib.client import connect

splunk_password = os.environ.get("SPLUNK_ADMIN_PASSWORD") or getpass.getpass("Splunk admin password: ")

# Store once (e.g. from a setup page or admin script) — scope owner/app explicitly
# to the app that will read it back later
service = connect(
    host="localhost", port=8089, username="admin", password=splunk_password,
    owner="nobody", app="myapp",
)

# Read the secret from the environment or prompt — never hardcode it
api_key = os.environ.get("MY_APP_API_KEY") or getpass.getpass("API key to store: ")
service.storage_passwords.create(
    password=api_key,
    username="myapp-api-key",
    realm="myapp",
)

```

> **Gotcha (confirmed live):** `self.service`/an unscoped `Service` (no `owner`/`app`) does **not** see a credential stored under an app-scoped namespace — `storage_passwords.list()` simply omits it, no error, `api_key` stays `None`. This isn't just "wrong realm/username" — even a *correct* realm/username silently misses if the `Service` itself isn't scoped to `owner="nobody", app=<package_id>`. Always construct or connect a scoped `Service` explicitly for both store and retrieve; never rely on a modular input's default `self.service`.
>
> For a full runtime retrieval example (a modular input's `_get_credential()` helper), see [ext-modular-inputs.md §5](ext-modular-inputs.md#5-minimal-working-script).

### Packaging note

`local/passwords.conf` is **not exported** with the app. Credentials set in your dev instance do not ship to production by design. Users must store credentials on each target Splunk instance after installation.

---

## 3. App-scoped permissions (`metadata/default.meta` and sharing)

| Scope | Meaning |
|---|---|
| `user` | Visible only to the owning user |
| `app` | Visible to all users of this app |
| `global` (system) | Visible across all apps |

### Control access and visibility

```ini
# metadata/default.meta

[views/my_dashboard]
access = read : [ * ], write : [ admin ]
export = system    # makes it visible outside this app; omit to keep it private
```

> **Gotcha:** Forgetting `export = system` on a custom visualization makes it invisible outside the app — it simply won't appear in the viz picker on other dashboards.

---

## 4. Capability gating (`authorize.conf` RBAC)

Define a custom capability so admin features can be gated to specific roles.

```ini
# default/authorize.conf

[capability::myapp_admin]
# Grant this capability to roles that should access admin features
```

Check at runtime in Python:

```python
import json

# Check if the authenticated user has the capability
context = json.load(
    self.service.get("authentication/current-context", output_mode="json").body
)
capabilities = context["entry"][0]["content"]["capabilities"]
if "myapp_admin" not in capabilities:
    raise Exception("myapp_admin capability required")
```

Roles are granted capabilities in `authorize.conf` under `[role_<rolename>]` stanzas, or via the Splunk UI under Settings → Access Controls.

---

## 5. Sensitive field masking (`transforms.conf` + `props.conf`)

Prevent PII and secrets from landing in the index at ingest time.

```ini
# default/transforms.conf

[mask_api_key]
REGEX = (api_key=)[^\s&]+
FORMAT = $1REDACTED
DEST_KEY = _raw
```

```ini
# default/props.conf

[sourcetype_with_keys]
SEDCMD-mask_keys = s/api_key=[^\s&]+/api_key=REDACTED/g
```

- `transforms.conf` + `TRANSFORMS-` in `props.conf` applies at index time (permanent — modifies `_raw` in the index).
- `SEDCMD-` in `props.conf` **also applies at index time** (permanent — rewrites `_raw` in the indexing pipeline).
- For display-only suppression that does not modify stored data, use `EVAL-` transforms or SPL expressions at search time.
- Use index-time masking for secrets that must never be stored.

---

## 6. HTTPS and certificate handling

- Splunk's internal REST API uses HTTPS with a self-signed certificate by default.
- `verify=False` in SDK or HTTP library calls disables certificate validation — acceptable only in development, never in production.

| Environment | Recommended approach |
|---|---|
| Development | `verify=False` is tolerable but log a warning |
| Production | `verify='/path/to/ca-bundle.pem'` or add the cert to the system trust store |
| Inside Splunk instance | CA bundle typically at `/opt/splunk/openssl/cert.pem` |

### SSL_CERT_FILE workaround

If `SSL_CERT_FILE` points to a path that doesn't exist on the target instance, SSL verification breaks silently. Guard against it:

```python
import os

CA_TRUST_STORE = "/opt/splunk/openssl/cert.pem"
if os.environ.get("SSL_CERT_FILE") == CA_TRUST_STORE and not os.path.exists(CA_TRUST_STORE):
    os.environ["SSL_CERT_FILE"] = ""
```

This workaround is also required when using `splunklib.ai` on some Splunk installations (see `llm-agents.md`).

---

## 7. `splunklib.ai` security layer

Brief summary — see `llm-agents.md` for full detail.

| Feature | Default | Notes |
|---|---|---|
| System-prompt hardening | Auto, always on | Injection-resistance rules injected for every Agent, no config required |
| `invoke_with_data(instructions, data)` | Opt-in | Separates your instructions from untrusted data to reduce prompt injection risk |
| `detect_injection(text)` | Opt-in | Scan user input before passing to the agent |
| `truncate_input(text)` | Opt-in | Cap input length before passing to the agent |
| Audit logging | Opt-in | Log tool names and call IDs via the SDK logger; **never** log message content or PII |

---

## 8. AppInspect will catch it

AppInspect flags hardcoded credentials and missing permissions among many other checks — full list and fixes: [exporting.md § AppInspect validation](exporting.md#appinspect-validation).

If credentials are stored in `StoragePasswords`, permissions are set in `metadata/default.meta`, and `app.conf` is complete, the credential and permissions checks will pass.
