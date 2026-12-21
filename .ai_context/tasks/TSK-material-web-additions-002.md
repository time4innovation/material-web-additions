# Task #TSK-material-web-additions-002: Slot `pagination-leading` vor „Einträge pro Seite“ in `md-data-table`
- **Status:** DONE (2026-12-21)
- **Parent-Ticket-ID:** TKT-t4i-global-utilities-mui-components-006
- **Parent-Ticket-Titel:** Tabellen-Ausbau und Hinweistexte in Dialogen
- **Parent-Ticket-Datei:** `.ai_context/tickets/done/TKT-t4i-global-utilities-mui-components-006/TKT-t4i-global-utilities-mui-components-006.md` (Workspace `t4i-workspace`)
- **Parent-Ticket-Ursprungsprojekt:** `t4i-global-utilities-mui-components` (Ember-Origin-Addon)
- **Betroffener Part (Hier liegt der Task):** `material-web-additions` (externes Paket, Fork `time4innovation/material-web-additions`, npm-Name `@maicol07/material-web-additions`)
- **Weitere Tasks desselben Tickets:** `TSK-t4i-global-utilities-mui-components-016` -> `t4i-global-utilities-mui-components` (Ember-Origin-Addon); weitere folgen in E1b (`t4i-global-flex-connector-core`, `ecosoil-cms`)
- **Übergabe (Zustand, Entscheidungen):** `.ai_context/tickets/done/TKT-t4i-global-utilities-mui-components-006/TKT-t4i-global-utilities-mui-components-006_UEBERGABE.md` (Workspace `t4i-workspace`)

## Kontext
- **Betroffene Pfade und Abhängigkeiten:** `data-table/internal/data-table.ts` (`renderPagination`). Bezogen per `github:time4innovation/material-web-additions` (Branch `main`) von `t4i-global-utilities-mui-components` und `ecosoil-cms`; neuer Stand erst nach Push und Merge nach `main` beziehbar (`allowBuilds`-Hash).
- **Stand beim Start (Commit des Parts):** `Commit: 834b5223723df47d5d2afd0ab7d04acf9fc2dd91` | *Datum: 2026-12-18 09.35*
- **Branch:** `Branch: TKT-t4i-global-utilities-mui-components-006` | *Ausgangs-Commit: 834b522 (main)* | *angelegt: 2026-12-18 09.35*
- **Basis für die Statistik:** `Basis: 834b5223723df47d5d2afd0ab7d04acf9fc2dd91` | *Grund: Stand beim Start, kein Ticket-Code im Part*

## Etappen
- [x] E1b: benannter Slot `pagination-leading` in der Paginierung vor „Einträge pro Seite“ (für das Feld „Gehe zu Seite“ in `t4i-global-utilities-mui-components`, D18); Version 1.9.0; lokaler Build zur Prüfung; Push und Merge nach `main` durch den Entwickler

## Geänderte Dateien
- `.gitignore` (E1b): vexp-Block (`.vexp/*`, `!.vexp/vexp.toml`), Befund der Start-Prüfung.
- `data-table/internal/data-table.ts` (E1b): Slot `pagination-leading` in `renderPagination`.
- `package.json` (E1b): Version 1.8.2 → 1.9.0.
- `CHANGELOG.md` (Ticket-Abschluss, wie in Ticket 002): Abschnitt 1.9.0 mit Link auf den Fork-Commit.
- `commit-message.txt`: laufend.

## Statuszeilen
- 2026-12-18 09.35: Task angelegt, Branch angelegt.
- 2026-12-18 09.51: Slot gebaut (`pnpm run build` Exit 0); vom Entwickler committet und nach `main` gemergt (`a570881`); in `t4i-global-utilities-mui-components` und `ecosoil-cms` bezogen. Offen: Sicht-Test E1b, `CHANGELOG.md` beim Ticket-Abschluss.
