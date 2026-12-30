# worm-vue3-print

**English** | [中文](./README.zh-CN.md)

An open-source monorepo (npm workspaces) providing a **Vue 3 visual print template designer**, a **template expression engine**, and an **isomorphic rendering pipeline**.

Design print templates visually with drag-and-drop, data binding, expression evaluation, and pagination layout. All three targets (browser preview, server-side PDF, and desktop silent printing) share the exact same rendering and pagination logic (logic-isomorphic; pixel-identical output additionally requires matching fonts and Chromium engine versions).
Built with pure Vue 3 + native HTML/CSS/SVG controls with zero UI component library dependencies, so it can be integrated into any Vue 3 project.

> ⚠️ **Experimental Feature Notice**: `packages/print-common` (`@go-wind/print-common`) and `demo-common/` are **experimental**. They expose the designer as a framework-agnostic runtime (native Custom Element) for **multiple frameworks including Vue 3 / Vue 2 / React / jQuery** (and vanilla hosts without any framework). This package has **not completed stability testing** and is published to npm as a **preview release** (dist-tag `next`, version format `1.3.7-beta.N`; install explicitly with `npm i @go-wind/print-common@next`). It is not recommended for production; for Vue 3 projects, please use the mature `@go-wind/print-canvas`.

## 🔗 Live Preview

GitHub Pages: **https://worm-longliu.github.io/worm-vue3-print/**

> Static deployment: supports template editing, browser preview, and browser printing only. Server-side PDF rendering and desktop client silent printing are unavailable.

## 🖼 Designer Preview

![Visual print template designer screenshot](docs/images/designer.png)

## 📖 Documentation

**English**: [Overview](docs/en/Overview.md) ｜ [Changelog](docs/en/CHANGELOG.en.md) *(AI-generated from the Chinese docs; the Chinese version is authoritative)*

**[Chinese Docs Home · Overview](docs/中文/文档总览.md)** ｜ [Quick Start](docs/中文/指南/快速开始.md) ｜ [API Reference](docs/中文/接口/API文档.md) ｜ [Examples](docs/中文/示例/示例文档.md)

Guides (in Chinese):

- [Usage Guide (Core Concepts & Output Selection)](docs/中文/指南/使用指南.md)
- [Template Designer (`PrintDesigner` Integration)](docs/中文/指南/模板设计器.md)
- [Expression Engine (Data Binding & Built-in Functions)](docs/中文/指南/表达式引擎.md)
- [Rendering Pipeline (Browser Preview / Server-side PDF)](docs/中文/指南/渲染管线.md)
- [Three-Target Rendering Consistency](docs/中文/指南/三端渲染一致性方案.md)
- [Silent Printing (Desktop Client + Browser SDK)](docs/中文/指南/静默打印.md)
- [Technical Retrospective (Deviation Causes & Client Selection)](docs/技术复盘.md)
- [CHANGELOG](docs/中文/CHANGELOG.md)

## Repository Structure

```
worm-vue3-print/
├── packages/                  # Publishable npm packages (npm workspaces)
│   ├── print-core/            # @go-wind/print-core   Expression engine + isomorphic rendering pipeline (includes browser silent-print SDK subpath /client)
│   ├── print-canvas/          # @go-wind/print-canvas Vue 3 visual designer canvas
│   ├── print-common/          # @go-wind/print-common Framework-agnostic designer (experimental; use print-canvas in production)
├── clients/
│   └── print-client/          # @go-wind/print-client Electron silent-print desktop client (private, not published to npm)
├── services/
│   └── print-render/          # @go-wind/print-render Server-side PDF rendering microservice (private, not published to npm)
├── demo/                      # Demo app: full Vue 3 designer + preview + silent-print integration
├── demo-common/               # Demo apps (experimental): four standalone host demos (Vue3/Vue2/React/jQuery) under apps/, with index.html navigation
├── docs/                      # Documentation
│   ├── 中文/                  #   Chinese docs (authoritative)
│   ├── en/                    #   English docs (Overview / CHANGELOG, AI-generated)
│   └── superpowers/           #   Design specs and implementation plans
├── skills/                    # opencode integration skill (worm-vue3-print-integration)
├── scripts/                   # Repo scripts (architecture guard, license banner injection)
├── .github/
│   ├── workflows/             # CI / automated release workflows
│   └── release/               # Release config
├── .opencode/                 # Local opencode config and plugins
├── package.json               # Root npm workspaces manifest
├── AGENTS.md                  # AI agent instructions for this repository
├── CONTRIBUTING.md            # Release and contribution guide
├── SECURITY.md                # Security vulnerability reporting
├── LICENSE                    # MIT
└── README.md
```

