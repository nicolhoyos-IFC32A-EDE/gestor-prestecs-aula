# Tasks: Gestió de Préstecs d'Equipament d'Aula

**Input**: Design documents from `/specs/001-gestio-prestecs-equipament/`

**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/, quickstart.md

**Tests**: No automated test framework (constitution prohibits external dependencies). Validation is manual, through the T01–T11 battery of `quickstart.md`, grouped in Fase 4 as requested.

**Organization**: Tasks follow the four incremental phases requested for this feature, mapped onto the template structure: Fase 1 = Setup (HTML/CSS base), Fase 2 = Foundational (the `storage.js` data layer blocks every user story), Fase 3 = user stories US1/US2/US3/US5 implemented in `js/app.js` with `[USn]` labels, Fase 4 = US4 (filters) plus the Polish/validation phase. Each story keeps its goal and independent test so it can be verified at its checkpoint.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Single static page at repository root**, per `plan.md`: `index.html`, `css/styles.css`, `js/storage.js`, `js/app.js`
- Design documents live in `specs/001-gestio-prestecs-equipament/` and are references, not runtime files

---

## Fase 1: Estructura HTML i estils base (index.html i css/styles.css)

**Purpose**: Pàgina buida però completa i presentable, amb tots els `id` i classes del contracte d'UI ja fixats, abans d'escriure cap lògica.

- [ ] T001 Create the `css/` and `js/` directories at the repository root for `css/styles.css` and `js/storage.js` / `js/app.js`
- [ ] T002 [P] Create semantic skeleton in `index.html`: `header`, `main`, `footer`, `missatge-estat` amb `aria-live="polite"`, seccions de formularis/inventari/historial del `contracts/ui-contract.md`, enllaç a `css/styles.css` i càrrega de `js/storage.js` abans que `js/app.js` al final del `body`; sense estils ni gestors en línia ni recursos externs
- [ ] T003 [P] Create base styles in `css/styles.css`: custom properties, layout, targetes de secció, focus visible i graella responsive; classes segons `contracts/ui-contract.md`
- [ ] T004 Complete every form in `index.html` with final ids and error elements: alta (`equip-codi`, `equip-nom`, `equip-categoria` amb `datalist` de suggeriments), préstec contextual, devolució contextual i filtres (`filtre-cerca`, `filtre-estat`, `filtre-categoria`), cada camp amb `label` i `<p class="error">` vinculat amb `aria-describedby`
- [ ] T005 Complete component styles in `css/styles.css` for forms, tables with horizontal scroll container, `.estat-disponible`/`.estat-prestat` badges (text, no només color), `.error` i breakpoint mòbil (~720px) without losing functionality

**Checkpoint**: Obrir `index.html` mostra capçalera, formularis, filtres i taules buides amb l'estil aplicat, en mòbil i escriptori, encara sense lògica.

---

## Fase 2: Capa de persistència localStorage i regles de negoci (js/storage.js)

