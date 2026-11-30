---
name: splunk-app-builder
description: "Use when building, extending, mounting, or debugging a Splunk app — adding a dashboard, custom visualization, modular/scripted input, custom search command, or custom REST endpoint, embedding an LLM/AI agent with splunklib.ai, wiring custom JS/CSS, getting an extension to load on a Splunk Enterprise instance, or chasing an error Splunk silently swallowed. Use even for routine Splunk app work; prefers the Splunk Python SDK (splunklib)."
license: Apache-2.0
allowed-tools:
  - shell
  - web
  - mcp
requires-mcp: false
metadata:
  splunk:
    domain: app-development
    products:
      - splunk-python-sdk
    entities:
      - dashboards
      - custom visualizations
      - modular and scripted inputs
      - custom search commands
      - custom REST endpoints
      - splunklib.ai LLM agents
      - credential store
      - app packaging
      - app validation
    triggers:
      - building or extending a Splunk app
      - adding a dashboard, custom visualization, modular/scripted input, custom search command, or custom REST endpoint
      - embedding an LLM or AI agent in a Splunk app
      - getting a Splunk extension to load, reload, or stop silently failing
      - storing a credential or API key in a Splunk app
      - packaging or exporting an app as .spl/.tgz for Splunkbase
    not-for:
      - alert actions
      - operational administration of a Splunk deployment (cluster health, capacity planning, performance tuning, incident response)
    outcomes:
      - a working extension mounted, reloaded, and verified on a Splunk Enterprise instance
      - the root cause of a silently failing extension, identified from the correct log
      - a packaged, AppInspect-checked app ready for Splunkbase distribution
---

# Splunk App Builder

Guided builder for **Splunk app extension points**. A Splunk app extends Splunk by adding things like screens, charts, data feeds, search commands, and API endpoints. This skill covers six extension points end to end — build, mount onto a Splunk Enterprise instance, reload, debug, and export for distribution:

- **Dashboards** (with custom JavaScript/CSS) — lay out and visualize data, add interactivity.
- **Custom visualizations** — a new chart type Splunk doesn't ship.
- **Modular inputs** — pull data into Splunk from an external source on a schedule.
- **Scripted inputs** — a simpler, SDK-free way to ingest data from a script's stdout.
- **Custom search commands** — transform, generate, or aggregate search results with your own Python (SPL `| mycommand`).
- **Custom REST endpoints** — expose your own API route on Splunk's management port (and optionally through Splunk Web).

Plus a cross-cutting capability that runs *inside* those points:

- **LLM agents** — embed an LLM with the public `splunklib.ai` SDK (any provider, your own key).

**Build with the least machinery that works:** prefer a plain `.conf` over code, and the Splunk Python SDK (`splunklib`) over hand-rolled REST/CLI when code is needed. Full ladder below.

**Before creating any files**, confirm these four things if the user hasn't already provided them — ask all at once, not one at a time:

1. **Target directory** — where to create the app on disk
2. **App name / id** — determines directory name, `[package] id`, stanza names, and tarball root
3. **Splunk admin access** — confirm admin access is available for credential store and REST API operations; do not ask users to paste passwords into chat
4. **External credential requirements** — identify which API keys or tokens are needed; collect actual values only through Splunk's credential store or a runtime prompt when a command needs them

**Splunk docs access — degradation order:** Use `mcp__splunk_docs__search_splunk_docs` / `mcp__splunk_docs__read_splunk_doc` when available. If not, fall back to `WebFetch` on `dev.splunk.com` or `help.splunk.com` (URLs in [references/doc-urls.md](references/doc-urls.md)). If that also fails, ask the user to paste the relevant doc section or confirm the behavior. Never block on docs unavailability — skip the doc check and proceed with what's known if the user is in a hurry.

> **Always ask first.** Start every new conversation with: *"Have you built a Splunk app before, or is this your first one?"* — unless their opening message already makes it obvious (e.g. they paste a stack trace, or say "I'm new"). Never infer experience level from memory, prior sessions, or guesswork. See [references/interview.md](references/interview.md) for how to adjust once you know. For beginners: do everything yourself — run commands, create files, handle the full flow. Only pause to ask when you genuinely can't proceed without their input (a credential to set as an env var, a choice between options). Don't hand a beginner a list of commands to run themselves.

