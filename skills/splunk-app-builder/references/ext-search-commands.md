---
name: ext-search-commands
description: Building a Splunk custom search command with splunklib.searchcommands — scaffold, pick a command type, implement, install, debug, gotchas, canonical doc URLs.
---

# Custom Search Commands

## 1. What a custom search command is

A custom search command is a Python script Splunk invokes as a pipe stage in SPL (`... | mycommand arg=1`). It subclasses one of four base classes from `splunklib.searchcommands` and runs under the **SCP v2 "chunked" protocol** — Splunk spawns the script, sends it a metadata handshake over stdin, and streams records back and forth in framed chunks. `splunklib` handles this protocol for you; you only implement the record-processing method.

This skill (and the SDK) only cover **SCP v2 (`chunked = true`)**. Legacy SCP v1 is a different wire format the SDK does not implement — don't set `chunked = false` for an `splunklib.searchcommands`-based script; it will crash (§8).

## 2. Pick a command type

| Type | Base class | Method to implement | Use for |
|---|---|---|---|
| Streaming | `StreamingCommand` | `stream(records)` | Transform each record independently (add/modify fields) |
| Generating | `GeneratingCommand` | `generate()` | Produce records from nothing (first command in a pipeline) |
| Reporting | `ReportingCommand` | `map(records)` + `reduce(records)` | Two-phase aggregation across the full result set |
| Eventing | `EventingCommand` | `transform(records)` | Filter/reorder events, preserving event semantics |

## 3. Files to create (scaffold)

| File | Purpose |
|---|---|
| `bin/<name>.py` | Main script (subclasses one of the four base classes above) |
| `default/commands.conf` | Declare the command stanza |
| `metadata/default.meta` | `export = system` if the command should be usable from other apps |
| `bin/lib/` | Vendored `splunk-sdk` (and any other runtime deps) — see §9 |

`default/commands.conf` minimal stanza:

```ini
[mycommand]
filename = mycommand.py
chunked = true
python.required = 3.13
```

**The stanza name is the literal SPL command name.** This is more restrictive than it looks:

> **Command names must be alphanumeric only — no `_`, `-`, or `.`.** SPL's parser truncates a command name at the first non-alphanumeric character and lowercases the rest. A stanza named `[my_command]` registers fine (visible via `curl .../services/data/commands`), passes `btool`, passes AppInspect — and is **permanently unreachable from SPL**: `| my_command` parses as `| my` and fails with `Unknown search command 'my'`. There is no warning anywhere. Use `mycommand` or `myCommand`-that-gets-lowercased, never `my_command`.

## 4. Minimal working scripts

**Streaming** — transform each record:

```python
import sys
from splunklib.searchcommands import dispatch, StreamingCommand, Configuration, Option, validators

@Configuration()
class MyStreamingCommand(StreamingCommand):
    factor = Option(require=True, validate=validators.Float())

    def stream(self, records):
        for record in records:
            record["scaled"] = float(record["value"]) * self.factor
            yield record

if __name__ == "__main__":
    dispatch(MyStreamingCommand, sys.argv, sys.stdin, sys.stdout, __name__)
```

**Generating** — produce records from nothing:

```python
import sys
import time
from splunklib.searchcommands import dispatch, GeneratingCommand, Configuration, Option, validators

@Configuration()
class MyGeneratingCommand(GeneratingCommand):
    count = Option(require=True, validate=validators.Integer(0))

    def generate(self):
        for i in range(self.count):
            yield {"_time": time.time(), "event_no": i, "_raw": f"Generated event {i}"}

if __name__ == "__main__":
    dispatch(MyGeneratingCommand, sys.argv, sys.stdin, sys.stdout, __name__)
```

**Reporting** — two-phase map/reduce:

```python
import sys
from splunklib.searchcommands import dispatch, ReportingCommand, Configuration, Option, validators

@Configuration()
class MyReportingCommand(ReportingCommand):
    cutoff = Option(require=True, validate=validators.Integer(0))

    @Configuration()
    def map(self, records):
        for record in records:
            record["over_cutoff"] = int(int(record.get("value", 0)) > self.cutoff)
            yield record

    def reduce(self, records):
        yield {"count_over_cutoff": sum(int(r["over_cutoff"]) for r in records)}

if __name__ == "__main__":
    dispatch(MyReportingCommand, sys.argv, sys.stdin, sys.stdout, __name__)
```

`requires_preop = true` and `streaming_preop` are auto-injected by the `map` phase's `@Configuration()` — don't set them by hand for `ReportingCommand`. **Never put `requires_preop = true` on a `StreamingCommand`** — it isn't a supported setting for that base class and crashes at Python import time with `AttributeError: Inapplicable configuration settings: requires_preop=True`, before the script ever talks to Splunk (§8).

**Eventing** — filter/reorder, preserving event semantics:

```python
import sys
from splunklib.searchcommands import dispatch, EventingCommand, Configuration, Option

@Configuration()
class MyEventingCommand(EventingCommand):
    status = Option(require=True)

    def transform(self, records):
        for record in records:
            if record.get("status") == str(self.status):
                yield record

if __name__ == "__main__":
    dispatch(MyEventingCommand, sys.argv, sys.stdin, sys.stdout, __name__)
```

## 5. `Option` and validators

- `Option(require=True, validate=validators.Integer(0))` — declarative option parsing. A missing required option produces a clean job-level error: `Error in '<cmd>' command: A value for "<opt>" is required`.
- `validators.Integer`, `validators.Float`, `validators.Boolean`, `validators.Set(...)`, `validators.RegularExpression(...)` cover most needs — don't hand-roll parsing/validation in the method body.

## 6. `self.service` — calling back into Splunk