Directory overview:

| Directory / File | Description |
|---|---|
| `packages/print-core` | Core package (`@go-wind/print-core`): expression engine (`lexer` / `parser` / `evaluator`), `template-parser`, data binding / pagination / HTML generation (`render`), designer kernel and browser adapters (`designer` / `browser`, including continuous-paper probing and `browserCodeRenderer`), and the browser silent-print SDK at subpath `/client` (transport / protocol & error codes / print facade). Pure TypeScript, zero Vue or host dependencies. |
| `packages/print-canvas` | Designer canvas (`@go-wind/print-canvas`): Vue 3 components (`components`), composables (`composables`), built-in help content (`help-content`), and native control styles (`styles`). Exports `PrintDesigner` and `PrintHtmlPreview`. |
| `packages/print-common` | ⚠️ **Experimental**: Framework-agnostic designer (`@go-wind/print-common`) exposed as a native Custom Element `<print-designer>` for Vue 3 / Vue 2 / React / jQuery / Angular or vanilla hosts without bundling Vue. Styles and icons are derived from the canvas build via `scripts/gen-styles.mjs` and `scripts/gen-icons.mjs`. Also outputs standalone browser bundles `dist/common.js` (UMD, `window.WormPrintCommon`) and `dist/common.css`. See `PARITY.md` inside the package and host demos in `demo-common/apps/`. |
| `clients/print-client` | Silent-print desktop client (Electron, private): main-process WebSocket server, print engine, printer service, config & job history (`src/main`), Vue 3 config window (`src/renderer`), hidden render worker (`src/worker`), sandboxed IPC bridge (`src/preload`), and IPC channel contracts (`src/shared`), plus `electron-builder` packaging config and smoke-test scripts (`scripts/`). |
| `services/print-render` | Server-side rendering microservice (private): Playwright-based PDF rendering (`driver-playwright` / `pdf-render` / `browser-pool` / `server`), linked to `core` via workspace so it shares the exact same pipeline as browser preview and desktop client. |
| `demo` | Vue 3 demo: designer integration (`App.vue`), silent-print integration, render client wrapper (`render-client.ts`), business fields (`business.ts`), and sample template JSON (`template-purchase-receipt.json`), port 9303. |
| `demo-common` | ⚠️ **Experimental demos** for `print-common`: four independent host apps (`apps/vue3` on 9331, `apps/vue2` on 9332, `apps/react` on 9335 via npm; `apps/jquery` on 9334 via direct JS/CSS `<script>` + `<link>`). Each has its own `package.json`, lockfile, and `node_modules` with no shared wrapper. Styles are synced verbatim from `demo/` via `scripts/sync-demo-styles.mjs` (`npm run styles:demo-common`). `index.html` is the navigation landing page, `scripts/dev-all.mjs` / `install-all.mjs` manage all four apps, and `scripts/verify-demo.mjs` runs 32 UI checks. |
| `docs` | Documentation: `中文/` (authoritative Chinese guides, API docs, examples, CHANGELOG), `en/` (AI-generated English Overview and CHANGELOG), and `superpowers/` (specs and plans). |
| `skills` | opencode integration skill `worm-vue3-print-integration` (`SKILL.md` + `references/`). |
| `scripts` | Repo-level Node scripts: `check-print-architecture.mjs` (`npm run lint:print-architecture`) and `inject-license-banner.mjs`. |
| `.github/workflows` | CI (build / test) and automated release workflows. |
| `package.json` | Root workspace manifest with build / test / packaging commands (`npm run pack:client`, etc.). |

