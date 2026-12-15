# AGENTS.md - LibreOffice WebVM kiosk

This project contains a ShadowClaw kiosk configuration and portable Alpine recipe, not ShadowClaw runtime source.

## Important files

- `shadow-claw.config.json`: PWA identity, kiosk controls, X11 tools, theme, storage, and network policy.
- `.well-known/recipes/libreoffice.recipe.json`: Alpine packages, LibreOffice entrypoint, and X11 health check.
- `pages/main/index.html`: fallback page and kiosk launch link.
- `pages/main/MEMORY.md`: minimal agent guidance covering GUI, X11, and `--headless` LibreOffice CLI usage.
- `pages/main/theme.css`: dark kiosk theme.
- `pages/resources/`: manifest, icons, routes, 404 page, and discovery metadata.
- `README.md`: user-facing kiosk, sharing, and build guidance.

## Invariants

- Keep the site URL, manifest ID, scope, and start URL aligned with `https://xt-ml.github.io/libreoffice/`.
- Preserve provisioning-only package networking, disabled guest runtime networking, and the persistent `libreoffice` disk namespace.
- Preserve the fallback page and its ability to return to a starting or running kiosk.
- Keep frameless kiosk controls and the seven configured VM, X11, and terminal tools (`vm_status`, `x11_list_windows`, `x11_wait_for_window`, `x11_screenshot`, `x11_interact`, `terminal_read`, `terminal_send`) available.
- Use `libreoffice -env:UserInstallation=file:///tmp/lo-cli --headless ...` in the terminal for headless conversions/extraction alongside the running GUI, and `x11_*` tools for interactive GUI work.
- Keep the manifest share target aligned with ShadowClaw's handler; do not imply that shared files automatically open in LibreOffice.
- Keep the theme, discovery files, and documentation consistent with the configuration and recipe.

## Validation

```bash
shadow-claw recipe validate ./.well-known/recipes/libreoffice.recipe.json
shadow-claw build --prod \
  --origin https://xt-ml.github.io/libreoffice/ \
  --base-path /libreoffice/
```
