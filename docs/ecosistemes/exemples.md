---
title: Exemples d'ecosistemes
icon: material/lightbulb-on-outline
alias: ecosistemes-exemples
---

# :material-lightbulb-on-outline: Exemples d'ecosistemes
Aquesta pàgina recull diverses propostes d'[[ecosistemes|:material-hub-outline: ecosistemes]]
per a inspirar l'elecció de la temàtica. No són tancades: cada ecosistema pot adaptar-les,
combinar-les o proposar-ne una de nova.

Cada proposta descriu les aplicacions que la formen, què gestiona cada una i com es
connecten entre elles. En els diagrames, cada fletxa indica __quina aplicació fa la
petició__ a quina altra, i l'etiqueta descriu per a què. Totes les propostes estan pensades
per a 3 equips, però també inclouen una versió reduïda per a ecosistemes de 2 equips.

!!! important "En la versió de 2 equips, cada aplicació també ha de cridar l'altra: no n'hi ha prou que una aplicació faça peticions i l'altra només responga."

## Cadena de producció
Aquesta proposta és la més genèrica, ja que reprodueix el recorregut d'un producte
des que es fabrica fins que arriba a la persona compradora. Està formada per tres aplicacions:

- __Botiga__: ven els productes a les persones clientes i gestiona el catàleg i les comandes.
- __Productor__: fabrica els productes a partir de matèries primeres i en controla l'estoc.
- __Transport__: porta el producte a la botiga o a la persona clienta i en fa el seguiment.

La Botiga fa les comandes al Productor. Quan la comanda està fabricada, el Productor
avisa la Botiga i sol·licita l'enviament al Transport. Finalment, la Botiga mostra
a la persona clienta el número de seguiment de l'enviament.

```mermaid
flowchart LR
    B["Botiga"] -- "crea comandes" --> P["Productor"]
    P -- "avisa que està llesta" --> B
    P -- "sol·licita l'enviament" --> T["Transport"]
    B -- "consulta el seguiment" --> T
```
/// figure-caption: Connexions de l'ecosistema de cadena de producció.

__Versió de 2 equips__: Botiga i Productor. La Botiga fa comandes al Productor i
el Productor avisa la Botiga quan cada comanda està fabricada.

### Adaptacions
La cadena de producció es pot adaptar a molts negocis diferents. Cada adaptació
afegeix una __regla de negoci pròpia__ que la fa diferent de la resta:

- __Mobles__: botiga de mobles, fàbrica i transport. Els mobles es fabriquen
    a comanda i cada moble consumeix materials (fusta, vidre, ferramenta), de manera
    que la fàbrica ha de comprovar que en té prou abans d'acceptar la comanda.
- __Llibres__: llibreria, editorial i distribuïdora. L'editorial imprimeix els llibres
    per tirades, i quan s'esgota una tirada la llibreria no pot demanar més exemplars
    fins que se n'imprimisca una de nova.
- __Roba personalitzada__: botiga en línia, taller d'estampació i transport. Cada comanda
    porta un disseny, una talla i un color, i el taller descompta les samarretes
    llises del seu estoc.
- __Forn i pastisseria__: pastisseria, obrador i repartiment. Els productes tenen data
    de caducitat i els encàrrecs es fan per a un dia concret, com ara un pastís d'aniversari.
- __Cervesa artesana__: bar o tenda, fàbrica de cervesa i distribució. La cervesa es
    produeix per lots, amb un número i una data d'embotellament, i les comandes es fan per caixes.
- __Bicicletes a mida__: botiga, taller de muntatge i transport. La persona clienta tria
    el quadre, les rodes i els components, i el taller valida que siguen compatibles
    i que n'hi haja estoc.
- __Ordinadors a mida__: botiga, muntador i transport. Funciona igual que les bicicletes,
    però amb components informàtics (processador, placa base, memòria) i la compatibilitat
    entre ells.
- __Impressió 3D__: botiga de figures, granja d'impressores i transport. El temps
    d'impressió depén de la mida de la figura, i el productor assigna cada comanda a
    una impressora lliure.

