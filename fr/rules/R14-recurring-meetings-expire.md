# R14. Les réunions récurrentes expirent

> Toute réunion récurrente prend fin au bout de 30 jours au maximum. Pour la conserver,
> l'organisateur la renouvelle avec une nouvelle note préalable expliquant pourquoi elle est encore
> nécessaire.

**Niveau :** DOIT · **Preuves :** Pratique · [Spécification](../SPEC.md#r14-les-réunions-récurrentes-expirent--doit)

## Pourquoi ça marche

Les réunions récurrentes sont créées pour une raison, et elles survivent à cette raison. Personne
n'annule un point hebdomadaire une fois que son objectif a disparu : annuler ressemble à une prise
de position, alors que le garder semble gratuit. Les agendas se remplissent donc de réunions que
personne ne réserverait aujourd'hui.

Une date d'expiration inverse la règle par défaut. Au lieu que quelqu'un doive justifier
l'annulation, c'est l'organisateur qui doit justifier le maintien. Tous les 30 jours, chaque
réunion récurrente doit à nouveau mériter sa place.

## Ce que disent les preuves

- **La purge des agendas chez Shopify.** En janvier 2023, Shopify a supprimé toutes les réunions
  récurrentes de 3 personnes ou plus, avec une période de réflexion de deux semaines avant que l'une
  d'elles puisse être rajoutée. L'entreprise a ensuite indiqué avoir supprimé 322,000 heures de
  réunions, « l'équivalent de l'ajout de 150 nouveaux employés ». Ces chiffres sont communiqués par
  l'entreprise elle-même, et les baisses du temps de réunion rapportées se contredisent (14% contre
  33%).
  <https://www.npr.org/2023/02/15/1156804295/shopify-delete-meetings-zoom-virtual-productivity>
  · <https://fortune.com/2023/07/12/remote-work-zoom-meeting-shopify-cost-calculator-modern-work-broken/>
- **Les réunions devraient s'arrêter quand leur objectif est atteint.** Le courriel de Musk à Tesla
  en 2018 : la fréquence des réunions devrait « baisser rapidement une fois l'affaire urgente
  réglée » (reproduction dans la presse d'un courriel divulgué).
  <https://www.inc.com/marcel-schwantes/5-productivity-tips-from-elon-musks-leaked-email-to-tesla-employees.html>

**Limites.** Shopify a mené une purge ponctuelle ; nous la rendons permanente. La période de 30
jours est un choix de conception.

## Avantages

- Les agendas restent propres sans que personne ait à les nettoyer.
- Chaque réunion récurrente restante a une raison d'être actuelle.
- Les participants disposent d'un moment régulier et légitime pour se retirer.

## Comment l'appliquer

1. Quand vous créez une réunion récurrente, fixez sa date de fin à 30 jours au plus.
2. Avant son expiration, décidez si elle est encore nécessaire. Si oui, rédigez une nouvelle note
   préalable expliquant pourquoi, et envoyez une nouvelle série.
3. Quand votre équipe adopte le protocole, annulez toutes les réunions récurrentes existantes et
   attendez deux semaines avant d'en reprogrammer une (voir le
   [guide d'adoption](../docs/adoption-guide.md)).

## Objections

**« Notre 1:1 hebdomadaire est toujours nécessaire. »** Alors le renouveler prend une ligne.
L'objectif n'est pas de supprimer les réunions utiles ; c'est de s'assurer que chacune reste un
choix.
