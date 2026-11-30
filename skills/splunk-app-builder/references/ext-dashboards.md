---
name: ext-dashboards
description: Building Splunk Simple XML dashboards with custom JavaScript and CSS — scaffold, implement, install, debug, gotchas, and canonical doc URLs.
---

# Simple XML Dashboards with Custom JS and CSS

## 1. What a dashboard is

A Simple XML dashboard is an XML file in `default/data/ui/views/` that defines panels, searches, and layout. Splunk renders it in the browser as a full-page experience. Custom JavaScript and CSS are loaded via `script=` and `stylesheet=` attributes on the `<dashboard>` tag — Splunk serves those files from `appserver/static/` automatically when the dashboard page loads.

---

## 2. Files to create (scaffold)

| File | Purpose |
|---|---|
| `default/data/ui/views/<name>.xml` | Dashboard XML |
| `appserver/static/<name>.js` | Custom JavaScript |
| `appserver/static/<name>.css` | Custom CSS |
| `metadata/default.meta` | Share the view so it is visible in navigation |

`default.meta` entry needed (add one block per view):

```ini
[views/<name>]
export = system
access = read : [ * ], write : [ admin ]
```

---

## 3. Minimal dashboard XML

```xml
<dashboard version="1.1" script="myapp.js" stylesheet="myapp.css">
  <label>My Dashboard</label>

  <row>
    <panel id="main_panel">  <!-- id is the hook for JS selectors -->
      <title>Recent Events</title>
      <table>
        <search>
          <query>index=main | head 10</query>
          <earliest>-24h</earliest>
          <latest>now</latest>
        </search>
        <option name="wrap">true</option>
      </table>
    </panel>
  </row>
</dashboard>
```

Key points:
- `version="1.1"` is the current Simple XML version.
- `script=` and `stylesheet=` are set on the root `<dashboard>` element.
- `id` attributes on `<panel>` are the stable hooks for JS and CSS — use them.
- `<label>` sets the display name shown in the navigation bar.

---

## 4. Loading custom JS and CSS

| Attribute | Where it goes | Notes |
|---|---|---|
| `script="a.js,b.js"` | `<dashboard>` tag | Comma-separated; load order is preserved |
| `stylesheet="a.css,b.css"` | `<dashboard>` tag | Comma-separated; load order is preserved |
| File location | `appserver/static/` | Splunk serves this directory automatically |

