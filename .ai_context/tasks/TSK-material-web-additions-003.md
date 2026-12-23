# Task #TSK-material-web-additions-003: Ladebalken der Datentabelle ohne MDC-Foundation einblenden
- **Status:** DONE (2026-12-23, 1.9.1 und 1.9.2 nach `main` gemergt)
- **Parent-Ticket-ID:** TKT-ecosoil-cms-016
- **Parent-Ticket-Titel:** Anpassungsrunde ecosoil-cms
- **Parent-Ticket-Datei:** `.ai_context/tickets/open/TKT-ecosoil-cms-016/TKT-ecosoil-cms-016.md` (Workspace `t4i-workspace`)
- **Parent-Ticket-Ursprungsprojekt:** `ecosoil-cms` (Ember-Projekt und Backend-Projekt)
- **Betroffener Part (Hier liegt der Task):** `material-web-additions` (externes Paket, Fork `time4innovation/material-web-additions`, npm-Name `@maicol07/material-web-additions`)
- **Weitere Tasks desselben Tickets:** TSK-ecosoil-cms-backend-027 -> `ecosoil-cms` (Backend-Projekt); TSK-t4i-global-flex-connector-core-022 -> `t4i-global-flex-connector-core` (Ember-Origin-Addon); TSK-t4i-global-utilities-mui-components-023 -> `t4i-global-utilities-mui-components` (Ember-Origin-Addon); TSK-addon-ecosoil-cms-022 -> `addon-ecosoil-cms` (Ember-Custom-Addon)
- **Übergabe (Zustand, Entscheidungen):** `.ai_context/tickets/open/TKT-ecosoil-cms-016/TKT-ecosoil-cms-016_UEBERGABE.md` (Workspace `t4i-workspace`)

## Kontext
- **Betroffene Pfade und Abhängigkeiten:** `data-table/internal/data-table.ts` (`updated`). Das Element legt `mdcFoundation` nie an (erbt von `LitElement`), `showProgress()` lief deshalb nie; Diagnose im Sicht-Test E1d (Chronik Nr. 15). Bezogen per `github:time4innovation/material-web-additions` (Branch `main`) von `t4i-global-utilities-mui-components` und `ecosoil-cms` (Ember-Projekt); neuer Stand erst nach Push und Merge nach `main` beziehbar (`allowBuilds`-Hash, Learnings 2026-11-18).
- **Stand beim Start (Commit des Parts):** `Commit: 5276374c82aed8674acd297402fd79392435ce1f` | *Datum: 2026-12-23*
- **Branch:** `Branch: TKT-ecosoil-cms-016` | *Ausgangs-Commit: 5276374c82aed8674acd297402fd79392435ce1f (main)* | *angelegt: 2026-12-23*
- **Basis für die Statistik:** `Basis: 5276374c82aed8674acd297402fd79392435ce1f` | *Grund: Stand beim Start, kein Ticket-Code im Part*

## Etappen
- [x] E1d (D27): Ladebalken in `updated()` direkt schalten (Lage unter dem Kopf, Klasse `mdc-data-table--in-progress`), Version 1.9.1, Changelog (gemergt `24f9021`, Balken im Sicht-Test sichtbar)
- [x] E1d (D29): Balken in die Tabelle verschieben, damit er alle Spalten abdeckt, Version 1.9.2

## Geänderte Dateien (Rückverfolgung)
- `.ai_context/tasks/TSK-material-web-additions-003.md` (E1d): dieser Task
- `data-table/internal/data-table.ts` (E1d): `updated()` schaltet den Ladebalken über `showProgressIndicator`/`hideProgressIndicator` statt über die nie angelegte Foundation (D27)
- `package.json` (E1d): 1.9.0 → 1.9.1
- `changelog-entwickler.md` (E1d): Eintrag 1.9.1 mit Rollout
- `.ai_context/learnings.md` (E1d): Eintrag 2026-12-23
- `commit-message.txt` (E1d)
- `data-table/internal/data-table.ts`, `data-table/internal/_data-table.scss` (E1d, D29): Balken in `.mdc-data-table__table`, `tableInnerElement`, `position: relative`; `package.json` 1.9.1 → 1.9.2; Changelog, Erkenntnis ergänzt

## Phase 4: Stand
- E1d gebaut 2026-12-23: `pnpm run build` Exit 0, gebauter Code enthält die Methoden; `git diff` nur die beabsichtigten Zeilen. Sicht-Test erst nach Push und Merge nach `main` und `pnpm update` in den Beziehern möglich. 1.9.1 gemergt und im Sicht-Test sichtbar; Breite reichte nicht über alle Spalten (D29), 1.9.2 gebaut (`pnpm run build` Exit 0), wartet auf Push und Merge.
- E1 abgenommen 2026-12-23 (Sicht-Tests E1a bis E1d bestanden).
