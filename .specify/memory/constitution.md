<!--
Sync Impact Report
==================
Version change: scaffold sense versió (plantilla buida) -> 1.0.0
Bump rationale: primera constitució ratificada; estableix els principis
  fundacionals del projecte (llançament inicial, no una esmena).
Modified principles (marcador de plantilla -> títol definit):
  PRINCIPLE_1 -> I. Stack Tecnològic Estricte
  PRINCIPLE_2 -> II. Persistència 100 % al Navegador
  PRINCIPLE_3 -> III. Qualitat i Claredat del Codi
  PRINCIPLE_4 -> IV. Experiència d'Usuari Accessible i Validada
  PRINCIPLE_5 -> V. Restricció d'Abast: Sense Llibreries de Tercers
Added sections:
  Restriccions Addicionals i Abast Tècnic (secció addicional definida)
  Flux de Treball, Revisió i Compliment (secció de procés definida)
  Governance complet amb procediment d'esmena i política de versions
Removed sections: cap (només s'eliminen els comentaris d'exemple)
Follow-up TODOs: cap; no queden marcadors sense resoldre.
Project name inferit del nom del directori del repositori.
-->

# Gestor de Préstecs d'Aula Constitution

## Core Principles

Els cinc principis següents són innegociables per a tot el codi, les
especificacions, els plans i les tasques del projecte. Qualsevol proposta
que els contradigui s'ha de rebutjar o bé s'ha de formalitzar prèviament
com una esmena d'aquesta constitució (vegeu Governance).

### I. Stack Tecnològic Estricte

El projecte MUST utilitzar únicament tecnologies web natives:

- Estructura: HTML5 semàntic (`header`, `nav`, `main`, `section`,
  `article`, `footer`, `form`, `label`, etc.); els elements s'han
  d'escollir pel significat, no per l'aparença.
- Estils: CSS3 modern (custom properties, flexbox/grid, media queries,
  `:focus-visible`, etc.), sense frameworks, preprocessadors ni
  llibreries d'estil externes.
- Lògica: JavaScript Vanilla ES6+ (`const`/`let`, arrow functions,
  mòduls, `template literals`, `addEventListener`, etc.), sense
  transpilació obligatòria, bundlers ni dependències.

Motiu: el stack natiu elimina cadenes de subministrament, garanteix
l'execució immediata en qualsevol navegador modern i manté el projecte
comprensible i auditable sense eines externes.

### II. Persistència 100 % al Navegador

Tota persistència MUST fer-se exclusivament mitjançant `localStorage`
del navegador, sense excepcions:

- Queda prohibit qualsevol backend, servidor, base de dades externa,
  servei al núvol o API remota per desar, llegir o sincronitzar dades.
- Les dades MUST serialitzar-se com a JSON i gestionar-se amb claus de
  `localStorage` amb noms descriptius i estables.
- L'aplicació MUST funcionar completament sense connexió i sense que
  calgui cap procés de servidor; l'única pèrdua admesa de dades és la
  derivada de buidar el `localStorage` del navegador per part de
  l'usuari.

