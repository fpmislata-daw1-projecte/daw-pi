---
title: Ferramentes de gestió
icon: lucide/chart-column
alias: eines
---

# :lucide-chart-column: Ferramentes de gestió
Per a organitzar el treball de l'equip, el projecte utilitza les __ferramentes de gestió__
que integra __:simple-github: GitHub__. Tindre les tasques en el mateix lloc que el codi
permet relacionar cada canvi amb la tasca que el motiva i veure en tot moment en quin
punt es troba el projecte.

## :octicons-issue-opened-16: Incidències (_Issues_)
Cada tasca o problema del projecte es registra com una [incidència (_issue_)][issues].
Una incidència és la unitat bàsica de treball: representa una cosa concreta que algú de
l'equip ha de fer, com implementar una funcionalitat o corregir un error.

Perquè les incidències siguen útils, cadascuna ha d'incloure:

- __Títol i descripció__: què s'ha de fer i, si cal, com saber que la tasca està acabada.
- __Persona assignada__: el membre de l'equip responsable de la tasca.
- __Etiquetes__: el tipus de tasca, com ara funcionalitat, error o documentació.

## :octicons-table-16: Projectes (_Projects_)
Les incidències s'organitzen en un [tauler Kanban][projects] de GitHub Projects. En un
__tauler Kanban__, cada tasca es representa amb una targeta que avança per columnes a
mesura que canvia el seu estat. El tauler del projecte ha de tindre aquestes columnes:

- __General Backlog__: tasques pendents que encara no s'han planificat.
- __Sprint Backlog__: tasques planificades per a l'_sprint_ actual.
- __In Progress__: tasques en curs.
- __Done__: tasques completades.

A més, cal configurar el camp [:octicons-iterations-16: Iterations][iterations] per a
assignar cada tasca a un _sprint_. Així, es pot filtrar el tauler per _sprint_ i veure
quines tasques s'han completat en cadascun.

## :lucide-package: Llançaments (_Releases_)
Un [llançament (_release_)][releases] marca una versió publicada del projecte, normalment
al final d'un _sprint_. Cada llançament ha d'incloure un __número de versió__, un __títol__
i una __descripció__ dels canvis que aporta respecte a la versió anterior.

Els llançaments no només serveixen per a documentar l'evolució del projecte: també
poden iniciar el [[desplegament|:lucide-cloud-upload: desplegament]] automàtic de
l'aplicació.

[issues]: https://docs.github.com/es/issues/tracking-your-work-with-issues/about-issues
[projects]: https://docs.github.com/es/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects
[iterations]: https://docs.github.com/es/issues/planning-and-tracking-with-projects/understanding-fields/about-the-iteration-field
[releases]: https://docs.github.com/es/github/administering-a-repository/managing-releases-in-a-repository
