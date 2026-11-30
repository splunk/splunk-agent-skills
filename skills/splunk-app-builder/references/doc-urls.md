---
name: doc-urls
description: Curated public help.splunk.com URLs for RAG indexing, per extension point. All URLs are public and fetchable via WebFetch.
---

# Splunk Documentation URLs

**Notes before using this file:**

- All URLs point to public `help.splunk.com` — accessible to anyone via `WebFetch`.
- The version segment in URLs uses the latest available at time of authoring. If the target app supports an older Splunk version, swap the version segment accordingly (e.g. replace `latest` with `9.3` or `9.2`).
- Before embedding a URL in generated code or guidance, verify it is live by fetching the page. A 404 usually means the page was reorganized — fetch the nearest parent path to find the new location.

---

## Splunk App Development hub

| Topic | URL |
|---|---|
| Building customizations for the Splunk platform | `https://help.splunk.com/en/splunk-enterprise/latest/developing-views-and-apps-for-splunk-web/get-started-with-building-customizations-for-the-splunk-platform` |

---

## Dashboards / Simple XML / Custom JS + CSS

| Topic | URL |
|---|---|
| Dashboards and visualizations overview | `https://help.splunk.com/en/splunk-enterprise/latest/exploring-splunk/dashboards-and-visualizations` |
| Customize dashboard styling and behavior (JS + CSS) | ⚠️ `https://help.splunk.com/en/splunk-enterprise/latest/developing-views-and-apps-for-splunk-web/customize-splunk-web-with-dashboard-javascript-and-css` — confirmed dead; no verified replacement URL available |
| Customization options and static asset caching | `https://help.splunk.com/en/splunk-enterprise/latest/developing-views-and-apps-for-splunk-web/customize-splunk-web` |

---

## Custom Visualizations

| Topic | URL |
|---|---|
| Build a custom visualization (tutorial) | `https://help.splunk.com/en/splunk-cloud-platform/developing-views-and-apps-for-splunk-web/10.4.2604/custom-visualizations/build-a-custom-visualization` |
| Custom Visualization API reference | `https://help.splunk.com/en/splunk-cloud-platform/developing-views-and-apps-for-splunk-web/10.4.2604/custom-visualizations/custom-visualization-api-reference` |

---

## Modular & Scripted Inputs

| Topic | URL |
|---|---|
| Create modular inputs | `https://help.splunk.com/en/splunk-enterprise/developing-views-and-apps-for-splunk-web/10.4/modular-inputs/create-modular-inputs` |
| `inputs.conf` (`interval`, `passAuth`, `[script://...]`, modinput stanzas) | `https://help.splunk.com/en/data-management/splunk-enterprise-admin-manual/10.4/configuration-file-reference/10.4.1-configuration-file-reference/inputs.conf` |

---

## Search Commands

| Topic | URL |
|---|---|
| `commands.conf` spec | `https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.4/configuration-file-reference/10.4.1-configuration-file-reference/commands.conf` |
| Command types (SPL reference) | `https://help.splunk.com/en/splunk-enterprise/search/spl-search-reference/10.4/quick-reference/command-types` |
| Federated search + custom command support (`requires_preop`) | `https://help.splunk.com/en/splunk-enterprise/search/federated-search/10.4/run-federated-searches-across-other-splunk-deployments/run-federated-searches-over-remote-splunk-platform-deployments/search-over-a-standard-mode-federated-provider/support-for-custom-search-commands` |

---

## REST Endpoints

| Topic | URL |
|---|---|
| `restmap.conf` spec | `https://help.splunk.com/en/data-management/splunk-enterprise-admin-manual/10.4/configuration-file-reference/10.4.1-configuration-file-reference/restmap.conf` |
| `web.conf` spec (`[expose:...]`) | `https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.4/configuration-file-reference/10.4.1-configuration-file-reference/web.conf` |
| REST API reference — introduction | `https://help.splunk.com/en/splunk-enterprise/rest-api-reference/10.4/introduction/using-the-rest-api-reference` |

---

## Configuration / Conf files

| Conf file | Spec URL |
|---|---|
| `inputs.conf` | `https://help.splunk.com/en/splunk-enterprise/latest/admin/inputs.conf` |
| `web.conf` | `https://help.splunk.com/en/splunk-enterprise/latest/admin/web.conf` |
| `transforms.conf` | `https://help.splunk.com/en/splunk-enterprise/latest/admin/transforms.conf` |
| `authorize.conf` | `https://help.splunk.com/en/splunk-enterprise/latest/admin/authorize.conf` |
| `commands.conf` | see Search Commands above |
| `restmap.conf` | see REST Endpoints above |

---

## Splunk Python SDK

| Topic | URL |
|---|---|
| SDK on dev.splunk.com | `https://dev.splunk.com/enterprise/docs/devtools/python/sdk-python/` |
| splunk-sdk-python on GitHub | `https://github.com/splunk/splunk-sdk-python` |
| splunklib.ai README (in the SDK repo) | `https://github.com/splunk/splunk-sdk-python/blob/develop/splunklib/ai/README.md` (⚠️ `main` branch 404s — use `develop`) |

---

## Security

| Topic | URL |
|---|---|
| Splunk credential store (`passwords.conf`, namespace-scoped REST URL pattern) | `https://help.splunk.com/en/splunk-enterprise/latest/admin/passwords.conf` |
| App permissions and sharing | ⚠️ `https://help.splunk.com/en/splunk-enterprise/latest/creating-splunk-apps/set-permissions-in-splunk-apps` — confirmed dead; see `default.meta.conf` reference at `https://help.splunk.com/en/splunk-enterprise/administer/admin-manual/10.0/configuration-file-reference/10.0.1-configuration-file-reference/default.meta.conf` |
| `authorize.conf` / RBAC | `https://help.splunk.com/en/splunk-enterprise/latest/admin/authorize.conf` |

---

## AppInspect / Packaging

| Topic | URL |
|---|---|
| AppInspect reference | `https://dev.splunk.com/enterprise/reference/appinspect/` (tag reference: `.../appinspecttagreference/`, CLI: `.../appinspectcliref/`, API: `.../appinspectapiepref/`) |

---

*These URL patterns follow the `help.splunk.com` structure as of Splunk Enterprise 10.x. Some page paths may change with Splunk version updates. If a URL 404s, fetch the Splunk docs index page and search for the topic.*