## Restauració
Aquesta proposta gira al voltant d'un restaurant que, a més de servir en sala,
compra els ingredients i ofereix menjar a domicili:

- __Restaurant__: gestiona la carta, les reserves de taula i les comandes.
- __Proveïdor d'aliments__: gestiona els productes, l'estoc i les comandes dels restaurants.
- __Repartiment a domicili__: gestiona les persones repartidores i les entregues.

El Restaurant demana els ingredients al Proveïdor, que en descompta l'estoc.
D'altra banda, les comandes a domicili del Restaurant passen al Repartiment, que
n'assigna l'entrega a una persona repartidora.

```mermaid
flowchart LR
    R["Restaurant"] -- "demana ingredients" --> P["Proveïdor d'aliments"]
    R -- "envia les comandes<br/>a domicili" --> D["Repartiment a domicili"]
```
/// figure-caption: Connexions de l'ecosistema de restauració.

__Versió de 2 equips__: Restaurant i Proveïdor. El Restaurant fa comandes al Proveïdor
i en consulta l'estoc, i el Proveïdor consulta en el Restaurant l'adreça i l'horari d'entrega.

## Esdeveniments
Aquesta proposta reprodueix l'organització de concerts, des de la reserva del recinte
fins a la venda d'entrades:

- __Promotora__: gestiona els artistes i els concerts.
- __Venda d'entrades__: gestiona les entrades i les compres.
- __Recinte__: gestiona les sales, l'aforament i el calendari.

La Promotora reserva una data en el Recinte per a cada concert. La Venda d'entrades
publica els concerts de la Promotora i consulta l'aforament del Recinte per a no
vendre més entrades de les permeses.

```mermaid
flowchart LR
    Pr["Promotora"] -- "reserva una data" --> R["Recinte"]
    V["Venda d'entrades"] -- "consulta els concerts" --> Pr
    V -- "consulta l'aforament" --> R
```
/// figure-caption: Connexions de l'ecosistema d'esdeveniments.

__Versió de 2 equips__: Venda d'entrades i Recinte. La Venda d'entrades consulta
l'aforament i el Recinte consulta les entrades venudes per a controlar l'accés.

## Esport
Aquesta proposta connecta una lliga esportiva amb les instal·lacions on es juguen
els partits i amb una botiga d'equipacions:

- __Lliga__: gestiona els equips, els jugadors i jugadores, els partits i la classificació.
- __Instal·lacions__: gestiona les pistes i les seues reserves.
- __Botiga esportiva__: gestiona les equipacions i les comandes.

La Lliga reserva les pistes on es juguen els partits. A més, els clubs de la Lliga
encarreguen les equipacions a la Botiga esportiva.

```mermaid
flowchart LR
    L["Lliga"] -- "reserva pistes" --> I["Instal·lacions"]
    L -- "encarrega equipacions" --> B["Botiga esportiva"]
```
/// figure-caption: Connexions de l'ecosistema d'esport.

__Versió de 2 equips__: Lliga i Instal·lacions. La Lliga reserva pistes i les
Instal·lacions consulten el calendari de partits.

## Taller mecànic
Aquesta proposta reprodueix el servei d'un taller de reparació de vehicles:

- __Taller__: gestiona els vehicles, les persones clientes i les ordres de reparació.
- __Recanvis__: gestiona les peces, l'estoc i les comandes dels tallers.
- __Grua__: gestiona els serveis de remolc i els vehicles grua.

El Taller demana les peces a Recanvis, que en descompta l'estoc. Quan un vehicle
s'avaria en carretera, la Grua el porta al Taller i hi crea l'ordre de reparació.

```mermaid
flowchart LR
    T["Taller"] -- "demana peces" --> R["Recanvis"]
    G["Grua"] -- "crea l'ordre<br/>de reparació" --> T
```
/// figure-caption: Connexions de l'ecosistema de taller mecànic.

__Versió de 2 equips__: Taller i Recanvis. El Taller demana peces i Recanvis
consulta les ordres de reparació per a reservar-ne les peces.

