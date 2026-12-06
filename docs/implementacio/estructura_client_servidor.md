---
title: Estructura client-servidor
icon: lucide/arrow-left-right
alias: estructura-client-servidor
---

*[API]: Application Programming Interface
*[REST]: Representational State Transfer
*[HTTP]: Hypertext Transfer Protocol
*[JSON]: JavaScript Object Notation

# :lucide-arrow-left-right: Estructura client-servidor
Hui en dia, la majoria de les aplicacions es dissenyen amb una __estructura
client-servidor__, que separa l'aplicació en dues parts:

- __Client__: la part que utilitza la persona usuària, com una pàgina web en el navegador
    o una aplicació mòbil.
- __Servidor__: la part que processa les peticions, aplica la lògica de negoci, guarda les
    dades i retorna la informació que el client necessita.

Un mateix servidor pot atendre clients molt diferents. Per això, el servidor no es
comunica amb cada client d'una manera pròpia, sinó per mitjà d'una __API REST__: una
interfície estàndard, basada en HTTP, que qualsevol client pot utilitzar independentment
de la tecnologia amb què estiga fet.

## Funcionament d'una API REST
Cada interacció entre el client i el servidor segueix el mateix cicle de petició i resposta:

1. __Petició__: el client envia una petició HTTP a una ruta del servidor (_endpoint_),
    com `/api/productes`. El mètode HTTP indica l'acció que vol fer: `GET` per a consultar,
    `POST` per a crear, `PUT` per a modificar i `DELETE` per a eliminar.
2. __Processament__: el servidor rep la petició, comprova que el client hi té accés i
    executa l'acció corresponent.
3. __Resposta__: el servidor retorna una resposta HTTP amb un __codi d'estat__, que indica
    si l'operació ha anat bé (`200 OK`) o no (`404 Not Found`), i, si cal, les dades
    sol·licitades en format __JSON__, un format de text lleuger i fàcil de llegir.

{% include "./implementacio/components/_client_servidor.html" %}
/// figure-caption | #figure-client-servidor : Diversos clients es comuniquen amb el mateix servidor a través de la seua API REST.

Tal com mostra la [figura anterior](#figure-client-servidor), el client no accedeix mai
directament a la base de dades: sempre ho fa a través del servidor, que és qui decideix
què es pot fer amb les dades.

## Client i servidor en aquest projecte
En aquest projecte, el client i el servidor es desenvolupen per separat, cadascun amb les
seues pròpies tecnologies.

El __:lucide-monitor: client__ és una aplicació web feta amb __:simple-html5: HTML__,
__:simple-css: CSS__ i __:simple-typescript: TypeScript__. S'encarrega de mostrar la
interfície, recollir i validar les dades que introdueix la persona usuària, enviar les
peticions a l'API REST i actualitzar la pàgina amb les dades que rep. La seua organització
es descriu en la pàgina [[interficie-web|:lucide-app-window: Interfície web]].

El __:lucide-server: servidor__ és una API REST feta amb __:simple-spring: Spring__.
S'encarrega d'exposar els _endpoints_, aplicar la lògica de negoci, gestionar l'accés a la
[[bd|:lucide-database: base de dades]] i retornar les dades en format JSON. La seua
organització interna es descriu en l'[[arquitectura|:lucide-layers: Arquitectura per capes]].

### El servidor com a client
Dins d'un [[ecosistemes|:lucide-network: ecosistema]], el servidor d'una aplicació
també actua com a __client__ d'altres aplicacions. Per exemple, quan la botiga crea una
comanda en la fàbrica, el servidor de la botiga envia una petició HTTP a l'API REST de la
fàbrica, igual que ho faria un navegador.

Per això, l'API REST de cada aplicació ha d'atendre dos tipus de clients: la seua pròpia
interfície web i els servidors de les altres aplicacions de l'ecosistema.
