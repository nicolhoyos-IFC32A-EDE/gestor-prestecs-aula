# Contracte de la capa de dades i validació — `js/storage.js`

Capçalera completa del que `js/storage.js` exporta i del que
`js/app.js` li pot demanar. La persistència física està definida
a `../data-model.md`. Aquest contracte és la font de veritat de
signatures per a la implementació i per a les proves manuals de
`../quickstart.md`.

## Principis del contracte

- `storage.js` és l'únic fitxer que coneix les claus de
  `localStorage`; `app.js` mai hi accedeix directament.
- Cap funció de negoci accedeix al DOM. Reben l'estat en memòria
  (`dades = {equips, prestecs}`) i hi treballen.
- La validació és prèvia i total: una operació només muta
  `dades` si tots els camps i regles són vàlids; en cas
  contrari no toca res i retorna els errors per camp.
- `app.js` persisteix cridant `desaDades(dades)` únicament
  després d'una operació amb `correcte: true`.

## Càrrega de l'script

`storage.js` s'autoexecutable i exposa un únic objecte global:

```js
window.GestorPrestecs = (() => { /* … */ return { /* API */ }; })();
```

Es carrega abans que `js/app.js` (scripts clàssics, sense
mòduls; vegeu la decisió D1 de `../research.md`).

## Constants exportades

| Constant | Valor |
|---|---|
| `CLAUS_LOCALSTORAGE.equips` | `"gestorPrestecs:v1:equips"` |
| `CLAUS_LOCALSTORAGE.prestecs` | `"gestorPrestecs:v1:prestecs"` |

## Tipus de retorn de les operacions

Totes les operacions de negoci retornen un objecte resultat:

```text
{
  correcte: boolean,          // true només si s'ha aplicat el canvi
  errors: { [camp: string]: string },  // missatge en català per camp; {} si correcte
  equip?: Equip,              // present en alta i en baixa correctes
  prestec?: Prestec           // present en préstec i en devolució correctes
}
```

Les claus d'`errors` coincideixen sempre amb els noms lògics de
camp de la UI, per tal que `app.js` pugui pintar cada missatge
sota el seu input (`contracts/ui-contract.md`).

## Persistència

### `carregaDades()`

- **Entrada**: cap.
- **Retorn**: `{equips: Equip[], prestecs: Prestec[]}` llegit de
  les dues claus.
- **Errors**: cap. Clau absent, JSON ininterpretable o valor que
  no és un array ⇒ es retorna un array buit per a aquella
  col·lecció (decisió D8 de `../research.md`).

### `desaDades(dades)`

- **Entrada**: `{equips, prestecs}` ja validat per les operacions.
- **Efecte**: escriu `JSON.stringify` de cada col·lecció a la
  seva clau.
- **Errors**: pot llançar una excepció si `localStorage` no està
  disponible o la quota és plena; qui l'invoca (`app.js`) l'ha
  de capturar i mostrar un missatge general, mai silenciar-la.

## Utilitats exportades

### `normalitzaCodi(codi)`

- Normalitza un codi per comparar-lo: retalla els espais i passa
  a majúscules. Entrada no-string ⇒ cadena buida.

### `netejaText(text)` (interna si es prefereix)

- Retalla els espais extrems; entrada no-string ⇒ cadena buida.

## Validació (funcions pures, sense mutar)

Cada funció retorna un objecte `errors` (buit = vàlid) amb claus
de camp. Missatges en català, específics per camp.

### `validaEquip(equipNou, equipsExistents)`

`equipNou = {codi, nom, categoria}`.

| Clau d'error | Condició |
|---|---|
| `codi` | Codi buit després de retallar, o ja existent (comparació normalitzada) |
| `nom` | Nom buit després de retallar |
| `categoria` | Categoria buida després de retallar |

### `validaPrestec(prestecNou, equip, prestecsExistents)`

`prestecNou = {equipCodi, alumneNom, alumneGrup, dataHoraSortida}`;
`equip` és l'equip trobat per codi normalitzat, o `null`.

| Clau d'error | Condició |
|---|---|
| `equipCodi` | No existeix cap equip amb aquest codi, o l'equip ja té un préstec actiu |
| `alumneNom` | Nom de l'alumne buit després de retallar |
| `alumneGrup` | Grup/curs buit després de retallar |
| `dataHoraSortida` | Valor absent o no interpretable com a data |

