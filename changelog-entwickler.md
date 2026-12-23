# Changelog für Entwickler

## [1.9.2] - 2026-12-23 06.44 Uhr (TKT-ecosoil-cms-016)

### Technische Hinweise

- Version 1.9.2.
- Ladebalken -> `.mdc-data-table__progress-indicator` steht jetzt in `.mdc-data-table__table` (mit `position: relative`) statt in `.mdc-data-table`; er ist so breit wie alle Spalten und scrollt mit, wenn die Tabelle breiter als ihr Container ist. Die Höhe rechnet `showProgressIndicator()` aus der Tabelle (`tableInnerElement`) ohne Kopf.

### Rollout

1. Nach Merge nach `main` in jedem Bezieher (`t4i-global-utilities-mui-components`, `ecosoil-cms`) den vollen Commit-Hash unter `allowBuilds` (`pnpm-workspace.yaml`) setzen und `pnpm update @maicol07/material-web-additions` ausführen.

## [1.9.1] - 2026-12-23 06.27 Uhr (TKT-ecosoil-cms-016)

### Technische Hinweise

- Version 1.9.1.
- Ladebalken -> `md-data-table` legt die MDC-Foundation nie an (erbt von `LitElement`), `updated()` rief deshalb `mdcFoundation?.showProgress()` ins Leere: `in-progress` blendete den Balken nie ein. Neu `showProgressIndicator()` und `hideProgressIndicator()`: setzen `top` und `height` von `.mdc-data-table__progress-indicator` (unter dem Kopf, über den Zeilen) und schalten `mdc-data-table--in-progress` an `.mdc-data-table` direkt.

### Rollout

1. Nach Merge nach `main` in jedem Bezieher (`t4i-global-utilities-mui-components`, `ecosoil-cms`) den vollen Commit-Hash unter `allowBuilds` (`pnpm-workspace.yaml`) setzen und `pnpm update @maicol07/material-web-additions` ausführen.

## [1.9.0] - 2026-12-18 10.57 Uhr (TKT-t4i-global-utilities-mui-components-006)

### Technische Hinweise

- Version 1.9.0.
- Paginierung -> neuer benannter Slot `pagination-leading` in `renderPagination` vor `.mdc-data-table__pagination-rows-per-page`; Inhalt als direktes Kind von `md-data-table` mit `slot="pagination-leading"`. Genutzt von `t4i-global-utilities-mui-components` für „Gehe zu Seite“.
- Fußzeile -> `md-data-table-footer` hat weiter die feste Höhe `--_footer-container-height` (52 px) und wächst bei umgebrochener Paginierung nicht mit; der Bezieher korrigiert das per Stylesheet in der Shadow-Root.

### Rollout

1. Nach Merge nach `main` in jedem Bezieher den vollen Commit-Hash unter `allowBuilds` (`pnpm-workspace.yaml`) setzen und `pnpm update @maicol07/material-web-additions` ausführen.
