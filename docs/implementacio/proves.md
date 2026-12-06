---
title: Proves del programari
icon: lucide/flask-conical
alias: proves
---

*[HTTP]: Hypertext Transfer Protocol
*[API]: Application Programming Interface

# :lucide-flask-conical: Proves del programari
Les __proves del programari__ són programes que comproven automàticament que el codi de
l'aplicació funciona com s'espera. Escriure-les requereix temps, però el retornen amb
escreix: cada vegada que es fa un canvi, n'hi ha prou amb executar-les per a saber si s'ha
trencat alguna cosa que abans funcionava.

A més, les proves serveixen per a comprovar que el codi compleix els requisits establerts.
Així, l'equip pot modificar i millorar el codi amb la confiança que, si les proves passen,
el comportament de l'aplicació continua sent el correcte.

## Tipus de proves
L'[[arquitectura|:lucide-layers: arquitectura per capes]] del servidor facilita provar
cada part per separat i també el conjunt. Per això, el projecte demana dos tipus de proves:

- __Proves unitàries__: comproven cada component de manera aïllada, com un servei de la
    capa de domini o un repositori de la capa de persistència. Les dependències del
    component es substitueixen per objectes simulats, de manera que, si la prova falla,
    l'error només pot estar en el component provat.
- __Proves d'integració__: comproven que diversos components funcionen correctament quan
    treballen junts, com un servei amb el seu repositori i una base de dades real.

## Ferramentes de proves
Les proves del projecte s'escriuen amb aquestes ferramentes:

- __[:simple-junit5: JUnit 5][junit5]__: la llibreria que permet escriure i executar les
    proves en Java.
- __[Mockito][mockito]__: una llibreria per a crear __objectes simulats__ (_mocks_), que
    imiten el comportament d'un component real. Per exemple, per a provar un servei sense
    dependre de la base de dades, es pot simular el repositori i indicar quines dades ha
    de retornar.
- __[:simple-h2database: H2 Database][h2]__: una __base de dades en memòria__ que es crea en
    començar les proves i desapareix en acabar. Permet provar els components que accedeixen
    a la base de dades sense dependre d'un servidor real, de manera més ràpida i sense
    alterar les dades de desenvolupament.

[junit5]: https://junit.org/junit5/
[mockito]: https://site.mockito.org/
[h2]: https://www.h2database.com/html/main.html

## Proves de la comunicació amb altres aplicacions
Les crides a les API dels altres equips de l'[[ecosistemes|:lucide-network: ecosistema]]
presenten una dificultat afegida: durant bona part del projecte, l'altra aplicació pot no
estar acabada o no estar disponible. Per això, aquestes proves no poden dependre de
l'aplicació real.

La solució és la mateixa que amb la base de dades. El codi que fa les peticions HTTP a una
altra aplicació s'encapsula en una classe pròpia amb la seua interfície, i en les proves es
substitueix per un objecte simulat amb Mockito. Aquest objecte retorna les respostes que
s'han acordat en el contracte de l'API, incloses les respostes d'error, i permet comprovar
com reacciona l'aplicació en cada cas.