## Packages

| Package | Directory | Distribution | Description |
|----|------|------|------|
| `@go-wind/print-core` | `packages/print-core` | npm | Template expression engine & isomorphic rendering pipeline (data binding / HTML generation / pagination, including continuous-paper probing). Pure TypeScript, runs in both browser and Node. Browser silent-print SDK is exported at `@go-wind/print-core/client`. |
| `@go-wind/print-canvas` | `packages/print-canvas` | npm | Vue 3 visual designer canvas (native controls, no Element Plus; exports `PrintDesigner`, `PrintHtmlPreview`). |
| `@go-wind/print-common` | `packages/print-common` | npm preview (`next`) · **Experimental** | ⚠️ Framework-agnostic designer `<print-designer>` (native Custom Element + Shadow DOM). Install explicitly with **`@go-wind/print-common@next`** (version `1.3.7-beta.N`). Not yet fully stability-tested; not recommended for production. Vue 3 projects should use `@go-wind/print-canvas`. |
| `@go-wind/print-render` | `services/print-render` | internal | Playwright (Headless Chromium) server-side PDF rendering microservice, deployed via Docker. Shares the exact same rendering pipeline as browser preview and desktop client. |
| `@go-wind/print-client` | `clients/print-client` | internal | Cross-platform Electron silent-print desktop client (loopback WebSocket + core isomorphic rendering + `webContents.print`). |

> Only `core` and `canvas` are published as stable npm releases (`npm run publish:npm`, triggered by GitHub Actions on git tags). `@go-wind/print-common` is published locally as a preview under dist-tag `next` (`npm run publish:common:beta`, see [CONTRIBUTING.md](CONTRIBUTING.md)). `render` and `print-client` are private workspace packages distributed as a Docker image and desktop installers on [GitHub Releases](https://github.com/worm-longliu/worm-vue3-print/releases).

## Features

- Visual canvas: drag-and-drop, snapping, alignment, guides, rulers, layer panel, multi-select & grouping, undo/redo
- Rich elements: text, long text, data tables, barcodes, QR codes, images, lines, shapes, HTML, page numbers, watermarks
- Data binding: `{field.path}` binding, safe expression evaluation (allowlist-based), formatting functions
- Smart tables: dynamic pagination, repeated headers across pages, row numbers / subtotals / totals, cell merging
- Isomorphic rendering: one rendering engine drives browser preview, server-side PDF, and desktop client output
- Silent printing: cross-platform Electron desktop client + browser SDK over local WebSocket with `webContents.print` — no print dialog, no browser plugins, automatic continuous-paper length calculation
- Built-in business templates: purchase receipt, wholesale sales order, inbound/outbound slip, inventory stocktake sheet
- Precise millimeter (`mm`) layout supporting A4 and custom paper sizes

## Development

```bash
npm install      # Install and link all workspace packages at the repo root
npm run build    # Build all packages
npm test         # Run tests across all packages
```

Common root scripts:

| Command | Description |
|---|---|
| `npm run dev:demo` | Start the Vue 3 demo (Vite, http://localhost:9303) |
| `npm run dev:demo-common:vue3` | Start the Vue 3 host demo (http://localhost:9331); `:vue2` / `:react` / `:jquery` use ports 9332 / 9335 / 9334 |
| `npm run dev:demo-common:all` | Start all four host demos (run `npm run install:demo-common:all` first) |
| `npm run styles:demo-common` | Regenerate `src/styles/demo-ui.css` for all four host demos from `demo/` |
| `npm run dev:render` | Start the PDF rendering microservice (tsx, http://localhost:3001) |
| `npm run dev:client` | Start the Electron desktop client (`electron-vite dev`) |
| `npm run dev:core` | Watch-build `core` (`tsup`) |
| `npm run dev:canvas` | Watch-build `canvas` (`vite build --watch`, without `vue-tsc`) |

> Both `demo` and the Electron client consume the compiled `dist` output of `core` / `canvas` / SDK. Run `npm run build` for full type-checking.

## Installation

```bash
# Core package (expression engine + isomorphic rendering pipeline)
npm install @go-wind/print-core

# Designer canvas (Vue 3 visual designer + preview component)
npm install @go-wind/print-canvas
```

The browser silent-print SDK is bundled with `core` — import it from `@go-wind/print-core/client` (requires the local desktop print client).

> Current `core` / `canvas` version: `1.3.11`.

## Updating

```bash
# Check available updates
npm outdated

# Update to the latest compatible version
npm update @go-wind/print-core @go-wind/print-canvas

# Or install latest directly
npm install @go-wind/print-core@latest @go-wind/print-canvas@latest
```

Other package managers:
- yarn: `yarn upgrade @go-wind/print-core @go-wind/print-canvas`
- pnpm: `pnpm update @go-wind/print-core @go-wind/print-canvas`

## Quick Start

### `@go-wind/print-core` (Expression Engine + Isomorphic Rendering Pipeline)

```ts
import { bindData, paginate, generateHtml } from '@go-wind/print-core'

const bound = bindData(templateJson, printData)      // Data binding
const pages = paginate(bound, measured, options)     // Pagination layout
const html = generateHtml(pages)                     // HTML generation
```

### `@go-wind/print-canvas` (Vue 3 Visual Designer)

The following setup matches `demo/App.vue`:

```ts
import { PrintDesigner, PrintHtmlPreview, createDefaultTemplate } from '@go-wind/print-canvas'
import type { PrintBusinessField, TemplateData } from '@go-wind/print-canvas'
// Designer stylesheet (single public CSS entry point; import once globally)
import '@go-wind/print-canvas/style.css'
```

```vue
<template>
  <PrintDesigner
    ref="designerRef"
    :initial-template="templateData"
    :fields="fields"
    :is-edit="true"
    :show-help="true"
    @preview="onPreview"
    @save="onSave"
  />

  <!-- Business actions such as "Load default layout" are rendered by the host app -->
  <button type="button" @click="onLoadDefaultLayout">Load Default Layout</button>

  <!-- Browser-side preview without saving -->
  <Teleport to="body">
    <PrintHtmlPreview
      v-if="previewVisible"
      ref="htmlPreviewRef"
      :template-json="previewTemplateJson"
      :print-data="printData"
      @rendered="(n) => previewPages = n"
    />
  </Teleport>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const templateData = ref<TemplateData>(/* initial TemplateData */)
const fields = ref<PrintBusinessField[]>(/* business PrintBusinessField[] */)
const designerRef = ref<InstanceType<typeof PrintDesigner> | null>(null)
const previewTemplateJson = ref<Record<string, any> | null>(null)

function onPreview() {
  const json = designerRef.value?.getTemplateJson?.()
  if (!json) return
  previewTemplateJson.value = json
}

function onSave(json: string) {
  // Persist template JSON in the host application
}

function onLoadDefaultLayout() {
  if (!confirm('This will overwrite the current canvas content. Continue?')) return
  templateData.value = createDefaultTemplate()
}
</script>
```

Key props / events / methods:

- `initial-template`: initial `TemplateData`; `fields`: business fields `PrintBusinessField[]`; `is-edit`: edit mode flag.
- `show-help`: toggles the help button and modal (enabled by default; pass `false` to disable).
- `@preview` / `@save`: preview and save events handled by the host app.
- `getTemplateJson()`: call via `ref` to read the current canvas template JSON.
- Loading/resetting templates is host logic: assign a new `TemplateData` object to `initial-template` to reload the canvas (recorded in undo history).
- `PrintHtmlPreview`: isomorphic preview component taking `template-json` and `print-data`, emitting `rendered` with page count, and exposing `ref.print()`.

## Silent Printing (Desktop Client)

Cross-platform (Windows / Linux / macOS) silent printing consists of two parts:

- **Desktop Print Client** (`clients/print-client`, Electron): runs on the workstation, renders templates in a hidden window via `core/browser`, and invokes `webContents.print({ silent: true })` directly — no system print dialog and no browser plugin.
- **Browser SDK** (`@go-wind/print-core/client`): connects to the local client over WebSocket (probing from `127.0.0.1:17521`, incrementing if busy) for port discovery, auto-reconnection, printer enumeration, and silent printing.

### Downloading Client Installers

Installers are **not published to npm or committed to the repo**; download them from GitHub Releases:

> **[GitHub Releases](https://github.com/worm-longliu/worm-vue3-print/releases)** — latest release: `v1.3.11`.

| Installer Direct Link | Platform |
| --- | --- |
| [WormPrintClient-1.3.11-mac-x64.dmg](https://github.com/worm-longliu/worm-vue3-print/releases/download/v1.3.11/WormPrintClient-1.3.11-mac-x64.dmg) | Intel Mac |
| [WormPrintClient-1.3.11-mac-arm64.dmg](https://github.com/worm-longliu/worm-vue3-print/releases/download/v1.3.11/WormPrintClient-1.3.11-mac-arm64.dmg) | Apple Silicon Mac |
| [WormPrintClient-1.3.11-win-x64.exe](https://github.com/worm-longliu/worm-vue3-print/releases/download/v1.3.11/WormPrintClient-1.3.11-win-x64.exe) | Windows 10 / 11 x64 (NSIS installer) |
| [WormPrintClient-1.3.11-linux-amd64.deb](https://github.com/worm-longliu/worm-vue3-print/releases/download/v1.3.11/WormPrintClient-1.3.11-linux-amd64.deb) | Debian / Ubuntu x64 (`sudo apt install ./<file>`) |
| [WormPrintClient-1.3.11-linux-x86_64.rpm](https://github.com/worm-longliu/worm-vue3-print/releases/download/v1.3.11/WormPrintClient-1.3.11-linux-x86_64.rpm) | Fedora / RHEL / openSUSE x64 (`sudo rpm -i <file>`) |
| [WormPrintClient-1.3.11-linux-x86_64.AppImage](https://github.com/worm-longliu/worm-vue3-print/releases/download/v1.3.11/WormPrintClient-1.3.11-linux-x86_64.AppImage) | Any x64 distro, portable single file (requires `libfuse2`) |
| [SHA256SUMS.txt](https://github.com/worm-longliu/worm-vue3-print/releases/download/v1.3.11/SHA256SUMS.txt) | SHA-256 checksums for the installers above |

Verify checksums in the download directory (use `sha256sum -c` on Linux):

```bash
shasum -a 256 -c SHA256SUMS.txt
```

- **Installers are unsigned / un-notarized**: on macOS, run `xattr -dr com.apple.quarantine /Applications/WormPrintClient.app` or allow in System Settings → Privacy & Security; on Windows, click "More info" → "Run anyway" in SmartScreen.
- **Linux packages** are cross-built in an x64 Docker container and have not been verified on physical Linux hardware (printing requires CUPS). The `chrome-sandbox` binary in `.deb`/`.rpm` is non-setuid (`0755`); enable unprivileged user namespaces or pass `--no-sandbox` if needed. On fuse3-only distros (e.g. Ubuntu 24.04), install `libfuse2` before running the AppImage or use `--appimage-extract-and-run`.
- Ignore `*.zip` and `*.blockmap` files in the release assets (intermediate artifacts for auto-update, which is not enabled).

### Building the Client from Source

```bash
# Build and package installers at the repo root (macOS can also cross-package Windows)
npm run pack:client

# Linux installers (deb / rpm / AppImage), cross-built inside Docker
npm run pack:client:linux

# Unpacked portable directory for the current OS
npm run pack:client:dir
```

### Host Integration (Browser SDK)

```ts
import { PrintClient, WormPrintError } from '@go-wind/print-core/client'

const client = new PrintClient()
client.onStatusChange((s) => console.log('Client status:', s)) // 'disconnected' | 'connecting' | 'connected'

await client.connect()                        // Probes ports and performs handshake; throws CLIENT_NOT_RUNNING if offline
const printers = await client.listPrinters()  // Lists local printers

// Continuous-paper (CONTINUOUS) templates derive height automatically; lengths are in micrometers (1mm = 1000μm)
const { jobId } = await client.print(templateJson, printData, {
  printerName: printers[0]?.name,
  copies: 1,
})

client.pair(token)                            // One-time pairing token when the client's security switch is enabled
```

- Reconnects automatically with exponential backoff; failures throw `WormPrintError` with codes such as `PRINTER_NOT_FOUND`, `BUSY`, and `PRINT_FAILED`.
- See the [Silent Printing Guide](docs/中文/指南/静默打印.md) and [`clients/print-client/README.md`](clients/print-client/README.md) for details.

## Rendering Service

The server-side PDF rendering microservice lives in `services/print-render` (private, not published to npm). It uses Playwright to expose `/render/pdf` and shares the `core` rendering pipeline via workspace symlink.

```bash
# Local development (run `npx playwright install chromium` once; macOS can use system Chrome)
npm run dev:render

# Docker build (run from the repo root)
docker build -f services/print-render/Dockerfile -t worm-vue3-print-render .
```

See [`services/print-render/README.md`](services/print-render/README.md) for details.

## Open Source

- License: MIT (see `LICENSE`).
- Clear layering boundary: `core` (pure logic) → `canvas` (designer UI).
- Release and contribution workflow: see `CONTRIBUTING.md`.

## Dependencies & License Compliance (Commercial Use)

This project is licensed under **MIT**. Commercial use, redistribution, closed-source integration, hosted services, and resale require **no authorization fee and no obligation to open-source your own code**. Your only obligation is to retain the copyright notice (`Copyright (c) 2026 worm <liu_long_qqcom@qq.com>`).

### Runtime Dependencies

| Dependency | License | Module | Purpose | Commercial Impact |
| --- | --- | --- | --- | --- |
| `jsbarcode` | MIT | core / canvas | 1D barcode rendering | Unrestricted |
| `qrcode` | MIT | core / canvas | QR code rendering | Unrestricted |
| `dompurify` | MPL-2.0 **or** Apache-2.0 (dual-licensed) | canvas | HTML XSS sanitization | Unrestricted |
| `lucide-vue-next` | ISC | canvas | Toolbar icons | Unrestricted |
| `express` | MIT | render service | HTTP server | Unrestricted |
| `playwright` | Apache-2.0 | render service | Headless Chromium PDF export | Unrestricted |
| `ws` | MIT | desktop client | Local WebSocket silent-print channel | Unrestricted |

### Audit Summary

- **No GPL / AGPL / LGPL / SSPL / CPAL** strong-copyleft dependencies.
- `dompurify` is dual-licensed under MPL-2.0 or Apache-2.0 — this project treats it under **Apache-2.0**.
- Development-only dependencies (Vite, TypeScript, Vitest, `vue-tsc`, Electron build tooling) use MIT / Apache-2.0 / BSD-3-Clause and are not bundled into published packages.
- All 545 packages (including dev dependencies) in the dependency tree were audited for `license` fields.

## Repositories

- Gitee: https://gitee.com/liulong_oschina/worm-vue3-print
- GitHub: https://github.com/worm-longliu/worm-vue3-print

## Sponsors & Social

This project is free and open-source under MIT; sponsorships are purely voluntary and unrelated to licensing or support.

<p align="center">
  <img src="./douyin.png" width="180" alt="Douyin QR Code" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="./docs/images/wpay.png" width="180" alt="WeChat Pay QR Code" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="./docs/images/alipay.jpg" width="180" alt="Alipay QR Code" />
</p>
