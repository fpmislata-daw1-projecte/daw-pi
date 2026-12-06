---
title: Exemples d'ecosistemes
icon: lucide/lightbulb
alias: ecosistemes-exemples
---

# :lucide-lightbulb: Exemples d'ecosistemes
Aquesta pàgina recull diverses propostes d'[[ecosistemes|:lucide-network: ecosistemes]]
per a inspirar l'elecció de la temàtica. No són tancades: cada ecosistema pot adaptar-les,
combinar-les o proposar-ne una de nova.

Cada proposta descriu les aplicacions que la formen i què gestiona cadascuna. A
continuació, recull __totes les comunicacions possibles__ entre les aplicacions, en els
dos sentits. No cal implementar-les totes: cada ecosistema tria les que vol incloure en el
seu contracte de l'API, sempre que cada aplicació complisca els
[requisits d'integració](index.md#requisits-dintegracio).

En els diagrames, cada fletxa indica __quina aplicació fa la petició__ a quina altra, i
l'etiqueta descriu per a què. Totes les propostes estan pensades per a 3 equips, però
també inclouen una versió reduïda per a ecosistemes de 2 equips.

!!! important "Moltes comunicacions necessiten identificar el mateix element en les dues aplicacions, com una persona, una comanda o un producte. El contracte de l'API ha de fixar quin identificador comú s'utilitza en cada cas, per exemple, el correu electrònic d'una persona o el codi d'un producte."

## Cadena de producció
Aquesta proposta és la més genèrica, ja que reprodueix el recorregut d'un producte
des que es fabrica fins que arriba a la persona compradora. Està formada per tres aplicacions:

- __Botiga__: ven els productes a les persones clientes i gestiona el catàleg i les comandes.
- __Productor__: fabrica els productes a partir de matèries primeres i en controla l'estoc.
- __Transport__: porta el producte a la botiga o a la persona clienta i en fa el seguiment.

El recorregut principal comença quan la Botiga fa una comanda al Productor. Quan la
comanda està fabricada, el Productor avisa la Botiga i sol·licita l'enviament al Transport.
Finalment, el Transport avisa la Botiga quan entrega el producte.

{% include "./ecosistemes/components/_exemple_1.html" %}
/// figure-caption: Comunicacions de l'ecosistema de cadena de producció.

??? info "Comunicacions possibles entre les aplicacions"
    | Petició | Comunicació |
    |---------|-------------|
    | Botiga → Productor | Consulta el catàleg del Productor, amb els productes disponibles i els seus preus. |
    | Botiga → Productor | Crea una comanda. |
    | Botiga → Productor | Cancel·la una comanda que encara no s'ha començat a fabricar. |
    | Productor → Botiga | Avisa que una comanda està fabricada i llesta per a enviar. |
    | Productor → Botiga | Avisa d'un retard en la fabricació, per exemple, per falta de materials. |
    | Productor → Transport | Calcula el preu i el termini d'un enviament abans de sol·licitar-lo. |
    | Productor → Transport | Sol·licita la recollida i l'enviament d'una comanda. |
    | Transport → Productor | Confirma que ha recollit la comanda en el Productor. |
    | Botiga → Transport | Consulta l'estat de l'enviament per a mostrar-lo a la persona clienta. |
    | Transport → Botiga | Avisa que ha entregat la comanda. |

__Versió de 2 equips__: Botiga i Productor. La Botiga fa i cancel·la comandes, i el Productor avisa quan
estan llestes o quan es retarden.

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
- __Restauració__: restaurant, proveïdor d'aliments i repartiment a domicili. El restaurant
    fa de botiga i de productor a la vegada: compra els ingredients al proveïdor, que en
    descompta l'estoc, i cuina els plats. El repartiment recull les comandes a domicili en el
    restaurant i n'assigna l'entrega a una persona repartidora.
- __Impressió 3D__: botiga de figures, granja d'impressores i transport. El temps
    d'impressió depén de la mida de la figura, i el productor assigna cada comanda a
    una impressora lliure.


## Esdeveniments
Aquesta proposta reprodueix l'organització de concerts, des de la reserva del recinte
fins a la venda d'entrades:

- __Promotora__: gestiona els artistes i els concerts.
- __Venda d'entrades__: gestiona les entrades i les compres.
- __Recinte__: gestiona les sales, l'aforament i el calendari.

La Promotora reserva una data en el Recinte per a cada concert i, una vegada
confirmada, el publica en la Venda d'entrades. La Venda d'entrades no pot vendre més
entrades que l'aforament de la sala, i el dia del concert el Recinte comprova que cada
entrada és vàlida.

{% include "./ecosistemes/components/_exemple_2.html" %}
/// figure-caption: Comunicacions de l'ecosistema d'esdeveniments.

??? info "Comunicacions possibles entre les aplicacions"
    | Petició | Comunicació |
    |---------|-------------|
    | Promotora → Recinte | Consulta les dates disponibles i reserva una sala per a un concert. |
    | Promotora → Recinte | Cancel·la la reserva d'una data. |
    | Recinte → Promotora | Confirma o rebutja una sol·licitud de reserva. |
    | Promotora → Venda d'entrades | Publica un concert perquè se'n puguen vendre entrades. |
    | Promotora → Venda d'entrades | Cancel·la un concert i, amb ell, la venda d'entrades. |
    | Venda d'entrades → Promotora | Informa de les entrades venudes de cada concert. |
    | Venda d'entrades → Recinte | Consulta l'aforament de la sala d'un concert. |
    | Recinte → Venda d'entrades | Comprova que una entrada és vàlida i la marca com a utilitzada. |

__Versió de 2 equips__: Venda d'entrades i Recinte. La Venda d'entrades consulta l'aforament, i el Recinte
valida les entrades en l'accés.

## Esport
Aquesta proposta connecta una lliga esportiva amb les instal·lacions on es juguen
els partits i amb una botiga d'equipacions:

- __Lliga__: gestiona els equips, els jugadors i jugadores, els partits i la classificació.
- __Instal·lacions__: gestiona les pistes i les seues reserves.
- __Botiga esportiva__: gestiona les equipacions i les comandes.

La Lliga reserva les pistes on es juguen els partits. A més, els clubs de la Lliga
encarreguen a la Botiga esportiva les equipacions personalitzades dels seus jugadors i
jugadores.

{% include "./ecosistemes/components/_exemple_3.html" %}
/// figure-caption: Comunicacions de l'ecosistema d'esport.

??? info "Comunicacions possibles entre les aplicacions"
    | Petició | Comunicació |
    |---------|-------------|
    | Lliga → Instal·lacions | Consulta les pistes disponibles i en reserva una per a un partit. |
    | Lliga → Instal·lacions | Cancel·la la reserva d'un partit ajornat. |
    | Instal·lacions → Lliga | Avisa que una pista reservada no està disponible, per exemple, per manteniment. |
    | Instal·lacions → Lliga | Consulta el calendari de partits per a preveure l'ocupació. |
    | Lliga → Botiga esportiva | Encarrega les equipacions d'un equip. |
    | Botiga esportiva → Lliga | Consulta els jugadors i jugadores d'un equip, amb els noms i els dorsals. |
    | Botiga esportiva → Lliga | Avisa que les equipacions estan llestes. |

En aquest ecosistema, les Instal·lacions i la Botiga esportiva no es comuniquen
directament. No cal que totes les parelles d'aplicacions es comuniquen: n'hi ha prou que
cada aplicació complisca els [requisits d'integració](index.md#requisits-dintegracio).

__Versió de 2 equips__: Lliga i Instal·lacions. La Lliga reserva pistes, i les Instal·lacions avisen de les
incidències i consulten el calendari de partits.

## Taller mecànic
Aquesta proposta reprodueix el servei d'un taller de reparació de vehicles:

- __Taller__: gestiona els vehicles, les persones clientes i les ordres de reparació.
- __Recanvis__: gestiona les peces, l'estoc i les comandes dels tallers.
- __Grua__: gestiona els serveis de remolc i els vehicles grua.

Quan un vehicle s'avaria en carretera, la Grua el porta al Taller i hi crea l'ordre de
reparació. El Taller demana a Recanvis les peces que necessita, que en descompta l'estoc.

{% include "./ecosistemes/components/_exemple_4.html" %}
/// figure-caption: Comunicacions de l'ecosistema de taller mecànic.

??? info "Comunicacions possibles entre les aplicacions"
    | Petició | Comunicació |
    |---------|-------------|
    | Taller → Recanvis | Consulta les peces compatibles amb un vehicle i el seu estoc. |
    | Taller → Recanvis | Fa una comanda de peces per a una ordre de reparació. |
    | Taller → Recanvis | Retorna una peça que no s'ha utilitzat. |
    | Recanvis → Taller | Avisa que les peces s'han enviat. |
    | Grua → Taller | Consulta si el Taller té places lliures abans de portar-hi un vehicle. |
    | Grua → Taller | Crea l'ordre de reparació del vehicle que porta. |
    | Taller → Grua | Sol·licita una grua per a recollir o tornar el vehicle d'una persona clienta. |
    | Taller → Grua | Consulta l'estat d'un servei de remolc. |

__Versió de 2 equips__: Taller i Recanvis. El Taller consulta l'estoc i demana peces, i Recanvis avisa quan
les envia.

## Coworking
Aquesta proposta gira al voltant d'un espai de treball compartit que lloga
espais a diverses empreses:

- __Coworking__: gestiona els espais, les sales i les reserves.
- __Gestor d'empreses__: gestiona les empreses, el seu personal i els contractes de lloguer.
- __Control d'accés__: gestiona les targetes i els registres d'entrada i d'eixida.

El Gestor d'empreses contracta espais en el Coworking per a les empreses. Quan algú
intenta entrar, el Control d'accés comprova en el Gestor d'empreses si la seua empresa té
un contracte actiu i en el Coworking si té un espai o una sala reservada.

{% include "./ecosistemes/components/_exemple_5.html" %}
/// figure-caption: Comunicacions de l'ecosistema de coworking.

??? info "Comunicacions possibles entre les aplicacions"
    | Petició | Comunicació |
    |---------|-------------|
    | Gestor d'empreses → Coworking | Consulta els espais disponibles i en contracta un per a una empresa. |
    | Gestor d'empreses → Coworking | Reserva una sala de reunions per a una empresa. |
    | Coworking → Gestor d'empreses | Comprova que una empresa té un contracte actiu abans d'acceptar una reserva. |
    | Gestor d'empreses → Control d'accés | Dona d'alta o de baixa la targeta d'accés d'una persona treballadora. |
    | Control d'accés → Gestor d'empreses | Comprova que la persona pertany a una empresa amb un contracte actiu. |
    | Control d'accés → Coworking | Comprova que la persona té un espai o una sala reservada en aquell moment. |
    | Coworking → Control d'accés | Consulta quantes persones hi ha dins de l'edifici en cada moment. |

__Versió de 2 equips__: Coworking i Gestor d'empreses. El Gestor d'empreses contracta espais i reserva
sales, i el Coworking valida que l'empresa té un contracte actiu.

## Turisme
Aquesta proposta reprodueix la contractació d'un viatge a través d'una agència:

- __Hotel__: gestiona les habitacions i les reserves.
- __Lloguer de cotxes__: gestiona els vehicles i els lloguers.
- __Agència de viatges__: gestiona els paquets turístics i les persones clientes.

L'Agència de viatges combina en un paquet una estada en l'Hotel i un cotxe de lloguer.
Per a fer-ho, consulta la disponibilitat de tots dos i, si la persona clienta confirma el
paquet, fa les dues reserves.

{% include "./ecosistemes/components/_exemple_6.html" %}
/// figure-caption: Comunicacions de l'ecosistema de turisme.

??? info "Comunicacions possibles entre les aplicacions"
    | Petició | Comunicació |
    |---------|-------------|
    | Agència de viatges → Hotel | Consulta la disponibilitat i els preus de les habitacions i en fa la reserva. |
    | Agència de viatges → Hotel | Cancel·la una reserva d'habitació. |
    | Hotel → Agència de viatges | Avisa d'un canvi en una reserva, per exemple, una habitació que ja no està disponible. |
    | Agència de viatges → Lloguer de cotxes | Consulta els vehicles disponibles i en fa la reserva. |
    | Agència de viatges → Lloguer de cotxes | Cancel·la una reserva de vehicle. |
    | Lloguer de cotxes → Agència de viatges | Avisa d'un canvi en una reserva de vehicle. |
    | Hotel → Lloguer de cotxes | Reserva un cotxe per a una persona allotjada en l'hotel. |
    | Lloguer de cotxes → Hotel | Consulta les dates d'estada d'una persona per a entregar-li el cotxe en l'hotel. |

__Versió de 2 equips__: Agència de viatges i Hotel. L'Agència consulta la disponibilitat i fa les reserves, i
l'Hotel l'avisa dels canvis.

## Mercat local
Aquesta proposta inclou un banc, que permet treballar amb diners i saldos:

- __Botiga de productors__: gestiona els productes de proximitat i les comandes.
- __Banc__: gestiona els comptes, els moviments i les transferències.
- __Transport__: gestiona els enviaments i el seu seguiment.

La Botiga cobra cada comanda amb una transferència del compte de la persona clienta al
compte de la Botiga. El Banc denega la transferència si el compte no té prou saldo. Després,
la Botiga sol·licita l'enviament al Transport, que cobra el servei a la Botiga també a
través del Banc.

{% include "./ecosistemes/components/_exemple_7.html" %}
/// figure-caption: Comunicacions de l'ecosistema de mercat local.

??? info "Comunicacions possibles entre les aplicacions"
    | Petició | Comunicació |
    |---------|-------------|
    | Botiga de productors → Banc | Sol·licita una transferència per a cobrar una comanda. |
    | Botiga de productors → Banc | Consulta els moviments del compte de la Botiga. |
    | Banc → Botiga de productors | Confirma o denega la transferència d'una comanda. |
    | Botiga de productors → Transport | Sol·licita l'enviament d'una comanda. |
    | Botiga de productors → Transport | Consulta l'estat d'un enviament. |
    | Transport → Botiga de productors | Avisa que ha entregat una comanda. |
    | Transport → Banc | Sol·licita una transferència per a cobrar els enviaments a la Botiga. |
    | Banc → Transport | Confirma o denega la transferència. |

El Banc és l'aplicació amb més lògica de negoci pura (saldos, validacions i
moviments), i per això és adequada per a un equip que vulga aprofundir en la capa de domini
i en les proves.

__Versió de 2 equips__: Botiga de productors i Banc. La Botiga sol·licita els cobraments, i el Banc els
confirma o els denega.

## Videojocs
Aquesta proposta connecta una plataforma de venda de videojocs amb dues comunitats
que en depenen:

- __Plataforma de venda__: gestiona els jocs, les compres i la biblioteca de cada persona usuària.
- __Ressenyes__: gestiona les valoracions i els comentaris.
- __Tornejos__: gestiona les inscripcions, les partides i el rànquing.

Ressenyes i Tornejos depenen de la Plataforma: abans de deixar que una persona valore
un joc o s'inscriga en un torneig, comproven que l'ha comprat. Al seu torn, la Plataforma
mostra en la fitxa de cada joc la seua valoració i els tornejos actius.

{% include "./ecosistemes/components/_exemple_8.html" %}
/// figure-caption: Comunicacions de l'ecosistema de videojocs.

??? info "Comunicacions possibles entre les aplicacions"
    | Petició | Comunicació |
    |---------|-------------|
    | Ressenyes → Plataforma de venda | Consulta el catàleg de jocs. |
    | Ressenyes → Plataforma de venda | Comprova que la persona té el joc que vol valorar. |
    | Plataforma de venda → Ressenyes | Consulta la valoració mitjana d'un joc per a mostrar-la en la seua fitxa. |
    | Tornejos → Plataforma de venda | Consulta el catàleg de jocs. |
    | Tornejos → Plataforma de venda | Comprova que la persona té el joc del torneig. |
    | Plataforma de venda → Tornejos | Consulta els tornejos actius d'un joc. |

__Versió de 2 equips__: Plataforma de venda i Tornejos. Tornejos comprova les compres, i la Plataforma
consulta els tornejos de cada joc.