---

## When to Activate

Activate this skill when the user:

- Wants to build or extend a Splunk app (dashboard, custom viz, modular/scripted input, search command, REST endpoint, LLM agent)
- Is debugging a Splunk extension that isn't appearing, loading, or running
- Needs to install an app onto a Splunk Enterprise instance
- Asks how to store credentials, API keys, or secrets in a Splunk app
- Mentions `splunklib`, `splunklib.ai`, `inputs.conf`, `commands.conf`, `restmap.conf`, `visualizations.conf`, or `SimpleXML`
- Pastes a Splunk error from `python.log`, `splunkd.log`, or the browser console
- Wants to package or export a Splunk app as `.spl`/`.tgz` for Splunkbase

**Limitations — this skill does not cover:**
- Alert actions (not yet supported — consult Splunk's alert action docs on dev.splunk.com directly)
- Splunk Cloud administration or SplunkBase submission process beyond packaging
- Company-internal connectors (`bedrock_connector.py`, `circuit_connector.py`) — not public
- Splunk ITSI, ES, or other premium apps

---

## Prerequisites

| Tool / Access | Purpose | Verify |
|---|---|---|
| Splunk Enterprise instance (local or Docker) | Runtime target for mounting and testing apps | `splunk version` or `docker ps` |
| Splunk Python SDK (`splunklib`) | SDK used by modular inputs, searches, and `splunklib.ai` examples | Bundled with Splunk; optionally `pip show splunk-sdk` for dev type-checking |
| `uv` | Dev tooling for venv setup, linting, and vendoring dependencies | `uv --version` |
| Python 3.13 dev venv | Match Splunk 10.4 bundled interpreter for local lint/type-checking | `uv venv --python 3.13 && source .venv/bin/activate` |
| `basedpyright` + `ruff` | Static type checking and linting/formatting of the app's Python, using type hints | `basedpyright <app>/bin/`, `ruff check <app>/bin/` |
| Splunk Docs MCP (`mcp__splunk_docs__*`) — optional | Search and read Splunk documentation; falls back to `WebFetch` | `mcp__splunk_docs__search_splunk_docs` is listed in the session's tools |
| Splunk AppInspect MCP (`mcp__splunk_appinspect__inspect`) — optional | Pre-certification check of the exported `.tgz` | `uvx splunk-appinspect mcp-server` starts without error |

The dev venv is for **tooling only** (linting, type-checking, vendoring deps). Splunk uses its own bundled Python at runtime — the venv never runs app code.

See [references/versions-and-setup.md](references/versions-and-setup.md) for full setup.

---

## Workflow Overview

```text
┌───────────────────────────────────────────────────┐
│ Step 0: Prerequisites  ->  versions-and-setup.md   │
└────────────────────────────┬────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────┐
│ Step 1: Scaffold       ->  app-anatomy.md          │
└────────────────────────────┬────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────┐
│ Step 2: Implement      ->  ext-dashboards          │
│                            ext-custom-viz          │
│                            ext-modular-inputs      │
│                            ext-search-commands     │
│                            ext-rest-endpoints      │
│                            llm-agents              │
└────────────────────────────┬────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────┐
│ Step 2b: Vendor deps   ->  ext-modular-inputs §9   │
│   uv pip install           requirements.txt        │
│   --target bin/lib/        tracks what's vendored  │
└────────────────────────────┬────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────┐
│ Step 3: Install        ->  dev-loop.md             │
│                        (AppInspect + Web upload)   │
└────────────────────────────┬────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────┐
│ Step 4: Reload & see   ->  dev-loop.md             │
│                        (debug/refresh or restart)  │
└────────────────────────────┬────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────┐
│ Step 5: Debug if blank ->  debugging.md            │
│                        (check logs FIRST)          │
└────────────────────────────┬────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────┐
│ Step 6: AppInspect     ->  exporting.md            │
│                        (MCP / uvx / pip)           │
└────────────────────────────┬────────────────────────┘
                             │
┌────────────────────────────▼────────────────────────┐
│ Step 7: Export         ->  exporting.md            │
│                        (.spl/.tgz tarball)         │
└───────────────────────────────────────────────────┘
```

*Already set up? Skip step 0.*

**Required response for a new app goal:** When the user describes what they want to build (rather than asking a narrow question about one step), outline the end-to-end lifecycle in the response: scaffold the app, implement the extension, mount/install it on a Splunk Enterprise instance, reload or apply the changes, debug and verify it, then package/export it. Naming the extension point, showing a directory tree, or giving implementation details alone is not a complete workflow. Keep the outline concise when the user is only asking for a recommendation, and make clear which steps can be handled once the target instance and access are known.

**Building more than one app in a session?** Take one app through the full loop above (steps 1-7, including a real install and one live run) before fanning out to build the rest. A bug hit at step 3+ (unvendored `splunklib`, unscoped credential lookup, a scheme collision) is invisible at steps 1-2 and gets multiplied across every app built in parallel before it surfaces.

---

## Pick what you're adding

Find your goal in the left column. **Experts:** read the "Use" column and jump to the reference. **Beginners:** start from "I want to...". YES = covered in depth here; NO = not yet, but the tool named is correct — follow the linked Splunk docs so you don't dead-end.

| I want to... | Use | Reference |
|---|---|---|
| Show/lay out data on a screen, add buttons or interactivity | Dashboard + custom JS/CSS | YES [ext-dashboards](references/ext-dashboards.md) |
| Draw a chart type Splunk doesn't ship | Custom visualization | YES [ext-custom-viz](references/ext-custom-viz.md) |
| Pull data from an API/source on a schedule | Modular input | YES [ext-modular-inputs](references/ext-modular-inputs.md) |
| Run a one-off script to ingest data, no structured config needed | Scripted input | YES [ext-modular-inputs §15](references/ext-modular-inputs.md#15-scripted-inputs-script--100-splunk-core-zero-sdk-involvement) |
| Add an LLM / AI agent to my app | `splunklib.ai` (runs inside a modinput or search command) | YES [llm-agents](references/llm-agents.md) |
| Store a password or API key securely | Encrypted credential store | YES [security](references/security.md) |
| Transform or score search results with my own logic | Custom search command | YES [ext-search-commands](references/ext-search-commands.md) |
| Expose a custom API endpoint | Custom REST handler | YES [ext-rest-endpoints](references/ext-rest-endpoints.md) |
| Do something when an alert fires (notify, webhook) | Alert action | NO — not yet covered; see Splunk's alert action docs on dev.splunk.com |

Stuck mid-build? → [debugging](references/debugging.md) · [dev-loop](references/dev-loop.md) (install/reload/cache) · [exporting](references/exporting.md) (package & ship)

---

## How to build it (precedence ladder)

Pick the **lowest rung** that solves the task — less code means less to debug:

1. **Conf only** — if a `.conf` stanza alone does it (a simple input, props/transforms), write no script. A vibe-coder doesn't need to write code that Splunk doesn't require.
2. **Splunk SDK (`splunklib`)** — when code *is* needed: `service.jobs.oneshot(...)` + `JSONResultsReader` for searches, `splunklib.modularinput.*` for modinputs, `service.inputs`/`service.confs` for config. Don't reinvent what the SDK already wraps.
3. **Raw REST / CLI** — only for the rare thing the SDK doesn't cover.

> **Whenever you handle a password, API key, or any external credential** — stop. Use Splunk's encrypted credential store, not a cleartext conf stanza or hardcoded string. AppInspect will flag it; more importantly, it's the right thing to do. → [references/security.md](references/security.md)

---

## When Splunk swallows the error

Splunk frequently fails silently — a blank panel, a missing input, an absent viz, an ignored conf. **Always check the log first, before assuming a code bug.**

| Symptom | Where the real error is |
|---|---|
| Modular/scripted input missing from UI / never runs | `$SPLUNK_HOME/var/log/splunk/splunkd.log`, `python.log`; run the script by hand (see step 5) |
| Dashboard panel blank / JS not working | **Browser console** (Splunk won't surface JS errors) |
| Custom viz not in the picker | Browser console; check `visualizations.conf` stanza name matches folder name; check `default.meta` export |
| Search command errors | `python.log` for ordinary exceptions; `search.log` in the job's dispatch dir for chunked-protocol-level failures — different locations |
| REST endpoint (`scripttype=python`) crash | `python.log` **only** |
| REST endpoint (`scripttype=persist`) crash | `splunkd.log` **only**, tag `PersistentScript` — opposite of the row above |
| Conf change ignored | `splunk btool <conf> list --debug`; confirm `local/` vs `default/` precedence |
| Stale JS/CSS after edit | Cache not busted — `debug/refresh` + hard reload; disable dev caching in `web.conf` |

Full detail: [references/debugging.md](references/debugging.md).

---

## Examples

**Beginner — describe a goal:**
```text
I want to pull data from a REST API into Splunk on a schedule
```
Expected output: Skill identifies modular input as the right extension point, then walks through all 6 steps — scaffold, implement, mount, reload, debug, export.

**Expert — name an extension point:**
```text
modular input --scheme introspection is failing silently
```
Expected output: Skill jumps directly to `python.log` and manual `--scheme` verification — no beginner hand-holding.

**Debugging — paste an error:**
```text
error while loading shared libraries: libssl.so.1.1: cannot open shared object file
```
Expected output: Skill identifies missing `LD_LIBRARY_PATH=$SPLUNK_HOME/lib`, gives the corrected command, and explains why Splunk's Python binary requires it.

**Security:**
```text
how do I store an API key for my modular input?
```
Expected output: Skill routes to `StoragePasswords` — never cleartext conf. Provides code snippet for storing and retrieving credentials.

---

## Troubleshooting

| Issue | Solution |
|---|---|
| Input/viz/dashboard missing entirely | Start from basics: check stanza exists, app is mounted, restart was done |
| `error while loading shared libraries: libssl.so.X` | Prepend `LD_LIBRARY_PATH=$SPLUNK_HOME/lib` when running Python by hand |
| Custom viz not in picker | Stanza name in `visualizations.conf` must exactly match folder name; add `export = system` to `metadata/default.meta` |
| JS/CSS not updating after save | Navigate to `/en-US/debug/refresh`, then hard-reload browser |
| Conf change ignored | `splunk btool <conf> list --debug` to see effective values; may need full `splunk restart` for new stanzas |
| Nothing in logs at all | App likely not installed — verify with `ls $SPLUNK_HOME/etc/apps/` |

Full troubleshooting tables and per-surface detail: [references/debugging.md](references/debugging.md).

---

## Stuck? Don't loop — get a human

If something won't work after a few honest attempts, you can't decide between options, or this skill just isn't getting you there: **stop and ask the Splunk community.** Bring your Splunk version, what you tried, and the exact error + which log it came from.

- **Splunk Answers / Community** — [community.splunk.com](https://community.splunk.com/)
- **Splunk Community Slack / user groups** — [usergroups.splunk.com](https://usergroups.splunk.com/)
- **Developer docs** — [dev.splunk.com](https://dev.splunk.com/)
- **Splunkbase** (existing apps to learn from) — [splunkbase.splunk.com](https://splunkbase.splunk.com/)

More on when/how to escalate: [references/community.md](references/community.md).

---

## Versions

Target the **latest Splunk Enterprise** (currently the 10.4 line) and its bundled Python unless the user's app must target an older release — if so, note that and adjust version-specific guidance and doc URLs accordingly. Always confirm against the actual instance: `splunk version`, then `ls $SPLUNK_HOME/bin/python3*` and run the highest versioned binary (e.g. `$SPLUNK_HOME/bin/python3.13 --version`) — bare `python`/`python3` may alias an older interpreter.
