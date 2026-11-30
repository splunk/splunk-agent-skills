---
name: versions-and-setup
description: Recommended Splunk Enterprise version, bundled Python version, how to confirm both on an instance, uv dev venv setup (dev-side only), and the runtime/dev split.
---

# Versions and Setup

## Recommended Splunk Enterprise version

Target the **10.4 line** (latest as of this writing) unless the user's app must support an older release. If they name an older version, note it and adjust guidance — some SDK features, conf options, and doc URLs differ between major lines.

## Confirming versions on the instance

Always verify rather than assume — the version in a container image or shared environment may not be what you expect.

```bash
# Splunk version
splunk version

# List all bundled Python binaries
ls $SPLUNK_HOME/bin/python3*

# Check the highest versioned one directly
$SPLUNK_HOME/bin/python3.13 --version
```

**Important:** bare `python` and `python3` on the system PATH may alias an older interpreter — or a system Python that is entirely separate from what Splunk uses. Never assume them. Always use the versioned binary (`python3.13`, `python3.12`, etc.) from `$SPLUNK_HOME/bin/`.

Splunk Enterprise 10.4 bundles **Python 3.13**. Earlier lines bundle earlier versions:

| Splunk Enterprise | Bundled Python |
|---|---|
| 10.4 | 3.13 |
| 10.3 | 3.11 |
| 9.x | 3.7 – 3.9 (varies by patch) |

Confirm with `ls $SPLUNK_HOME/bin/python3*` on the actual instance rather than relying on the table above.

## `python.required` — pinning the interpreter

Set `python.required` in `inputs.conf` (for modular inputs) or `commands.conf` (for search commands) to declare which Python versions the extension point requires (comma-separated list). Splunk filters to available versions and runs the highest match.

```ini
[<stanza>]
python.required = 3.13
```

This pins to Python 3.13 (Splunk 10.4's bundled version). If the target instance bundles multiple Python 3 versions, specify a list: `3.9, 3.13`. Splunk picks the highest available.

`python.required` is available from Splunk Enterprise 10.2+. On older versions, use the deprecated `python.version = python3` key (still works for backward compatibility).

> Source: [Python compatibility — dev.splunk.com](https://dev.splunk.com/enterprise/docs/developapps/python-compatibility)

## Dev environment with `uv` (dev-side only)

The dev venv is for **tooling only** — linting, type-checking, and vendoring deps. It does not run your app code. Splunk uses its own interpreter at runtime.

**Install `uv`:**

See https://docs.astral.sh/uv/ for the current installation method. If you don't already have `uv`, install it before continuing — it's a prerequisite for the dev workflow.

**Create the venv, matching Splunk's bundled Python:**

```bash
uv venv --python 3.13
source .venv/bin/activate
```

Match the Python version to what Splunk bundles (confirmed above) so that `basedpyright`'s type resolution reflects what will actually run.

**Install dev deps:**

```bash
uv pip install splunk-sdk basedpyright ruff
```

| Package | Purpose |
|---|---|
| `splunk-sdk` | SDK source for `splunklib` — enables accurate type-checking by basedpyright; does not include separate type stubs |
| `basedpyright` | Static type checker (LSP-aware, stricter than pyright defaults) |
| `ruff` | Linter + formatter |

Write type hints on app Python (function signatures, class attributes) — `basedpyright` only catches what's annotated. Untyped code passes silently.

**The two jobs of the dev venv:**

1. **Lint/type-check** the app's Python: `basedpyright <app>/bin/`, `ruff check <app>/bin/`
2. **Vendor runtime deps** into the app before export: `uv pip install --target <app>/bin/lib/ <dep>`

That's it. The venv has no other role.

## The runtime split — the most important thing to understand

| Where code runs | Python used | Sees |
|---|---|---|
| Dev machine (lint, type-check) | Dev venv (`$PWD/.venv/bin/python3.13`) | Everything in `.venv/lib/` |
| Splunk Enterprise (app at runtime) | `$SPLUNK_HOME/bin/python3.13` | Only `<app>/bin/lib/` on `sys.path` |

**Consequences:**

- A package installed in your dev venv but **not vendored** into `<app>/bin/lib/` will raise `ImportError` inside Splunk even if it imports fine locally.
- Splunk's bundled Python does **not** ship `splunklib` — vendor it into `bin/lib/` like any other runtime dep (same for `requests`, `openai`, `anthropic`, etc.). Never assume it's ambiently available.
- The dev venv is **never** on Splunk's path and **never** executes app code.

**Vendor a runtime dep:**

```bash
uv pip install --target <app>/bin/lib/ requests
```

Commit `bin/lib/` with the app. Do not gitignore it — it is part of the shippable artifact.

## Verifying the runtime path

To confirm a modinput script is loading `splunklib` from the right place (not a stray system install), add this inside the script temporarily:

```python
import splunklib.client as client
import sys
print(client.__file__, file=sys.stderr)
```

Run it by hand (see [dev-loop.md](dev-loop.md)) and check stderr. You should see a path under `<app>/bin/lib/`, not under your `.venv`. Remove the debug line before shipping.
