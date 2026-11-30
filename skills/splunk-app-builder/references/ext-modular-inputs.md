---
name: ext-modular-inputs
description: Building a Splunk modular input with splunklib, or a classic scripted input — scaffold, implement Script/get_scheme/stream_events, poll-loop vs one-shot patterns, scripted-input stdout/interval/passAuth contract, install, debug, gotchas, canonical doc URLs.
---

# Modular Inputs (and Scripted Inputs)

## 1. What a modular input is

A modular input is a Python script Splunk calls on a schedule to pull external data into an index. It subclasses `splunklib.modularinput.Script` and emits events via `EventWriter`.

Two separate things have to succeed before an input ever produces events, and Splunk tracks them as two separate registrations:

1. **The scheme registers.** Splunk discovers that an input *type* exists at all (e.g. `my_input`) — this is what makes it show up as a choice under Settings → Data Inputs. Governed entirely by `README/inputs.conf.spec` (see §14).
2. **An instance registers.** A specific configured occurrence of that scheme (e.g. `my_input://default`) is enabled and actually gets invoked by `splunkd`. Governed by `default/inputs.conf` / `local/inputs.conf` (see §4).

These are independent — **a scheme can be fully registered and visible while every instance of it is silently absent**, with zero errors anywhere. Don't assume "the input type shows up in the UI" means "it's running." Always verify both levels (commands in §12).

When an instance *is* correctly registered, splunkd genuinely invokes the script — it is not just introspected once and left alone. Each poll interval, splunkd runs the script without `--scheme`/`--validate-arguments` flags and writes an XML payload to its stdin: `<server_host>`, `<server_uri>`, `<session_key>`, `<checkpoint_dir>`, and `<configuration><stanza name="scheme://instance">` with the configured params. This is real, observable, testable behavior — if you're unsure whether an input is actually running, log the fields that confirm it (e.g. `server_host`, `stanza name`, configured params) rather than trusting the UI. Don't log the raw stdin payload verbatim — it contains `<session_key>`, an auth secret, and `python.log` isn't a secrets store.

## 2. Should you use a modular input?

| Situation | Recommendation |
|---|---|
| Index a local file or directory | File monitor input — no code required |
| Run a one-off script, don't need structured events, config UI, or checkpointing | Scripted input — see §15 |
| Authenticated config parameters surfaced in the UI | Modular input |
| Structured/JSON events | Modular input |
| Long-running poll loop with SDK access | Modular input |
| Need `validate_input`/UI-driven config validation before enabling | Modular input — scripted inputs have no equivalent |

## 3. Decide event grain before writing any code

`stream_events` looks trivial to write, but the wrong shape produces an input that passes every mechanical check (scheme registers, events land, dashboard renders) while reporting numbers that don't mean what they look like. Answer these before scaffolding:

- **What is the entity/event ID?** The stable identifier a source item is known by (a ticket number, a device ID, a log line) — not an incidental field that happens to be unique today.
- **Are repeated IDs duplicates, updates, or expected snapshots?** A polling source that re-emits the same entity every interval is not the same as an append-only event log. Decide which one you have — it changes whether `dc(id)` or plain `count` is the right measure downstream.
- **What drives `_time`?** The source's own event timestamp, or the time you happened to poll it. These diverge for backfilled/batched data and change what a time-range picker actually filters on.
- **What does each planned dashboard stat measure?** For every panel you intend to build, write down in one sentence whether it counts records, distinct entities, latest known state, or a rate of change. `count` over a snapshot-style input measures polls, not distinct things — that's a common silent mismatch.

Verify the choice against representative data before building the dashboard: run `count` and `dc(<id_field>)` side by side over an indexed sample — a large gap between them confirms which regime you're in.

## 4. Files to create (scaffold)

| File | Purpose |
|---|---|
| `bin/<name>.py` | Main script (subclasses `Script`) |
| `default/inputs.conf` | Declare the input stanza |
| `README/inputs.conf.spec` | Document parameters (required for AppInspect) |
| `requirements.txt` | Pin runtime deps vendored into `bin/lib/` |

