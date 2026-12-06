---
title: Base de dades
icon: lucide/database
alias: bd
---

*[SGBD]: Sistema Gestor de Bases de Dades
*[DAO]: Data Access Object
*[SQL]: Structured Query Language

# :lucide-database: Base de dades
La base de dades és on l'aplicació guarda tota la seua informació. Una __base de dades ben
dissenyada__ és fonamental per a garantir la integritat i la coherència de les dades i el
bon rendiment de l'aplicació, sobretot quan diverses persones usuàries hi accedeixen alhora.

## Disseny de la base de dades
Abans de començar a programar, cal dissenyar la base de dades. Un error de disseny
detectat tard obliga a modificar moltes parts del codi, mentre que corregir-lo sobre el
paper és immediat.

El disseny es fa en dues passes:

1. __Model relacional__: identificar les entitats del sistema, els seus atributs i les
    relacions entre elles, i definir les __claus primàries__ i les __claus foranes__ que
    garanteixen la integritat referencial.
2. __Normalització__: revisar l'estructura de les taules per a evitar redundàncies i
    anomalies en la inserció, la modificació o l'eliminació de dades.

## Sistemes gestors de bases de dades
L'aplicació ha d'utilitzar __dos sistemes gestors de bases de dades__ (SGBD) diferents,
cadascun per al tipus de dades a què millor s'adapta. Combinar-los és habitual en les
aplicacions reals i permet conéixer els avantatges de cada model.

:simple-mariadb: __MariaDB__ és una base de dades __relacional__. Guarda les dades en taules
amb una estructura fixa i garanteix la integritat referencial entre elles. Per això, és
adequada per a les dades principals de l'aplicació, com les persones usuàries, els
productes o les comandes, que estan molt relacionades entre si i necessiten consultes
complexes.

:simple-mongodb: __MongoDB__ és una base de dades __NoSQL orientada a documents__. Guarda
cada registre com un document JSON, que no ha de seguir una estructura fixa. Per això, és
adequada per a les dades amb una estructura variable o que creixen molt, com els registres
d'activitat, l'historial de canvis d'una comanda o les valoracions dels productes.

!!! important "Cada equip ha de decidir quines dades de la seua aplicació guarda en MongoDB i justificar per què s'adapten millor a una base de dades orientada a documents."

## Accés a les dades des del servidor
Seguint l'[[arquitectura|:lucide-layers: arquitectura per capes]], l'accés a les dades es
fa exclusivament des de la capa de __persistència__, que s'organitza en tres tipus de
classes:

- __Repositoris__: defineixen les operacions disponibles sobre cada entitat, com crear,
    consultar, actualitzar o eliminar. Per a la resta de l'aplicació, és indiferent si les
    dades estan en MariaDB o en MongoDB.
- __DAO__: implementen l'accés a una base de dades concreta. Els DAO de MariaDB executen
    sentències SQL amb :simple-spring: __Spring JDBC__, mentre que els de MongoDB executen
    consultes de documents amb el __driver de MongoDB__.
- __RowMappers__: converteixen cada resultat d'una consulta en una entitat del domini. En
    MariaDB, cada resultat és una fila d'una taula, i en MongoDB, un document.

!!! note "El nom _RowMapper_ ve de Spring JDBC, on cada resultat és una fila (_row_). Per a MongoDB s'utilitza el mateix nom per coherència, encara que el que es converteix siga un document."