## Coworking
Aquesta proposta gira al voltant d'un espai de treball compartit que lloga
espais a diverses empreses:

- __Coworking__: gestiona els espais, les sales i les reserves.
- __Gestor d'empreses__: gestiona les empreses, el seu personal i els contractes de lloguer.
- __Control d'accés__: gestiona les targetes i els registres d'entrada i d'eixida.

El Gestor d'empreses contracta espais en el Coworking. Quan algú intenta entrar,
el Control d'accés comprova en el Gestor d'empreses si té un contracte actiu i en
el Coworking si té una reserva.

```mermaid
flowchart LR
    G["Gestor d'empreses"] -- "contracta espais" --> C["Coworking"]
    A["Control d'accés"] -- "comprova el contracte" --> G
    A -- "comprova la reserva" --> C
```
/// figure-caption: Connexions de l'ecosistema de coworking.

__Versió de 2 equips__: Coworking i Gestor d'empreses. El Gestor reserva espais
i el Coworking valida que l'empresa té un contracte actiu.

## Turisme
Aquesta proposta reprodueix la contractació d'un viatge a través d'una agència:

- __Hotel__: gestiona les habitacions i les reserves.
- __Lloguer de cotxes__: gestiona els vehicles i els lloguers.
- __Agència de viatges__: gestiona els paquets turístics i les persones clientes.

L'Agència de viatges consulta la disponibilitat de l'Hotel i del Lloguer de cotxes
i hi fa les reserves de cada paquet.

```mermaid
flowchart LR
    A["Agència de viatges"] -- "consulta i reserva<br/>habitacions" --> H["Hotel"]
    A -- "consulta i reserva<br/>vehicles" --> L["Lloguer de cotxes"]
```
/// figure-caption: Connexions de l'ecosistema de turisme.

__Versió de 2 equips__: Agència de viatges i Hotel. L'Agència consulta la disponibilitat
i reserva, i l'Hotel consulta les dades de la persona clienta de l'agència.

## Mercat local
Aquesta proposta inclou un banc, que permet treballar amb diners i saldos:

- __Botiga de productors__: gestiona els productes de proximitat i les comandes.
- __Banc__: gestiona els comptes, els moviments i les transferències.
- __Transport__: gestiona els enviaments i el seu seguiment.

La Botiga cobra cada comanda amb una transferència al Banc, que la denega si el
compte no té prou saldo. Després, la Botiga sol·licita l'enviament al Transport.

```mermaid
flowchart LR
    B["Botiga de productors"] -- "cobra amb<br/>una transferència" --> Bn["Banc"]
    B -- "sol·licita l'enviament" --> T["Transport"]
```
/// figure-caption: Connexions de l'ecosistema de mercat local.

El Banc és l'aplicació amb més lògica de negoci pura (saldos, validacions,
moviments), i per això és adequada per a un equip que vulga aprofundir en la capa
de domini i en les proves.

__Versió de 2 equips__: Botiga de productors i Banc. La Botiga cobra amb transferències
i el Banc consulta les dades del comerç.

## Videojocs
Aquesta proposta connecta una plataforma de venda de videojocs amb dues comunitats
que en depenen:

- __Plataforma de venda__: gestiona els jocs, les compres i la biblioteca de cada persona usuària.
- __Ressenyes__: gestiona les valoracions i els comentaris.
- __Tornejos__: gestiona les inscripcions, les partides i el rànquing.

Ressenyes i Tornejos comproven en la Plataforma que la persona usuària té el joc
abans de deixar-la valorar-lo o inscriure's en un torneig.

```mermaid
flowchart LR
    R["Ressenyes"] -- "comprova que<br/>té el joc" --> P["Plataforma de venda"]
    T["Tornejos"] -- "comprova que<br/>té el joc" --> P
```
/// figure-caption: Connexions de l'ecosistema de videojocs.

__Versió de 2 equips__: Plataforma de venda i Tornejos. Tornejos valida que la persona
usuària té el joc i la Plataforma mostra els tornejos de cada joc.