### `validaDevolucio(dataHoraDevolucio, prestec)`

| Clau d'error | Condició |
|---|---|
| `dataHoraDevolucio` | Valor absent/ininterpretable, o anterior a `prestec.dataHoraSortida` |

## Operacions de negoci

### `afegirEquip(dades, equipNou)`

`equipNou = {codi, nom, categoria}` (textos crus de la UI).

- Valida amb `validaEquip`. Si hi ha errors: retorna
  `{correcte: false, errors}` sense tocar `dades`.
- Si és vàlid: afegeix `{codi, nom, categoria}` amb els textos
  retallats a `dades.equips` i retorna
  `{correcte: true, errors: {}, equip}`.

### `registrarPrestec(dades, prestecNou)`

`prestecNou = {equipCodi, alumneNom, alumneGrup, dataHoraSortida}`.

- Cerca l'equip pel codi normalitzat i valida amb
  `validaPrestec` (inclou «equip inexistent» i «equip ja
  prestat»). Si hi ha errors: retorna `{correcte: false, errors}`
  sense tocar `dades`.
- Si és vàlid: crea el préstec amb `id` nou
  (màxim sufix numèric + 1), `equipCodi` i `equipNom` presos de
  l'equip, textos retallats, `dataHoraSortida` normalitzada a
  ISO 8601 UTC i `dataHoraDevolucio: null`; l'afegeix a
  `dades.prestecs` i retorna `{correcte: true, errors: {}, prestec}`.

### `retornarPrestec(dades, prestecId, dataHoraDevolucio)`

- Cerca el préstec per `id`. Si no existeix o ja està retornat:
  retorna `{correcte: false, errors: {dataHoraDevolucio: "…" }}`
  amb un missatge que indica que no hi ha cap préstec actiu amb
  aquest identificador, sense tocar `dades`.
- Valida la data amb `validaDevolucio` (present, interpretable
  i ≥ sortida). Si falla: retorna els errors sense tocar res.
- Si és vàlid: fixa `prestec.dataHoraDevolucio` normalitzada a
  ISO 8601 UTC i retorna `{correcte: true, errors: {}, prestec}`.

### `eliminarEquip(dades, equipCodi)`

- Cerca l'equip pel codi normalitzat. Si no existeix: retorna
  `{correcte: false, errors: {equipCodi: "…" }}`.
- Si l'equip té un préstec actiu: retorna
  `{correcte: false, errors: {equipCodi: "L'equip té un préstec
  actiu sense retornar…"}}` sense tocar `dades` (regla crítica).
- Si és vàlid: retira l'equip de `dades.equips` (els préstecs
  retornats queden intactes, amb la seva instantània) i retorna
  `{correcte: true, errors: {}, equip}` amb l'equip eliminat.

## Consultes (sense mutar)

### `obtenirEstatEquip(dades, equipCodi)`

Retorna `"Prestat"` si existeix un préstec actiu per al codi
normalitzat; `"Disponible"` en cas contrari (també si l'equip
no existeix).

### `obtenirPrestecActiu(dades, equipCodi)`

Retorna el préstec actiu de l'equip, o `null` si no en té cap.

### `filtrarEquips(dades, filtres)`

`filtres = {estat: "Tots"|"Disponible"|"Prestat",
categoria: string|null, cerca: string}`.

Retorna un array d'elements decorats
`{codi, nom, categoria, estat, prestecActiu}` resultat d'aplicar
tots els criteris:

- `estat`: per estat derivat (D3).
- `categoria`: coincidència exacta amb el text desat (si no és
  `null` ni buit).
- `cerca`: substring sense distingir majúscules/minúscules sobre
  `codi`, `nom` i, si l'equip està prestat, el nom de l'alumne
  del préstec actiu. Buit ⇒ sense filtre de cerca.
- Resultat ordenat per codi ascendent (comparació simple de
  cadenes normalitzades) per a una presentació estable.

### `obtenirHistorialPrestecs(dades)`

Retorna els préstecs amb `dataHoraDevolucio !== null`, ordenats
per data de devolució descendent (i, en empat, per data de
sortida descendent). No muta `dades.prestecs`.

### `obtenirCategories(dades)`

Retorna les categories distintes de `dades.equips`, ordenades
alfabèticament. Alimenta el filtre per categoria i les
suggerències (`<datalist>`) del formulari d'alta.
