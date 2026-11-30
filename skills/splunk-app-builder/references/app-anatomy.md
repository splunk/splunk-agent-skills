---
name: app-anatomy
description: Minimal Splunk app directory structure, default/ vs local/ precedence, metadata/default.meta permissions, and where each extension point's files live.
---

# App Anatomy

## Minimal layout

```
<appname>/
├── default/
│   └── app.conf          # Required — identity, label, version
├── local/                # Dev overrides (wins over default/; NOT packaged)
├── bin/                  # Python scripts (modinputs, search commands)
│   └── lib/              # Vendored runtime deps (uv pip install --target here)
├── appserver/
│   └── static/           # JS/CSS for dashboards and custom viz
│       └── visualizations/
│           └── <name>/   # Custom visualization files
├── metadata/
│   └── default.meta      # Permissions / sharing for conf objects
└── README
```

Every directory is optional except `default/app.conf`. Create only what the extension point requires — don't scaffold dirs you won't use.

### What each piece is for

| Path | Purpose |
|---|---|
| `default/app.conf` | Required. Defines app identity (`[ui]` label, `[launcher]` description, `[package]` id + version). |
| `default/` | Shipped configuration — the source of truth for packaged apps. Checked into source control. |
| `local/` | Dev overrides. Wins over `default/` at runtime. Never packaged for distribution. Good for secrets and local tweaks. |
| `bin/` | Python scripts executed by Splunk (modinputs, search commands). Splunk calls these directly. |
| `bin/lib/` | Conventional location for vendored runtime deps. Add it to `sys.path` before importing those deps; Splunk does not add it recursively for you. |
| `appserver/static/` | Static assets (JS, CSS) served by Splunk Web for dashboards and custom viz. |
| `appserver/static/visualizations/<name>/` | All files for one custom visualization: `visualization.js`, `visualization.css`, `formatter.html`, `preview.png`; plus optionally `src/visualization_source.js`, `webpack.config.js`, `package.json` if using a build step. The conf stanza goes in `default/visualizations.conf` at the app root, not here. |
| `metadata/default.meta` | Sets permissions and sharing for conf objects. Required for custom vizs and search commands to be visible outside the app. |

### Vendor Python dependencies

Splunk launches scripts from `bin/`, but does not recursively add `bin/lib/` to Python's import path. Vendor runtime dependencies there, including `splunk-sdk` (`splunklib`), and bootstrap that path before the first import from a vendored package:

```python
import os
import sys

sys.path.insert(0, os.path.join(os.path.dirname(__file__), "lib"))

from splunklib import client
```

Use the same bootstrap in modular inputs, search commands, and other Python scripts that import vendored dependencies. A dependency installed only in your development environment will not be available to Splunk at runtime.

## `default/` vs `local/` precedence

At runtime, Splunk merges conf files from both directories. **`local/` always wins** over `default/` when the same stanza key appears in both.

| Layer | When to use |
|---|---|
| `default/` | Ship here. Checked into source control. Overridable by admins. |
| `local/` | Dev and admin overrides. Never package this. Credentials live here (Splunk manages them). |

**Rule:** develop in `local/` when experimenting; move finalized config to `default/` before export. Never ship `local/`.

## `metadata/default.meta`

Controls which conf objects are visible to other apps and users. Without the right permissions, a custom viz won't appear in the picker and a search command won't be usable outside the app.

```ini
# metadata/default.meta

# Make all objects in this app readable by everyone (required for viz/commands)
[]
access = read : [ * ], write : [ admin, power ]
export = system

# Override for a specific conf object
[visualizations/<viz-stanza-name>]
access = read : [ * ], write : [ admin ]
export = system
```

`export = system` makes the object visible globally — across all apps. Without it, a custom visualization only appears within the app that defines it.

## `app.conf` minimal example

Three sections are required for a shippable app:

```ini
[ui]
label = My Splunk App
is_visible = 1

[launcher]
description = One-line description of what this app does.
author = Your Name
version = 1.0.0

[package]
id = my_splunk_app
check_for_updates = 0
```

- `[package] id` must match the app directory name exactly.
- `[launcher] version` must be semver-style (`major.minor.patch`).
- `is_visible = 1` shows the app in the Splunk Web navigation bar. Set to `0` for utility/library apps.

## Where each extension point's files live

| Extension point | Key files / dirs |
|---|---|
| Dashboard (Simple XML) | `default/data/ui/views/<name>.xml` |
| Dashboard (JS/CSS) | `appserver/static/<name>.js`, `appserver/static/<name>.css`; linked from the dashboard XML |
| Custom visualization | `appserver/static/visualizations/<name>/visualization.js`, `visualization.css`, `formatter.html`, `preview.png`; stanza in `default/visualizations.conf`; export in `metadata/default.meta` — see [ext-custom-viz](ext-custom-viz.md) |
| Modular input | `bin/<name>.py`; stanza in `default/inputs.conf`; schema in `README/inputs.conf.spec` |
| Scripted input | `bin/<script>`; stanza in `default/inputs.conf` (`[script://$SPLUNK_HOME/etc/apps/<app>/bin/<script>]`) — no `README/inputs.conf.spec` entry needed, no SDK involvement |
| Search command | `bin/<name>.py`; stanza in `default/commands.conf` (`chunked = true`, `python.required = 3.13`); export in `metadata/default.meta` — see [ext-search-commands](ext-search-commands.md) |
| REST endpoint | `bin/<name>.py`; stanza in `default/restmap.conf` (`[script:<name>]` or `[admin_external:<name>]` + `[admin:<name>]`); `default/web.conf [expose:<name>]` if it needs to be reachable through Splunk Web (port 8000) — see [ext-rest-endpoints](ext-rest-endpoints.md) |
| Alert action *(not covered by this skill — see SKILL.md § Limitations)* | `default/alert_actions.conf`; `bin/<name>.py`; `appserver/static/` for UI |

## Installing an app

See [dev-loop.md § Installing onto Splunk Enterprise](dev-loop.md#installing-onto-splunk-enterprise) for the full preflight/install decision process.
