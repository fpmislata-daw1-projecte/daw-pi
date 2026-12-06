---
title: Scrum
icon: octicons/iterations-16
alias: scrum
---
# :octicons-iterations-16: Scrum
__Scrum__ és una __metodologia àgil__ de desenvolupament de programari que organitza el
treball en cicles curts anomenats _sprints_. Un __sprint__ és un període de durada fixa,
normalment d'una a quatre setmanes, al començament del qual l'equip decideix quines tasques
completarà i al final del qual mostra el resultat obtingut.

La idea central és que no cal planificar tot el projecte des del principi. En lloc d'això,
el producte es construeix a poc a poc, i després de cada _sprint_ l'equip revisa què ha
funcionat i ajusta el pla. Per això, Scrum s'adapta bé als projectes en què els requisits
canvien o no es coneixen del tot a l'inici.

![Esquema del procés de Scrum](img/scrum.png)
/// attribution: [Dr ian mitchell, Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Scrum_Framework.png)
/// figure-caption: Esquema del procés de Scrum.

## Característiques de Scrum
Les característiques de Scrum deriven d'aquesta manera de treballar per cicles:

- __Iteratiu__: el desenvolupament es repeteix en cicles curts i successius.
- __Incremental__: cada cicle afegeix noves funcionalitats a les que ja existien, de manera
    que el producte creix progressivament.
- __Adaptatiu__: com que el pla es revisa en cada cicle, es poden incorporar els canvis
    en els requisits que sorgisquen durant el procés.
- __Col·laboratiu__: es basa en la comunicació constant entre els membres de l'equip.
- __Autoorganitzat__: el mateix equip decideix com es reparteix i s'organitza el treball
    de cada _sprint_.

## Rols de Scrum
Scrum defineix uns rols amb responsabilitats diferents, que permeten separar qui decideix
__què__ s'ha de fer de qui decideix __com__ fer-ho:

- __Client o part interessada (_stakeholder_)__: la persona o entitat que té interés en el
    producte i que pot aportar informació i opinió sobre els requisits.
- __Propietari del producte (_Product Owner_)__: la persona que representa els interessos
    del client. Defineix els requisits del producte i els prioritza en el _backlog_, que és
    la llista ordenada de tot el que queda per fer.
- __Scrum Master__: la persona responsable que l'equip seguisca els principis i les
    pràctiques de Scrum i que no tinga obstacles per a treballar.
- __Equip de desenvolupament__: les persones que realitzen les tasques de desenvolupament
    del producte.

## Cerimònies de Scrum
Les __cerimònies__ són les reunions que marquen el ritme de cada _sprint_. Serveixen perquè
tot l'equip conega en tot moment l'estat del projecte i puga detectar a temps els problemes:

- __Planificació de l'_sprint_ (_sprint planning_)__: a l'inici de l'_sprint_, l'equip fixa
    els objectius i tria del _backlog_ les tasques que realitzarà.
- __Reunió diària (_daily scrum_)__: una reunió breu en què cada membre explica què ha fet,
    què farà a continuació i quins impediments té.
- __Revisió de l'_sprint_ (_sprint review_)__: en acabar l'_sprint_, l'equip presenta el
    producte desenvolupat i rep l'opinió del client.
- __Retrospectiva de l'_sprint_ (_sprint retrospective_)__: després de la revisió, l'equip
    reflexiona sobre com ha treballat i decideix què pot millorar en el següent _sprint_.
- __Refinament del _backlog_ (_backlog refinement_)__: l'equip revisa i detalla les tasques
    pendents del _backlog_ per a preparar-les per als _sprints_ següents.

## Scrum en aquest projecte
Aquest apartat concreta com s'aplica Scrum en el projecte, ja que la metodologia original
està pensada per a equips professionals que treballen a jornada completa.

### Assignació dels rols
Els rols de Scrum es reparteixen de la manera següent:

- __Propietari del producte__: sempre és el __professorat__. Defineix i prioritza els
    requisits, resol els dubtes sobre l'abast de les tasques i valida el resultat de
    cada _sprint_ durant la revisió.
- __Scrum Master__: __rota entre els membres de l'equip en cada _sprint___, de manera que
    tothom passe per aquest rol al llarg del projecte. La persona que l'ocupa modera la
    reunió diària, vetla pel compliment de les pràctiques de Scrum i ajuda a resoldre els
    impediments que sorgisquen.
- __Equip de desenvolupament__: tots els membres de l'equip, inclosa la persona que fa de
    Scrum Master, que també desenvolupa.

### Calendari de les cerimònies
El projecte es divideix en _sprints_ de durada fixa. La temporalització de cada _sprint_ i
les tasques orientatives es poden consultar en el [[calendari|:lucide-calendar: Calendari]].

Com que les sessions a l'aula són limitades, les cerimònies d'inici i de final d'_sprint_
es concentren en __el primer dia de cada _sprint___. Aquell dia, cada equip fa, en aquest ordre:

1. La __revisió de l'_sprint_ anterior__, en què presenta els avanços a la resta de la classe
    i al propietari del producte.
2. La __retrospectiva de l'_sprint_ anterior__, les conclusions de la qual s'han de recollir
    per escrit per a tindre-les en compte en els _sprints_ següents.
3. La __planificació del nou _sprint___, amb la presència del propietari del producte.

La resta de cerimònies es reparteixen al llarg de l'_sprint_. La __reunió diària__ es fa a
l'inici de cada sessió de treball, moderada pel Scrum Master. En canvi, el
__refinament del _backlog___ és continu: l'equip el fa quan ho necessita, sota la
supervisió del propietari del producte.

### Coordinació entre equips d'un ecosistema
Els equips d'un [[ecosistemes|:lucide-network: ecosistema]] treballen amb _backlogs_
independents, però les seues aplicacions depenen les unes de les altres. Per això, durant
la planificació de cada _sprint_ és convenient que els equips d'un mateix ecosistema posen
en comú les tasques que afecten la integració, com ara un _endpoint_ que un equip necessita
que un altre tinga acabat.

El propietari del producte valida el contracte de l'API que acorden els equips, i qualsevol
canvi posterior en el contracte s'ha de comunicar a tots els equips afectats.

### Gestió del _backlog_
El seguiment de les tasques i dels _sprints_ es fa amb les
[[eines|:lucide-chart-column: ferramentes de gestió]] de :simple-github: GitHub.

## Recursos
/// html | div.spell-ignore
- [:simple-youtube: Introducción a Scrum... en menos de 5 minutos | Exceltic](https://www.youtube.com/watch?v=P25JP0u6UKw)
- [:lucide-external-link: Qué es scrum y cómo empezar | :simple-atlassian: Atlassian](https://www.atlassian.com/es/agile/scrum)
///
