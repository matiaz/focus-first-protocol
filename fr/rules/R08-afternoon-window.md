# R8. Créneau de l'après-midi

> Chaque équipe choisit un créneau de réunions quotidien après le déjeuner. Les réunions s'y
> enchaînent, par tranches de 20 minutes : 15 minutes de réunion, puis 5 minutes de pause.

**Niveau :** DEVRAIT · **Preuves :** Faible · [Spécification](../SPEC.md#r8-créneau-de-laprès-midi--devrait)

## Pourquoi ça marche

Même avec le Bloc du matin protégé, des réunions dispersées dans l'après-midi le découpent en
morceaux trop courts pour être utiles. Les regrouper dans un seul créneau signifie un seul passage
en « mode réunion » et un long bloc de temps de concentration restant.

La pause de 5 minutes entre les réunions a deux rôles. Elle empêche une réunion de déborder sur la
suivante, ce qui protège la règle des cinq minutes (R3). Elle donne aussi aux gens un moment pour
se remettre à zéro, afin que le stress ne s'accumule pas d'un appel à l'autre.

Des tranches commençant à :00, :20 et :40 rendent le créneau facile à lire et facile à réserver.

## Ce que disent les preuves

- **Les pauses entre les réunions réduisent l'accumulation du stress.** Dans une étude EEG du Human
  Factors Lab de Microsoft, 14 personnes ont assisté à quatre visioconférences de 30 minutes
  enchaînées un jour, et avec des pauses de 10 minutes un autre jour. Sans pause, l'activité
  cérébrale associée au stress s'accumulait au fil du temps et culminait à chaque transition. Avec
  des pauses, elle restait stable. C'est une petite étude d'éditeur, non évaluée par les pairs.
  <https://www.microsoft.com/en-us/worklab/work-trend-index/brain-research>
- **Regrouper les réunions est la solution de l'agenda du manager.** Paul Graham place ses réunions
  sur des heures de permanence en fin de journée, pour qu'elles « ne soient jamais une
  interruption ».
  <https://paulgraham.com/makersschedule.html>
- **Les pauses rétablissent la performance.** Sievertsen, Gino & Piovesan (PNAS 2016) ont constaté
  qu'une pause de 20–30 minutes améliorait les résultats aux examens de 1.7% d'écart type.
  <https://pmc.ncbi.nlm.nih.gov/articles/PMC4790980>
- **Les outils d'agenda prennent en charge les marges.** Google Agenda permet aux utilisateurs et
  aux administrateurs d'ajouter des marges par défaut avant ou après les réunions (2026).
  <https://workspaceupdates.googleblog.com/2026/11/schedule-meetings-with-default-buffer-google-calendar.html>

**Limites.** Les preuves en faveur des marges sont minces et viennent d'éditeurs, c'est pourquoi la
règle est un DEVRAIT.

## Avantages

- L'après-midi garde lui aussi un long bloc de concentration.
- Les réunions ne débordent jamais les unes sur les autres.
- Une planification simple : tout le monde sait où les réunions peuvent se placer.

## Comment l'appliquer

1. Choisissez un créneau, par exemple de 14:00 à 16:00, et publiez-le dans votre
   [déclaration d'adoption](../templates/adoption.md).
2. Réglez votre agenda pour terminer les réunions 5 minutes plus tôt ou ajoutez une marge de 5
   minutes, s'il le permet.
3. Réservez dans la prochaine tranche libre : :00, :20 ou :40.

## Objections

**« Les réunions enchaînées sont épuisantes. »** Sans pauses, oui. Ici, chaque réunion dure 15
minutes et est suivie d'une pause, et un créneau complet de deux heures en contient au plus six. La
plupart des jours, il en contiendra beaucoup moins.
