# Implementation Plan: Gestió de Préstecs d'Equipament d'Aula

**Branch**: `001-gestio-prestecs-equipament` | **Date**: 2026-12-11 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `/specs/001-gestio-prestecs-equipament/spec.md`

## Summary

Aplicació web estàtica d'una sola pàgina per gestionar l'inventari
d'equipament d'aula i el seu cicle de préstecs (alta, préstec,
devolució, baixa, consulta/filtratge i historial), per a un únic
responsable d'aula. Arquitectura en dues capes JS sense build:
`js/storage.js` concentra tota la lògica de dades i validació
(pura, sense DOM) i la persistència exclusiva a `localStorage`;
`js/app.js` només manipula el DOM (formularis, taules, filtres)
i crida l'API de `storage.js`. Decisiones de disseny a
`research.md` (D1–D8); model exacte a `data-model.md`; contractes
a `contracts/storage-contract.md` i `contracts/ui-contract.md`;
validació manual a `quickstart.md`.

## Technical Context

**Language/Version**: HTML5 semàntic, CSS3 modern i JavaScript
Vanilla ES2020+ en scripts clàssics (sense mòduls ES, per funcionar
des de `file://` sense servidor; vegeu D1 a `research.md`)

**Primary Dependencies**: Cap. Funcionalitats natives del navegador
(`localStorage`, `Date`, `Intl.DateTimeFormat`, DOM). Prohibides
llibreries, frameworks, CDN, fonts externes i paquets.

**Storage**: `localStorage` del navegador, dues claus versionades
amb JSON — `gestorPrestecs:v1:equips` i
`gestorPrestecs:v1:prestecs` — detallades a `data-model.md`.
Sense backend, bases de dades externes ni xarxa.

**Testing**: Proves manuals amb navegador, seguint la bateria
T01–T11 de `quickstart.md` (inclou inspecció de `localStorage`
amb les eines de desenvolupament, casos negatius de les tres
regles crítiques, navegació per teclat i amplades mòbil/escriptori).
Sense framework de tests automatitzats, per la prohibició
constitucional de dependències externes.

**Target Platform**: Navegadors moderns d'escriptori i mòbil
(Chrome, Edge, Firefox, Safari recents); execució directa obrint
`index.html`, també sense connexió.

**Project Type**: Aplicació web estàtica d'una sola pàgina
(frontend pur, sense servidor ni build).

**Performance Goals**: Operacions locals i filtratge percebuts
com a instantanis per a l'escala d'aula; consulta completa de
l'estat de l'inventari en menys de 30 segons per a l'usuari amb
fins a 200 equips (SC-005 de l'especificació).

**Constraints**: Els cinc principis innegociables de la
constitució v1.0.0 (stack natiu, persistència 100 % a
`localStorage`, separació HTML/CSS/JS amb validació i lògica
pura sense DOM, UX accessible/responsiva amb validació prèvia a
qualsevol desament, zero dependències de tercers); execució sense
build ni servidor; mòbil i escriptori sense pèrdua funcional.

**Scale/Scope**: Un sol usuari operatiu (responsable d'aula);
inventari habitual d'aula (fins a ~200 equips) amb historial de
préstecs creixent; quatre fitxers en execució i una pàgina amb
tres formularis i dues taules.

Tots els punts oberts del context inicial queden resolts a
`research.md` (organització d'scripts, claus, estat derivat, format
de dates, identificadors, ubicació de la validació, presentació i
càrrega defensiva): no resta cap incògnita pendent de disseny.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### Pre-design (Phase 0 gate)

| Principi | Veredicte | Com s'ha decomplir |
|---|---|---|
| I. Stack Tecnològic Estricte | PASS | Només HTML5 semàntic a `index.html`, CSS3 a `css/styles.css` i JS Vanilla ES2020+ a `js/storage.js`/`js/app.js`; cap framework ni eina externa |
| II. Persistència 100 % al Navegador | PASS | Únic emmagatzematge: les dues claus `gestorPrestecs:v1:*` de `localStorage`; cap backend, API ni sincronització |
| III. Qualitat i Claredat del Codi | PASS | `storage.js` = dades/validació pures sense DOM; `app.js` = DOM; noms descriptius en català a tot el contracte (`afegirEquip`, `dataHoraSortida`, `gestorPrestecs:v1:equips`…) |
| IV. Experiència d'Usuari Accessible i Validada | PASS | Validació completa a `storage.js` abans de qualsevol `desaDades`; errors per camp amb `aria-describedby`; disseny responsiu mòbil/escriptori al contracte d'UI |
| V. Restricció d'Abast: Sense Llibreries de Tercers | PASS | Zero dependències: ni paquets, ni CDN, ni fonts/scripts externs |
| Restriccions addicionals | PASS | Execució obrint `index.html` sense build; cap recurs remot; format JSON estable i documentat a `data-model.md` |

Cap violació a justificar: el disseny no necessita excepcions.

### Post-design (re-check after Phase 1)

S'ha reavaluat el Constitution Check després de `research.md`,
`data-model.md` i els dos contractes, amb el mateix resultat:
**tots els gates PASS**. Evidències concretes:

- La decisió D1 (scripts clàssics + espai de noms
  `window.GestorPrestecs`) preserva l'execució des de `file://`
  sense build ni mòduls (principis I i restricció addicional).
- L'estat derivat (D3) fa que préstec, devolució i baixa siguin
  operacions sobre una sola col·lecció: FR-017 (no aplicar mai a
  mitges) es compleix per construcció (principi II).
- Les funcions pures de validació i negoci (D6) retornen errors
  per camp i només muten amb tot correcte; `app.js` només desa
  després d'un resultat correcte (principis III i IV).
- El contracte d'UI fixa etiquetes, `aria-describedby`,
  `aria-live`, focus visible i mogut al primer error, taules amb
  `caption`/`scope` i comportament responsive (principi IV).
- El Technical Context declara «Primary Dependencies: Cap» i el
  contracte CSS prohibeix fonts/recursos externs (principi V).

## Project Structure

### Documentation (this feature)

```text
specs/001-gestio-prestecs-equipament/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/
│   ├── storage-contract.md # API de js/storage.js (dades i validació)
│   └── ui-contract.md      # Seccions, formularis, taules i CSS (index/app)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

```text
gestor-prestecs-aula/
├── index.html           # Estructura semàntica: capçalera, formularis, filtres, taules
├── css/
│   └── styles.css       # Presentació completa (variables, targetes, taules, responsive)
└── js/
    ├── storage.js       # Dades + validació pures; únic accés a localStorage (D1/D6)
    └── app.js           # DOM: esdeveniments, renderització, filtres, missatges
```

**Structure Decision**: Pàgina estàtica única a l'arrel del
repositori, amb els quatre fitxers exactes acordats:
`index.html` només conté estructura i contingut (els errors i les
files els omple `app.js`), `css/styles.css` concentre tota la
presentació, `js/storage.js` (carregat primer) exposa
`window.GestorPrestecs` amb dades i validació sense DOM, i
`js/app.js` orquestra la interacció cridant aquesta API i
persistint només després de validacions correctes. Els documents
de disseny viuen separats, a `specs/001-gestio-prestecs-equipament/`,
i no formen part de l'execució.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

Cap violació de la constitució: tots els gates (pre-design i
post-design) són PASS sense excepcions, per la qual cosa no hi ha
res a justificar en aquesta taula.
