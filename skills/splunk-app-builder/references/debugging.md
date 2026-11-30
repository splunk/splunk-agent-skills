---
name: debugging
description: Cross-cutting guide to the errors Splunk silently swallows — per-surface symptom→cause→fix, log locations, and how to surface the real error for modular/scripted inputs, search commands, REST endpoints, dashboards, custom viz, and conf files.
---

# Splunk App Debugging

## Overview: Splunk swallows errors

Splunk fails silently in more places than most platforms:

- **Modular inputs** crash inside a subprocess — the crash surfaces only in `python.log`, never in the UI.
- **Search commands** split their errors across two different logs depending on failure type (§ Search Commands below) — check both, not just one.
- **REST endpoints** log crashes to *opposite* logs depending on handler type (`scripttype=python` vs `scripttype=persist`) — checking the wrong one for the handler type wastes time (§ REST Endpoints below).
- **JavaScript errors** in dashboards and custom viz don't bubble to the Splunk UI — open the browser console.
- **Conf file typos** are silently ignored — Splunk skips unrecognized stanzas and keys without warning.
- **Viz registration failures** show no error in the picker — the viz simply doesn't appear.
- **Import errors** in Python scripts kill the process before any logging code runs — check `python.log`.

Default workflow: **check the relevant log first**, then reproduce manually outside Splunk's process.

---

## Log locations quick-reference

| Log | Path | What it covers |
|---|---|---|
| `splunkd.log` | `$SPLUNK_HOME/var/log/splunk/splunkd.log` | Everything; search for `ERROR`/`WARN` + your script name. Also where `scripttype=persist` REST handler crashes land (tag `PersistentScript`) |
| `python.log` | `$SPLUNK_HOME/var/log/splunk/python.log` | Python exceptions from modular inputs, search commands, and `scripttype=python` REST handlers |
| `search.log` (per-job dispatch dir) | `$SPLUNK_HOME/var/run/splunk/dispatch/<sid>/search.log` | Chunked-protocol-level search command failures (e.g. `requires_preop` misuse) — not in `python.log` |
| `web_service.log` | `$SPLUNK_HOME/var/log/splunk/web_service.log` | Splunk Web errors |
| App-specific | Via SDK logger in your script | Your own `logger.info()`/`logger.error()` calls |
| Browser console | F12 in the browser | All JS errors from dashboards and custom viz |

Search tip: `grep -n "ERROR\|your_script_name" $SPLUNK_HOME/var/log/splunk/python.log | tail -50`

---

## Modular inputs

### Symptom → cause → fix

