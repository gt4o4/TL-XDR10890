# TL-XDR10890 Web UI

Front-end JavaScript assets from the web admin interface of a **TP-Link TL-XDR10890** Wi-Fi router. This is the browser-side firmware UI that talks to the router's backend over AJAX, reached in normal use at `http://192.168.1.1` (or `tplogin.cn`).

> **Note:** This is a flat *capture* of assets the router serves under `web-static/`, not a buildable source checkout. There is no build system, package manager, or test suite. Most files are minified (Closure-Compiler style). Treat the code as read-mostly: read it to understand behavior, and when editing make minimal changes that preserve the existing style.

## Viewing locally

There is no build step. The UI normally runs served by the router. The AJAX layer also has an offline/simulator mode: when loaded over the `file:` protocol, or when a global `bWebUISimulator === true` is defined, `$.local` becomes `true` and network requests/page loads are stubbed for local inspection (see `Basic._init` and `WebAjax` in `ajax.js`).

## Architecture

The UI is built on a single extended jQuery object (`$`) that serves as the app controller, the page loader, **and** the HTTP/data layer all at once.

1. **Bootstrap (`class.js`, `ajax.js`).** `PageFunc` is the application controller. `pageOnload()` injects external scripts in a fixed order (`json.js`, jQuery, then `ajax.js`, `uci.js`, language packs, `verify.js`, `macFactory.js`, `settings.js`, then the `dynaform/` widgets). `Load.call(jQuery)` then mixes `Basic` + `WebAjax` + `Load` into jQuery, so afterward `$.load()`, `$.auth()`, `$.action()`, `$.modify()`, etc. all live on `$`.

2. **Page model.** Pages are `.htm` fragments fetched via `loadPage(url, containerId, cb, opts)` and injected into DOM containers; embedded `<script>` blocks are extracted and `eval`'d. `VM119.js` (Basic dashboard) and `VM2010.js` (wireless settings) are DevTools-captured copies of these dynamically-evaluated per-page scripts; `saveRegion.js` is a similar captured fragment. Navigation/menus live in `menu.js`.

3. **Data model (`uci.js`).** Descriptor objects (`uciNetwork`, `uciWireless`, `uciFirewall`, `uciDhcpd`, `uciSystem`, …) map friendly JS names to the firmware's UCI config strings (`fileName`/`secType`/`secName`/`optName`/`optValue`). Page scripts build request payloads from these so the wire keys always match the backend.

4. **Requests & auth (`ajax.js`).** Requests carry a session token via `$.orgURL()` (prepends `/stok=<session>`). Responses are JSON normalized to `{errorno, data, timeout}`, where the error is under the `ERR_CODE` key and `ENONE` means success. `EUNAUTH` triggers re-auth; `ESYSRESET` / `ESYSLOCKED` branch the login flow.

   *The CRUD verbs page scripts call (`$.action`, `$.modify`, `$.write`, `$.read`/`$.readEx`, `$.toText`) are defined in firmware scripts not included in this capture (e.g. `json.js`). A missing symbol here is not necessarily a bug.*

## Files

| File | Role |
|------|------|
| `class.js` | App controller (`PageFunc`) + bootstrap; also `NiceScroll` and `DateControl` (weekly schedule grid). |
| `ajax.js` | HTTP/data layer mixed into `$`: `Basic`, `WebAjax`, `Load`. Session token, auth, error normalization. |
| `uci.js` | UCI config descriptors mapping JS names → backend config strings. The contract with the firmware. |
| `verify.js` | `Checks` validators (`checkIp`, `checkMac`, `checkSsid`, `checkPskPasswd`, …), returning `E*` codes. |
| `settings.js` | Timing constants (`REBOOT_SECONDS`, `SYSUPGRADE_SECONDS`, …). |
| `macFactory.js` | MAC OUI → vendor map (`MacBrands`) and vendor → icon sprite offsets. |
| `menu.js` | Left-nav menu construction (`menuTool_BC`, `menuInit_BRS`). |
| `VM119.js` | Captured page script: Basic dashboard (`basicLisConf`, `basicMenuClick`). |
| `VM2010.js` | Captured page script: wireless settings (SSID/channel/band/encryption). |
| `saveRegion.js` | Captured fragment: wireless region save handler. |
| `jtopo.js` | Standalone HTML5-canvas topology library (`JTopo`) for the network map. |

### `dynaform/` UI widgets

Reusable components, each a constructor with `init` / `render` / `refresh` / `destroy`:

| File | Widget |
|------|--------|
| `DataGrid.js` | Paged, editable data table (clients, rules, bindings) with typed edit cells, sorting, toolbar. |
| `PortConfig.js` | Visual router-port row, display or interactive mode (GE/2.5GE/10GE/SFP). |
| `BandConfig.js` | Clickable band on/off tiles. |
| `MultiComboBox.js` | Multi-select dropdown with a max-selection cap. |
| `SelectableDiv.js` | Parent/child checkbox tree. |

## Conventions

- **Globals:** `id(x)` = `getElementById`, `el(tag)` = create element, plus `setStyle` / `emptyNodes`; `$` is the extended jQuery super-object.
- **Strings:** user-facing text comes from language packs as `label.*`, `btn.*`, `menuStr.*` — don't hardcode it.
- **Radios:** multi-band addressed via `2g` / `5g1` / `5g4` / `6g` suffixes, gated by capability flags (`gSupport*`, `gAuthSupport*`, `gCipherSupport*`). Mirror the existing suffix/flag pattern.
- **New work:** derive request keys from the matching `uci*` descriptor in `uci.js`, and validate inputs with the matching `Checks.*` in `verify.js`, comparing against `ENONE`.
