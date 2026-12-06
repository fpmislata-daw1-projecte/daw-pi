---
title: Projecte intermodular
icon: lucide/users
alias: rubriques-proj
---

*[RA]: Resultat d'aprenentatge
*[PR]: Pull Request
*[API]: Application Programming Interface

# :lucide-users: Projecte intermodular

Aquestes rúbriques s'utilitzen per a avaluar __tots els sprints__ del projecte. Cada sprint
s'avalua exclusivament sobre els RA propis del Projecte Intermodular (PI-RA1 a PI-RA4).
La ponderació de cada RA i de cada sprint està definida a [[avaluacio]].


## Nivells i qualificació

Cada criteri es valora amb un dels nivells següents. La nota de cada RA és la mitjana
ponderada dels seus criteris, segons el pes de cada criteri.

/// html | div.center
| Nivell | Puntuació | Significat |
| - | - | - |
| Insuficient | 3 | No s'assoleix el mínim exigible. |
| Suficient | 5,5 | S'assoleix el mínim, amb mancances apreciables. |
| Notable | 7,5 | S'assoleix amb qualitat, amb mancances menors. |
| Excel·lent | 10 | S'assoleix de manera completa, autònoma i amb iniciativa. |
///

Si no hi ha cap evidència d'un criteri, es puntua amb un 0.

/// html | div.center
| RA | Bloc | Pes en el mòdul | Nivell d'avaluació |
| - | - | - | - |
| PI-RA1 | Planificació | 20 % | Equip |
| PI-RA2 | Control de versions | 10 % | Equip |
| PI-RA3 | Participació i implicació | 40 % | Individual |
| PI-RA4 | Presentació | 30 % | Equip i individual |
///

!!! important "Cada RA s'ha de superar amb un 5 com a mínim (programació didàctica, apartat 7.3)."


## PI-RA1: Planificació

Avalua si l'equip planifica i gestiona el sprint amb :lucide-iteration-ccw: [[scrum|Scrum]] i
:simple-github: GitHub Projects. Les evidències són el tauler, les _issues_ i les reunions de
control (vegeu [[eines]]).

/// rubric
levels:
  - Insuficient
  - Suficient
  - Notable
  - Excel·lent

criteria:
  - title: Tauler i tasques
    score: 50 %
    levels:
      - No hi ha tauler, o les tasques no es corresponen amb el sprint.
      - Hi ha tauler amb columnes (General Backlog, Sprint Backlog, In Progress, Done) i tasques bàsiques.
      - Totes les tasques són issues associades a la iteració del sprint, amb títol i descripció.
      - A més, tenen responsable, etiquetes i prioritat o complexitat, i cobreixen tot l'abast del sprint.
  - title: Seguiment i actualització
    score: 50 %
    levels:
      - El tauler no s'actualitza o s'ompli al final del sprint.
      - S'actualitza de manera irregular.
      - S'actualitza durant la major part del sprint, amb algun desfasament respecte de l'estat real.
      - S'actualitza durant tot el sprint i reflecteix l'estat real.
///


## PI-RA2: Control de versions

Avalua l'ús de :simple-git: Git i :simple-github: GitHub segons l'estratègia de ramificació
definida a [[control-versions]]. Les evidències són l'historial de _commits_, les branques i
les _Pull Requests_ del repositori.

/// rubric
levels:
  - Insuficient
  - Suficient
  - Notable
  - Excel·lent