`self.service` is a ready-to-use `splunklib.client.Service`, available inside `stream`/`generate`/`map`/`reduce`/`transform`. Under the chunked v2 protocol, it is populated automatically from the metadata handshake and is **always available** — `enableheader`/`requires_srinfo` in `commands.conf` do not gate it (those are legacy SCP v1 settings; some SDK docstrings incorrectly describe them as gating `self.service`, but that's stale SCP v1 behavior). You don't need to set either to use `self.service`.

## 7. Interpreter selection

- `python.required = 3.13` (preferred) pins the interpreter version. `python.version` is the deprecated predecessor key — set `python.required`, not `python.version`.
- **If both are omitted, the command silently runs under whatever `server.conf [general] python.version` resolves to** (observed: Python 3.9 on a Splunk 10.4 instance where 3.13 is the "current" bundled interpreter) — no warning anywhere. Always set `python.required` explicitly; don't rely on the server default.

## 8. Gotchas

| Symptom | Cause | Fix |
|---|---|---|
| `Unknown search command 'foo'` for a command you can see is registered | Command name contains `_`, `-`, or `.` — SPL truncates at the first non-alphanumeric character (§3) | Rename the stanza/command to alphanumeric-only |
| `Error in 'mycommand' command: exited unexpectedly with non-zero error code 1` (generic, no detail) | `@Configuration(requires_preop=True)` set on a class that doesn't support it (e.g. `StreamingCommand`) — crashes at Python import time | Only use `requires_preop`/`streaming_preop` on `ReportingCommand`'s `map` phase |
| `External search command 'mycommand' returned error code 1. Script output = "..."` mentioning a transport-header parse failure | `chunked` omitted or set to `false` — this SDK does not implement real SCP v1 | Always set `chunked = true` |
| `Error in 'mycommand' command: Could not find file: '<name>'.` | Wrong or missing `filename` (defaults to `<stanza>.py`, but the error text doesn't show which extension it tried) | Set `filename` explicitly to the actual script path |
| Command works from its own app's searches, `Unknown search command` from any other app | Missing `export = system` in `metadata/default.meta` `[commands/<name>]` stanza | Add `export = system` |
| Command silently runs on an unexpected Python version | Both `python.version`/`python.required` omitted | Always set `python.required` explicitly (§7) |
| `metadata/default.meta` has `export = SYSTEM` (capital) and AppInspect passes it clean, but the command still isn't visible cross-app | `export` is case-sensitive; `SYSTEM` is silently rejected by splunkd's conf parser and the previous/default export state is kept — AppInspect does not catch this | Use lowercase `export = system` |
| `default.meta` `owner=` or a role in `write:` doesn't match any real user/role | Accepted silently by splunkd, no warning anywhere, effectively means "nobody can match" | Double-check ACL values against real usernames/roles by hand |
| `ImportError: libssl.so.3` when running the script by hand outside Splunk | Bypassing splunkd's managed launch loses `LD_LIBRARY_PATH` | `LD_LIBRARY_PATH=$SPLUNK_HOME/lib $SPLUNK_HOME/bin/python3.13 bin/mycommand.py` |
| The real error for a chunked-protocol crash isn't in `python.log` or the job message | Chunked-protocol-level failures (e.g. the `requires_preop` crash above) log to `search.log` in the per-job dispatch dir, under `ChunkedExternProcessorStderrLogger` — a different location than ordinary script exceptions | `$SPLUNK_HOME/var/run/splunk/dispatch/<sid>/search.log`, not `python.log` |

`btool commands list --debug` shows only the **static** `commands.conf` merge — it never reflects the dynamic wire-level negotiation (e.g. `StreamingCommand`/`GeneratingCommand` rewriting their wire `type` to `stateful` when `distributed=False`, which is real but happens over the protocol handshake, not in any conf file). Don't use `btool` as your source of truth for chunked-protocol behavior — check `search.log` in the dispatch dir instead.

## 9. Vendoring runtime dependencies

Same convention as modular inputs — see [ext-modular-inputs.md §10](ext-modular-inputs.md#10-vendoring-runtime-dependencies). Splunk's bundled Python does **not** ship `splunklib`; vendor it into `bin/lib/` and bootstrap `sys.path` at the top of your script:

```python
import sys, os
sys.path.insert(0, os.path.join(os.path.dirname(__file__), "lib"))
```

## 10. Install, reload, debug

- New commands require a **full `splunk restart`** to register (like new modular input scripts — `commands.conf` stanzas aren't picked up by `debug/refresh`).
- **Manual verification before packaging:** run the script by hand and confirm it doesn't crash importing. `splunklib.searchcommands` scripts don't have a simple `--scheme`-equivalent standalone check the way modular inputs do (the chunked protocol expects a real metadata handshake on stdin) — the fastest sanity check is a real search from the CLI or Search UI: `| mycommand arg=1` (generating) or `| makeresults | mycommand` (streaming/eventing/reporting).
- Logs: `$SPLUNK_HOME/var/log/splunk/python.log` for ordinary script exceptions; `$SPLUNK_HOME/var/run/splunk/dispatch/<sid>/search.log` for chunked-protocol-level failures (see §8's last row) — check both, they're not interchangeable.
- Verify registration: `curl -sk --netrc-file ~/.netrc.splunk-dev "https://localhost:8089/services/data/commands?output_mode=json"` lists all registered commands; cross-reference against `metadata/default.meta` if a command isn't visible where expected. See [dev-loop.md § Reload tiers](dev-loop.md#reload-tiers) for how `~/.netrc.splunk-dev` is set up and why it's used instead of `-u admin:$VAR`.

## 11. Canonical docs

- `commands.conf` spec: see `doc-urls.md`
- Command types (SPL reference): see `doc-urls.md`
- `splunklib.searchcommands` API: see `doc-urls.md` (Splunk Python SDK)