**Purpose**: Tota la lògica de dades i validació, pura i sense DOM, que bloqueja totes les històries. Cap altra tasca de codi comença fins a acabar-la.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T006 Create `js/storage.js` shell: IIFE exposing `window.GestorPrestecs`, exported `CLAUS_LOCALSTORAGE` with keys `gestorPrestecs:v1:equips` and `gestorPrestecs:v1:prestecs` (data-model.md, Equip and Prestec collections), plus internal helpers `netejaText` and `normalitzaCodi` per `contracts/storage-contract.md`
- [ ] T007 Implement `carregaDades()` and `desaDades(dades)` in `js/storage.js`: read both keys, defensive parsing (absent/corrupt/non-array ⇒ empty array), and `JSON.stringify` writes that may throw on quota/unavailable storage for the caller to show
- [ ] T008 Implement `validaEquip(equipNou, equipsExistents)` in `js/storage.js` returning per-field errors for `Equip.codi`, `Equip.nom` and `Equip.categoria` (data-model.md: Equip.codi, Equip.nom, Equip.categoria), including normalized-code uniqueness
- [ ] T009 Implement `afegirEquip(dades, equipNou)` in `js/storage.js`: validate first and mutate `dades.equips` only when correct, storing trimmed `Equip.codi`, `Equip.nom` and `Equip.categoria` (data-model.md: Equip.codi, Equip.nom, Equip.categoria)
- [ ] T010 Implement `obtenirPrestecActiu(dades, equipCodi)`, `obtenirEstatEquip(dades, equipCodi)` and `validaPrestec(prestecNou, equip, prestecsExistents)` in `js/storage.js`, covering nonexistent equip, equip already lent and required loan fields (data-model.md: Prestec.equipCodi, Prestec.alumneNom, Prestec.alumneGrup, Prestec.dataHoraSortida; derived Equip.estat and Equip.prestecActiu)
- [ ] T011 Implement `registrarPrestec(dades, prestecNou)` in `js/storage.js`: validate, then append the loan with the next sequential id, snapshots and ISO-normalized output date (data-model.md: Prestec.id, Prestec.equipCodi, Prestec.equipNom, Prestec.alumneNom, Prestec.alumneGrup, Prestec.dataHoraSortida, Prestec.dataHoraDevolucio), mutating nothing when invalid
- [ ] T012 Implement `validaDevolucio(dataHoraDevolucio, prestec)` and `retornarPrestec(dades, prestecId, dataHoraDevolucio)` in `js/storage.js` (data-model.md: Prestec.id, Prestec.dataHoraDevolucio, Prestec.dataHoraSortida): reject missing/invalid/earlier-than-loan returns and already-returned loans, close the loan only when valid
- [ ] T013 Implement `eliminarEquip(dades, equipCodi)` in `js/storage.js` (data-model.md: Equip.codi, Prestec.equipCodi, Prestec.equipNom): reject equipments with an active loan untouched, otherwise remove only the equip and preserve its returned loans with their snapshot
- [ ] T014 Implement `filtrarEquips(dades, filtres)`, `obtenirHistorialPrestecs(dades)` and `obtenirCategories(dades)` in `js/storage.js` (data-model.md: Equip.estat, Equip.prestecActiu, Equip.categoria, Equip.codi, Equip.nom; Prestec.alumneNom, Prestec.dataHoraDevolucio, Prestec.dataHoraSortida): combined filters/search, returned-history ordering newest first, distinct sorted categories

**Checkpoint**: Foundation ready — `storage.js` es pot exercir des de la consola del navegador seguint `contracts/storage-contract.md` (alta, préstec i rebuig de doble préstec, com a T05 de `quickstart.md`) amb persistència després de recarregar.

---

## Fase 3: Connexió amb el DOM, formularis i renderitzat (js/app.js)

**Purpose**: La interfície completa de les històries centrals US1, US2, US3 i US5, en aquest ordre dins el mateix fitxer.

### User Story 1 - Alta i consulta d'inventari (Priority: P1) 🎯 MVP

**Goal**: Donar d'alta equips i veure'ls a l'inventari com a «Disponible», amb persistència.

**Independent Test**: Casos T01–T03 de `quickstart.md` (alta correcta i persistència, codi duplicat, camps buits).

#### Implementation for User Story 1

- [ ] T015 [US1] Implement bootstrap and initial rendering in `js/app.js`: `carregaDades()`, fill category suggestions from `obtenirCategories`, render empty inventory/history tables and register listeners, displaying `Equip.codi`, `Equip.nom`, `Equip.categoria` and derived `Equip.estat` (data-model.md: Equip.codi, Equip.nom, Equip.categoria, Equip.estat)
- [ ] T016 [US1] Wire the alta-equip submit in `js/app.js` to `afegirEquip` + `desaDades` (only on success): paint per-field errors with `aria-invalid`, focus the first invalid field, reset and re-render on success, storing trimmed `Equip.codi`, `Equip.nom` and `Equip.categoria` (data-model.md: Equip.codi, Equip.nom, Equip.categoria)
- [ ] T017 [US1] Render inventory rows in `js/app.js` from storage state with status badges and action buttons carrying `data-equip-codi` («Prestar»/«Eliminar» on available rows, «—» in the alumne column), plus the empty-inventory message in `index.html` (data-model.md: Equip.estat, Equip.prestecActiu)