Motiu: la persistència local assegura privadesa (les dades no surten de
l'equip), simplicitat operativa i absència de costos ni manteniment
d'infraestructura.

### III. Qualitat i Claredat del Codi

El codi MUST ser modular i llegible, i MUST mantenir una separació
estricta de responsabilitats:

- Separació estricta: l'HTML conté només estructura i contingut, el CSS
  només presentació, i el JS només lògica i gestió de dades. Queda
  prohibit barrejar estils en l'HTML/JS i lògica en l'HTML/CSS.
- El JS MUST organitzar-se en funcions i/o mòduls amb una única
  responsabilitat cadascun; les funcions pures de validació i
  transformació de dades MUST ser independents de la manipulació del DOM.
- Els noms de variables, funcions, identificadors i classes MUST ser
  descriptius i expressar la intenció (p. ex. `prestecsDesats`,
  `validaDadesPrestec`, `btn-afegeix-prestec`); queden prohibits els
  noms opacs o genèrics llevat d'abreviacions inequívoques del domini.

Motiu: la separació i els noms descriptius fan el codi revisable,
reutilitzable i depurable sense coneixement extern del projecte.

### IV. Experiència d'Usuari Accessible i Validada

La interfície MUST ser neta, accessible, responsiva i segura en l'entrada
de dades:

- Accessibilitat: tot formulari MUST tenir etiquetes (`label`)
  associades, textos d'error vinculats als camps (`aria-describedby`)
  i estat d'error anunciat; la navegació per teclat i el focus visible
  han de funcionar en tots els controls interactius.
- Responsivitat: el disseny MUST adaptar-se correctament tant a mòbil
  com a escriptori, sense perdre funcionalitat en cap ample de pantalla.
- Validació prèvia: MUST validar-se totes les entrades (camps obligatoris,
  formats, valors fora de rang) abans de desar cap dada a `localStorage`;
  si la validació falla, MUST mostrar-se un missatge d'error clar,
  específic per a cada camp, i MUST NOT persistir cap dada parcial o
  invàlida.

Motiu: una interfície accessible i una validació prèvia eviten dades
corruptes, errors silenciosos i barreres d'ús per a qualsevol usuari.

### V. Restricció d'Abast: Sense Llibreries de Tercers

Queda prohibida la instal·lació o inclusió de llibreries, frameworks o
recursos de tercers de qualsevol mena:

- Prohibits, entre d'altres: React, Vue, Angular, Bootstrap, Tailwind,
  jQuery, i qualsevol paquet npm, CDN, font web externa o script aliè.
- La funcionalitat que falti MUST implementar-se amb HTML, CSS i JS
  natius propis del projecte, seguint els principis I–IV.
- Qualsevol excepció MUST requerir una esmena prèvia d'aquesta
  constitució amb justificació documentada; mai no s'hi pot incórrer
  de manera implícita o transitiva.

Motiu: prohibir dependències alinea l'abast amb els principis I i II,
elimina riscos de seguretat i manteniment extern i garanteix que el
projecte funcioni tal qual es descarrega, sense processos d'instal·lació.

## Restriccions Addicionals i Abast Tècnic

A més dels principis nuclears, s'apliquen les restriccions següents, que
es deriven directament d'ells i en fan operativa la verificació:

- L'aplicació MUST poder executar-se obrint directament els fitxers del
  projecte en un navegador modern, sense pas de build ni servidor de
  desenvolupament obligatori.
- Cap fitxer MUST carregar recursos remots (fulls d'estil, scripts,
  imatges o fonts allotjats fora del projecte) per a la funcionalitat
  essencial; l'aplicació ha de ser autosuficient.
- Tota dada persistida MUST considerar-se propietat exclusiva de
  l'usuari en el seu navegador: no s'hi ha d'incloure informació
  personal més enllà de la necessària per a la gestió de préstecs
  d'aula, ni transmetre-la a cap destinació externa.
- El format de les dades desades MUST ser estable i documentat en el
  codi mitjançant constants o estructura de dades explícita, de manera
  que versions futures puguin migrar-lo de forma segura si s'esmena
  la constitució.

## Flux de Treball, Revisió i Compliment

- Tot canvi de codi MUST respectar la separació HTML/CSS/JS i la
  nomenclatura descriptiva del principi III; el codi que barregi
  capes o introdueixi dependències externes MUST ser rebutjat en
  revisió.
- Tota funcionalitat nova o modificada MUST comprovar-se manualment
  en mòbil i escriptori, amb teclat, i amb entrades vàlides i
  invàlids per confirmar que la validació prèvia (principi IV)
  bloqueja el desament de dades incorrectes.
- Abans de desar res a `localStorage`, el flux MUST passar per la
  validació completa; les dades persistides MUST poder serialitzar-se
  i recuperar-se sense errors després de recarregar la pàgina.
- En cada revisió s'ha de verificar explícitament: (a) absència de
  llibreries/frameworks/CDN, (b) absència de backend o crides de
  xarxa per a dades, (c) separació de capes, (d) accessibilitat i
  responsivitat bàsiques. Un incompliment de qualsevol punt bloqueja
  l'acceptació del canvi.

## Governance

Aquesta constitució és la norma suprema del projecte: preval sobre
especificacions, plans, tasques, codi i pràctiques habituals. En cas de
conflicte, s'aplica la constitució o bé s'esmena formalment abans de
continuar.

**Procediment d'esmena**

1. Es proposa l'esmena per escrit, identificant el principi o la secció
   afectada i la justificació.
2. S'avalua l'impacte sobre la resta de principis (especialment els
   principis I, II i V, que són mútuament reforçants).
3. S'aplica el canvi actualitzant el fitxer, l'informe d'impacte de
   sincronització inclòs a l'encapçalament i la línia de versió/data.
4. No s'aplica cap excepció temporal sense esmena aprovada: les
   excepcions no documentades es consideren incompliments.

**Política de versionat (semàntic)**

- MAJOR: eliminació o redefinició incompatible d'un principi o de la
  governança (p. ex. permetre un backend o una llibreria externa).
- MINOR: incorporació d'un principi o secció nova, o ampliació
  material d'una guia existent.
- PATCH: aclariments de redacció, correccions o refinaments sense
  impacte normatiu.

**Revisió de compliment**

- Totes les especificacions, plans, tasques i canvis de codi MUST
  verificar-se contra aquesta constitució abans de la seva aprovació.
- La complexitat afegida sense justificació alineada amb els principis
  MUST revertir-se; en cas de dubte, preval la solució més simple
  dins de l'stack natiu i la persistència local.
- Aquesta constitució es revisa quan un canvi normatiu esdevé
  necessari; el seu incompliment reiterat és motiu suficient per
  aturar el treball fins a esmenar-la o corregir el compliment.

**Version**: 1.0.0 | **Ratified**: 2026-12-11 | **Last Amended**: 2026-12-11
