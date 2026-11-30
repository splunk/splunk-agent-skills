---
name: ext-rest-endpoints
description: Building a custom Splunk REST endpoint — script vs persist handler vs EAI admin_external, web.conf exposure, install, debug, gotchas, canonical doc URLs.
---

# Custom REST Endpoints

## 1. What a custom REST endpoint is

A custom REST endpoint adds a route under splunkd's management REST API (port 8089), backed by a Python handler you write. Splunk supports three distinct handler mechanisms, all declared in `default/restmap.conf`:

| Mechanism | Stanza | Base class | Use for |
|---|---|---|---|
| Script handler | `[script:<name>]`, `scripttype=python` | `splunk.rest.BaseRestHandler` | Simple request/response endpoints, one process per request |
| Persistent handler | `[script:<name>]`, `scripttype=persist` | `splunk.persistconn.application.PersistentServerConnectionApplication` | Endpoints needing low per-request overhead (long-lived worker process) |
| EAI admin handler | `[admin_external:<name>]` + `[admin:<name>]` | `splunk.admin.MConfigHandler` | CRUD-style config/entity management surfaced through Splunk's standard EAI (Atom/JSON) collection semantics |

`splunk.rest.BaseRestHandler`, `splunk.persistconn.application.PersistentServerConnectionApplication`, and `splunk.admin.MConfigHandler` are **Splunk-core classes, not part of `splunklib`** — they're importable on the server (`/opt/splunk/lib/python3.13/site-packages/splunk/...`) but ship no SDK-side documentation or examples in `splunklib`. Don't look for them in the SDK repo; they only exist on a running Splunk install.

## 2. `[script:...]` with `scripttype=python` — the simple case

`default/restmap.conf`:

```ini
[script:myendpoint]
match           = /myendpoint
scripttype      = python
handler         = myendpoint.Handler
python.required = 3.13
```

`bin/myendpoint.py`:

```python
import splunk.rest

class Handler(splunk.rest.BaseRestHandler):
    def handle_GET(self):
        self.response.setHeader("content-type", "application/json")
        self.response.write('{"status": "ok"}')

    def handle_POST(self):
        self.response.setHeader("content-type", "application/json")
        self.response.write('{"status": "accepted"}')
```

- Override `handle_GET`/`handle_POST`/`handle_PUT`/`handle_PATCH`/`handle_DELETE` per verb you support.
- `self.request["payload"]` is the **raw, unparsed** request body — a plain string, never form- or JSON-decoded for you.
- `self.request["headers"]` keys are **always lower-cased**, regardless of how the client sent them.
- `self.response` — `.setHeader()`, `.setStatus()`, `.write()`.
- **The server does not reject a GET with a body.** It's a `200` and the body is silently ignored if the handler doesn't read `payload`. "GET can't carry a body" is a client-side convention only — don't rely on the server enforcing it.
- PATCH works but is **not documented or enumerated** anywhere in the platform's method lists (restmap.conf/web.conf docs mention only GET/POST/PUT/DELETE) — it's functional, just unofficial. Don't be surprised it works; don't cite a doc for it, there isn't one.
- **Without an explicit `default.meta` ACL, namespace path segments in the URL are cosmetic.** `/services/execute`, `/servicesNS/nobody/myapp/execute`, `/servicesNS/-/-/execute`, even `/servicesNS/nobody/someotherapp/execute` (wrong app) all resolve to the same handler with `200`. Set an explicit ACL if you actually need namespace isolation — don't assume the URL path scopes access on its own.

## 3. `[script:...]` with `scripttype=persist` — long-lived worker process

```ini
[script:myendpoint-persist]
match           = /myendpoint_persist
script          = persist_handler.py
scripttype      = persist
handler         = persist_handler.MyPersistHandler
python.required = 3.13
output_modes    = json
passPayload     = true
passHttpHeaders = true
passHttpCookies = true
```

```python
from splunk.persistconn.application import PersistentServerConnectionApplication

class MyPersistHandler(PersistentServerConnectionApplication):
    def __init__(self, command_line, command_arg):
        PersistentServerConnectionApplication.__init__(self)

    def handle(self, in_string):
        return {"payload": '{"status": "ok"}', "status": 200}
```

- `handle(self, in_string) -> dict|str` — return a dict and it's auto-JSON-encoded; return a string and it's sent verbatim. Optional `handleStream(handle, in_bytes)` for streaming bodies, optional `done()` for cleanup.
- **`script=<filename>.py` is effectively mandatory alongside `handler=` for `scripttype=persist`.** restmap.conf.spec's wording implies it's optional and only relevant to `scripttype=python` — that's misleading for `persist`. Omitting it produces a **silent 404 to the client**, while `splunkd.log` floods with `ERROR ScriptRestHandler ... No 'script' given for persistent REST handler`. Always set both.
- `passHttpHeaders=true` delivers headers as a list of `[name, value]` pairs with **original case preserved** — unlike the script handler's lower-cased dict. Don't reuse header-parsing code between the two handler types.
- With `passHttpHeaders`/`passHttpCookies` enabled, `in_string` contains request headers and cookies alongside the body — don't echo it back in the response, that reflects session data to the caller. Return a fixed or validated payload instead.
- Same GET-with-body leniency as the script handler (§2).

## 4. `[admin_external:...]` — EAI / config-management handler

Requires **two** paired stanzas:

```ini
[admin_external:myconfig]
handlertype           = python
handlerfile           = myconfig_handler.py
handlerpersistentmode = true
handleractions        = create, edit, list, delete, _reload

[admin:myconfig]
match   = /myconfig
members = myconfig
```

```python
import splunk.admin as admin

class MyConfigHandler(admin.MConfigHandler):
    def handleList(self, confInfo):
        entity = confInfo["my_entity"]
        entity["some_key"] = "some_value"
```

- Without the `[admin:<name>]` stanza (`match=` + `members=<admin_external name>`), the handler is never exposed as a REST collection — both stanzas are required.
- `handleractions` values map directly to `splunk.admin.ACTION_LIST`/`ACTION_EDIT`/etc. constants (`import splunk.admin as admin; admin.ACTION_LIST == 2`).
- Renders as a standard EAI Atom/JSON feed at `GET /servicesNS/<owner>/<app>/<admin-name>/<entityName>` — same conventions as any built-in Splunk config endpoint.
- If invoked by hand outside splunkd's launch wrapper for testing, needs `LD_LIBRARY_PATH=$SPLUNK_HOME/lib` or it fails with `ImportError: libxslt.so`.

## 5. `web.conf [expose:...]` — bridging mgmt port to splunkweb

By default, a REST endpoint is reachable **only on port 8089** (management REST). To make it callable from browser/dashboard JavaScript through splunkweb (port 8000), you must add:

```ini
[expose:myendpoint]
pattern = myendpoint
methods = GET, POST
```

- **Port 8089 is completely unaffected by `web.conf`** — every endpoint is always reachable there, `[expose]` or not.
- **The 8000 splunkweb proxy path** is `http://<host>:8000/en-US/splunkd/__raw/servicesNS/<owner>/<app>/<endpoint>` — this is the URL your dashboard JS/browser code should call, not the raw 8089 URL.
- **Without a matching `[expose:...]` stanza, the endpoint 404s through the 8000 proxy** even though it's fully working on 8089. This is the single most common "works with curl, broken from the dashboard" symptom.
- `methods=` in `[expose:...]` is enforced **independently** by the splunkweb proxy layer — list every verb you need there, or you'll get `405` through 8000 even though the handler itself supports the method fine and answers it correctly on 8089.

## 6. Install, reload, debug

- New `[script:...]`/`[admin_external:...]`/`[admin:...]` stanzas take effect without a full restart on an already-registered app — see [dev-loop.md § New restmap.conf stanzas](dev-loop.md#new-restmapconf-stanzas--the-exception-to-new-stanza-needs-a-restart) for the `_reload` endpoints and the brand-new-app caveat.
- Errors surface in **different logs depending on handler type** — this is the single biggest REST-debugging trap:

  | Handler type | Client sees on unhandled exception | Where the real traceback is |
  |---|---|---|
  | `scripttype=python` / `BaseRestHandler` | `500`, plain-text = just the exception message | `python.log` **only** — nothing in splunkd.log |
  | `scripttype=persist` / `PersistentServerConnectionApplication` | `500`, generic `<msg type="ERROR">JSON reply had no "payload" value</msg>` (not the real exception) | `splunkd.log` **only**, tagged `PersistentScript`, followed by `WARN ... PID <pid> exited with code 1` — nothing in python.log |

  If you only check one log, you will miss crashes from the other handler type entirely. Check both.

## 7. Gotchas

| Symptom | Cause | Fix |
|---|---|---|
| `scripttype=persist` endpoint always 404s, looks unregistered | `script=` omitted — mandatory for persist despite spec wording implying otherwise | Always pair `script=` with `handler=` |
| `BaseRestHandler` crash → terse 500, no useful client-side detail | By design | Tail `python.log`, not `splunkd.log` |
| `PersistentServerConnectionApplication` crash → opaque `JSON reply had no "payload" value` | splunkd never relays the real exception on persist-worker death | Tail `splunkd.log` (tag `PersistentScript`), not `python.log` |
| Endpoint works via curl/SDK (8089) but 404s from browser/dashboard JS | Missing `web.conf [expose:...]` — 8000 proxy enforces its own allowlist | Add `[expose:<name>] pattern=<endpoint> methods=...`, then reload |
| POST works on 8089 but 405s through Splunk Web | `[expose:...] methods=` doesn't list POST | List every verb you need in `methods=` |
| AppInspect fails a correctly-configured `python.required` restmap stanza | `check_rest_handler_python_executable_exists` only recognizes the deprecated `python.version` | See [exporting.md § AppInspect validation](exporting.md#appinspect-validation) |
| GET-with-body expected to error, instead just works | Server never validates that GET bodies are empty | Don't rely on server-side rejection; enforce client-side if it matters |
| Different app/owner in the URL doesn't actually scope a `[script:...]` handler | No `default.meta` ACL set → resolution ignores namespace path segments | Set an explicit `default.meta` ACL if namespace isolation matters |
| Changes to `restmap.conf` for a new app never take effect via `_reload` | `_reload` only works for apps splunkd has already discovered once | Full `splunk restart` for a brand-new app directory |

AppInspect is not a safety net for any of these except the `python.required` false positive — it doesn't check for missing `script=`, missing `[expose]`, or namespace-scoping ACLs. It's a packaging/structure linter, not a runtime or cross-file-consistency checker for REST handlers.

## 8. Canonical docs

- `restmap.conf` spec: see `doc-urls.md`
- `web.conf` spec (`[expose:...]`): see `doc-urls.md`
- REST API reference: see `doc-urls.md`