`default/inputs.conf` minimal stanza:

```ini
[<name>://<instance_name>]
interval = 60
python.required = 3.13
```

`python.required` (Splunk 10.2+) declares which Python versions this input requires. Splunk filters to available versions and runs the highest match. On Splunk 10.4, `3.13` is the bundled version. On older Splunk, use the deprecated `python.version = python3` key instead.

**The stanza header must be exactly `[<name>://<instance_name>]`, verbatim, including a real instance name (not the literal string `<name>`).** `<instance_name>` is any identifier you choose — `default` is the conventional choice for a single always-on instance. This is empirically verified — get it wrong and there is no error anywhere:

- `[<name>]` (missing `://<instance_name>`) — the stanza is **silently dropped**. The scheme still shows as registered under `/services/data/modular-inputs` (§14 governs that, not this file), but the instance never appears under `/services/data/inputs/<name>`, and nothing is logged in `splunkd.log` or `python.log`. This is the most dangerous failure mode for this file — it looks like everything is fine right up until you notice no events are arriving.
- `[<name>://default]` — correct, registers and runs.

> Source: [Python compatibility — dev.splunk.com](https://dev.splunk.com/enterprise/docs/developapps/python-compatibility)

## 5. Minimal working script

```python
import sys
import json
from splunklib import client
from splunklib.modularinput import Script, Scheme, Argument, Event

APP_NAME = "myapp"  # this app's package id — must match the installed app dir name

class MyInput(Script):

    def get_scheme(self):
        scheme = Scheme("My Input")
        scheme.description = "Pulls data from my source"
        scheme.use_external_validation = False

        arg = Argument("api_key")
        arg.data_type = Argument.data_type_string
        arg.description = "API key (store in credential store; paste the name here)"
        arg.required_on_create = True
        scheme.add_argument(arg)

        return scheme

    def stream_events(self, inputs, ew):
        for input_name, input_item in inputs.inputs.items():
            api_key = self._get_credential(realm="myapp", username=input_item.get("api_key", ""))

            data = {"message": "hello", "source": input_name, "api_key_present": bool(api_key)}
            event = Event()
            event.stanza = input_name
            event.data = json.dumps(data)
            ew.write_event(event)

    def _get_credential(self, realm, username):
        # self.service is unscoped (owner=None, app=None) — it will NOT see a
        # credential stored under this app's own namespace (§11). Build a
        # separately scoped Service that shares the same session token.
        scoped_service = client.Service(
            token=self.service.token,
            host=self.service.host,
            port=self.service.port,
            scheme=self.service.scheme,
            owner="nobody",
            app=APP_NAME,
        )
        for cred in scoped_service.storage_passwords:
            if cred.realm == realm and cred.username == username:
                return cred.clear_password
        raise ValueError(f"Credential realm='{realm}' username='{username}' not found in "
                         "StoragePasswords. Store it via Settings > Passwords before enabling this input.")

if __name__ == "__main__":
    sys.exit(MyInput().run(sys.argv))
```

## 6. `get_scheme()` contract

- Must return a `Scheme` object with a name and description.
- Add `Argument` objects for each config parameter the user sets in the UI.
- `scheme.use_external_validation = True` enables `validate_input()` — implement it to reject bad config before the input runs.
- **Introspection contract:** Splunk calls `--scheme` and `--validate-arguments` to discover the input. If either crashes, the input silently vanishes from the UI.

## 7. `stream_events()` contract

- Called once per poll interval with `inputs` (config) and `ew` (EventWriter).
- Emit events with `ew.write_event(event)`.
- **Never print to stdout** — stdout is the event stream; debug output will corrupt it and produce parse errors.
- Use `ew.log(EventWriter.INFO, "message")` for debug logging (goes to `python.log`).
- Access the Splunk SDK service via `self.service` (authenticated, ready to use).

## 8. Poll patterns

**One-shot (simple, most common):**
`stream_events` runs to completion and exits. Splunk re-calls it on the next interval. Good for: periodic API polling, batch data ingestion.

**Long-running loop (for low-latency or streaming sources):**

```python
import time

def stream_events(self, inputs, ew):
    while True:
        # fetch + emit events
        data = fetch_new_data()
        for item in data:
            event = Event()
            event.data = json.dumps(item)
            ew.write_event(event)
        time.sleep(10)
```

Gotcha: if the long-running loop holds state in memory, it resets on Splunk restart. Use an external store (index search, file) for checkpointing.

**`use_single_instance`** (set on the `Scheme` object in `get_scheme()`, not in a conf file) controls the process model, confirmed live:
- `scheme.use_single_instance = True` — **one OS process serves every stanza** of that scheme. Your `stream_events` loop must iterate `inputs.inputs.items()` and multiplex all configured instances itself.
- `False` (default) — **one process per stanza**, each with its own independent `stream_events` call.

**`checkpoint_dir`** is delivered to the script via the stdin input-definition XML (`<checkpoint_dir>`, see §1) — but **splunklib provides no checkpoint helper API**. You read the path and manage the files in it yourself; there's no `Script.checkpoint()` or similar to reach for.

## 9. Reading Splunk search results from inside the input

Use `splunklib.results.JSONResultsReader`:

```python
from splunklib.results import JSONResultsReader

stream = self.service.jobs.oneshot(
    "search index=main source=mydata | head 10",
    output_mode="json",
)
for result in JSONResultsReader(stream):
    if isinstance(result, dict):
        event = Event()
        event.data = result["_raw"]
        ew.write_event(event)
```

## 10. Vendoring runtime dependencies

Every app must vendor all its own runtime dependencies into `bin/lib/` — including `splunk-sdk`. Never rely on what's installed elsewhere on the Splunk instance. Splunk's Python only sees `bin/lib/` for your app.

**Track dependencies in `pyproject.toml`** at the app root:

```toml
[project]
name = "my_app"
dependencies = [
    "splunk-sdk",
    "requests",
]
```

**Vendor with `uv` (preferred):**

```bash
uv pip install --target bin/lib/ splunk-sdk requests
```

**Vendor with `pip` (fallback if `uv` not available):**

```bash
pip install --target bin/lib/ splunk-sdk requests
```

After vendoring, delete the `.lock` file `uv` leaves behind — AppInspect flags hidden files:

```bash
rm -f bin/lib/.lock
```

Commit `bin/lib/` — it is part of the shippable artifact. Do not `.gitignore` it.

**macOS packaging note:** `uv`/`pip` on macOS may vendor platform-specific `.so` binary files (e.g. `charset_normalizer/*.so`). These can trigger AppInspect binary flags. The pure-Python fallback still works — add `--exclude='*.so'` to the `gtar` command or manually prune them from `bin/lib/` before packaging.

## 11. Sourcing config from the credential store

Never read API keys from `input_item` as cleartext. Store them using `StoragePasswords` and retrieve at runtime.

**`self.service` is unscoped** (`owner=None, app=None`) and won't see an app-scoped credential. Always build a scoped `Service` (sharing `self.service`'s token) rather than iterating `self.service.storage_passwords` directly — working pattern: the `_get_credential()` helper in §5. Full explanation and the store-side equivalent: [security.md § Encrypted credential store](security.md#2-encrypted-credential-store-passwordsconf--storagepasswords).

## 12. Install, reload, debug

- **Install:** AppInspect-validate, then upload via Splunk Web → [dev-loop.md](dev-loop.md#installing-onto-splunk-enterprise). A **full restart is required** for new modinput scripts to register.
- Enable the input: Settings → Data Inputs → [your input type] → New/Enable.
- **Manual verification before packaging** — run `--scheme` by hand to confirm the script starts cleanly. Splunk catches crashes silently; the input simply vanishes from the UI with no error.

  ```bash
  ls $SPLUNK_HOME/bin/python3*   # find the highest versioned binary
  LD_LIBRARY_PATH=$SPLUNK_HOME/lib $SPLUNK_HOME/bin/python3.13 bin/myinput.py --scheme
  LD_LIBRARY_PATH=$SPLUNK_HOME/lib $SPLUNK_HOME/bin/python3.13 bin/myinput.py --validate-arguments
  ```

- **LD_LIBRARY_PATH is required** — see [dev-loop.md § Manual script verification](dev-loop.md#manual-script-verification) for why.
- Logs: `$SPLUNK_HOME/var/log/splunk/python.log`, `splunkd.log`.
- **After install/enable, verify registration at both levels — checking only one gives a false sense of success:**
  `$SPLUNK_ADMIN_PASSWORD` below and elsewhere in this file comes from a local `.env` (`source .env`) — never type the password inline, it lands in shell history. This is only for ad-hoc admin auth to your own dev instance; a credential your app needs at runtime belongs in Splunk's encrypted credential store instead — see [security.md §2](security.md#2-encrypted-credential-store-passwordsconf--storagepasswords).

  ```bash
  # 1. Scheme registered? (governed by README/inputs.conf.spec — see §14)
  curl -sk --netrc-file ~/.netrc.splunk-dev https://localhost:8089/services/data/modular-inputs?output_mode=json \
    | python3 -c "import json,sys; [print(e['name']) for e in json.load(sys.stdin)['entry']]"

  # 2. Instance actually registered and enabled? (governed by inputs.conf — see §4)
  curl -sk --netrc-file ~/.netrc.splunk-dev "https://localhost:8089/services/data/inputs/<scheme_name>?output_mode=json" \
    | python3 -c "import json,sys; d=json.load(sys.stdin)['entry']; print([ (e['name'], e['content']['disabled']) for e in d ])"
  ```

  Command 1 returning your scheme name means only that Splunk found a valid `inputs.conf.spec` stanza — it says nothing about whether any instance is running. Command 2 returning an empty `entry` list means the scheme exists but no instance was ever created; check your `inputs.conf` stanza header (§4). An entry with `disabled: true` means it registered but isn't enabled.
- For local/on-box debugging you can also introspect directly: `splunk cmd splunkd print-modinput-config --debug <scheme> <scheme>://<name>` prints what splunkd would actually pass to the script for that instance.
- **Creating an instance via REST is not `POST .../data/inputs/<kind>/_new`** — that URL's `rel="create"` link implies it's POST-able, but it's GET-only metadata; POSTing to it fails with `Argument "X" is not supported by this handler`. The correct call is **`POST /services/data/inputs/<kind>`** (the collection URL itself) with `name=` plus the scheme's argument values, which returns `201`.
- Adding a new **instance** of an **already-registered** scheme via REST takes effect without restart (a `use_single_instance=true` script picks it up on its next poll loop, observed ~20s later). A brand-new **scheme** (never-before-seen `README/inputs.conf.spec`) still needs a full `splunk restart` to be discovered at all (§1, §14).

## 13. Gotchas

| Symptom | Cause | Fix |
|---|---|---|
| Input missing from UI after enable | `get_scheme()` or `--scheme` crashed | Run by hand with `--scheme`; check `python.log` |
| Input enabled but no events in index | `stream_events` crashed silently | Run by hand; check `python.log` |
| `ImportError` for a dep | Dep not vendored in `bin/lib/` | `uv pip install --target bin/lib/ <dep>` |
| Debug prints corrupt events | Printing to stdout | Use `ew.log()` instead |
| `LD_LIBRARY_PATH` error when running by hand | Missing env var | Prepend `LD_LIBRARY_PATH=$SPLUNK_HOME/lib` |
| In-memory state lost after Splunk restart | Long-running loop | Checkpoint to an index or file |
| New script not appearing after install | No restart | `splunk restart` required for new scripts |
| Input *type* (scheme) never appears in Settings → Data Inputs, no error in logs | `README/inputs.conf.spec` stanza uses `[<name>]` not `[<name>://<name>]`, or declares zero params under the stanza | Fix spec stanza to use `://<name>` notation and declare at least one param; restart. Verify with the scheme-level curl in §12 |
| Input type *does* appear in Settings → Data Inputs, but you configured an instance and no events ever show up, nothing in any log | `default/inputs.conf` stanza uses `[<name>]` instead of `[<name>://<instance_name>]` — the instance is silently dropped even though the scheme is fine (see §1, §4) | Fix the `inputs.conf` stanza header to include `://<instance_name>`; restart. Confirm with the instance-level curl in §12 — an empty `entry` list means this |
| Credential not found despite being stored | `Script.service` is unscoped (`owner=None, app=None`) and can't see an app-scoped credential | Build a scoped `client.Service(owner="nobody", app=<package_id>, ...)`, don't iterate `self.service.storage_passwords` directly (see §11) |
| `splunklib` importable in dev but the input never registers on a real install, `splunkd.log` shows `ModuleNotFoundError: No module named 'splunklib'` during introspection | Splunk's bundled Python does **not** ship `splunklib` — it's only there because your dev env has it installed some other way | Vendor `splunklib` into `bin/lib/` like any other dep (§10); never assume ambient availability |
| A second app's identically-named modular input never runs, not even for its own stanzas, only an `ERROR`-level log line | Scheme names are global across the install — the first-scanned app wins, the second is silently discarded (`SpecFiles ... has been redefined ... Ignoring the redefinition`); not visible via REST | Prefix every scheme name with a package/vendor-specific namespace (see §14) |
| `POST .../data/inputs/<kind>/_new` fails with `Argument "X" is not supported by this handler` | `_new` is GET-only metadata, not a POST target, despite its `rel="create"` link | POST to the collection URL `/services/data/inputs/<kind>` directly (§12) |

## 14. `inputs.conf.spec` (required for AppInspect and modinput discovery)

AppInspect requires `README/inputs.conf.spec` documenting your parameters. **The stanza must use `://<name>` notation** — a bare `[scheme_name]` stanza is silently ignored by Splunk's modinput discovery engine and the input type will never appear in the UI:

```
[<scheme_name>://<name>]
interval = <integer>
    * How often to poll (seconds)
api_key = <string>
    * Credential store key name for the API key
```

Where `<scheme_name>` is your literal scheme (e.g. `my_input`) and `<name>` is the **literal string `<name>`** — it is a required spec placeholder that Splunk ignores at runtime. Do not substitute an instance name like `default` or your scheme name here.

> **Critical:** `[myinput]` (no `://`) → scheme silently never registers. `[myinput://default]` (instance name instead of the literal `<name>`) → also silently never registers. `[myinput://<name>]` with at least one param declared under it → correct. Splunk's `SpecFiles` loader scans spec files to discover modinput scheme names; it only recognises stanzas with the `://<name>` form, and skips a stanza entirely if it declares zero parameters — even if the `://<name>` form is right.

This spec file governs **scheme** registration only (`/services/data/modular-inputs`) — whether the input type exists at all. It has no bearing on whether any *instance* of it runs; that's a separate, unrelated file (`inputs.conf`, §4) with its own `://<name>` requirement and its own silent-failure mode. Getting the spec file right and stopping there is a common mistake — always check both levels, not just this one.

**Scheme name uniqueness:** modular input scheme names are global across the Splunk installation. A name collision with another installed app causes one or both inputs to fail silently — confirmed live: the **first-scanned app wins**, splunkd logs one `ERROR SpecFiles ... scheme "X" first seen in "<app A>" ... has been redefined inside ... "<app B>". Ignoring the redefinition.` line, and the second app's script is **never invoked at all**, not even for its own stanzas. This is `ERROR`-level but does not block startup, and it's **invisible via REST** — `/services/data/modular-inputs` shows only one entry either way, giving no hint two apps are competing for the name. Derive the scheme name from the package id to avoid collisions: use `<package_id>` (e.g. `weather_app`) rather than a generic name like `weather`. Check for collisions, and confirm your own scheme *and* instance are both actually registered, before packaging:

```bash
# 1. Is the scheme registered at all (yours, or a colliding name from another app)?
curl -sk --netrc-file ~/.netrc.splunk-dev https://localhost:8089/services/data/modular-inputs?output_mode=json \
  | python3 -c "import json,sys; [print(e['name']) for e in json.load(sys.stdin)['entry']]"

# 2. Does your scheme have any actual instance registered and enabled?
curl -sk --netrc-file ~/.netrc.splunk-dev "https://localhost:8089/services/data/inputs/<scheme_name>?output_mode=json" \
  | python3 -c "import json,sys; d=json.load(sys.stdin)['entry']; print([ (e['name'], e['content']['disabled']) for e in d ])"
```

See §12 for what an empty result from command 2 means.

## 15. Scripted inputs (`[script://...]`) — 100% Splunk-core, zero SDK involvement

A scripted input runs an arbitrary executable on a schedule and ingests whatever it writes to stdout, raw. There is no `splunklib` class for this — no scheme, no `Script` base class, no XML contract on either side. Reach for this only when you don't need structured config in the UI, checkpointing, or `validate_input` — otherwise use a modular input (§2).

`default/inputs.conf`:

```ini
[script://$SPLUNK_HOME/etc/apps/<app>/bin/scripted.sh]
interval = 15
index = main
sourcetype = <sourcetype>
passAuth = admin
```

- `$SPLUNK_HOME` in the stanza header is **actually expanded** by splunkd at config-parse time — confirmed via `btool`, which shows the literal expanded path in the resolved stanza name, not just a documentation convention.
- **Ingestion is raw, line-by-line stdout — zero XML framing.** `_raw` is exactly the script's stdout line. This is the core difference from modular inputs, which mandate `<stream><event>...</event></stream>` XML. Ordinary `props.conf` line-breaking rules apply, same as any other raw text source.
- **`interval` semantics, confirmed live:**
  - A positive value (e.g. `15`) is recurring — **a fresh process is spawned every interval**, not a long-lived process (distinct pid each run).
  - `interval = -1` fires **once per splunkd startup**, not "never" — confirmed with 4 restarts producing exactly 4 events, timestamps matching each restart. Don't confuse "once ever" with "once per process lifetime."
- **`passAuth=<user>`** generates a session token and passes it to the script, but not the way you'd expect: the script receives **only the bare session-key string on stdin, with zero framing** — no XML, no key=value wrapper, nothing else. Read all of stdin as an opaque secret; don't reuse any modular-input XML-parsing code here, it doesn't apply.
- New scripts (like new modular input kinds) require a **full `splunk restart`** to register. Editing an existing stanza's settings (e.g. `disabled=1`) in `local/inputs.conf` takes effect immediately, no restart needed.
- No SDK, no checkpoint mechanism, no external validation before enabling — none of §6/§7/§9/§11's SDK-backed conveniences apply here.

### Capability comparison

| Capability | Modular input | Scripted input |
|---|---|---|
| Structured event framing (XML) | Mandatory | None — raw stdout only |
| Single shared process across instances | Via `use_single_instance` (§8) | N/A — one process per invocation always |
| Built-in checkpoint mechanism | No SDK helper — self-implement against `checkpoint_dir` | No concept of checkpointing at all |
| External validation before enabling | `validate_input`/`--validate-arguments` | None |
| New instance takes effect without restart | Yes (existing scheme) | Yes (`inputs.conf` edits apply live) |
| New script/kind takes effect without restart | No — needs restart | No — needs restart |
| Receives auth token | Via XML input-definition (`session_key` field) | Via `passAuth=`, bare token on stdin |

### Gotchas

| Symptom | Cause | Fix |
|---|---|---|
| `interval = -1` scripted input looks like it "never runs" | Runs once per splunkd startup, not once ever | Check indexed event count against restart count, not wall-clock time |
| `passAuth` stdin assumed to be structured/XML | It's the bare session-key string, no framing at all | `read()` all of stdin as an opaque secret |
| Script output looks garbled/split oddly in events | Raw stdout ingestion has no event framing — it's just lines | Set `props.conf` line-breaking rules for the sourcetype, same as any raw text source |

## 16. Canonical docs

- Create modular inputs: see `doc-urls.md`
- `splunklib.modularinput` API: see `doc-urls.md` (Splunk Python SDK)
- inputs.conf (`interval`, `passAuth`, `[script://...]`): see `doc-urls.md`
