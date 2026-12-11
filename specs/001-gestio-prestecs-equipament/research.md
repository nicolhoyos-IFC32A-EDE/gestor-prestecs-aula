# Research: Gestió de Préstecs d'Equipament d'Aula

Decisions tècniques per resoldre els punts oberts del Technical
Context. Totes són coherents amb la constitució v1.0.0 (HTML5
semàntic, CSS3 i JS Vanilla ES6+ sense llibreries, persistència
100 % a `localStorage`, sense build ni servidor).

## D1. Com organitzar el JavaScript sense build

- **Decision**: Dos scripts clàssics carregats en ordre —
  `js/storage.js` i després `js/app.js` — amb `storage.js`
  exposant un únic espai de noms global `window.GestorPrestecs`
  mitjançant una funció autoexecutable (IIFE). Cada fitxer té una
  única responsabilitat: dades i validació davant DOM.
- **Rationale**: Els scripts clàssics funcionen obrint
  `index.html` directament (`file://`), tal com exigeix la
  constitució, i mantenen la separació estricta de capes sense
  cap pas de build.
- **Alternatives considered**: Mòduls ES
  (`<script type="module">` amb `import`/`export`): rebutjats
  perquè els navegadors bloquegen la càrrega de mòduls locals des
  de `file://` per CORS, cosa que trencaria l'execució sense
  servidor. Bundler/transpilador: rebutjats perquè la constitució
  prohibeix dependències i eines externes.

## D2. Claus i organització a `localStorage`

- **Decision**: Dues claus independents amb versió al nom,
  `gestorPrestecs:v1:equips` i `gestorPrestecs:v1:prestecs`,
  cadascuna amb un array JSON (vegeu `data-model.md`).
- **Rationale**: Cada col·lecció es llegeix i desa per separat, el
  prefix versionat permet migracions futures sense col·lisions, i
  amb l'estat derivat (D3) cada operació només modifica una de les
  dues col·leccions, la qual cosa redueix el risc d'incoherència.
- **Alternatives considered**: Una sola clau amb un objecte
  `{equips, prestecs}`: rebutjada perquè obliga a reescriure-ho tot
  a cada operació i barreja dues col·leccions amb cicles de vida
  diferents. Claus sense versió: rebutjades perquè impedirien
  evolucionar el format de manera segura.

## D3. Estat de l'equip: derivat, no desat

- **Decision**: L'estat («Disponible»/«Prestat») no es desa a
  l'equip; es deriva de l'existència d'un préstec actiu per a
  aquell equip (funció `obtenirEstatEquip`).
- **Rationale**: Hi ha una única font de veritàt (els préstecs), i
  és impossible que l'estat i el préstec actiu contradiguin-se
  (FR-017). Prestar és afegir un préstec; retornar és tancar-lo.
- **Alternatives considered**: Desar un camp `estat` a cada equip
  i actualitzar-lo a cada operació: rebutjat perquè duplica la
  informació i pot quedar incoherent si una escriptura falla a
  mitges (per exemple, quota plena).

## D4. Dates i hores: ISO 8601 en desar, local en mostrar

- **Decision**: Les entrades de formulari són `datetime-local`
  (hora local); `storage.js` valida que siguin dates vàlides i les
  normalitza a cadena ISO 8601 UTC (`toISOString()`) abans de
  desar. La interfície les mostra formatades en català amb
  `Intl.DateTimeFormat('ca-ES', …)`.
- **Rationale**: El format desat és inequívoc, ordenable i
  comparable numèricament; el format mostrat és el familiar per a
  l'usuari. Les comparacions (devolució ≥ sortida) fallen de
  manera segura davant entrades invàlides.
- **Alternatives considered**: Desar la cadena local del
  `datetime-local` tal qual: rebutjada per ambigua respecte a la
  zona horària. Desar marca temporal numèrica: rebutjada perquè
  el JSON resultat seria opac en revisar les dades desades.

## D5. Identificadors de préstec seqüencials

- **Decision**: Cada préstec nou rep un identificador
  `PRESTEC-NNNN` calculat com el màxim sufix numèric existent més
  un (amb zeros a l'esquerra fins a 4 dígits).
- **Rationale**: Els préstecs mai no s'eliminen (els retornats
  passen a l'historial i es conserven), de manera que l'identificador
  és únic i reutilitzable sense col·lisions en el flux normal; a
  més, és llegible i determinista en proves manuals.
- **Alternatives considered**: `crypto.randomUUID()`: vàlid en
  navegadors moderns, però opac i no determinista en proves.
  Comptador desat a part: rebutjat per ser estat addicional a
  sincronitzar amb les dues claus.

## D6. Validació i regles de negoci a `storage.js`, pures i sense DOM

- **Decision**: Les funcions de negoci (`afegirEquip`,
  `registrarPrestec`, `retornarPrestec`, `eliminarEquip`) i de
  validació (`validaEquip`, `validaPrestec`, `validaDevolucio`)
  viuen a `storage.js`, no toquen el DOM, reben l'estat en memòria
  i retornen un resultat `{correcte, errors}`. Només muten
  l'estat si tot és vàlid; `app.js` persisteix amb `desaDades`
  solament en cas d'èxit (vegeu `contracts/storage-contract.md`).
- **Rationale**: Una única validació per a UI i proves (FR-016),
  defensa en profunditat davant crides incorrectes des de la UI, i
  separació estricta exigida pel principi III de la constitució.
- **Alternatives considered**: Validar als gestors d'esdeveniments
  d'`app.js`: rebutjat perquè barreja DOM amb negoci i permetria
  bypassos si la UI canvia. Validar amb atributs HTML
  (`required`, etc.) com a única barrera: rebutjat perquè no
  cobreix regles com ara codis duplicats o devolucions anteriors.

## D7. Presentació: taules semàntiques per a inventari i historial

- **Decision**: L'inventari i l'historial es mostren en taules
  HTML semàntiques dins un contenidor amb desplaçament horitzontal
  en pantalles estretes; els formularis són seccions (`<section>`)
  amb targeta visual. Les accions per fila són botons («Prestar»,
  «Retornar», «Eliminar») seleccionats per codi/identificador.
- **Rationale**: Les taules són escanejables, accessibles amb
  lector de pantalla (`<caption>`, `<th scope>`) i adients per
  comparar molts equips d'un cop d'ull (SC-005); el desplaçament
  horitzontal manté la funcionalitat completa al mòbil.
- **Alternatives considered**: Targetes per equip: rebutjades per
  a l'inventari principal perquè dificulten la comparació ràpida
  de moltes files; es mantenen com a presentació visual només per
  als formularis. Vista única combinada inventari+historial:
  rebutjada perquè l'especificació exigeix l'historial separat
  dels actius (FR-015).

## D8. Càrrega defensiva de `localStorage`

- **Decision**: Si una clau no existeix, `carregaDades` retorna un
  array buit per a aquella col·lecció. Si el JSON és corrupte (no
  es pot interpretar o no és un array), també retorna un array
  buit sense bloquejar l'aplicació; la corrupció només es podria
  produir per edició manual externa de les dades del navegador.
- **Rationale**: L'aplicació ha d'arrencar sempre en un entorn
  d'aula amb un únic operador; un error de càrrega mai no ha de
  deixar la pantalla inutilitzable.
- **Alternatives considered**: Bloquejar l'arrencada davant de
  dades corruptes: rebutjat per desproporcionat per a aquesta
  escala. Reparació automàtica parcial: rebutjada per complexa i
  perquè podria amagar pèrdues en lloc de fer-les visibles en
  proves manuals.
