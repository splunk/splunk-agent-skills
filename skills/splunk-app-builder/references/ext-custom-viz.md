---
name: ext-custom-viz
description: Building a Splunk Custom Visualization — no-build path (AMD module, no webpack/npm), scaffold, implement with SplunkVisualizationBase, mount, debug, gotchas, and canonical doc URLs.
---

# Custom Visualizations (Classic Simple XML)

## 1. What a custom visualization is

A custom visualization is a new chart type registered with Splunk. It is an AMD JavaScript module that Splunk loads when the viz is used in a dashboard. No build step is required for the basic path — it is just a plain JS file that implements Splunk's `SplunkVisualizationBase` API, registered via `visualizations.conf`, and loaded by Splunk's RequireJS runtime at dashboard render time.

---

## 2. Files to create (scaffold)

| File | Purpose |
|---|---|
| `appserver/static/visualizations/<name>/visualization.js` | Main viz implementation (AMD module) |
| `appserver/static/visualizations/<name>/visualization.css` | Viz-specific CSS |
| `appserver/static/visualizations/<name>/formatter.html` | Format editor HTML (can be empty `<form></form>`) |
| `appserver/static/visualizations/<name>/preview.png` | Thumbnail shown in the viz picker |
| `default/visualizations.conf` | Register the viz with Splunk |
| `metadata/default.meta` | Export so it's visible outside the app |

### `visualizations.conf`

```ini
[<name>]
label = My Visualization
```

**Critical:** the stanza name `[<name>]` must match the folder name in `appserver/static/visualizations/` exactly (case-sensitive).

### `metadata/default.meta`

```ini
[visualizations/<name>]
export = system
```

---

## 3. Minimal `visualization.js` (no-build, AMD)

Use modern JavaScript (`const`, `let`, arrow functions, template literals). Do not use `var` — it is outdated and has function-scope gotchas.

```javascript
define([
    "api/SplunkVisualizationBase",
    "api/SplunkVisualizationUtils"
], function(SplunkVisualizationBase, SplunkVisualizationUtils) {

    return SplunkVisualizationBase.extend({

        initialize: function() {
            SplunkVisualizationBase.prototype.initialize.apply(this, arguments);
            this.el.innerHTML = "";
        },

        getInitialDataParams: function() {
            return {
                outputMode: SplunkVisualizationBase.ROW_MAJOR_OUTPUT_MODE,
                count: 10000
            };
        },

        formatData: function(data) {
            if (!data || !data.rows || data.rows.length === 0) return null;
            return data;
        },

        updateView: function(data) {
            if (!data) return;
            const rows = data.rows.map(row =>
                `<li>${SplunkVisualizationUtils.escapeHtml(row[0] || "")}</li>`
            ).join("");
            // Safe: user data passed through escapeHtml(). Static HTML structure is a constant.
            this.el.innerHTML = `<ul>${rows}</ul>`;
        },

        reflow: function() {
            // Called on resize; re-render if needed
        }
    });
});
```

---

## 4. The AMD contract (no build step needed)

- `visualization.js` uses `define([...], factory)` — this is RequireJS/AMD, the same module system Splunk uses internally.
- The only allowed deps in the standard no-build path are Splunk-provided: `jquery`, `underscore`, `api/SplunkVisualizationBase`, `api/SplunkVisualizationUtils`.
- No `npm install`, no `webpack`, no `node_modules`. Just a plain JS file.

---

## 5. `SplunkVisualizationBase` contract

| Method | Required | Purpose |
|---|---|---|
| `initialize()` | No | Optional setup of the DOM container (`this.el`); called once on creation |
| `getInitialDataParams()` | Yes | Tell Splunk what data format to send |
| `formatData(rawData, config)` | No | Optional transform of raw search data; return `null` to skip render |
| `updateView(data, config)` | Yes | Render into `this.el` |
| `reflow()` | No | Called on container resize |

> Source: [Custom Visualization API reference](https://help.splunk.com/en/splunk-cloud-platform/developing-views-and-apps-for-splunk-web/10.4.2604/custom-visualizations/custom-visualization-api-reference)

- `this.el` — the container DOM element. Write all HTML here.
- `SplunkVisualizationUtils.escapeHtml(str)` — always escape user/data strings before inserting into DOM.
- Throw `new SplunkVisualizationBase.VisualizationError("message")` for user-visible errors.

---

## 6. Config / format options

If the viz has user-configurable options, read them from `config` in `updateView`:

```javascript
updateView: function(data, config) {
    var myOption = config["display.visualizations.custom.myapp.myviz.myOption"] || "default";
    // Alternatively, use getPropertyNamespaceInfo() to build the key prefix:
    // var ns = this.getPropertyNamespaceInfo().propertyNamespace;
    // var myOption = config[ns + "myOption"] || "default";
}
```

Add the format editor HTML to `formatter.html` so users can set options in the dashboard editor.

---

## 7. Install, reload, debug

- Install: AppInspect-validate, then upload via Splunk Web → [dev-loop.md](dev-loop.md#installing-onto-splunk-enterprise)
- After any change: `debug/refresh` + hard-reload browser.
- Disable JS caching during dev: see [dev-loop.md § Disabling dev caching](dev-loop.md#disabling-dev-caching).
- **All errors are in the browser console only.**

---

## 8. Gotchas

| Symptom | Cause | Fix |
|---|---|---|
| Viz doesn't appear in the picker | `visualizations.conf` stanza name ≠ folder name | They must match exactly (case-sensitive) |
| Viz appears but renders blank | `formatData` returned null, or `updateView` threw | Check browser console |
| AMD/require error in console | Wrong dep path or typo in `define([...])` | Only use Splunk-provided dep paths |
| `export = system` missing | Viz invisible outside the app | Add to `metadata/default.meta` |
| `preview.png` missing | Viz shows blank thumbnail | Add a 116×76px PNG (recommended size per API docs) |
| Config option not appearing | `formatter.html` missing or empty | Add the form element |
| JS changes not loading despite `debug/refresh` | Browser still serving cached JS | Add `cacheEntriesLimit = 0`, `cacheBytesLimit = 0` to `local/web.conf` + full Splunk restart; then hard-reload browser (Cmd+Shift+R) |

---

## 9. Optional: webpack/npm (for bundling 3rd-party libs only)

If you need a 3rd-party library that isn't AMD-compatible (e.g. D3 v5+, ECharts), you'll need a build step to bundle it into `visualization.js`. This is **not** required for the basic path. Approach:

- `npm init` + install webpack + your lib
- Entry point: `visualization.js` wrapping the lib with the `define([...], factory)` AMD output format
- `webpack --output-library-type=amd` to produce an AMD-compatible bundle

Only do this if you can't get the lib working as a plain script.

---

## 10. Canonical docs

- Build a custom visualization (tutorial): see `doc-urls.md`
- Custom Visualization API reference: see `doc-urls.md`
