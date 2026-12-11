# Data Model: Gestió de Préstecs d'Equipament d'Aula

Model exacte de les dades persistides a `localStorage`. La
definició de funcions que creen i validen aquestes dades és a
`contracts/storage-contract.md`; qui les mostra és a
`contracts/ui-contract.md`.

## Claus de `localStorage`

| Clau | Valor desat | Contingut |
|---|---|---|
| `gestorPrestecs:v1:equips` | Cadena JSON | Array d'equips (ordre d'alta) |
| `gestorPrestecs:v1:prestecs` | Cadena JSON | Array de préstecs (ordre de creació) |

Les dues claus sempre es llegeixen juntes amb `carregaDades()`
(que retorna `{equips, prestecs}`), i `desaDades(dades)` escriu
les dues serialitzades amb `JSON.stringify`.

## Entitat Equip (persistida)

Nom de clau JSON: objecte dins de `gestorPrestecs:v1:equips`.

| Camp | Tipus JSON | Obligatori | Regles |
|---|---|---|---|
| `codi` | string | Sí | Text retallat (`.trim()`), no buit. Únic a l'inventari sense distingir majúscules/minúscules ni espais extrems (comparació amb la forma normalitzada en majúscules). Ex.: `"PORT-01"`. |
| `nom` | string | Sí | Text retallat, no buit. Ex.: `"Portàtil aula 1"` |
| `categoria` | string | Sí | Text retallat, no buit. Text lliure. Ex.: `"Portàtils"` |

Camps derivats (NO persistits; es calculen en llegir):

| Camp derivat | Tipus | Definició |
|---|---|---|
| `estat` | string | `"Prestat"` si existeix un préstec actiu per a aquest equip; `"Disponible"` en cas contrari |
| `prestecActiu` | objecte o `null` | El préstec actiu de l'equip, o `null` si està disponible |

### Exemple d'equip desat

```json
{
  "codi": "PORT-01",
  "nom": "Portàtil aula 1",
  "categoria": "Portàtils"
}
```

## Entitat Préstec (persistida)

Nom de clau JSON: objecte dins de `gestorPrestecs:v1:prestecs`.
Tant els préstecs actius com els retornats viuen a la mateixa
col·lecció; es distingeixen pel camp `dataHoraDevolucio`.

| Camp | Tipus JSON | Obligatori | Regles |
|---|---|---|---|
| `id` | string | Sí | Identificador únic `PRESTEC-NNNN` (sufix numèric consecutiu: màxim existent + 1, zeros fins a 4 dígits). Mai no es reutilitza. |
| `equipCodi` | string | Sí | Codi de l'equip prestat, tal com era en crear el préstec. Referència lògica a `Equip.codi` (comparació normalitzada). |
| `equipNom` | string | Sí | Instantània («snapshot») del nom de l'equip en el moment del préstec. Permet mostrar l'historial encara que l'equip s'elimini després. |
| `alumneNom` | string | Sí | Text retallat, no buit. |
| `alumneGrup` | string | Sí | Text retallat, no buit (grup/curs, ex.: `"2n ESO A"`). |
| `dataHoraSortida` | string | Sí | ISO 8601 UTC `AAAA-MM-DDTHH:mm:ss.sssZ`, resultat de normalitzar l'entrada a `new Date(…).toISOString()`. |
| `dataHoraDevolucio` | string o `null` | Sí (nullable) | `null` mentre el préstec és actiu; ISO 8601 UTC quan és retornat. Quan no és `null`, MUST ser ≥ `dataHoraSortida`. |

Camps derivats (NO persistits): un préstec és «actiu» si i només
si `dataHoraDevolucio === null`; és «retornat» en cas contrari.

### Exemples de préstecs desats

Actiu:

```json
{
  "id": "PRESTEC-0001",
  "equipCodi": "PORT-01",
  "equipNom": "Portàtil aula 1",
  "alumneNom": "Maria Puig",
  "alumneGrup": "2n ESO A",
  "dataHoraSortida": "2026-12-11T08:05:00.000Z",
  "dataHoraDevolucio": null
}
```

Retornat:

```json
{
  "id": "PRESTEC-0002",
  "equipCodi": "HDMI-03",
  "equipNom": "Cable HDMI 2 m",
  "alumneNom": "Júlia Serra",
  "alumneGrup": "1r Batxillerat B",
  "dataHoraSortida": "2026-12-10T10:00:00.000Z",
  "dataHoraDevolucio": "2026-12-11T11:30:00.000Z"
}
```

### Instantània completa de les dues claus (exemple)

```json
// gestorPrestecs:v1:equips
[
  { "codi": "PORT-01", "nom": "Portàtil aula 1", "categoria": "Portàtils" },
  { "codi": "HDMI-03", "nom": "Cable HDMI 2 m", "categoria": "Cables HDMI" }
]

// gestorPrestecs:v1:prestecs
[
  {
    "id": "PRESTEC-0001",
    "equipCodi": "PORT-01",
    "equipNom": "Portàtil aula 1",
    "alumneNom": "Maria Puig",
    "alumneGrup": "2n ESO A",
    "dataHoraSortida": "2026-12-11T08:05:00.000Z",
    "dataHoraDevolucio": null
  },
  {
    "id": "PRESTEC-0002",
    "equipCodi": "HDMI-03",
    "equipNom": "Cable HDMI 2 m",
    "alumneNom": "Júlia Serra",
    "alumneGrup": "1r Batxillerat B",
    "dataHoraSortida": "2026-12-10T10:00:00.000Z",
    "dataHoraDevolucio": "2026-12-11T11:30:00.000Z"
  }
]
```

Amb aquestes dades: `PORT-01` està «Prestat» (té
`PRESTEC-0001` actiu) i `HDMI-03` està «Disponible» (el seu
únic préstec, `PRESTEC-0002`, ja és retornat i apareix a
l'historial).

## Relacions i invariants

1. **Unicitat**: dos equips NO poden compartir la forma
   normalitzada del codi (retallat + majúscules).
2. **Un sol préstec actiu per equip**: per a cada
   `equipCodi` normalitzat hi ha com a màxim un préstec amb
   `dataHoraDevolucio === null`.
3. **Integritat referencial en actius**: tot préstec actiu
   referencia un equip existent (la baixa d'un equip amb
   préstec actiu és rebutjada).
4. **Historial immutable**: un cop retornat, un préstec no es
   modifica mai; la baixa d'un equip només elimina l'equip de
   `gestorPrestecs:v1:equips`, els seus préstecs retornats
   romanen amb `equipCodi`/`equipNom` com a instantània.
5. **Coherència temporal**: `dataHoraDevolucio` és `null` o una
   data ≥ `dataHoraSortida`; mai anterior.
6. **Identificadors únics**: cap `id` de préstec no es repeteix
   ni es reutilitza, perquè els préstecs mai no s'eliminen.

## Transicions d'estat

| Operació | Efecte a `equips` | Efecte a `prestecs` | Estat resultant de l'equip |
|---|---|---|---|
| `afegirEquip` | S'hi afegeix l'equip | Sense canvis | «Disponible» |
| `registrarPrestec` | Sense canvis | S'hi afegeix un préstec amb `dataHoraDevolucio: null` | «Prestat» |
| `retornarPrestec` | Sense canvis | El préstec actiu rep `dataHoraDevolucio` | «Disponible» |
| `eliminarEquip` | Se'n retira l'equip (només si no té préstec actiu) | Sense canvis | — (fora de l'inventari) |

## Normalització i validació de camps

- **Text**: tots els camps de text es desen retallats
  (`.trim()`); es consideren buits si després de retallar són
  la cadena buida.
- **Codi**: la unicitat i les cerques comparen la forma
  normalitzada (retallat + majúscules); el valor desat conserva
  el text introdüït (retallat).
- **Dates**: l'entrada vàlida és qualsevol cadena que `Date`
  pugui interpretar (la UI envia el format de `datetime-local`,
  `AAAA-MM-DDTHH:mm`); el valor desat és sempre
  `new Date(entrada).toISOString()`. Una entrada no interpretable
  és un error de validació del camp corresponent.
- **Lectura defensiva**: clau absent → array buit; JSON
  ininterpretable o no-array → array buit (decisió D8 de
  `research.md`).
