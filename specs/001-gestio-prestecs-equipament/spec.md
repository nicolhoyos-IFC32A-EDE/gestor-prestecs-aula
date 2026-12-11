# Feature Specification: Gestió de Préstecs d'Equipament d'Aula

**Feature Branch**: `001-gestio-prestecs-equipament`

**Created**: 2026-12-11

**Status**: Draft

**Input**: User description: "Aplicació de Gestió de Préstecs
d'Equipament d'Aula (portàtils, cables HDMI, plaques Arduino,
adaptadors): gestió d'inventari amb codi identificador únic, nom/
descripció i categoria; préstec d'un equip disponible a un alumne
(nom, grup/curs, data i hora de sortida) que passa l'equip a
«Prestat»; devolució que registra la data i hora de retorn i torna
l'equip a «Disponible»; consulta i filtratge d'equips disponibles,
prestats (i qui els té) i de l'historial de préstecs retornats.
Regles crítiques: sense codis duplicats, sense prestar un equip ja
prestat i sense eliminar un equip amb un préstec actiu sense retornar."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Alta i consulta d'inventari (Priority: P1)

El responsable d'aula dona d'alta nous equips a l'inventari
indicant-hi un codi identificador únic (per exemple, PORT-01), un
nom o descripció i una categoria, i els pot veure tots a
l'inventari amb el seu estat. En donar-lo d'alta, cada equip neix
en estat «Disponible».

**Why this priority**: Sense inventari no hi ha res a prestar; és
la base de totes les funcionalitats posteriors.

**Independent Test**: Donar d'alta dos equips de categories
diferents i comprovar que apareixen a l'inventari com a
«Disponible»; intentar donar d'alta un tercer amb un codi ja
existent i comprovar que és rebutjat sense crear cap registre.

**Acceptance Scenarios**:

1. **Donat** que no existeix cap equip amb el codi PORT-01,
   **Quan** el responsable el dona d'alta amb nom i categoria,
   **Aleshores** l'equip apareix a l'inventari en estat
   «Disponible» amb el codi, el nom i la categoria indicats.
2. **Donat** que ja existeix un equip amb el codi PORT-01,
   **Quan** el responsable intenta donar d'alta un altre equip
   amb el mateix codi, **Aleshores** l'alta és rebutjada amb un
   missatge clar que indica que el codi ja existeix i no es crea
   cap equip nou.
3. **Donat** el formulari d'alta, **Quan** el responsable envia
   el formulari amb algun camp obligatori buit o només amb
   espais, **Aleshores** cada camp invàlid mostra el seu missatge
   d'error i no es desa cap equip.

---

### User Story 2 - Préstec d'un equip disponible (Priority: P1)

El responsable presta un equip en estat «Disponible» a un alumne,
registrant el nom de l'alumne, el grup/curs i la data i hora de
sortida. En registrar el préstec, l'equip passa automàticament a
estat «Prestat» i es pot veure qui el té.

**Why this priority**: És l'acció central del negoci; sense
préstecs no hi ha devolucions ni historial.

**Independent Test**: Donar d'alta un equip, prestar-lo i
comprovar que passa a «Prestat» mostrant l'alumne; intentar
prestar-lo de nou i comprovar que és rebutjat i que el préstec
original continua intacte.

**Acceptance Scenarios**:

1. **Donat** un equip en estat «Disponible», **Quan** el
   responsable registra un préstec amb el nom de l'alumne, el
   grup/curs i la data i hora de sortida, **Aleshores** es crea
   un préstec actiu, l'equip passa a «Prestat» i la consulta
   mostra qui el té (alumne i grup/curs) i des de quan.
2. **Donat** un equip en estat «Prestat», **Quan** el responsable
   intenta registrar-hi un altre préstec, **Aleshores** l'operació
   és rebutjada amb un missatge clar i l'estat de l'equip i el
   préstec actiu no canvien.
3. **Donat** el formulari de préstec, **Quan** falta el nom de
   l'alumne, el grup/curs o la data i hora de sortida, **Aleshores**
   cada camp invàlid mostra el seu missatge d'error, no es crea
   cap préstec i l'equip continua en estat «Disponible».

---

### User Story 3 - Devolució d'un equip prestat (Priority: P1)

El responsable marca un préstec actiu com a retornat registrant
la data i hora de devolució. L'equip torna a estar «Disponible»,
el préstec surt dels actius i passa a formar part de l'historial
de préstecs retornats, i l'equip es pot tornar a prestar.

