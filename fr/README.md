# Focus First Protocol

[English](../README.md) · [Español](../es/README.md) · [Português](../pt/README.md) · Français · [Deutsch](../de/README.md)

> Ceci est une traduction. La version anglaise fait foi ; en cas de divergence, le texte anglais prévaut.

Un protocole ouvert et versionné pour les réunions : **se réunir moins, se réunir moins longtemps, et
protéger les heures où se fait le vrai travail.**

> Version 1.0.1 · Publiée le 2026-12-03 · [Lire la spécification](SPEC.md) · [Versions publiées](https://github.com/matiaz/focus-first-protocol/releases)

## L'idée

La plupart des journées de travail sont découpées en morceaux par les réunions, et chaque réunion
coûte plus que sa durée. Il y a l'heure qui la précède, où commencer quoi que ce soit en profondeur
semble inutile. Il y a le temps qui la suit, passé à se replonger dans ce que vous faisiez. Et il y a
les longues plages calmes qu'elle interrompt, qui sont celles où se fait le travail difficile.

Le Focus First Protocol fait de la concentration la norme et des réunions l'exception.

**Chaque personne commence la journée par un Bloc du matin ininterrompu qui dure jusqu'au
déjeuner.** Commencez à 7:00 ou à 10:00, c'est vous qui choisissez, et vous disposez de quatre ou
cinq heures de vrai travail avant votre première pause. Les réunions viennent après le déjeuner.
Elles sont courtes, commencent à l'heure, ont un objectif écrit et se terminent par un résultat
écrit. La plupart des sujets n'ont jamais besoin de réunion, parce qu'ils sont d'abord réglés par
écrit.

## Les règles

| # | Règle | Niveau |
|---|---|---|
| [R1](rules/R01-morning-block.md) | **Bloc du matin.** Pas de réunion avant le déjeuner. | DOIT |
| [R2](rules/R02-fifteen-minute-cap.md) | **Limite de quinze minutes.** Les réunions durent 15 minutes au maximum et se terminent à l'heure. | DOIT |
| [R3](rules/R03-five-minute-rule.md) | **Règle des cinq minutes.** Si quelqu'un a plus de 5 minutes de retard, la réunion est annulée et se poursuit par écrit. Pas de replanification. | DOIT |
| [R4](rules/R04-async-first.md) | **L'écrit d'abord.** Chaque sujet commence par écrit. On ne se réunit qu'après l'échec de trois échanges écrits. | DOIT |
| [R5](rules/R05-no-brief-no-meeting.md) | **Pas de note préalable, pas de réunion.** L'invitation indique la décision et renvoie vers une note préalable d'une page. | DOIT |
| [R6](rules/R06-five-attendees.md) | **Cinq participants au maximum.** Un seul décideur, et aucun participant facultatif. | DOIT |
| [R7](rules/R07-no-same-day-booking.md) | **Pas de réservation le jour même.** Les appels impromptus exigent un consentement écrit. | DOIT |
| [R8](rules/R08-afternoon-window.md) | **Créneau de l'après-midi.** Les réunions sont regroupées en tranches de 20 minutes : 15 minutes de réunion plus 5 minutes de pause. | DEVRAIT |
| [R9](rules/R09-meeting-free-day.md) | **Journée sans réunion.** Au moins une journée complète par semaine. | DEVRAIT |
| [R10](rules/R10-status-is-written.md) | **Les points d'avancement sont écrits.** Pas de réunions de point d'avancement, et pas de réunions quotidiennes (stand-up). | DOIT |
| [R11](rules/R11-cameras-off.md) | **Caméras éteintes par défaut.** Allumées seulement si c'est nécessaire ou souhaité. | DOIT |
| [R12](rules/R12-right-to-decline-and-leave.md) | **Droit de refuser et de partir.** Nommer la règle suffit. | DOIT |
| [R13](rules/R13-outcome-record.md) | **Compte rendu de décision.** Un court résultat écrit dans les 2 heures, sinon la réunion n'a jamais eu lieu. | DOIT |
| [R14](rules/R14-recurring-meetings-expire.md) | **Les réunions récurrentes expirent** après 30 jours, sauf renouvellement. | DOIT |
| [R15](rules/R15-extended-session.md) | **Session prolongée.** Jusqu'à 60 minutes, au plus une fois par semaine et par personne. | PEUT |
| [R16](rules/R16-emergency-override.md) | **Dérogation d'urgence.** Uniquement pour les pannes et la sécurité des personnes, et toujours consignée. | PEUT |

Chaque règle renvoie à sa justification : pourquoi elle fonctionne, ce que dit la recherche, ses
avantages, comment l'appliquer, et des réponses aux objections courantes.

## Pourquoi lui faire confiance

Chaque règle cite ses sources et évalue honnêtement ses preuves. Aucune des trois règles centrales
n'a été testée directement par la recherche. Elles reposent sur ce que l'on sait des interruptions,
de l'attention, du moment de la journée et des retards, et nous le disons sur chaque page.

Nous listons aussi les affirmations populaires sur la productivité que nous n'utilisons
délibérément *pas*, parce que leurs sources ne les soutiennent pas, comme les fameuses "23 minutes
pour se reconcentrer". Voir [docs/evidence.md](docs/evidence.md).

## L'adopter

**En équipe :** remplissez la [déclaration d'adoption](templates/adoption.md), publiez-la et suivez
le [guide d'adoption](docs/adoption-guide.md). Puis dites :

> Nous suivons le [Focus First Protocol v1.0](https://github.com/matiaz/focus-first-protocol/blob/main/fr/SPEC.md).

**Par vous-même :** protégez votre Bloc du matin, demandez des notes préalables et envoyez des
comptes rendus de décision. Le [guide d'adoption](docs/adoption-guide.md#par-vous-même) explique
comment.

**Modèles :** [Note préalable](templates/meeting-brief.md) ·
[Compte rendu de décision](templates/outcome-record.md) · [Déclaration d'adoption](templates/adoption.md)

## Organisation du dépôt

```
SPEC.md            Le protocole normatif : règles, définitions, conformité, gestion des versions
rules/             Une page par règle : pourquoi elle fonctionne, preuves, avantages, comment l'appliquer
templates/         Note préalable, compte rendu de décision, déclaration d'adoption
docs/evidence.md   Toutes les sources, et les affirmations que nous n'utilisons délibérément pas
docs/adoption-guide.md   Le déployer dans une équipe, ou le suivre par vous-même
```

## Contribuer

Les améliorations sont les bienvenues, en particulier sur les preuves : nouvelles études, meilleures
sources ou corrections. Voir [CONTRIBUTING.md](../CONTRIBUTING.md).

## Licence

[CC BY 4.0](../LICENSE). Utilisez-le, adaptez-le et traduisez-le, y compris à des fins
commerciales, à condition de citer le Focus First Protocol et de renvoyer vers ce dépôt.