**Gotchas:**
- Filename in the attribute must match the file on disk **exactly** — case-sensitive on Linux.
- Do not include path separators; just the filename (e.g. `myapp.js`, not `static/myapp.js`).
- After editing static files, a browser hard-reload alone is not enough — see [Section 9](#9-install-reload-debug).

---

## 5. The require gate (mandatory)

Every custom JS file must gate its code behind `require` with the `simplexml/ready!` plugin. Without it, the code runs before the DOM and panels exist — panels will be `null` and event listeners will silently fail.

```javascript
require(["splunkjs/mvc", "splunkjs/mvc/simplexml/ready!"], function(mvc) {
    // Safe: dashboard DOM and all panels are ready here.
    console.log("Dashboard ready");
});
```

Rules:
- `splunkjs/mvc` gives access to `mvc.createService()`, component registry, and token models.
- `splunkjs/mvc/simplexml/ready!` is a side-effect plugin — it has no return value, so no argument slot is needed for it.
- Never put top-level code (DOM queries, search calls, event handlers) outside this callback.

---

## 6. Running a search from JS (SDK approach)

Preferred: use `mvc.createService()` to get a pre-authenticated `splunkjs.Service` instance, then call `oneshotSearch`. This is the JavaScript SDK approach — preferred over hand-crafting REST calls.

```javascript
require(["splunkjs/mvc", "splunkjs/mvc/simplexml/ready!"], function(mvc) {
    const service = mvc.createService();

    service.oneshotSearch(
        "search index=main | head 5",
        { earliest_time: "-24h", count: 5, output_mode: "json_rows" },
        function(err, results) {
            if (err) { console.error(err); return; }

            const fields = results.fields || [];
            const rows   = results.rows   || [];

            // Example: log each row as an object
            rows.forEach(function(row) {
                const record = {};
                fields.forEach(function(f, i) { record[f] = row[i]; });
                console.log(record);
            });
        }
    );
});
```

Notes:
- `mvc.createService()` uses the session token already in the browser — no credentials to manage.
- `oneshotSearch` is synchronous from Splunk's perspective (one blocking HTTP call) — fine for small result sets.
- For large or long-running searches, use `service.jobs.create(...)` + poll instead.
- `output_mode: "json_rows"` is the most compact format; `"json"` returns full event objects if you need `_raw`.

---

## 7. CSS patterns

| Pattern | Notes |
|---|---|
| `[id$="-panel"]` | Attribute-suffix selector; safe to use against Splunk-generated panel wrappers |
| `font-family: inherit !important` | Splunk injects its own `font-family` on panel elements; override explicitly |
| CSS classes and `id` attributes | Use these as hooks — `data-*` attributes are stripped at render time |
| Event delegation | Required for content inside panels that renders asynchronously after DOM ready |

Example — override panel font and target a specific panel by id:

```css
/* Target all panel bodies */
.dashboard-panel .panel-body {
    font-family: inherit !important;
}

/* Target a specific panel */
#main_panel .panel-body {
    background: #1a1a2e;
    color: #e0e0e0;
}
```

Example — event delegation for async panel content:

```javascript
require(["splunkjs/mvc", "splunkjs/mvc/simplexml/ready!"], function(mvc) {
    document.addEventListener("click", function(e) {
        if (e.target.matches(".my-dynamic-button")) {
            // handle click on elements injected after ready
        }
    });
});
```

---

## 8. HTML panels note

`<html>` panels allow arbitrary HTML markup inline in the dashboard XML. They require an additional `web.conf` setting:

```ini
[settings]
dashboard_html_allow_embeddable_content = true
```

Without this setting, Splunk sanitizes the HTML and strips most tags. Place `web.conf` in `default/` inside your app or in `$SPLUNK_HOME/etc/system/local/` (requires admin access and a restart).

---

## 9. Install, reload, debug

- **Install:** AppInspect-validate, then upload via Splunk Web → [dev-loop.md](dev-loop.md#installing-onto-splunk-enterprise)
- **Reload after JS/CSS changes:** fetch `http://<splunk-host>:8000/en-US/debug/refresh` in the browser (the locale prefix `en-US` is required), then do a hard-reload of the dashboard (`Shift+Cmd+R` / `Ctrl+Shift+R`). This reloads all conf and busts the static asset cache. For cache-bust only (no conf reload) use `http://<splunk-host>:8000/<locale>/_bump`.
- **Debug:** **all JS errors appear in the browser console only** — Splunk never surfaces JavaScript exceptions in the UI. Open DevTools before loading the dashboard.

---

## 10. Gotchas

| Symptom | Cause | Fix |
|---|---|---|
| `Error parsing dashboard XML: Invalid identifier` on a panel | Panel `id` contains a hyphen — Splunk requires alphanumeric + underscores only | Replace hyphens with underscores in the `id` attribute and any `getElementById` calls |
| Panel is blank, no error shown | JS exception silently swallowed | Open browser console; look for errors before `ready` fires |
| JS file not loading | Filename mismatch in `script=` attribute | Check exact filename case; verify file is in `appserver/static/` |
| Code runs before DOM is ready | Missing `simplexml/ready!` in require | Add it to the require array |
| Stale JS/CSS after edit | Browser or Splunk asset cache | Hit `debug/refresh` + hard-reload |
| `data-*` attributes missing at runtime | Splunk strips them during panel rendering | Use CSS classes or `id` attributes instead |
| Panel text uses wrong font | Splunk injects `font-family` on panel elements | Override with `!important` |
| Dashboard not visible in navigation | `export` missing in `default.meta` | Add `export = system` to the view's meta block |
| HTML panel content stripped | `dashboard_html_allow_embeddable_content` not set | Add the `web.conf` setting and restart Splunk |
| Search returns no results | SPL syntax error eaten silently | Test the search in the Search app first; check `service.oneshotSearch` error callback |

---

## 11. Canonical docs

From [doc-urls.md](doc-urls.md):

| Topic | URL |
|---|---|
| Simple XML reference (dashboards overview) | `https://help.splunk.com/en/splunk-enterprise/latest/exploring-splunk/dashboards-and-visualizations` |
| Customize dashboard styling and behavior (JS + CSS) | ⚠️ Original URL dead — see `doc-urls.md`; no verified replacement URL available |
| Customization options and static asset caching | `https://help.splunk.com/en/splunk-enterprise/latest/developing-views-and-apps-for-splunk-web/customize-splunk-web` |

Verify URLs are live before embedding them in generated guidance — fetch the page and check for a 404.