**Why this priority**: Tanca el cicle de vida del préstec i és
necessària perquè l'equip pugui reutilitzar-se.

**Independent Test**: Prestar un equip, retornar-lo i comprovar
que torna a «Disponible», que el préstec apareix a l'historial
amb totes dues dates i que es pot prestar de nou.

**Acceptance Scenarios**:

1. **Donat** un préstec actiu, **Quan** el responsable registra
   la devolució amb una data i hora igual o posterior a la de
   sortida, **Aleshores** el préstec deixa de ser actiu, l'equip
   torna a «Disponible» i el préstec apareix a l'historial de
   retornats amb l'equip, l'alumne, la sortida i la devolució.
2. **Donat** un préstec actiu, **Quan** la data i hora de
   devolució indicada és anterior a la de sortida, **Aleshores**
   la devolució és rebutjada amb un missatge clar, el préstec
   continua actiu i l'equip continua en estat «Prestat».
3. **Donat** un préstec ja retornat, **Quan** es consulta
   l'historial, **Aleshores** el préstec hi apareix una sola
   vegada i ja no s'hi pot tornar a registrar una altra devolució.

---

### User Story 4 - Consulta i filtratge (Priority: P2)

El responsable pot veure d'un cop d'ull quins equips estan
disponibles, quins estan prestats i qui els té, filtrar
l'inventari per estat i categoria, cercar per codi, nom o alumne,
i consultar l'historial complet de préstecs retornats.

**Why this priority**: Sense una consulta ràpida, el responsable
no pot atendre una petició de préstec ni saber qui té un equip
determinat sense revisar-lo element per element.

**Independent Test**: Amb un inventari amb equips disponibles i
prestats i diversos préstecs retornats, aplicar cada filtre i
comprovar que només es mostren els elements corresponents, i que
un filtre sense resultats mostra un missatge explícit.

**Acceptance Scenarios**:

1. **Donat** un inventari amb equips disponibles i prestats,
   **Quan** el responsable filtra per l'estat «Disponible»,
   **Aleshores** només es mostren els equips disponibles; el
   mateix passa filtrant per «Prestat», on cada equip mostra
   també l'alumne que el té i el seu grup/curs.
2. **Donat** un inventari amb diverses categories, **Quan** el
   responsable filtra per una categoria o cerca un codi, un nom
   d'equip o un nom d'alumne, **Aleshores** només es mostren els
   elements que coincideixen amb tots els criteris aplicats.
3. **Donat** cap element que coincideixi amb els criteris,
   **Quan** s'aplica el filtre, **Aleshores** es mostra un
   missatge explícit de «sense resultats» en lloc d'una llista
   buida sense explicació.
4. **Donat** diversos préstecs retornats, **Quan** el responsable
   consulta l'historial, **Aleshores** hi veu l'equip, l'alumne,
   el grup/curs, la data i hora de sortida i la de devolució de
   cada préstec, ordenats del retorn més recent al més antic.

---

### User Story 5 - Baixa d'un equip de l'inventari (Priority: P3)

El responsable pot eliminar de l'inventari un equip que no té cap
préstec actiu. Si l'equip té un préstec sense retornar, l'eliminació
és rebutjada. Els préstecs ja retornats es conserven a l'historial.

**Why this priority**: Permet retirar equipament obsolet o
erroni, però no és necessària per al cicle bàsic de préstec i
devolució.

**Independent Test**: Intentar eliminar un equip prestat i
comprovar el rebuig; retornar-lo, eliminar-lo i comprovar que
desapareix de l'inventari però que el seu préstec retornat
continua a l'historial.

**Acceptance Scenarios**:

1. **Donat** un equip amb un préstec actiu sense retornar,
   **Quan** el responsable intenta eliminar-lo de l'inventari,
   **Aleshores** l'operació és rebutjada amb un missatge que
   indica que l'equip té un préstec actiu, i ni l'equip ni el
   préstec canvien.
2. **Donat** un equip sense préstec actiu (disponible, amb o
   sense préstecs retornats), **Quan** el responsable
   l'elimina, **Aleshores** l'equip desapareix de l'inventari i
   els seus préstecs retornats es conserven a l'historial amb
   el codi i el nom que tenien.

---

### Edge Cases

- Codi duplicat que només difereix en majúscules/minúscules o en
  espais extrems (per exemple, «port-01 » davant «PORT-01»):
  es tracta com a duplicat i l'alta és rebutjada.
