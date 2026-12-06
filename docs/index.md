---
title: Inici
icon: lucide/house
landing: true
---

/// html | div.landing-hero
CIPFP Mislata · Desenvolupament d'Aplicacions Web
{ .eyebrow }

# :lucide-globe: Projecte Intermodular de 1r de DAW

Projecte intermodular de 1r de __Desenvolupament d'Aplicacions Web (DAW1)__: disseny i implementació d'una aplicació web completa des de zero.
{ .subtitle }

[:lucide-target: Objectius](#objectius){ .md-button .md-button--primary }
[:lucide-calendar: Calendari](./calendari/index.md){ .md-button }
[:lucide-book: Programació didàctica](./programacio/index.md){ .md-button }
{ .actions }
///

*[DAW]: Desenvolupament d'Aplicacions Web

## Descripció

El projecte consisteix a desenvolupar __una aplicació web completa des de zero__. És
l'oportunitat de posar en pràctica, en un mateix treball, els coneixements dels diferents
mòduls del curs i de viure el procés sencer d'un desenvolupament: des del disseny de la base
de dades fins a la posada en producció.

L'alumnat treballa en __equips de 2 o 3 persones__, i cada equip desenvolupa la seua pròpia
aplicació. A més, els equips s'agrupen en [[ecosistemes|:lucide-network: ecosistemes]]:
conjunts de 2 o 3 equips que desenvolupen aplicacions de negocis relacionats, com una botiga
i la fàbrica que li subministra els productes, i que es comuniquen entre elles.

Cada aplicació està formada per una __base de dades__, un __servidor__ que conté la lògica
de negoci i una __interfície web__ que utilitzen les persones usuàries. Una vegada
implementada, l'aplicació s'ha de desplegar en un servidor perquè estiga disponible en un
entorn real.

El treball s'organitza amb la metodologia àgil [[scrum|:octicons-iterations-16: Scrum]], és
a dir, en cicles curts de treball anomenats _sprints_. Al final de cada _sprint_, cada equip
presenta a la resta de la classe els avanços que ha aconseguit.

## Objectius

Més enllà de l'aplicació resultant, el projecte persegueix aquests objectius:

- __Habilitats tècniques__: aplicar les tècniques i les ferramentes del desenvolupament
    d'aplicacions web en un projecte real.
- __Visió de conjunt__: reconéixer com es relacionen els continguts dels diferents mòduls
    i recórrer el procés complet de desenvolupament d'una aplicació web senzilla.
- __Treball en equip__: col·laborar i coordinar-se amb altres persones, tant dins de l'equip
    com amb els altres equips de l'ecosistema.
- __Comunicació__: negociar, resoldre conflictes i presentar els resultats del treball
    davant d'altres persones.

## Desenvolupament del projecte

El projecte avança en una sèrie d'etapes, cadascuna documentada en una pàgina d'aquest lloc.
Conéixer-les des del principi ajuda a entendre per què es demana cada cosa i en quin moment:

1. __Formació dels equips__: el professorat forma els equips i els agrupa en ecosistemes.
    Cada equip redacta un contracte d'equip amb les seues normes de funcionament.
    Vegeu [[formacio-grups|:lucide-users: Formació dels equips]].
2. __Elecció de la temàtica__: els equips de cada ecosistema trien el negoci en què treballaran
    i decideixen quina aplicació desenvolupa cada equip.
    Vegeu [[ecosistemes-exemples|:lucide-lightbulb: Exemples d'ecosistemes]].
3. __Contracte de l'API__: els equips de l'ecosistema acorden com es comunicaran les seues
    aplicacions, perquè cada equip sàpiga què pot demanar a la resta abans de programar.
    Vegeu [[ecosistemes|:lucide-network: Ecosistemes d'aplicacions]].
4. __Desenvolupament per _sprints___: cada equip dissenya i implementa la seua aplicació
    seguint les pràctiques de [[scrum|:octicons-iterations-16: Scrum]] i del
    [[control-versions|:lucide-git-branch: control de versions]].
5. __Integració__: una vegada les aplicacions funcionen per separat, es connecten entre elles
    per mitjà de les API acordades.
6. __Desplegament__: cada equip posa la seua aplicació en producció.
    Vegeu [[desplegament|:lucide-cloud-upload: Desplegament]].

## Tecnologies

El projecte es desenvolupa amb les tecnologies i ferramentes següents:

/// html | div.grid.cards
- :material-language-java:{ .lg .middle } __[Java][java]__

    ---

    Llenguatge de programació per a la part del servidor.

- :simple-spring:{ .lg .middle } __[Spring][spring]__

    ---

    Framework per a Java que facilita el desenvolupament d'aplicacions web.

- :simple-junit5:{ .lg .middle } __[JUnit5][junit5]__

    ---

    Llibreria per realitzar proves en Java.

- :simple-html5:{ .lg .middle } __[HTML][html]__ i :simple-css:{ .lg .middle } __[CSS][css]__

    ---

    Per crear l'estructura i donar estil a les vistes i pàgines de l'aplicació.

- :simple-typescript:{ .lg .middle } __[TypeScript][typescript]__

    ---

    Superconjunt de JavaScript amb tipatge estàtic, per implementar la lògica de la interfície web.

- :simple-mariadb:{ .lg .middle } __[MariaDB][mariadb]__

    ---

    Sistema gestor de bases de dades relacional.

- :simple-mongodb:{ .lg .middle } __[MongoDB][mongodb]__

    ---

    Sistema gestor de bases de dades NoSQL orientat a documents.

- :simple-docker:{ .lg .middle } __[Docker][docker]__

    ---

    Plataforma per a desenvolupar, desplegar i executar aplicacions en contenidors.

- :simple-proxmox:{ .lg .middle } __[Proxmox][proxmox]__

    ---

    Plataforma de virtualització del centre on es desplega l'aplicació.

- :material-aws:{ .lg .middle } __[Amazon Web Services][aws]__

    ---

    Plataforma en el núvol on desplegar l'aplicació com a ampliació.

- :simple-git:{ .lg .middle } __[Git][git]__

    ---

    Sistema de control de versions per a la gestió del codi font.

- :simple-github:{ .lg .middle } __[GitHub][github]__

    ---

    Plataforma per a l'allotjament de repositoris Git.

- :octicons-table-16:{ .lg .middle } __[GitHub Projects][github-projects]__

    ---

    Ferramenta de seguiment de les tasques i d'organització del projecte.
///

[java]: https://www.java.com/
[spring]: https://spring.io/
[junit5]: https://junit.org/junit5/
[html]: https://developer.mozilla.org/es/docs/Web/HTML
[css]: https://developer.mozilla.org/es/docs/Web/CSS
[typescript]: https://www.typescriptlang.org/
[mariadb]: https://mariadb.org/
[mongodb]: https://www.mongodb.com/
[docker]: https://www.docker.com/
[proxmox]: https://www.proxmox.com/
[aws]: https://aws.amazon.com/
[git]: https://git-scm.com/
[github]: https://github.com
[github-projects]: https://docs.github.com/es/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects

## Requeriments mínims

Independentment de la temàtica triada, cada aplicació ha de complir uns requeriments mínims,
que són els que es tenen en compte en l'[[avaluacio|:lucide-clipboard-check: avaluació]]:

- __Base de dades__: dissenyar i implementar una base de dades relacional en
    :simple-mariadb: MariaDB i utilitzar :simple-mongodb: MongoDB per a les dades amb una
    estructura més flexible.
- __Arquitectura__: organitzar el servidor en una arquitectura per capes.
- __Proves__: escriure proves unitàries i d'integració dels components de l'aplicació.
- __Interfície web__: oferir una interfície web amb un disseny modern i responsiu.
- __Integració__: comunicar l'aplicació amb almenys una altra aplicació de l'ecosistema.
- __Control de versions__: treballar en equip amb una estratègia de ramificació de Git.
- __Desplegament__: desplegar l'aplicació en el servidor :simple-proxmox: Proxmox del centre.
