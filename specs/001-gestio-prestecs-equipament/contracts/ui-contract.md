# Contracte d'interfície — `index.html`, `css/styles.css`, `js/app.js`

Defineix l'estructura observable de la pàgina que `js/app.js`
ha de construir i mantenir. El comportament de dades ve de
`storage-contract.md`; el format desat, de `../data-model.md`.
Cap estil no s'escriu a l'HTML ni al JS, i cap lògica a l'HTML:
tots els gestors d'esdeveniments viuen a `app.js`.

## Estructura semàntica de la pàgina

```text
<body>
  <header>            Títol principal i subtítol (ús de l'aplicació)
  <main>
    <p id="missatge-estat" aria-live="polite">   Anuncis d'èxit/error general
    <section id="seccio-formularis-operacions"> «Gestió» (targetes de formulari)
      <section id="formulari-equip-contenidor">   Alta d'equip
      <section id="formulari-prestec-contenidor"> Préstec (amagat fins a triar «Prestar»)
      <section id="formulari-devolucio-contenidor"> Devolució (amagat fins a triar «Retornar»)
    <section id="seccio-inventari">
      Filtres (cerca, estat, categoria) + taula d'equips
    <section id="seccio-historial">
      Taula de préstecs retornats
  <footer>            Nota: les dades es desen només en aquest navegador
</body>
```

## Secció: Alta d'equip (`formulari-equip`)

Formulari (`<form id="formulari-equip">`), camps:

| Input | Tipus | `label` | Error associat (`<p class="error">`) |
|---|---|---|---|
| `equip-codi` | `text` | «Codi identificador» | `error-equip-codi` |
| `equip-nom` | `text` | «Nom / descripció» | `error-equip-nom` |
| `equip-categoria` | `text` amb `list="suggerencies-categories"` | «Categoria» | `error-equip-categoria` |

Cada input declara `aria-describedby` cap al seu `<p>` d'error
(buit quan no hi ha error). El `<datalist id="suggerencies-categories">`
conté les categories existents més les suggerides «Portàtils»,
«Cables HDMI», «Plaques Arduino» i «Adaptadors»; el camp segueix
sent de text lliure (assumpció de l'especificació).

Botó «Donar d'alta» (`type="submit"`). En enviar: es llegeixen
els valors, s'invoca `GestorPrestecs.afegirEquip`; si hi ha
errors es pinten sota cada camp i es desa res; si és correcte es
crida `desaDades`, es neteja el formulari, es re-renderitza i
s'anuncia l'èxit a `missatge-estat`.

## Secció: Préstec (`formulari-prestec`)

Visible només després de prémer «Prestar» en una fila disponible;
en mostrar-lo, l'altre formulari contextual s'amaga.

| Input | Tipus | Notes |
|---|---|---|
| `prestec-equip-codi` | `text` `readonly` | Omplert amb el codi triat; identifica l'equip |
| `prestec-alumne-nom` | `text` | Obligatori; error a `error-prestec-alumne-nom` |
| `prestec-alumne-grup` | `text` | Obligatori; error a `error-prestec-alumne-grup` |
| `prestec-data-hora-sortida` | `datetime-local` | Preomplert amb la data/hora actual; editable; error a `error-prestec-data-hora-sortida` |

Botons: «Registrar préstec» (`submit`) i «Cancel·lar»
(`type="button"`, amaga la secció i buida la selecció sense desar).
Flux d'èxit idèntic a l'alta. La defensa davant un equip ja
prestat la garanteix `registrarPrestec` encara que la UI no
ofereixi l'acció en files prestades (prova T05 del
`../quickstart.md`).

## Secció: Devolució (`formulari-devolucio`)

Visible només després de prémer «Retornar» en una fila prestada.

| Input | Tipus | Notes |
|---|---|---|
| `devolucio-equip` | `text` `readonly` | «Codi — Nom» de l'equip triat |
| `devolucio-alumne` | `text` `readonly` | Alumne i grup que el té |
| `devolucio-data-hora` | `datetime-local` | Preomplert amb l'actual; editable; error a `error-devolucio-data-hora` |

L'identificador del préstec actiu es conserva a l'estat d'`app.js`
(no cal cap camp HTML) i es passa a `retornarPrestec`. Botons:
«Registrar devolució» i «Cancel·lar», amb el mateix flux que el
préstec.

## Secció: Inventari i filtres

Filtres (`<form id="formulari-filtres">` o grup de controls amb
`<fieldset>`/`<legend>` «Filtrar l'inventari»):

| Control | Tipus | Opcions / comportament |
|---|---|---|
| `filtre-cerca` | `search` | Cerca a codi, nom i alumne (filtre de `filtrarEquips`) en escriure |
| `filtre-estat` | `select` | `Tots`, `Disponible`, `Prestat` |
| `filtre-categoria` | `select` | `Totes` + una opció per categoria existent |
| Botó per netejar | `button` | Restableix cerca buida i selects a `Tots`/`Totes` |

Taula `<table id="taula-equips">` amb `<caption>` («Inventari
d'equipament»), capçaleres amb `scope="col"`: Codi, Nom,
Categoria, Estat, Alumne (qui el té), Accions. El cos
(`<tbody id="cos-taula-equips">`) el genera `app.js`:

- Fila disponible: estat amb insígnia «Disponible», alumne «—»,
  botons «Prestar» i «Eliminar».
- Fila prestada: estat amb insígnia «Prestat», alumne «Nom
  (Grup)», botons «Retornar» i «Eliminar» (aquest darrer
  exercita el rebuig de `eliminarEquip` amb préstec actiu).
- Sense resultats: una única fila amb el missatge «No hi ha
  equips que coincideixin amb els filtres».

Tots els botons de fila porten el codi de l'equip en un atribut
`data-equip-codi`; cap gestor no s'escriu a l'HTML.

## Secció: Historial de retornats

Taula `<table id="taula-historial">` amb `<caption>` («Historial
de préstecs retornats») i columnes: Equip (codi — nom), Alumne,
Grup/curs, Sortida, Devolució. El cos (`<tbody
id="cos-taula-historial">`) mostra el resultat d'
`obtenirHistorialPrestecs` amb dates formatades en català. Sense
retornats: una única fila amb «Encara no hi ha préstecs
retornats».

## Flux de renderització (`js/app.js`)

1. **Arrencada**: `carregaDades` → omple les opcions de
   categoria del filtre i del `<datalist>` → renderitza
   inventari i historial → registra tots els gestors
   (`addEventListener`) i amaga préstec/devolució.
2. **Filtres**: canvi en cerca/estat/categoria ⇒ re-renderitza
   només la taula d'inventari amb `filtrarEquips` conservant els
   valors dels controls.
3. **Accions**: «Prestar»/«Retornar» ⇒ mostra el formulari
   contextual corresponent, l'omple i hi mou el focus
   (principi IV). «Eliminar» ⇒ crida `eliminarEquip`; si és
   rebutjat, mostra el missatge a `missatge-estat` sense cap
   canvi visual de dades.
4. **Enviaments**: llegeix el formulari ⇒ operació de
   `storage.js` ⇒ errors: pintar per camp, anunciar i moure el
   focus al primer camp amb error; èxit: `desaDades`,
   re-renderitzar tot el que canvia, netejar el formulari i
   anunciar l'èxit a `missatge-estat`.

## Contracte CSS (`css/styles.css`)

- Variables personalitzades per a colors, espais i radis;
  sense frameworks, fonts externes ni preprocessadors.
- Insígnies d'estat: `.estat-disponible` (verd) i
  `.estat-prestat` (ambre), sempre amb el text de l'estat (mai
  només color).
- Textos d'error `.error` amb color de contrast suficient i
  camp marcat amb `aria-invalid` quan té error.
- Contenidor de taula amb `overflow-x: auto` per a mòbil;
  graella de formularis que passa a una columna sota uns
  720px sense perdre funcionalitat.
- `:focus-visible` amb contorn visible en tots els controls;
  respectar `prefers-reduced-motion` si s'introdueixen transicions.

## Accessibilitat obligatòria (resum verificable)

- Tota entrada amb `<label for>`; tot error vinculat amb
  `aria-describedby` i anunciat; camp invàlid amb
  `aria-invalid="true"`.
- `missatge-estat` amb `aria-live="polite"` per a èxits i
  errors generals (com ara el rebuig d'eliminar un equip prestat).
- Navegació completa per teclat: ordre natural del DOM, botons
  reals (`<button>`), focus visible i focus mogut als formularis
  contextuals i al primer camp amb error.
- Les taules porten `<caption>` i `<th scope="col">`; les
  insígnies són text, no només color.