- Intent de prestar el mateix equip dues vegades, o de tornar a
  registrar la devolució d'un préstec ja retornat: rebutjat
  sense cap canvi d'estat.
- Devolució amb data i hora anterior a la sortida, o amb algun
  camp obligatori buit (alumne, grup/curs, dates): missatge
  d'error específic per camp i cap dada desada.
- Eliminar un equip amb préstecs retornats: l'equip surt de
  l'inventari, però l'historial conserva els préstecs amb el
  codi i el nom de l'equip en el moment del préstec.
- Un mateix alumne amb diversos préstecs actius simultanis:
  permès, sempre que cada equip estigui disponible.
- Inventari buit, sense préstecs actius o sense coincidències
  de filtre: missatge explícit i comprensible en cada cas, mai
  una pantalla en blanc.
- Codis reutilitzats després d'una baixa: admesos per a equips
  nous; l'historial antic conserva la instantània del seu codi
  i nom originals.

## Requirements *(mandatory)*

### Functional Requirements

**Gestió d'inventari**

- **FR-001**: El sistema MUST permetre donar d'alta un equip amb
  un codi identificador, un nom o descripció i una categoria, tots
  obligatoris i no buits (comptant només espais com a buit).
- **FR-002**: El sistema MUST assignar l'estat «Disponible» a tot
  equip nou en el moment de l'alta; l'estat inicial no l'ha
  d'haver d'indicar el responsable.
- **FR-003**: El sistema MUST rebutjar l'alta d'un equip el codi
  del qual ja existeix a l'inventari —sense distingir majúscules
  de minúscules ni espais extrems—, mostrant un missatge clar i
  sense crear cap registre parcial.
- **FR-004**: El sistema MUST mostrar, per a cada equip de
  l'inventari, el seu codi, el nom o descripció, la categoria i
  l'estat actual («Disponible» o «Prestat»).

**Registre de préstecs**

- **FR-005**: El sistema MUST permetre registrar un préstec
  només sobre un equip en estat «Disponible», amb el nom de
  l'alumne, el grup/curs i la data i hora de sortida, tots
  obligatoris i vàlids.
- **FR-006**: En registrar un préstec correctament, el sistema
  MUST crear el préstec com a actiu i passar l'equip
  automàticament a l'estat «Prestat».
- **FR-007**: El sistema MUST rebutjar qualsevol intent de
  prestar un equip que ja està en estat «Prestat», sense
  modificar ni l'equip ni el préstec actiu existent.

**Devolució d'equips**

- **FR-008**: El sistema MUST permetre marcar un préstec actiu
  com a retornat registrant la data i hora de devolució, que
  MUST ser igual o posterior a la data i hora de sortida.
- **FR-009**: En registrar una devolució vàlida, el sistema MUST
  tancar el préstec (deixa de ser actiu i passa a l'historial de
  retornats) i tornar l'equip automàticament a l'estat
  «Disponible», perquè es pugui tornar a prestar.
- **FR-010**: El sistema MUST rebutjar una devolució amb data i
  hora anterior a la sortida o incompleta, mantenint el préstec
  actiu i l'equip en estat «Prestat»; un préstec ja retornat
  MUST NOT poder-se retornar de nou.

**Baixa d'equips**

- **FR-011**: El sistema MUST rebutjar l'eliminació d'un equip
  que tingui un préstec actiu sense retornar, mostrant un
  missatge explícit i sense eliminar ni modificar cap dada.
- **FR-012**: En eliminar un equip sense préstec actiu, el
  sistema MUST retirar-lo de l'inventari i conservar els seus
  préstecs retornats a l'historial amb el codi i el nom de
  l'equip tal com eren en el moment de cada préstec.

**Consulta i filtratge**

- **FR-013**: El sistema MUST permetre distingir en tot moment
  els equips disponibles dels prestats i, per als prestats,
  mostrar qui els té: el nom de l'alumne, el seu grup/curs i la
  data i hora de sortida.
- **FR-014**: El sistema MUST permetre filtrar l'inventari per
  estat («Disponible» o «Prestat») i per categoria, i cercar
  per codi o nom d'equip i per nom d'alumne; els criteris
  MUST poder combinar-se i, quan no hagi resultats, MUST
  mostrar-se un missatge explícit de «sense resultats».
