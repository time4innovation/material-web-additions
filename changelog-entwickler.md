# Changelog für Entwickler

## [1.9.0] - 2026-12-18 10.57 Uhr (TKT-t4i-global-utilities-mui-components-006)

### Technische Hinweise

- Version 1.9.0.
- Paginierung -> neuer benannter Slot `pagination-leading` in `renderPagination` vor `.mdc-data-table__pagination-rows-per-page`; Inhalt als direktes Kind von `md-data-table` mit `slot="pagination-leading"`. Genutzt von `t4i-global-utilities-mui-components` für „Gehe zu Seite“.
- Fußzeile -> `md-data-table-footer` hat weiter die feste Höhe `--_footer-container-height` (52 px) und wächst bei umgebrochener Paginierung nicht mit; der Bezieher korrigiert das per Stylesheet in der Shadow-Root.

### Rollout

1. Nach Merge nach `main` in jedem Bezieher den vollen Commit-Hash unter `allowBuilds` (`pnpm-workspace.yaml`) setzen und `pnpm update @maicol07/material-web-additions` ausführen.
