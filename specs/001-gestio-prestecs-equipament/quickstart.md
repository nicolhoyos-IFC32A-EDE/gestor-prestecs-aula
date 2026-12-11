# Quickstart i proves manuals: Gestió de Préstecs d'Equipament d'Aula

Guia per validar l'aplicació de cap a cap sense eines externes.
El comportament esperat es defineix a `../spec.md` (històries
d'usuari i FR/SC); aquest document només dona els passos per
comprovar-lo. Referències: `data-model.md`,
`contracts/storage-contract.md`, `contracts/ui-contract.md`.

## Prerequisits

- Un navegador modern (Chrome, Edge, Firefox o Safari recents).
- Cap servidor ni instal·lació: n'hi ha prou amb obrir
  `index.html` des del navegador (`file://`).
- Opcional, per a l'inspecció de dades: les eines de desenvolupament
  del navegador (panell «Aplicació» / «Application» →
  `localStorage`).

## Preparació (estat net)

1. Obre `index.html`.
2. Si hi ha dades d'una sessió anterior, eliminales des de les
   eines de desenvolupament: esborra les claus
   `gestorPrestecs:v1:equips` i `gestorPrestecs:v1:prestecs`
   (o buida tot el `localStorage` de l'origen) i recarrega.
3. Comprova que l'inventari i l'historial mostren el missatge de
   buit corresponent.

## Casos de prova manuals

### T01 — Alta d'equip i persistència (US1, FR-001…FR-004, SC-001)

1. Al formulari d'alta, introdueix codi `PORT-01`, nom
   «Portàtil aula 1», categoria «Portàtils» i desa.
2. **Esperat**: l'equip apareix a l'inventari en estat
   «Disponible» amb codi, nom i categoria.
3. Recarrega la pàgina.
   **Esperat**: l'equip hi continua (les dades persisteixen).
4. A les eines de desenvolupament, inspecciona
   `gestorPrestecs:v1:equips`.
   **Esperat**: un array JSON amb exactament els tres camps de
   `data-model.md` per a `PORT-01`.

### T02 — Codi duplicat (US1, FR-003, SC-002)

1. Torna a donar d'alta un equip amb codi `PORT-01`.
2. **Esperat**: error sota el camp de codi indicant que ja
   existeix; l'inventari no guanya cap fila.
3. Repeteix amb el codi `port-01 ` (minúscules i espai final).
   **Esperat**: el mateix rebuig.

### T03 — Validació de camps buits (US1/US2, FR-016, SC-002)

1. Envia l'alta amb el nom buit i la categoria només amb espais.
2. **Esperat**: un missatge d'error per a cada camp invàlid, el
   primer camp rep el focus i no es crea cap equip.
3. Obre el formulari de préstec d'un equip disponible i envia'l
   sense alumne. **Esperat**: error al camp d'alumne i l'equip
   continua «Disponible»; a `localStorage` no apareix cap
   préstec nou.

### T04 — Préstec correcte (US2, FR-005, FR-006, SC-003)

1. A la fila de `PORT-01`, prem «Prestar»: s'obre el formulari
   contextual amb el codi omplert i la sortida preomplerta amb
   l'hora actual.
2. Introdueix alumne «Maria Puig», grup «2n ESO A» i desa.
3. **Esperat**: la fila passa a «Prestat» mostrant alumne i grup;
   el botó «Prestar» desapareix i hi apareix «Retornar».
4. Inspecciona `gestorPrestecs:v1:prestecs`.
   **Esperat**: un préstec actiu amb `id` `PRESTEC-0001`,
   `dataHoraDevolucio: null` i dates ISO 8601.

### T05 — Préstec d'un equip ja prestat (US2, FR-007, SC-002)

La UI no ofereix «Prestar» en files prestades; la defensa és a la
capa de dades i es comprova des de la consola de les eines de
desenvolupament, seguint `contracts/storage-contract.md`:

1. A la consola, amb l'aplicació oberta, crida
   `GestorPrestecs.registrarPrestec(GestorPrestecs.carregaDades(), {equipCodi: "PORT-01", alumneNom: "Prova", alumneGrup: "X", dataHoraSortida: new Date().toISOString()})`.
2. **Esperat**: el resultat és `{correcte: false, …}` amb error
   a `equipCodi`, i en recarregar la pàgina l'equip i el préstec
   originals continuen intactes (no s'ha desat res).

### T06 — Devolució correcta i reutilització (US3, FR-008, FR-009, SC-004, SC-006)

1. Prem «Retornar» a la fila de `PORT-01`, confirma la data/hora
   preomplerta i desa.
2. **Esperat**: la fila torna a «Disponible» i el préstec apareix
   a l'historial amb equip, alumne, sortida i devolució.
3. Presta `PORT-01` de nou a un altre alumne.
   **Esperat**: el préstec és acceptat i rep un identificador
   nou (`PRESTEC-0002` o següent), sense reutilitzar l'anterior.

### T07 — Devolució incoherent (US3, FR-010, SC-002)

1. Amb un préstec actiu, obre «Retornar» i posa una data/hora
   anterior a la sortida.
2. **Esperat**: error sota el camp de data, el préstec continua
   actiu i l'equip continua «Prestat».

### T08 — Baixa bloquejada i baixa correcta (US5, FR-011, FR-012, SC-002)

1. Amb `PORT-01` prestat, prem «Eliminar».
   **Esperat**: missatge d'error general («té un préstec actiu»);
   l'equip continua a l'inventari.
2. Retorna el préstec i prem «Eliminar» de nou.
   **Esperat**: l'equip desapareix de l'inventari, però l'historial
   conserva els seus préstecs retornats amb codi i nom.
3. Dona d'alta un equip nou amb el mateix codi.
   **Esperat**: és acceptat (el codi es pot reutilitzar després
   d'una baixa).

### T09 — Filtres i cerca (US4, FR-013, FR-014, SC-005)

Preparació: dona d'alta almenys dos equips de categories
diferents, presta'n un i retorna'n un altre préstec perquè
l'historial tingui contingut.

1. Filtra per estat «Disponible» i després per «Prestat».
   **Esperat**: només les files de cada estat, i les prestades
   mostrant alumne i grup.
2. Filtra per una categoria i cerca pel codi d'un equip i pel nom
   d'un alumne que el té prestat.
   **Esperat**: només les coincidències de tots els criteris.
3. Cerca un text inexistent.
   **Esperat**: missatge explícit de «sense resultats», mai una
   taula buida sense explicació.
4. Neteja els filtres. **Esperat**: torna tot l'inventari.

### T10 — Historial ordenat (US4, FR-015, SC-006)

1. Amb diversos préstecs retornats, consulta l'historial.
2. **Esperat**: equip, alumne, grup/curs, sortida i devolució per
   a cada préstec, del retorn més recent al més antic, sense
   duplicats i sense cap préstec actiu barrejat.

### T11 — Accessibilitat i responsivitat (FR-013…FR-016, SC-005)

1. Navega només amb teclat (Tab/Shift+Tab, Enter) per donar
   d'alta un equip i prestar-lo.
   **Esperat**: tots els controls són abastables, el focus és
   sempre visible, cada camp té la seva etiqueta i els errors
   apareixen sota el camp i s'anuncien.
2. Provoca un error d'alta. **Esperat**: el focus es mou al
   primer camp invàlid.
3. Redueix l'amplada a uns 390px (finestra estreta o emulació de
   mòbil). **Esperat**: els formularis passen a una columna, les
   taules es desplacen horitzontalment dins el contenidor i cap
   funcionalitat es perd.
4. Torna a escriptori/amplada completa i comprova la graella de
   formularis i les taules senceres.

## Criteri d'acceptació de la bateria

Tots els casos T01–T11 han de complir l'«Esperat» corresponent,
amb especial atenció als rebutjos T02, T05, T07 i T08 (regles
crítiques de negoci i SC-002 al 100 %). Les comprovacions
d'inspecció de `localStorage` (T01, T04) confirmen el model de
`data-model.md`; les de teclat i amplada (T11) confirmen el
contracte d'interfície. En acabar, deixa les dades de prova o
buida-les amb el procediment de «Preparació».

## Executar l'aplicació (desenvolupament)

No hi ha cap pas de build ni servidor obligatori: obre
`index.html` al navegador. Els quatre fitxers en execució són
`index.html`, `css/styles.css`, `js/storage.js` (carregat primer)
i `js/app.js`, tots a l'arrel del repositori.
