---
title: Automatització
icon: lucide/workflow
alias: automatitzacio
---

*[CI]: Continuous Integration
*[CD]: Continuous Deployment

# :lucide-workflow: Automatització
Un aspecte clau del desenvolupament modern de programari és __l'automatització__ de les
tasques repetitives, com executar les proves o publicar una nova versió. Si una màquina
s'encarrega d'aquestes tasques, no s'obliden mai, es fan sempre de la mateixa manera i
l'equip pot dedicar el seu temps a desenvolupar.

## Integració contínua i desplegament continu (CI/CD)
Les pràctiques d'automatització més esteses es coneixen amb les sigles CI/CD:

- __Integració contínua (_Continuous Integration_ o CI)__: consisteix a
    integrar els canvis en la branca de desenvolupament de manera contínua i
    freqüent, executant de manera automàtica les
    [[proves|:lucide-flask-conical: proves del programari]] i altres
    validacions cada vegada que s'integra un canvi. Així, els errors es detecten
    poc després d'introduir-los, quan encara són fàcils de localitzar.
- __Desplegament continu (_Continuous Deployment_ o CD)__: consisteix a
    automatitzar el procés de [[desplegament|:lucide-cloud-upload: desplegament]]
    de l'aplicació, des de la compilació fins a la publicació en el
    servidor de producció.

![Exemple d'un flux de treball de CI/CD](img/pipeline.png)
/// attribution: [Katalon](https://katalon.com/)
/// figure-caption: Exemple d'un flux de treball de CI/CD.

## :lucide-circle-play: GitHub Actions
El projecte utilitza [:lucide-circle-play: GitHub Actions][actions] per a definir els
fluxos de treball automatitzats. Cada flux es configura en un fitxer YAML del directori
`.github/workflows/` i s'executa automàticament quan es produeix algun dels esdeveniments
indicats en el fitxer, com ara:

- `pull_request`: quan s'obri o s'actualitze una Pull Request.
- `push`: quan es puja un canvi a una branca concreta.
- `release`: quan es crea un nou [:lucide-package: Llançament (_Release_)][releases].
- `workflow_dispatch`: per a poder executar el flux de treball manualment.

## Tasques automatitzades en el projecte
Les tasques automatitzades del projecte es divideixen en dos moments. Les primeres
s'executen quan una :lucide-git-pull-request: _Pull Request_ està preparada per a ser revisada,
per a evitar que s'integre en `develop` codi que no funciona:

- __Proves__: executar les [:lucide-flask-conical: proves del programari][proves].
- __Validació d'estil__: comprovar que el codi font segueix les normes d'estil acordades.

La resta s'executen quan es crea un nou [:lucide-package: llançament (_release_)][releases],
per a publicar la nova versió:

- __Empaquetament__: compilar i empaquetar el codi del projecte.
- __Desplegament__: publicar automàticament l'aplicació en el servidor de producció, tal com
    es descriu en [[desplegament|:lucide-cloud-upload: Desplegament]].

## :octicons-key-asterisk-16: Secrets
El desplegament automatitzat necessita informació sensible per a connectar-se als
servidors, com credencials d'accés o claus SSH. Aquesta informació __no s'ha d'incloure mai
directament__ en els fitxers de configuració, perquè qualsevol persona amb accés al
repositori la podria llegir.

GitHub Actions permet gestionar aquesta informació de manera segura amb els __:octicons-key-asterisk-16: Secrets__: variables que es
poden utilitzar en els fluxos de treball, però que no són visibles en els
fitxers de configuració. Es configuren en
__:octicons-gear-24: Settings > :octicons-key-asterisk-16: Secrets and
variables > Actions__ del repositori.

[proves]: proves.md
[actions]: https://github.com/features/actions
[releases]: https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases
