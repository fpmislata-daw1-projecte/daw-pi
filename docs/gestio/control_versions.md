---
title: Control de versions
icon: lucide/git-branch
alias: control-versions
---

*[PR]: Pull Request

# :lucide-git-branch: Control de versions
Un __sistema de control de versions__ guarda l'historial de tots els canvis del codi i
permet que diverses persones treballen alhora sobre el mateix projecte sense trepitjar-se.
Ara bé, perquè siga realment útil en equip, s'ha d'utilitzar d'una manera estructurada,
seguint unes normes que tots els membres coneguen i respecten.

## Ferramentes
El control de versions del projecte es fa amb dues ferramentes complementàries:

- __[:simple-git: Git][git]__: el sistema de control de versions distribuït, que s'utilitza
    en l'ordinador de cada membre de l'equip.
- __[:simple-github: GitHub][github]__: la plataforma que allotja el repositori compartit
    i que afig funcionalitats de col·laboració, com les _Pull Requests_.

[git]: https://git-scm.com/
[github]: https://github.com/

## Estratègia de ramificació
Una __estratègia de ramificació__ és un conjunt de normes que indica quines branques
existeixen en el repositori, per a què serveix cadascuna i com s'integren els canvis
d'unes en les altres. Seguir-ne una evita que el codi en desenvolupament es barege amb
el codi que ja funciona.

El projecte utilitza les branques següents:

- __Branca principal (`main`)__: conté el codi estable que ja s'ha publicat.
- __Branca de desenvolupament (`develop`)__: conté la versió més actualitzada del codi,
    que encara no s'ha publicat.
- __Branques de funcionalitat (`feature/*`)__: cada funcionalitat nova es desenvolupa en
    una branca pròpia, creada a partir de `develop`. Segons la naturalesa del canvi, es
    poden utilitzar altres prefixos, com `fix/` per a la correcció d'errors.
- __Branques de publicació (`release/*`)__: branques temporals per a preparar la
    publicació d'una nova versió, tal com es descriu en
    [Publicació d'una versió](#publicacio-duna-versio).

Les branques de funcionalitat s'integren en `develop` amb un __`merge --squash`__, que
agrupa tots els _commits_ de la branca en un de sol. D'aquesta manera, l'historial de
`develop` conté un _commit_ per funcionalitat i resulta molt més fàcil de llegir.

![Fusió de branques en un sol commit](img/merge_squash.png)
/// figure-caption: Fusió de branques amb `merge --squash`.

!!! info "El flux de treball complet s'explica en els apunts [:lucide-external-link: Estratègies de ramificació](https://joapuiib.github.io/curs-git/apunts/05_estrategies/01_estrategies_ramificacio/) – Curs de Git"

## _Pull Requests_
Una __:lucide-git-pull-request: _Pull Request___ és una sol·licitud, feta en GitHub, per a
integrar els canvis d'una branca en una altra. La seua principal avantatja és que, abans de
la integració, la resta de l'equip pot revisar els canvis, comentar-los i demanar
correccions.

Per a garantir que totes les integracions passen per aquesta revisió, el repositori s'ha
de configurar amb aquestes regles de protecció per a `main` i `develop`:

- ___Pull Request_ obligatòria__: no es poden fer _commits_ directament en `main` ni en
    `develop`; els canvis només s'hi poden integrar per mitjà d'una _Pull Request_.
- __Revisió obligatòria__: una _Pull Request_ no es pot fusionar fins que almenys un altre
    membre de l'equip l'ha revisada i aprovada.
- __Historial lineal__: no es permeten _commits_ de fusió que trenquen la linealitat de
    l'historial.
- __Només `merge --squash`__: la resta de mètodes d'integració queden deshabilitats.

!!! info "Les _Pull Requests_ s'expliquen amb més detall en els apunts [:lucide-external-link: Pull Requests](https://joapuiib.github.io/curs-git/apunts/06_projectes/02_forks/#pull-requests) – Curs de Git"

## Flux de treball
El flux de treball per a desenvolupar cada funcionalitat combina les branques i les
_Pull Requests_ descrites abans. Obrir la _Pull Request_ com a esborrany des del principi
permet que la resta de l'equip veja en què s'està treballant, encara que no estiga acabat.

1. Crea una branca `feature/*` a partir de `develop`, amb un nom que descriga la funcionalitat.
2. Fes almenys un _commit_ en la branca.
3. Obri una _Pull Request_ de la branca cap a `develop` en estat
    __:lucide-git-pull-request-draft: Esborrany (_Draft_)__. Indica un títol
    significatiu, una descripció clara dels canvis i assigna-te-la.
4. Continua fent tots els _commits_ necessaris per a completar la funcionalitat.
5. Si `develop` ha avançat mentrestant, fusiona `develop` en la teua branca i resol els
    conflictes que apareguen.
6. Canvia l'estat de la _Pull Request_ a __A punt per a revisió (_Ready for review_)__.
7. Espera que les [[automatitzacio|:lucide-workflow: tasques automatitzades]]
    s'executen correctament. Si falla alguna, corregeix els errors amb nous _commits_ i
    torna a esperar.
8. Quan un altre membre de l'equip haja aprovat la _Pull Request_, integra-la en `develop`
    amb un __`merge --squash`__.

## Publicació d'una versió
Quan `develop` conté un conjunt de funcionalitats que es vol publicar, normalment al final
d'un _sprint_, es crea una branca `release/*` a partir de `develop`. En aquesta branca
només es fan els últims ajustos, com corregir errors o actualitzar el número de versió.

Una vegada preparada, la branca `release/*` s'integra en `main` per mitjà d'una
_Pull Request_, i es crea un [[eines|:lucide-package: llançament (_release_)]] amb la
nova versió. Els ajustos fets en la branca de publicació també s'han d'integrar en `develop`,
perquè no es perden en les versions següents.