**Checkpoint**: User Story 1 is fully functional and testable independently (alta + llista + persistència).

### User Story 2 - Préstec d'un equip disponible (Priority: P1)

**Goal**: Prestar un equip disponible a un alumne; l'equip passa a «Prestat» mostrant qui el té.

**Independent Test**: Casos T04–T05 de `quickstart.md` (préstec correcte, defensa de la capa de dades davant un segon préstec).

#### Implementation for User Story 2

- [ ] T018 [US2] Implement the contextual préstec form behaviour in `js/app.js`: clicking «Prestar» shows `formulari-prestec-contenidor` (hiding devolucio), fills readonly `prestec-equip-codi`, prefills `prestec-data-hora-sortida` with the current local datetime (editable input for `data-model.md: Prestec.dataHoraSortida`) and moves focus to the form heading
- [ ] T019 [US2] Wire the préstec submit in `js/app.js` to `registrarPrestec` + `desaDades` (only on success): per-field errors for `Prestec.alumneNom`, `Prestec.alumneGrup` and `Prestec.dataHoraSortida` without persisting, and on success re-render the row as «Prestat» showing alumne/grup with a «Retornar» button (data-model.md: Prestec.alumneNom, Prestec.alumneGrup, Prestec.dataHoraSortida, Prestec.equipCodi)
- [ ] T020 [US2] Implement «Cancel·lar» for the préstec form in `js/app.js`: hide the section, clear its fields and selection, and persist nothing

**Checkpoint**: User Stories 1 AND 2 work independently; an available equip can be lent and shows its holder.

### User Story 3 - Devolució d'un equip prestat (Priority: P1)

**Goal**: Marcar un préstec actiu com a retornat, alliberar l'equip i deixar-lo a l'historial.

**Independent Test**: Casos T06–T07 de `quickstart.md` (devolució correcta i reutilització, devolució anterior a la sortida rebutjada).

#### Implementation for User Story 3

- [ ] T021 [US3] Implement the contextual devolució form behaviour in `js/app.js`: clicking «Retornar» shows `formulari-devolucio-contenidor` (hiding préstec), fills readonly equip and alumne summary, keeps the active `Prestec.id` in app state and prefills `devolucio-data-hora` with the current local datetime (editable input for `data-model.md: Prestec.dataHoraDevolucio`)
- [ ] T022 [US3] Wire the devolució submit in `js/app.js` to `retornarPrestec` + `desaDades` (only on success): reject with the field error and keep equip «Prestat» when `Prestec.dataHoraDevolucio` is invalid or earlier than `Prestec.dataHoraSortida`, otherwise re-render the equip as «Disponible» and append the loan to the historial (data-model.md: Prestec.dataHoraDevolucio, Prestec.dataHoraSortida, Prestec.equipCodi, Prestec.equipNom, Prestec.alumneNom, Prestec.alumneGrup)
- [ ] T023 [US3] Implement «Cancel·lar» for the devolució form in `js/app.js`: hide the section, clear its fields and the stored active-loan selection, and persist nothing

**Checkpoint**: User Stories 1, 2 AND 3 work independently; the full loan cycle alta → préstec → devolució → nou préstec funciona.

### User Story 5 - Baixa d'un equip de l'inventari (Priority: P3)

**Goal**: Eliminar equips sense préstec actiu, amb bloqueig explícit quan n'hi ha un d'actiu i conservació de l'historial.

