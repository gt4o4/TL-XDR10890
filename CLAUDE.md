# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A collection of front-end JavaScript assets from the web admin UI of a **TP-Link TL-XDR10890** router. The code is the browser-side firmware UI that talks to the router's backend over AJAX. It is **not a buildable application checked out from source** — there is no `package.json`, no build/lint/test tooling, no git history, and the files are a flat capture of what the router serves under `web-static/` (the `lib/` and `dynaform/` folders flattened together) plus a few runtime page scripts.

Most files are minified (Closure-Compiler style: single-letter locals, `!0`/`!1` for booleans, comma-sequenced statements). Treat them as **read-mostly**: when reverse-engineering, read for behavior; when editing, make the smallest possible change and preserve the existing minified style rather than reformatting whole files.

### Running / inspecting it
There is no build step. The UI is designed to be served by the router under `web-static/` and reached at `http://192.168.1.1` (or `tplogin.cn`). The AJAX layer has a **local/offline mode**: when loaded over the `file:` protocol or when a global `bWebUISimulator === true` is defined, `$.local` becomes true and requests/loads are stubbed for local viewing (see `Basic._init` and `WebAjax` in `ajax.js`). To inspect a single file's logic, read it directly — do not expect `node`/`npm` to do anything here.

## Architecture (the big picture)

The whole UI is built on one extended jQuery object used as both the app singleton and the data layer. Understanding these four pieces explains most of the codebase:

**1. Bootstrap & the `$` super-object (`class.js`, `ajax.js`)**
`PageFunc` (defined in `class.js`) is the application controller. At startup `pageOnload()` injects external resources in a fixed order — `json.js`, `jquery-1.10.1.js`, then `ajax.js`, `uci.js`, the language packs (`language/cn/str.js`, `error.js`), `verify.js`, `macFactory.js`, `settings.js`, then the `dynaform/` UI components. `$Init()` then calls `Load.call(jQuery)`, which mixes `Basic` + `WebAjax` + `Load` (all in `ajax.js`) into jQuery. **After this, `$` is simultaneously the jQuery object, the page controller, and the HTTP/data API** — calls like `$.load(...)`, `$.detect(...)`, `$.auth(...)`, `$.action(...)`, `$.modify(...)` all live on it. Many helpers are also dumped onto `window` (e.g. `id()`, `loadPage()`, `label`, `btn`).

**2. Page loading model (HTM fragments + injected scripts)**
Pages are not separate documents. `loadPage(url, containerId, cb, opts)` AJAX-fetches an `.htm` fragment and injects it into a DOM container; any `<script>` inside is extracted and `eval`'d via `addScript()`. This is why **`VM119.js` and `VM2010.js` exist** — they are DevTools-captured copies of those dynamically-evaluated per-page scripts (Chrome names anonymous eval'd scripts `VM<n>`). They are pretty-printed, not minified, and hold page-specific view logic: `VM119.js` is the **Basic dashboard** (the `basicLisConf` tiles / `basicMenuClick` navigation), `VM2010.js` is a **wireless settings page** (`init()` wiring SSID/channel/band/encryption controls). `saveRegion.js` is a similar captured fragment (the wireless region save handler). Left-nav and menu construction live in `menu.js` (`menuTool_BC`, `menuInit_BRS`).

**3. The UCI data model (`uci.js`) — the contract with the backend**
`uci.js` is the single most important file for understanding requests. It defines descriptor objects (`uciNetwork`, `uciWireless`, `uciFirewall`, `uciDhcpd`, `uciSystem`, `uciHostsInfo`, `uciGuestNet`, `uciAccessCtrl`, `uciAppInfo`, …) that map **friendly JS names → the firmware's UCI config strings** (`fileName`, `secType`, `secName`, `optName`, `optValue`, `dynData`, `actionName`). Page scripts build request payloads by reading these descriptors (e.g. `uciWireless.optName.ssid` → `"ssid"`), so the wire keys always match the backend. When adding or changing a feature, find the relevant `uci*` descriptor first and reuse its keys rather than hardcoding strings.

**4. Request / auth / error conventions (`ajax.js`)**
Requests are authenticated with a session token `stok`: `$.orgURL(path)` prepends `/stok=<session>` to URLs. Responses are JSON; the result is normalized to `{errorno, data, timeout}`, where the error lives under the `ERR_CODE` key and `ENONE` means success. `EUNAUTH` triggers the re-auth flow (`getUnAuthHandle` → `parseAuthRlt` → `auth`/`authUsrPwd` → login page), and auth-status codes like `ESYSRESET` (factory reset → force password set) and `ESYSLOCKED`/`ESYSLOCKEDFOREVER` (lockout → show auth log) branch the login UI in `loginChange`.

> Note: the CRUD verbs page scripts call — `$.action`, `$.modify`, `$.write`, `$.read`/`$.readEx`, `$.toText` — are **not defined in this directory** (they come from firmware-side scripts such as `json.js` that aren't part of this capture). This collection is partial; don't assume a missing symbol is a bug.

## Supporting pieces

- **`verify.js`** — `Checks`, a set of validators mixed onto `window`: `checkIp`, `checkMask`, `checkMac`, `checkSsid`, `checkPskPasswd`, `checkWlanPwd`, `checkMtu`, `checkEmail`, `checkPin`, etc. They return `E*` error-code constants (`ENONE` on success), not booleans — check against `ENONE`.
- **`settings.js`** — timing constants only (`REBOOT_SECONDS`, `RESTORE_SECONDS`, `SYSUPGRADE_SECONDS`, …) used to size progress/wait UI.
- **`macFactory.js`** — `MacBrands` maps MAC OUI prefixes → device vendor, and `MacFactoryArr` maps vendors → sprite icon offsets, used to label/illustrate connected clients.
- **`dynaform/` UI component library** — reusable widgets, each a constructor with `init/render/refresh/destroy`:
  - `DataGrid.js` — paged, editable data table (the workhorse for lists: clients, rules, bindings). Rich options object with typed edit cells (`ip`/`mac`/`mask`/`select`), paging, sorting, toolbar.
  - `PortConfig.js` — visual router-port row, in `display` or interactive picker mode (GE/2.5GE/10GE/SFP).
  - `BandConfig.js` — clickable band on/off (disable/normal/active) tiles.
  - `MultiComboBox.js` — multi-select dropdown with a max-selection cap.
  - `SelectableDiv.js` — parent/child checkbox tree.
  - `class.js` also defines `NiceScroll` (custom scrollbar used by the above) and `DateControl` (weekly 7×24 hour schedule grid for parental-control / timed rules).
- **`jtopo.js`** — standalone HTML5-canvas topology library (`JTopo`, `Stage`/`Scene`/`Node`/`Link`), used to draw the network map.

## Conventions to follow when editing

- Globals: `id(x)` = `document.getElementById`, `el(tag)` = create element, `setStyle`, `emptyNodes`, and `$` = the extended jQuery super-object. UI text comes from the language packs as `label.*`, `btn.*`, `menuStr.*` — never hardcode user-facing strings; add them to the language layer.
- Multi-band radios are addressed as `2g` / `5g1` / `5g4` / `6g` suffixes, gated by capability flags (`gSupport*`, `gAuthSupport*`, `gCipherSupport*`, `gSupportBand`, `gSupport5G1Switch6G`). Mirror the existing suffix/flag pattern when touching wireless code.
- New requests should derive their keys from the matching `uci*` descriptor in `uci.js`; new inputs should be validated with the matching `Checks.*` in `verify.js` and compared against `ENONE`.