- **FR-015**: El sistema MUST oferir una consulta de l'historial
  de préstecs retornats, separada dels préstecs actius, que
  mostri per a cada préstec l'equip (codi i nom), l'alumne, el
  grup/curs i les dates i hores de sortida i de devolució,
  ordenats de la devolució més recent a la més antiga.

**Validació i integritat**

- **FR-016**: El sistema MUST validar tots els camps obligatoris
  i les regles de negoci abans de desar qualsevol canvi; davant
  d'un error, MUST mostrar un missatge clar per a cada camp
  afectat i MUST NOT persistir cap dada parcial o invàlida.
- **FR-017**: Cada operació (alta, préstec, devolució i baixa)
  MUST aplicar-se sencera o no aplicar-se gens: mai no han de
  quedar estats intermedis incoherents, com ara un equip
  «Prestat» sense préstec actiu o un préstec actiu sobre un
  equip inexistent.

### Key Entities *(include if feature involves data)*

- **Equip**: Unitat física prestable. Atributs: codi identificador
  únic, nom o descripció, categoria i estat (derivat: «Prestat»
  mentre té un préstec actiu, «Disponible» en cas contrari).
  Cada equip existent té com a màxim un préstec actiu.
- **Préstec**: Relació entre un equip i un alumne durant un
  període. Atributs: equip, nom de l'alumne, grup/curs, data i
  hora de sortida, data i hora de devolució (buida mentre el
  préstec és actiu) i estat (actiu o retornat). Un equip acumula
  molts préstecs retornats al llarg del temps, però només un
  d'actiu cada vegada.
- **Alumne**: No és un usuari del sistema; només són les dades
  registrades en cada préstec (nom i grup/curs). Un mateix
  alumne pot aparèixer en molts préstecs, simultanis i passats.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Un responsable pot donar d'alta un equip i
  confirmar-ne l'estat «Disponible» a l'inventari en menys d'1
  minut, sense ajuda externa.
- **SC-002**: El 100 % dels intents de codi duplicat, préstec
  d'un equip ja prestat, devolució incoherent i baixa amb
  préstec actiu són rebutjats amb un missatge comprensible i
  sense cap canvi en les dades.
- **SC-003**: Prestar un equip disponible i comprovar-ne l'estat
  «Prestat» i qui el té es completa en menys d'1 minut.
- **SC-004**: Retornar un equip i tornar-lo a prestar es
  completa en menys d'1 minut.
- **SC-005**: Amb un inventari habitual d'aula de fins a 200
  equips, l'estat complet de l'inventari (disponibles i prestats
  amb qui els té) es pot consultar en menys de 30 segons.
- **SC-006**: El 100 % dels préstecs retornats apareixen a
  l'historial amb les seves dates i hores de sortida i de
  devolució correctes, i cap préstec retornat hi apareix
  duplicat.

## Assumptions

- Hi ha un únic tipus d'usuari operatiu: el responsable d'aula
  (per exemple, el docent). No hi ha comptes, contrasenyes ni
  permisos diferenciats en aquesta versió; els alumnes no
  interactuen amb l'aplicació, només són les dades de cada
  préstec.
- Cada equip és una unitat individual amb el seu codi propi; no
  hi ha quantitats ni estoc agregat d'articles repetits.
- La categoria és un text obligatori introduït pel responsable
  (per exemple, «Portàtil», «Cable HDMI», «Placa Arduino»,
  «Adaptador»); no s'imposa una llista tancada i el filtre per
  categoria coincideix exactament amb el text desat.
- Les dates i hores de sortida i de devolució es proposen amb el
  moment actual ja omplert, però el responsable les pot
  modificar abans de desar; l'única regla temporal és que la
  devolució no sigui anterior a la sortida.
- L'única unicitat exigida és la del codi d'equip, sense
  distingir majúscules de minúscules ni els espais extrems.
- En aquesta versió no s'editin les dades d'un equip ja donat
  d'alta (codi, nom o categoria): per corregir un error cal
  eliminar-lo —si no té préstec actiu— i tornar-lo a donar
  d'alta. La baixa conserva l'historial de préstecs retornats.
- Queden fora d'abast: data prevista de retorn i alertes de
  retard, reserves d'equips, notificacions, sancions per retard,
  múltiples aules o responsables simultanis, i qualsevol mode
  d'accés per als alumnes.
- L'aplicació s'utilitza en un entorn d'aula amb un únic
  responsable operatiu alhora; la implementació posterior ha de
  complir la constitució vigent del projecte, però aquesta
  especificació descriu únicament el comportament observable i
  no prescriu cap tecnologia.
