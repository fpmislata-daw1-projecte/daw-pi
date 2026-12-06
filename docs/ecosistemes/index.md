---
title: Ecosistemes d'aplicacions
icon: lucide/network
alias: ecosistemes
---

*[API]: Application Programming Interface
*[REST]: Representational State Transfer
*[HTTP]: Hypertext Transfer Protocol
*[HTTPS]: Hypertext Transfer Protocol Secure
*[JSON]: JavaScript Object Notation

# :lucide-network: Ecosistemes d'aplicacions
En el món real, una aplicació web rarament treballa aïllada: una botiga en línia
consulta l'estoc del seu proveïdor, sol·licita enviaments a una empresa de transport
i cobra a través d'un banc. Per a reproduir aquesta situació, el projecte s'organitza
en __ecosistemes__ d'aplicacions que es comuniquen entre elles.

La temàtica és __lliure__: cada ecosistema tria el negoci en què vol treballar.
Per a inspirar l'elecció, la pàgina [[ecosistemes-exemples|:lucide-lightbulb: Exemples d'ecosistemes]]
recull diverses propostes.

## Equips i ecosistemes
El projecte distingeix dos nivells d'agrupació de l'alumnat:

- __Equip__: grup de __2 o 3 persones__ que desenvolupa __una aplicació__ completa,
    amb la seua base de dades, el seu servidor i la seua interfície web.
- __Ecosistema__: grup de __2 o 3 equips__ les aplicacions dels quals representen
    negocis relacionats i es connecten entre elles.

Cada aplicació modela un negoci diferent dins del mateix ecosistema. Per exemple,
en un ecosistema de producció de mobles, un equip desenvolupa la botiga, un altre la
fàbrica i un altre l'empresa de transport.

{% include "./ecosistemes/components/_ecosistema.html" %}
/// figure-caption | #figure-ecosistema : Cada equip desenvolupa una aplicació completa, i els servidors de les aplicacions es comuniquen a través de les seues API REST.

Tal com mostra la [figura anterior](#figure-ecosistema), cada aplicació té la seua pròpia base de dades:
cap equip accedeix directament a la base de dades d'un altre equip. Si una aplicació
necessita una dada d'una altra, l'ha de demanar a través de l'API.

L'abast de l'aplicació depén de la mida de l'equip. Un equip de 3 persones ha
d'afegir un mòdul més que un equip de 2, és a dir, una entitat amb els seus casos
d'ús complets o una integració addicional amb una altra aplicació.

!!! info "La formació dels equips i dels ecosistemes es descriu en [[formacio-grups|:lucide-users: Formació dels equips]]."

## Comunicació entre aplicacions
Les aplicacions d'un ecosistema es comuniquen a través de les seues
[[estructura-client-servidor|:lucide-arrow-left-right: API REST]]. Quan una aplicació
necessita informació d'una altra, el seu servidor fa una petició HTTP al servidor de
l'altra aplicació, de la mateixa manera que ho fa la interfície web.

Per exemple, quan una persona usuària confirma una compra en la botiga, el servidor de
la botiga crea la comanda en la fàbrica:

```http
POST /api/comandes HTTP/1.1
Host: fabrica.example.com
Content-Type: application/json
X-API-Key: 7c1e4b2a-exemple

{
  "referencia": "BOT-0042",
  "producte": "TAULA-ROURE-180",
  "quantitat": 2
}
```

Aquesta comunicació és __síncrona__: l'aplicació que fa la petició espera la
resposta abans de continuar.

### Requisits d'integració
Perquè la integració siga real i equilibrada, cada aplicació ha de complir aquests requisits:

- __Exposar almenys un _endpoint___: l'aplicació ofereix almenys una ruta de la seua
    API pensada perquè la utilitze una altra aplicació de l'ecosistema.
- __Consumir almenys un _endpoint___: l'aplicació crida almenys una ruta d'una altra
    aplicació de l'ecosistema. No n'hi ha prou amb respondre peticions.
- __Funcionar de manera autònoma__: si l'altra aplicació no està disponible, el
    personal administrador ha de poder introduir les dades a mà. Així, el retard d'un
    equip no impedeix que la resta continue treballant.

Aquest últim requisit és important per a l'avaluació, perquè cada equip s'avalua
pel seu treball, independentment de l'estat de les altres aplicacions de l'ecosistema.

### Contracte de l'API
Un __contracte de l'API__ és el document en què els equips d'un ecosistema acorden
com es comunicaran les seues aplicacions. Per a cada _endpoint_ que s'exposa a un
altre equip, el contracte ha d'indicar:

- __Ruta i mètode__: la ruta i el mètode HTTP (`GET`, `POST`, `PUT` o `DELETE`).
- __Petició__: els paràmetres i el cos JSON que s'envien.
- __Resposta__: el cos JSON que es retorna i els codis d'estat possibles
    (`200`, `201`, `400`, `401`, `404`).

El contracte es redacta durant el __primer sprint__, perquè cada equip necessita
saber què pot demanar a la resta abans de començar a programar la integració.
Una vegada acordat, només es pot modificar amb l'acord de tots els equips de
l'ecosistema, ja que qualsevol canvi pot trencar les aplicacions que en depenen.

### Autenticació entre aplicacions
Els _endpoints_ que s'exposen a altres aplicacions no han d'estar oberts a qualsevol.
Per això, s'utilitza una __clau d'API__ (_API key_): una cadena secreta que identifica
l'aplicació que fa la petició, no la persona que la utilitza.

El funcionament és el següent:

1. L'aplicació servidora genera una clau per a cada aplicació client i la guarda
    en la seua base de dades.
2. L'aplicació client envia la clau en cada petició, dins de la capçalera `X-API-Key`.
3. L'aplicació servidora comprova la clau. Si falta o no és vàlida, respon amb el
    codi `401 Unauthorized`.

{% include "./ecosistemes/components/_api_key.html" %}
/// figure-caption | #figure-api-key : Petició entre la botiga i la fàbrica autenticada amb una clau d'API.

En la [figura anterior](#figure-api-key) es pot comprovar que la persona clienta mai no veu la clau:
només la coneixen els servidors de les dues aplicacions.

!!! warning "La clau d'API és un secret estàtic que no caduca: qui l'intercepte la pot reutilitzar. Per això, les peticions s'han de fer sempre per HTTPS."

### Proves de la integració
Durant el desenvolupament, l'aplicació de l'altre equip pot no estar disponible o
no estar acabada. Per això, el codi que fa les peticions a altres aplicacions s'ha de
provar amb [[proves|:lucide-flask-conical: objectes simulats (_mocks_)]] que
emulen les respostes acordades en el contracte.

La integració real entre les aplicacions desplegades és l'objectiu de l'__últim sprint__,
una vegada totes les aplicacions estan en producció.

{% include "./ecosistemes/components/_sprints.html" %}
/// figure-caption: Evolució de la integració al llarg dels sprints.