Start from the basics before chasing Python or SDK issues — Splunk gives no error for most of these. Two independent registrations have to succeed (see `ext-modular-inputs.md` §1): the **scheme** (input type exists, governed by `README/inputs.conf.spec`) and the **instance** (a configured occurrence of it, governed by `inputs.conf`). Diagnose which one is actually missing rather than guessing — the fixes are in different files. The curl checks below use `--netrc-file` for admin auth — see [dev-loop.md § Reload tiers](dev-loop.md#reload-tiers) for why:

| Symptom | Likely cause | Fix |
|---|---|---|
| Input type never appears under Settings → Data Inputs at all, no log entry | `README/inputs.conf.spec` stanza uses `[<name>]` instead of `[<name>://<name>]`, or declares zero parameters under the stanza | Fix spec stanza to `://<name>` form with at least one param declared; Splunk's `SpecFiles` loader silently skips stanzas failing either check. Verify with the scheme-level curl in [ext-modular-inputs.md §12](ext-modular-inputs.md#12-install-reload-debug) |
| Input type *does* appear, but a configured instance never shows up / produces no events, nothing in any log | `default/inputs.conf` stanza is `[<name>]` instead of `[<name>://<instance_name>]` — the instance is silently dropped even though the scheme itself is fine | Fix the `inputs.conf` stanza header to include `://<instance_name>`. Verify with the instance-level curl in [ext-modular-inputs.md §12](ext-modular-inputs.md#12-install-reload-debug) — an empty `entry` list confirms this |
| Nothing works, logs show no app activity | App not installed | Verify app dir is present: `ls $SPLUNK_HOME/etc/apps/` |
| Input missing from UI / never appears after enable | `--scheme` introspection failed silently | Check `python.log`; run `$SPLUNK_HOME/bin/python3 bin/myinput.py --scheme` by hand and read the output |
| Input enabled but produces no events | `stream_events` crashed after startup | Check `python.log` (and the app's own log) for the `stream_events` traceback after Splunk invokes the input. To reproduce by hand, run `$SPLUNK_HOME/bin/python3 bin/myinput.py` with no flags and feed representative input XML on stdin (see [Manual introspection commands](#manual-introspection-commands)); `--scheme` only exercises introspection and will not reach `stream_events` |
| `ImportError` at startup | Dependency not vendored into `bin/lib/` | Install with `uv pip install --target bin/lib/ <package>` and retry |
| Debug `print()` statements cause garbled or missing events | `stdout` is the event transport; writing to it corrupts the stream | Replace all `print()` with `ew.log(EventWriter.INFO, "msg")` (writes to stderr) or Python's `logging` module directed to stderr. `self.service` is not a logger. |
| `error while loading shared libraries: libssl.so` when running by hand | Bundled Python needs `LD_LIBRARY_PATH` to find Splunk's own libs | Run with: `LD_LIBRARY_PATH=$SPLUNK_HOME/lib $SPLUNK_HOME/bin/python3 bin/myinput.py --scheme` |
| Input runs once then stops | Unhandled exception in the event loop | Wrap `stream_events` body in `try/except` and log the exception; otherwise the process exits and Splunk won't restart it immediately |

### Manual introspection commands

```bash
# Verify scheme output is valid XML
$SPLUNK_HOME/bin/python3 bin/myinput.py --scheme

# Validate a specific input config (Splunk passes XML on stdin)
echo '<input><server_host>localhost</server_host><server_uri>https://localhost:8089</server_uri><session_key>...</session_key><checkpoint_dir>/tmp</checkpoint_dir><configuration><stanza name="myinput://default"><param name="interval">60</param></stanza></configuration></input>' \
  | $SPLUNK_HOME/bin/python3 bin/myinput.py --validate-arguments
```

Introspection XML errors look like `ExpatError` or a silent empty response — both mean the scheme XML your script printed is malformed. Add a `try/except` around the entire `__main__` block and print the exception to `stderr`.

---

## Scripted inputs

### Symptom → cause → fix

| Symptom | Likely cause | Fix |
|---|---|---|
| `interval = -1` input looks like it "never runs" | Fires once **per splunkd startup**, not once ever | Compare indexed event count to the number of restarts, not wall-clock time |
| Events look garbled or split at the wrong boundary | Raw stdout ingestion has zero XML framing — `_raw` is exactly one stdout line, no event delimiter beyond that | Set `props.conf` line-breaking rules for the sourcetype, same as any other raw text source |
| Script that reads `passAuth` token seems to get garbage | Code assumes XML/structured framing on stdin | The token is the bare session-key string only — `read()` all of stdin as an opaque secret, no parsing |
| New script never runs after install | New scripted-input scripts need a full restart to register, same as modular inputs | `splunk restart` |

See [ext-modular-inputs.md §15](ext-modular-inputs.md#15-scripted-inputs-script--100-splunk-core-zero-sdk-involvement) for the full contract — there is no SDK involvement here at all, so there's no `--scheme`/`--validate-arguments` introspection step to run.

---

## Search commands

### Symptom → cause → fix

| Symptom | Likely cause | Fix |
|---|---|---|
| `Unknown search command 'foo'` for a command you can see is registered | Command name contains `_`, `-`, or `.` — SPL truncates at the first non-alphanumeric character | Rename the stanza/command to alphanumeric-only (see [ext-search-commands §3](ext-search-commands.md#3-files-to-create-scaffold)) |
| `External search command '<cmd>' returned error code 1. Script output = "..."` | `chunked` omitted or `false` — this SDK only implements SCP v2 | Set `chunked = true` in `commands.conf` |
| Generic `exited unexpectedly with non-zero error code 1`, nothing useful in the job message | `@Configuration(requires_preop=True)` set on a class that doesn't support it (e.g. `StreamingCommand`) — crashes at Python import time | Only use `requires_preop`/`streaming_preop` on `ReportingCommand`'s map phase; see [ext-search-commands.md § Gotchas](ext-search-commands.md#8-gotchas) for where the real traceback lands |
| Command invisible outside its own app | Missing `export = system` in `metadata/default.meta` | Add `export = system` under `[commands/<name>]` |
| Command silently runs on an unexpected Python version | Both `python.version`/`python.required` omitted → falls back to server default | Set `python.required` explicitly |

**Where the real error is:** ordinary script exceptions go to `python.log`; chunked-protocol-level failures go to `search.log` inside the job's own dispatch directory instead — not `python.log`. Full explanation: [ext-search-commands.md § Gotchas](ext-search-commands.md#8-gotchas).

`btool commands list --debug` only shows the static `commands.conf` merge — it never reflects the dynamic wire-level negotiation (e.g. the `type→stateful` rewrite). Don't use it as your source of truth for chunked-protocol behavior.

---

## REST endpoints

### Symptom → cause → fix

| Symptom | Likely cause | Fix |
|---|---|---|
| `scripttype=persist` endpoint always 404s | `script=` omitted — effectively mandatory for persist despite `restmap.conf.spec` wording implying otherwise | Always pair `script=` with `handler=`; check `splunkd.log` for `No 'script' given for persistent REST handler` |
| Endpoint works via curl/SDK on port 8089 but 404s from browser/dashboard JS | Missing `web.conf [expose:...]` — the 8000 splunkweb proxy enforces its own allowlist independent of 8089 | Add `[expose:<name>] pattern=<endpoint> methods=...`, then reload |
| POST works on 8089 but 405s through Splunk Web | `[expose:...] methods=` doesn't list POST | List every verb you need in `methods=` |
| AppInspect fails a correctly-configured `python.required` restmap stanza | `check_rest_handler_python_executable_exists` only recognizes the deprecated `python.version` | See [exporting.md § AppInspect validation](exporting.md#appinspect-validation) |

**Opposite log destinations depending on handler type** — the single biggest REST-debugging trap: `scripttype=python` crashes go to `python.log` only, `scripttype=persist` crashes go to `splunkd.log` only (tag `PersistentScript`). If you only check one log, you will miss crashes from the other handler type entirely. Full table: [ext-rest-endpoints.md § Install, reload, debug](ext-rest-endpoints.md#6-install-reload-debug).

---

## Dashboards / Custom JS / CSS

### Symptom → cause → fix

| Symptom | Likely cause | Fix |
|---|---|---|
| Panel is blank with no visible error | JavaScript exception during render | Open browser console (F12) and look for uncaught errors before anything else |
| JS file not loading | Filename in the `script=` attribute doesn't match the file in `appserver/static/` | Filenames are case-sensitive; verify exact match including extension |
| Code runs before the DOM / panels are ready | Missing AMD readiness gate | Wrap code in `require(["splunkjs/mvc/simplexml/ready!"], function() { ... })` |
| Stale JS or CSS despite saving | Splunk's static asset cache hasn't been cleared | Navigate to `/debug/refresh` in your Splunk instance, then do a hard reload (Ctrl+Shift+R / Cmd+Shift+R) |
| `data-*` attributes stripped from HTML | Splunk sanitizes custom `data-*` attributes in dashboard XML | Use CSS classes or a separate data store (e.g. token model) instead |
| Panel font-family unexpectedly overridden | Splunk's global CSS injects its own font stack | Target the element more specifically or use `!important` on the rule |

### CSS specificity tip

Splunk's own styles load after app styles. If your CSS isn't winning, inspect the computed styles in the browser to find what Splunk rule is overriding it, then match or exceed that specificity.

---

## Custom visualizations

### Symptom → cause → fix

| Symptom | Likely cause | Fix |
|---|---|---|
| Viz doesn't appear in the viz picker | Stanza name in `visualizations.conf` doesn't match the folder name under `appserver/static/visualizations/`; or missing `export = system` in `metadata/default.meta` | Verify exact name match; add `export = system` to `metadata/default.meta` for the viz stanza |
| Viz appears in picker but renders blank | JS exception in `updateView` or `formatData`; or AMD module failed to load | Open browser console; check for `require` errors and uncaught exceptions in your viz JS |
| Formatter panel doesn't appear | `formatter.html` path is wrong or file is missing | The path in `visualizations.conf` under `formatter` must be relative to `appserver/static/` |
| Webpack / build step errors | Unnecessary build tooling introduced | Standard Splunk viz only requires AMD modules Splunk already provides: `jquery`, `underscore`, `SplunkVisualizationBase`, `SplunkVisualizationUtils` — no build step is needed unless you're bundling a 3rd-party library |
| Viz works in one app, invisible in another | Missing `export = system` | Add to `metadata/default.meta` under the viz's object stanza |

Canonical AMD skeleton (no build step required): [ext-custom-viz.md §3](ext-custom-viz.md#3-minimal-visualizationjs-no-build-amd).

---

## Conf files

### Symptom → cause → fix

| Symptom | Likely cause | Fix |
|---|---|---|
| Stanza change ignored at runtime | Conf not reloaded after edit | Navigate to `/debug/refresh` in the Splunk UI |
| New stanza *type* not recognized | Some conf changes require a full restart | `splunk restart` — `debug/refresh` does not reload everything |
| Typo in stanza name or key silently ignored | Splunk skips unrecognized conf entries without error | Verify effective config with `splunk btool <conf> list --debug` |
| `local/` override not taking effect | Confusion between `default/` and `local/` | At runtime `local/` wins over `default/`, but the packaged app ships only `default/` — `local/` is instance-specific and is never bundled |
| `transforms.conf` lookup not matching | Wrong `filename`, wrong column names, or CSV not in `lookups/` | Run `| inputlookup <filename>` in Search to verify the lookup table loads and columns match |

### `splunk btool` cheatsheet

```bash
# Show the effective merged value of every stanza in a conf (default/ + local/)
splunk btool inputs list --debug
splunk btool transforms list --debug
splunk btool props list --debug

# Filter to a specific app
splunk btool inputs list --debug --app=myapp

# Check authorize.conf (capabilities, roles)
splunk btool authorize list --debug --app=myapp
```

`btool` output includes the source file for each setting — useful for tracing which `local/` or `default/` file is winning.
