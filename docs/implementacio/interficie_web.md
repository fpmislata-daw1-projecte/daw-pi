---
title: Interfície web
icon: lucide/app-window
alias: interficie-web
---

*[API]: Application Programming Interface
*[HTTP]: Hypertext Transfer Protocol
*[JSON]: JavaScript Object Notation
*[DOM]: Document Object Model

# :lucide-app-window: Interfície web
La interfície web és el client de l'aplicació: la part que veu i utilitza la persona
usuària. Per molt completa que siga la lògica del servidor, és a través de la interfície
que es percep la qualitat de l'aplicació. Per això, ha de ser __moderna__, __fàcil
d'utilitzar__ i __responsiva__, i ha de comunicar-se amb el servidor a través de
l'[[estructura-client-servidor|:lucide-arrow-left-right: API REST]].

## Tecnologies
La interfície es construeix amb les tres tecnologies bàsiques del web, cadascuna amb una
responsabilitat diferent:

- __:simple-html5: HTML__: estructura el contingut de cada pàgina amb etiquetes semàntiques.
- __:simple-css: CSS__: dona estil a la interfície i defineix com es distribueixen i
    s'adapten els elements a la pantalla.
- __:simple-typescript: TypeScript__: implementa la lògica de la interfície, com la
    interacció amb la persona usuària o les peticions a l'API.

## Requisits de la interfície
Abans de maquetar cap pantalla, cal dissenyar-ne un __prototip__ (_mockup_): un esbós que
mostra quina informació i quines accions conté cada pantalla. Dissenyar primer i maquetar
després evita haver de refer pantalles senceres quan es detecta que falta informació o que
la navegació no té sentit.

La interfície resultant ha de ser __responsiva__, és a dir, s'ha d'adaptar a les mides de
pantalla de diferents dispositius, com mòbils, tauletes i ordinadors.

També ha de mantindre una __imatge visual coherent__ en totes les pantalles, amb els
mateixos colors, tipografies i espaiats, i seguir criteris bàsics d'__accessibilitat__,
com un contrast suficient o textos alternatius en les imatges. Per a aconseguir-ho sense
repetir codi, els estils comuns s'han de definir una sola vegada i reutilitzar-se.

Finalment, la interfície pot incorporar __transicions i animacions__ que milloren
l'experiència d'usuari, per exemple, per a indicar que una acció s'està processant.
Cal utilitzar-les amb mesura: una animació ha d'aportar informació, no distraure.

## Consum de l'API des del client
Cada vegada que la interfície necessita dades, segueix el mateix procés:

1. Fa una __petició HTTP__ a l'API REST del servidor per a obtenir o enviar dades.
2. Comprova el __codi d'estat__ de la resposta. Si indica un error, mostra a la persona
    usuària un missatge que explique què ha passat.
3. Converteix la resposta JSON en __objectes de TypeScript__.
4. __Actualitza la interfície__ modificant el DOM, sense necessitat de recarregar la pàgina.