**Independent Test**: Cas T08 de `quickstart.md` (bloqueig amb préstec actiu, baixa correcta conservant l'historial, rebuig de codi reutilitzable).

#### Implementation for User Story 5

- [ ] T024 [US5] Wire the «Eliminar» buttons in `js/app.js` to `eliminarEquip` + `desaDades` (only on success): show the active-loan rejection in `missatge-estat` changing nothing, and on success remove the row, re-render inventory/history and announce it (data-model.md: Equip.codi, Prestec.equipCodi, Prestec.equipNom)

**Checkpoint**: All Fase 3 stories are independently functional; remaining work is Fase 4.

---

## Fase 4: Validacions d'interfície, filtres i dades inicials de prova

**Purpose**: Consulta filtrada (US4), validació d'UI completa, navegador i responsive, dataset de prova i tancament de compliment. Inclou la fase Polish & Cross-Cutting Concerns de la plantilla.

### User Story 4 - Consulta i filtratge (Priority: P2)

**Goal**: Veure disponibles/prestats (amb qui els té) d'un cop d'ull, filtrar i cercar, i consultar l'historial ordenat.

**Independent Test**: Casos T09–T10 de `quickstart.md` (cadascun dels filtres, cerca sense resultats, historial del més recent al més antic).

#### Implementation for User Story 4

- [ ] T025 [US4] Wire the filters in `js/app.js` (`filtre-cerca`, `filtre-estat`, `filtre-categoria` and the clear button) to `filtrarEquips`, re-rendering only the inventory table and preserving control values, filtering by `Equip.estat` and `Equip.categoria` and searching `Equip.codi`, `Equip.nom` and the holder's `Prestec.alumneNom` (data-model.md: Equip.estat, Equip.categoria, Equip.codi, Equip.nom, Prestec.alumneNom — via Equip.prestecActiu)
- [ ] T026 [US4] Render empty/no-result states in `js/app.js` and `index.html`: explicit «sense resultats» inventory message for `filtrarEquips` output and the history-empty message, with `obtenirHistorialPrestecs` rows showing `Prestec.equipCodi`, `Prestec.equipNom`, `Prestec.alumneNom`, `Prestec.alumneGrup`, `Prestec.dataHoraSortida` and `Prestec.dataHoraDevolucio` newest first (data-model.md: Prestec.equipCodi, Prestec.equipNom, Prestec.alumneNom, Prestec.alumneGrup, Prestec.dataHoraSortida, Prestec.dataHoraDevolucio)

**Checkpoint**: User Story 4 funciona sobre les anteriors; l'aplicació és completa funcionalment.

### Polish & Cross-Cutting Concerns

- [ ] T027 Harden UI validation feedback in `js/app.js`, `index.html` and `css/styles.css`: toggle `aria-invalid` and per-field error text on every submit path (alta, préstec, devolució), keep the `missatge-estat` `aria-live` announcements for successes and general rejections, and move focus to the first invalid field
- [ ] T028 Execute manual cases T01–T03 of `quickstart.md` in `index.html` (alta, persistència després de recarregar, codi duplicat amb variació de majúscules/espais, camps buits) and fix any defects found in `js/app.js` or `js/storage.js`
- [ ] T029 Execute manual cases T04–T08 of `quickstart.md` in `index.html` (préstec, defensa al segon préstec per consola segons `contracts/storage-contract.md`, devolució vàlida i incoherent, baixa bloquejada i correcta) and fix any defects found in `js/app.js` or `js/storage.js`
- [ ] T030 Execute manual case T11 of `quickstart.md` in `index.html` and `css/styles.css` (keyboard-only flow, visible focus, error announcement, ~390px mobile width with horizontal table scroll, full desktop layout) and fix any accessibility/responsive defects in `js/app.js`, `index.html` or `css/styles.css`
- [ ] T031 Load the initial manual test dataset through the UI in `index.html` (e.g. `PORT-01`/`HDMI-03` of `data-model.md`, one loan returned and one active) and verify both `localStorage` keys with DevTools; no seed data hardcoded in `js/storage.js` or `js/app.js`
- [ ] T032 Final compliance pass over `index.html`, `css/styles.css`, `js/storage.js` and `js/app.js`: no external resources, inline handlers or third-party code, no debug logging, layer separation intact, then run the full T01–T11 battery of `quickstart.md` end to end

---

## Dependencies & Execution Order

### Phase Dependencies

- **Fase 1 (Setup)**: No dependencies — T002 and T003 can start in parallel per the UI contract.
- **Fase 2 (Foundational)**: Depends on the Fase 1 contracts (ids/classes already defined in `contracts/ui-contract.md`); **blocks all user stories**. The `storage.js` API is testable from the console before any DOM work.
- **Fase 3 (User Stories)**: Depends on Fase 1 + Fase 2. Within a single `js/app.js` file the stories are implemented sequentially (US1 → US2 → US3 → US5), each reaching its own checkpoint independently.
- **Fase 4 (US4 + Polish)**: Depends on Fase 3 (filters need rendered rows, holders and history). Validation/polish tasks depend on the features they verify.

### User Story Dependencies

- **User Story 1 (P1)**: After Foundational — no dependencies on other stories. MVP.
- **User Story 2 (P1)**: Builds on US1 inventory rendering (the «Prestar» action lives on its rows); independently testable with T04–T05.
- **User Story 3 (P1)**: Builds on US2 active loans; independently testable with T06–T07.
- **User Story 5 (P3)**: Implemented in Fase 3 after US3 by the user's phase order; it only needs US1 rows and the Fase 2 `eliminarEquip`, and is testable with T08.
- **User Story 4 (P2)**: Delivered in Fase 4 by the user's phase order; needs US1 rows, US2 holders (alumne search) and US3 history, and is testable with T09–T10.

### Within Each User Story

- Storage-layer rules (Fase 2) before DOM wiring (Fase 3/4)
- Rendering before contextual forms that depend on rows/buttons
- Core submit flows before cancel/empty-state polish within the story
- Story checkpoint validated before moving to the next story

### Parallel Opportunities

- T002 and T003 (different files: `index.html` skeleton and `css/styles.css` base) can run in parallel.
- No other task is marked [P]: Fase 2 and Fase 3 each concentrate on a single file (`js/storage.js`, then `js/app.js`), so parallel edits would conflict; stories are sequential increments in one file, as noted above.
- Manual validation cases in Fase 4 share browser state and run sequentially per `quickstart.md`.

---

## Parallel Example: Fase 1 launch

```bash
# Launch the two independent files of Fase 1 together:
Task: "Create semantic skeleton in index.html (T002)"
Task: "Create base styles in css/styles.css (T003)"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Fase 1 (HTML/CSS base)
2. Complete Fase 2 (Foundational storage layer — CRITICAL, blocks all stories)
3. Complete Fase 3, User Story 1 (alta + inventari renderitzat)
4. **STOP and VALIDATE**: run T01–T03 of `quickstart.md`
5. Demo: equipment can be registered, listed and survives reload

### Incremental Delivery

1. Complete Fase 1 + Fase 2 → Foundation ready (storage testable from console)
2. Add US1 → Test independently → MVP
3. Add US2 → Test independently (T04–T05)
4. Add US3 → Test independently (T06–T07) — full loan cycle complete
5. Add US5 → Test independently (T08)
6. Add Fase 4 (US4 filters/history polish, T09–T11, test dataset, final compliance) → Test T09–T11
7. Each increment adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers the only safe parallelism is Fase 1 (T002 + T003, different files). From Fase 2 on, work is single-file (`js/storage.js`, then `js/app.js`): one developer takes the sequence T001→T032, while a second person can prepare/execute the `quickstart.md` validation battery for each checkpoint and review constitution compliance (no external resources, layer separation).

---

## Notes

- [P] tasks = different files, no dependencies (only T002/T003 qualify)
- [Story] label maps task to specific user story for traceability; Fase 1/Fase 2 are setup/foundational and Fase 4 polish tasks carry no label, per the template format
- Every constrained field of `data-model.md` is cited as `data-model.md: Entity.field` in at least one implementing task (Equip.codi/nom/categoria/estat/prestecActiu; Prestec.id/equipCodi/equipNom/alumneNom/alumneGrup/dataHoraSortida/dataHoraDevolucio)
- Each user story should be independently completable and testable at its checkpoint
- Commit after each task or logical group; stop at any checkpoint to validate
- Avoid: vague tasks, same-file parallel edits, cross-story dependencies that break checkpoint independence
