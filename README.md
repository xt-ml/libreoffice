# [LibreOffice WebVM kiosk](https://xt-ml.github.io/libreoffice/)

[![ShadowClaw](https://img.shields.io/badge/Github-xt--ml%2Fshadow--claw-red.svg)](https://github.com/xt-ml/shadow-claw)
[![libreoffice](https://img.shields.io/badge/Github-xt--ml%2Flibreoffice-green.svg)](https://github.com/xt-ml/libreoffice)
[![Ask DeepWiki](https://img.shields.io/badge/DeepWiki-xt--ml%2Flibreoffice-blue.svg)](https://deepwiki.com/xt-ml/libreoffice)

[![libreoffice](pages/resources/assets/screenshots/libreoffice-screenshot.png)](https://xt-ml.github.io/libreoffice/)

LibreOffice runs as a native X11 application in an Alpine Linux virtual machine in the browser, using [ShadowClaw](https://github.com/xt-ml/shadow-claw) and Unkernel. The planned deployment is [xt-ml.github.io/libreoffice](https://xt-ml.github.io/libreoffice/).

## Starting and using the kiosk

The first start downloads and installs LibreOffice and its dependencies; this can take several minutes. The starting screen reports provisioning progress and logs. After the recipe's health-check timeout, **Open ShadowClaw** is available while startup continues.

The kiosk has a frameless X11 canvas. Tap or pull down the top-center handle (or drag it to any screen edge) for keyboard, full screen, and **Open ShadowClaw** controls. From the fallback page, select **Launch LibreOffice** to return to the starting screen or the running window. `?kiosk=0` also opens ShadowClaw.

The VM disk is persistent browser storage under the `libreoffice` namespace, so later starts normally reuse the installed packages. Clearing browser data or resetting the disk removes that storage. Package networking is enabled during provisioning and disabled for guest runtime.

## Sharing and automation

The installable PWA registers a share target for text, URLs, and files on supported platforms. ShadowClaw handles shared content; registration does not automatically open a shared file in LibreOffice.

The initial configuration enables `vm_status`, `x11_list_windows`, `x11_wait_for_window`, `x11_screenshot`, `x11_interact`, `terminal_read`, and `terminal_send` and exposes WebMCP. Existing browser profiles retain their previously configured tools and may need these enabled manually.

### CLI and headless conversion mode

LibreOffice supports `--headless` conversions (`--convert-to`, `--outdir`) and text extraction (`--cat`) in the VM terminal. Pass `-env:UserInstallation=file:///tmp/lo-cli` when the kiosk GUI is already running so the headless process uses a separate profile directory:

```sh
libreoffice -env:UserInstallation=file:///tmp/lo-cli --headless --convert-to pdf --outdir /home/user doc.odt
libreoffice -env:UserInstallation=file:///tmp/lo-cli --headless --cat doc.docx
```

## Configuration and build

- [`shadow-claw.config.json`](shadow-claw.config.json) configures the kiosk, X11 tools, PWA identity, theme, persistent disk, and network policy.
- [`.well-known/recipes/libreoffice.recipe.json`](.well-known/recipes/libreoffice.recipe.json) declares the Alpine packages, entrypoint, and X11 health check.
- [`pages/main/index.html`](pages/main/index.html) is the fallback page and kiosk launch link.
- [`pages/main/MEMORY.md`](pages/main/MEMORY.md) provides concise workspace, tool, and CLI guidance for agents.
- [`pages/main/theme.css`](pages/main/theme.css) and [`pages/resources/`](pages/resources/) contain the theme, PWA assets, and site metadata.

With the ShadowClaw CLI installed, validate the recipe and build for GitHub Pages:

```bash
shadow-claw recipe validate ./.well-known/recipes/libreoffice.recipe.json
shadow-claw build --prod \
  --origin https://xt-ml.github.io/libreoffice/ \
  --base-path /libreoffice/
```

The default build output is `dist/public/`. Before deploying, verify that it includes both `service-worker.js` and `service-worker/share-target.js`; the share target requires the service worker. Deploy that directory to the `/libreoffice/` GitHub Pages site.
