---
title: Desplegament
icon: lucide/cloud-upload
alias: desplegament
---

*[AWS]: Amazon Web Services

# :lucide-cloud-upload: Desplegament
Una aplicació que només funciona en l'ordinador de l'equip de desenvolupament no és útil
per a ningú més. El __desplegament__ és el procés d'instal·lar l'aplicació en un servidor
perquè estiga disponible i es puga utilitzar en un entorn real.

En el projecte, el desplegament també és imprescindible per a la integració de
l'[[ecosistemes|:lucide-network: ecosistema]]: les aplicacions dels altres equips
només poden fer peticions a la teua si està desplegada i accessible.

## Docker
L'aplicació es desplega amb __:simple-docker: Docker__, que empaqueta cada part de
l'aplicació (el servidor, les bases de dades, etc.) en un __contenidor__: un entorn aïllat
que inclou tot el que la part necessita per a funcionar.

El principal avantatge de Docker és que l'aplicació s'executa igual en qualsevol màquina.
Així s'evita el problema clàssic de l'aplicació que funciona en l'ordinador d'un membre de
l'equip però no en el servidor.

## Servidors de desplegament
El desplegament es fa en dues fases:

- __:simple-proxmox: Proxmox__: el servidor virtualitzat allotjat al __CIPFP Mislata__.
    És el __servidor de desplegament obligatori__ del projecte.
- __:material-aws: Amazon Web Services (AWS)__: com a __ampliació__, una vegada
    l'aplicació funciona correctament en Proxmox, es pot desplegar també en AWS per a
    practicar el desplegament en un núvol públic.

## Desplegament automatitzat
El desplegament es pot afegir com una tasca més de
l'[[automatitzacio|:lucide-workflow: automatització]] del projecte. Amb
:lucide-circle-play: GitHub Actions, l'aplicació es pot publicar automàticament en el
servidor cada vegada que es crea un nou
[[eines|:lucide-package: llançament (_release_)]], seguint les pràctiques de
desplegament continu.