criteria:
  - title: Estructura del repositori i branques
    score: 30 %
    levels:
      - Tot en main, o sense repositori en l'organització.
      - Existeix develop, però les branques feature/* s'usen poc o amb noms poc descriptius.
      - Cada funcionalitat té la seua branca feature/* amb nom significatiu.
      - A més, es respecta tot el flux (main, develop, feature/*, release/*) i les branques es netegen.
  - title: Qualitat dels commits
    score: 25 %
    levels:
      - Commits escassos, massius o amb missatges sense sentit.
      - Missatges comprensibles, però irregulars o massa grans.
      - Missatges clars en general, amb algun commit massa gran o poc descriptiu.
      - Commits atòmics amb missatges clars i coherents.
  - title: Pull Requests i integració
    score: 30 %
    levels:
      - Es fan commits directes a develop o main, sense PR.
      - Hi ha PR, però sense descripció, responsable ni revisió.
      - La majoria de PR tenen títol, descripció, responsable i revisió d'un altre membre, però no totes s'integren amb merge --squash.
      - PR amb títol, descripció, responsable i revisió d'un altre membre, i integració amb merge --squash.
  - title: Participació de tot l'equip
    score: 15 %
    levels:
      - Una sola persona fa pràcticament tots els commits.
      - La majoria de persones contribueix, de manera desigual.
      - Totes les persones contribueixen de manera raonable.
      - Contribució equilibrada i sostinguda durant tot el sprint.
///

!!! note "La participació en l'historial es pot valorar de manera individual si hi ha diferències notables dins de l'equip."


## PI-RA3: Participació i implicació

Aquest RA té el pes més gran i s'avalua de manera __individual__. Combina l'observació del
professorat durant les sessions amb l'autoavaluació i la coavaluació de l'equip.

/// rubric
levels:
  - Insuficient
  - Suficient
  - Notable
  - Excel·lent

criteria:
  - title: Assistència i treball a l'aula
    score: 20 %
    levels:
      - Absències freqüents o poca activitat durant les sessions.
      - Assisteix i treballa, però cal recordar-li les tasques.
      - Treballa de manera constant i aprofita les sessions.
      - A més, ajuda a mantindre el ritme de l'equip.
  - title: Assumpció de responsabilitats
    score: 25 %
    levels:
      - Evita les tasques o no completa les assignades.
      - Completa les tasques assignades amb retards.
      - Completa les tasques assignades en el termini previst.
      - A més, assumeix tasques addicionals i ajuda a desbloquejar-ne d'altres.
  - title: Comunicació amb l'equip
    score: 20 %
    levels:
      - No es comunica o genera conflictes sense resoldre'ls.
      - Es comunica quan se li demana.
      - Informa de l'estat de les seues tasques i dels bloquejos.
      - A més, escolta, aporta retroacció constructiva i facilita l'acord.
  - title: Presa de decisions i col·laboració
    score: 15 %
    levels:
      - No participa en les decisions o les imposa.
      - Participa de manera passiva.
      - Aporta idees i accepta les decisions de l'equip.
      - A més, justifica les propostes i busca el consens.
  - title: Autonomia i resolució de problemes
    score: 20 %
    levels:
      - Depén sempre del professorat.
      - Consulta recursos amb ajuda.
      - Investiga i resol la majoria de problemes per si mateix.
      - A més, comparteix el que aprén amb la resta de l'equip.
///

### Autoavaluació i coavaluació

Al final de cada sprint, cada persona valora la seua pròpia implicació i la de la resta de
l'equip, amb una puntuació de 0 a 10, en quatre aspectes: __responsabilitat__,
__qualitat de les aportacions__, __compliment de terminis__ i __actitud cap a l'equip__.

El professorat contrasta aquestes valoracions amb l'observació i amb les evidències
(_issues_, _commits_ i PR), i pot ajustar-les si hi ha divergències grans. La coavaluació
no pot suposar més del 30 % de la nota d'aquest RA.


## PI-RA4: Presentació

Avalua la presentació i la defensa oral de cada sprint. Els criteris de contingut,
estructura, suport visual i participació són comuns a tot l'equip. El llenguatge tècnic i
l'expressió oral es valoren de manera individual.

/// rubric
levels:
  - Insuficient
  - Suficient
  - Notable
  - Excel·lent

criteria:
  - title: "Contingut: funcionalitats de l'aplicació"
    description: Equip
    score: 20 %
    levels:
      - No es mostra cap funcionalitat, o les que es mostren no funcionen.
      - Mostra algunes funcionalitats, sense relacionar-les amb el backlog del sprint.
      - Mostra en funcionament les funcionalitats completades en el sprint i les relaciona amb el backlog.
      - A més, mostra l'aplicació desplegada i la comunicació amb les altres aplicacions de l'ecosistema.
  - title: "Contingut: solució tècnica"
    description: Equip
    score: 20 %
    levels:
      - No es mostra o hi ha errors greus de disseny.
      - Mostra les tecnologies i l'estructura del codi, sense justificar les decisions.
      - Explica l'arquitectura per capes, la base de dades i l'API REST.
      - A més, justifica les decisions i mostra les proves que en validen el funcionament.
  - title: Estructura i gestió del temps
    description: Equip
    score: 10 %
    levels:
      - Sense estructura, o no es respecta el temps.
      - Estructura bàsica; ajust parcial al temps.
      - Introducció, desenvolupament i conclusió clars; temps respectat.
      - A més, el ritme és àgil i inclou conclusions i properes passes.
  - title: Suport visual
    description: Equip
    score: 10 %
    levels:
      - Diapositives il·legibles, sobrecarregades o inexistents.
      - Diapositives llegibles, amb molt de text.
      - Disseny clar, amb imatges i diagrames adequats.
      - Disseny professional, coherent i que reforça el missatge.
  - title: Participació equilibrada
    description: Equip
    score: 5 %
    levels:
      - Només exposa una part de l'equip, o el temps no es reparteix.
      - Participen totes les persones, de manera molt desigual.
      - Participació equilibrada.
      - Transicions fluides i coordinades entre persones.
  - title: Llenguatge tècnic i domini del contingut
    description: Individual
    score: 25 %
    levels:
      - Termes incorrectes o vocabulari massa col·loquial; si se li pregunta, no respon o respon de manera errònia.
      - Terminologia correcta en general; respon parcialment les preguntes.
      - Terminologia precisa i registre formal; si se li pregunta, respon amb correcció i demostra comprensió.
      - Domini del vocabulari, definint els termes quan cal; respon amb precisió i amplia amb criteri tècnic.
  - title: Expressió oral
    description: Individual
    score: 10 %
    levels:
      - Llig les diapositives o és poc audible.
      - Exposa amb dubtes i dependència de les notes.
      - Fluïdesa, bona veu i contacte visual.
      - Naturalitat, seguretat i connexió amb l'audiència.
///

La resposta a preguntes forma part del criteri de llenguatge tècnic. Com que no hi ha prou
temps perquè tothom en responga, només es té en compte en les persones a qui se'ls ha preguntat.

!!! info "Si el professorat ho considera necessari, pot fer una prova de validació per a confirmar que cada persona entén i sap aplicar el que s'ha presentat."
