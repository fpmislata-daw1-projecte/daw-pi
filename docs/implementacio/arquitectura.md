---
title: Arquitectura per capes
icon: lucide/layers
alias: arquitectura
---

*[DAO]: Data Access Object
*[API]: Application Programming Interface
*[REST]: Representational State Transfer
*[HTTP]: Hypertext Transfer Protocol
*[JSON]: JavaScript Object Notation
*[SQL]: Structured Query Language

# :lucide-layers: Arquitectura per capes
El servidor és el nucli de l'aplicació, ja que gestiona tota la lògica de negoci i
l'accés a les dades. A mesura que l'aplicació creix, si tot aquest codi es barreja, cada
canvi resulta més difícil i arriscat. Per a evitar-ho, el servidor s'ha d'organitzar en
una __arquitectura per capes__: una manera d'estructurar el codi en què cada capa té una
única responsabilitat i només es comunica amb la capa immediatament inferior.

## Capes de l'arquitectura
El servidor s'organitza en tres capes. Una petició les travessa de dalt a baix, i la
resposta torna pel mateix camí en sentit contrari.

{% include "./implementacio/components/_arquitectura.html" %}
/// figure-caption | #figure-arquitectura : Recorregut d'una petició per les capes del servidor.

### Controladors
La capa de __controladors__ és la cara visible del servidor. Defineix les rutes
(_endpoints_) de l'API REST, com `/api/productes`, i és el punt d'entrada de totes les
peticions.

Quan arriba una petició, el controlador n'extrau les dades (els paràmetres de la URL, el
cos JSON o les capçaleres), crida la funció corresponent de la capa de domini i retorna
una resposta amb el codi d'estat HTTP adequat, com `200`, `201`, `400`, `404` o `500`.
El controlador no decideix res sobre el negoci: només tradueix entre HTTP i el domini.

### Domini
La capa de __domini__ és el cervell de l'aplicació. Ací resideix la lògica de negoci, és a
dir, les regles que decideixen què es pot fer i què no. Per exemple, és la capa que
comprova que no es pot fer una comanda d'un producte sense estoc.

Aquesta capa conté dos tipus de classes:

- __Entitats__: representen els objectes de negoci de l'aplicació, com un producte o una
    comanda.
- __Serveis__: contenen la lògica de negoci. Validen les dades, les processen (filtrar,
    ordenar, transformar), coordinen operacions que impliquen diverses entitats i criden
    la capa de persistència per a llegir o guardar informació.

### Persistència
La capa de __persistència__ és l'única que té permís per a parlar amb la base de dades. El
seu objectiu és amagar a la resta de l'aplicació com i on es guarden les dades, de manera
que el domini no ha de saber si una dada està en :simple-mariadb: MariaDB o en
:simple-mongodb: MongoDB.

Aquesta capa conté tres tipus de classes:

- __Repositoris__: ofereixen al domini les operacions disponibles sobre cada entitat.
- __DAO__: executen les consultes en la base de dades concreta, amb SQL en MariaDB o amb
    consultes de documents en MongoDB.
- __RowMappers__: converteixen el resultat d'una consulta en entitats del domini.

Els detalls de cadascuna es descriuen en la pàgina [[bd|:lucide-database: Base de dades]].

## Importància de les interfícies
Dins d'una arquitectura per capes, les interfícies actuen com un __contracte__ entre les
diferents capes: defineixen __què__ fa un component sense determinar __com__ ho fa. Per
això, en la [figura anterior](#figure-arquitectura) els serveis i els repositoris es
representen amb una interfície i la seua implementació.

Aquesta separació aporta tres avantatges:

- __Desacoblament__: la implementació de cada capa és independent de les altres, i es pot
    canviar sense afectar la resta del sistema.

    > Si es vol canviar la base de dades de MariaDB a MongoDB, només cal modificar la capa
    > de persistència.

- __Facilitat per a fer proves__: es pot substituir una implementació real per un
    [[proves|:lucide-flask-conical: objecte simulat (_mock_)]] que emula el seu
    comportament, per a provar cada capa de manera aïllada.
- __Inversió de dependències__: seguint els principis SOLID, les capes superiors no depenen
    de les implementacions de les capes inferiors, sinó de les seues interfícies. Així, els
    canvis o les migracions de tecnologia tenen un impacte mínim.
