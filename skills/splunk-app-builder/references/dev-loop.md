---
name: dev-loop
description: Installing a Splunk app onto Enterprise, reload tiers (debug/refresh vs restart), disabling dev caching, manual script verification with LD_LIBRARY_PATH, and log locations.
---

# Dev Loop

## Installing onto Splunk Enterprise

### Preflight — pick the right install method before trying one

Trying CLI, then REST, then manual drop in sequence after each one fails wastes a full round-trip per attempt. Check once, then pick:

| Check | Command | If it fails |
|---|---|---|
| Who owns `$SPLUNK_HOME`? | `stat -c '%U' $SPLUNK_HOME` (Linux) / `stat -f '%Su' $SPLUNK_HOME` (macOS) | If the current exec user doesn't match, `splunk install app` (CLI) will fail with a permission error — use Splunk Web or manual drop instead |
| Is the management port reachable? | `curl -sk https://localhost:8089/services/server/info` | If unreachable, REST upload and CLI are both out — only manual drop (direct filesystem copy + restart) works |
| Is this a container exec context? | `whoami` inside the container vs the process that started splunkd | A mismatched exec user is the most common cause of the ownership failure above |

**Recommended:** validate with AppInspect first (see [exporting.md](exporting.md)), then install via Splunk Web:

> Apps → Manage Apps → Install app from file → upload the `.tgz`

This is the supported installation path for all Splunk Enterprise instances.

**CLI alternative** (requires the exec user to own `$SPLUNK_HOME`):

```bash
splunk install app myapp.tgz
```

## Reload tiers

Use the **least disruptive** option that picks up your change. Work top-down; reach for `splunk restart` only when the lighter options aren't enough.

| Tier | What it does | When to use |
|---|---|---|
| `debug/refresh` | Reloads all conf files + busts the static-asset cache | JS/CSS edits, conf value changes in an existing stanza, dashboard XML edits |
| `_bump` endpoint | Cache-bust only — no conf reload | Stale JS/CSS when conf hasn't changed |
| Per-conf `_reload` endpoint | Reloads one specific conf file/app without restarting splunkd | New `restmap.conf` stanzas (`[script:...]`, `[admin_external:...]`) on an **already-installed** app — see §"New restmap.conf stanzas" below |
| `splunk restart` | Full restart — reloads everything | New modinput/search-command scripts, most new conf stanzas, enabling/disabling inputs, a brand-new app splunkd has never seen |

**`debug/refresh` URL:**

```
http://<splunk-host>:8000/<locale>/debug/refresh
```

`en-US` is the most common locale — use it as the default. If unsure, check:

`$SPLUNK_ADMIN_PASSWORD` comes from a local `.env` (`source .env`) — never type the password inline, it lands in shell history. Don't pass it via curl's `-u admin:$VAR` either — that puts the password in the process's argv, visible to any local user via `ps`. Write it to a `.netrc` file instead, which curl reads from disk:

```bash
install -m 600 /dev/null ~/.netrc.splunk-dev
printf 'machine localhost login admin password %s\n' "$SPLUNK_ADMIN_PASSWORD" > ~/.netrc.splunk-dev
```

Every `curl` below uses `--netrc-file ~/.netrc.splunk-dev` for this reason. This is only for ad-hoc admin auth to your own dev instance; a credential your app needs at runtime belongs in Splunk's encrypted credential store instead — see [security.md §2](security.md#2-encrypted-credential-store-passwordsconf--storagepasswords).

```bash
curl -sk --netrc-file ~/.netrc.splunk-dev https://localhost:8089/services/server/settings?output_mode=json \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['entry'][0]['content'].get('lang','en-US'))"
```

Hit this URL **in a browser** — it redirects to a confirmation page that requires clicking a button. **Do not use `curl`** — it follows the redirect silently and does nothing. If the LLM has no browser tool available, tell the user to open the URL themselves and click the Refresh button.

**Scriptable alternative** (no locale needed — use this from the terminal):

```bash
curl -sk --netrc-file ~/.netrc.splunk-dev -X POST \
  "https://localhost:8089/services/data/ui/views/_reload"
```

## Disabling dev caching

Add this to `<app>/local/web.conf` (or `$SPLUNK_HOME/etc/system/local/web.conf` for instance-wide effect) to avoid needing `debug/refresh` on every asset edit during development:

```ini
[settings]
cacheEntriesLimit = 0
cacheBytesLimit = 0
minify_js = False
enableWebDebug = True
```

(`js_no_cache` is deprecated in Splunk 10.4 and has no effect — use `cacheEntriesLimit = 0` and `cacheBytesLimit = 0` instead.)

**Remove or revert this before packaging** — it degrades performance in production and will likely cause AppInspect warnings if left in `default/`.

## When a full restart is required

`debug/refresh` does not pick up every change, and "new stanza always needs a restart" is not universally true — it depends on the conf file. A full `splunk restart` is required when:

- Adding or modifying a **modular input or search command Python script** in `bin/` (new `inputs.conf`/`commands.conf` stanzas for these are not picked up by any reload endpoint)
- **Enabling or disabling** an input
- Installing an app for the **first time** (splunkd has never discovered the app directory before — this applies even to new `restmap.conf` stanzas, see below)
- Changing `web.conf` settings that affect the server process

### New `restmap.conf` stanzas — the exception to "new stanza needs a restart"

For an app **splunkd already knows about**, new `[script:...]`/`[admin_external:...]`/`[admin:...]` stanzas added to `restmap.conf` take effect **without a full restart** — confirmed live:

```bash
# Either of these picks up new restmap.conf stanzas for an already-registered app:
curl -sk --netrc-file ~/.netrc.splunk-dev -X POST "https://localhost:8089/services/apps/local/<app>/_reload"
curl -sk --netrc-file ~/.netrc.splunk-dev "https://localhost:8089/services/configs/conf-restmap/_reload"
```

`debug/refresh`/`POST /debug/refresh` does **not** cover this (`GET` → 404, `POST` → 405 on Splunk 10.4) — use the `_reload` endpoints above instead. This only works for an app splunkd has discovered at least once; a brand-new app directory still needs one `splunk restart` to be discovered at all, same as everything else in this section.

## Manual script verification

For modular inputs, **run the script by hand before mounting** to confirm it starts cleanly. Splunk catches script crashes silently — the input simply vanishes from the UI with no error shown.

```bash
# List bundled Python binaries — use the highest versioned one
ls $SPLUNK_HOME/bin/python3*

# Run with LD_LIBRARY_PATH so bundled Python can load its own shared libs (libssl, etc.)
LD_LIBRARY_PATH=$SPLUNK_HOME/lib $SPLUNK_HOME/bin/python3.13 /path/to/script.py --scheme
```

**Why `LD_LIBRARY_PATH`:** Splunk ships its own `libssl`/`libcrypto` (version-pinned; the system's OpenSSL may be a different major version with an incompatible ABI). The bundled Python binary has no RPATH pointing to `$SPLUNK_HOME/lib`, so without this env var `ld.so` falls through to system paths and fails with `error while loading shared libraries: libssl.so.X: cannot open shared object file` or an `undefined symbol` import error. When Splunk launches Python normally, `splunkd` sets `LD_LIBRARY_PATH` in the child process environment before `execve()` — running the binary directly from a shell skips that setup.

Running by hand shows the real traceback. Fix all import errors and crashes before mounting.

**Search commands don't have a `--scheme`-equivalent standalone check** — the chunked protocol expects a real metadata handshake on stdin that's impractical to hand-construct. The fastest sanity check is a real search: `| mycommand arg=1` (generating) or `| makeresults | mycommand` (streaming/eventing/reporting). See [ext-search-commands.md](ext-search-commands.md).

## Log locations

Full table and per-surface detail: [debugging.md § Log locations quick-reference](debugging.md#log-locations-quick-reference). The two to tail during the dev loop:

```bash
tail -f $SPLUNK_HOME/var/log/splunk/splunkd.log
tail -f $SPLUNK_HOME/var/log/splunk/python.log
```

## Definition of done

AppInspect passing and `--scheme` introspection succeeding are necessary, not sufficient — neither proves data actually lands correctly or that a dashboard shows anything real. Before calling an app finished, work through all of these, not just the ones that are easy to check:

1. **Package hygiene** — directory checklist in [exporting.md](exporting.md) clean (no `local/`, no `.lock`/`__pycache__`, correct `default.meta` export values).
2. **AppInspect clean** — see [exporting.md § AppInspect validation](exporting.md#appinspect-validation); re-run after any runtime fix, not just once up front.
3. **Runtime import check** — the script actually runs under Splunk's bundled Python without `ImportError` (Manual script verification, above).
4. **Scheme/search-command introspection** — `--scheme`/`--validate-arguments` for modular inputs; a real `| mycommand` search for search commands (both above).
5. **Effective config check** — `splunk btool inputs list --debug --app=<app>` (or the relevant conf) shows exactly the stanzas you intended, no more, no less.
6. **One real, bounded collection cycle completes** — don't stop at "the scheme loaded"; wait for or trigger one actual poll interval and confirm it finishes without error.
7. **Events land where expected** — correct index and sourcetype, via `index=<idx> sourcetype=<st>` in Search.
8. **Required fields present with sane types and values** — spot-check the fields your dashboard depends on, not just that *some* fields exist. If you did the event-grain exercise ([ext-modular-inputs.md §3](ext-modular-inputs.md#3-decide-event-grain-before-writing-any-code)), verify `count` vs `dc(<id_field>)` matches the regime you designed for.
9. **Dashboard panels return real results** — open the dashboard (or run its underlying SPL directly) and confirm non-empty, sensible output, not just that the view registers.
10. **Logs clean for the current run** — scope the check to this app and this run (by app id, script name, and time since the last restart/install) rather than reading unrelated historical noise.

Any step that fails sends you back to [debugging.md](debugging.md) — check the relevant log before assuming a code bug.
