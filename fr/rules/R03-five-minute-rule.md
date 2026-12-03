# R3. Règle des cinq minutes

> Si quelqu'un a plus de 5 minutes de retard, la réunion est annulée. Elle n'est pas reprogrammée :
> le sujet se poursuit à l'écrit.

**Niveau :** DOIT · **Preuves :** Indirecte · [Spécification](../SPEC.md#r3-règle-des-cinq-minutes--doit)

## Pourquoi ça marche

Attendre un participant en retard pénalise tous ceux qui sont arrivés à l'heure. Cela apprend aussi
à toute l'équipe que les heures de début ne sont que des suggestions. Dans une réunion de 15
minutes, 5 minutes représentent un tiers du temps.

Annuler semble dur, mais c'est la règle la plus douce du protocole. Personne n'est blâmé et
personne n'est retenu dans une salle d'attente. Le sujet ne meurt pas non plus : il passe à l'écrit,
là où il aurait probablement dû être dès le départ.

Ne pas reprogrammer compte tout autant. Si un retard produit simplement un nouveau créneau, il ne
coûte rien à la personne en retard et ajoute une réunion de plus à l'agenda de tout le monde. Faire
passer le sujet à l'écrit garde l'agenda propre et donne de l'importance à la ponctualité, sans que
personne ait à la faire respecter.

## Ce que disent les preuves

- **Les débuts en retard sont fréquents et coûteux.** Rogelberg et al. (*European Journal of Work
  and Organizational Psychology*, 2014) ont étudié 195 employés et plus de 300 réunions : 37% des
  réunions ont commencé en retard. Le retard provoquait de la frustration, était perçu comme un
  manque de respect, et faisait paraître la personne en retard impolie.
  <https://www.bps.org.uk/research-digest/scourge-meeting-late-comers>
- **Le retard nuit à la réunion elle-même.** Allen, Lehmann-Willenbrock & Rogelberg (*Journal of
  Organizational Behavior*, 2018) ont constaté que le retard était « négativement lié à la fois à la
  satisfaction et à l'efficacité des réunions ». Dans une expérience, des groupes assignés au hasard
  à un début à l'heure, avec 5 minutes de retard ou avec 10 minutes de retard différaient en
  satisfaction, en efficacité et en comportement de groupe.
  <https://digitalcommons.unomaha.edu/psychfacpub/199>

**Limites.** Aucune étude ne teste l'annulation des réunions pour cause de retard. Les preuves
montrent que le retard coûte cher. L'annulation suivie du passage à l'écrit est notre remède, et
c'est un choix de conception.

## Avantages

- La ponctualité devient vite la norme, parce que la conséquence est immédiate et visible.
- Le temps de personne n'est pris en otage.
- Beaucoup de réunions annulées se révèlent inutiles : le fil écrit les résout.

## Comment l'appliquer

1. À l'heure de début + 5 minutes, si quelqu'un manque, l'organisateur met fin à l'appel.
2. L'organisateur publie une annulation dans le canal partagé dans les 2 heures :

   ```
   ANNULÉE (R3) · <Sujet> · <AAAA-MM-JJ>
   Ce sujet se poursuit à l'écrit. Note préalable : <lien>
   Décideur : @nom · Merci de répondre avant le <date>
   ```

3. La décision est prise dans ce fil et consignée comme n'importe quelle autre.

## Objections

**« Ma réunion précédente a débordé. »** Avec R2 et R8, les réunions se terminent à l'heure et sont
suivies d'une pause de 5 minutes, donc les débordements ne devraient pas se produire. Si cela
arrive, la règle s'applique quand même : le protocole préfère une décision écrite à une salle
d'attente.

**« C'est trop strict pour la direction. »** La règle est impersonnelle à dessein. Elle s'applique
au PDG exactement comme à tout le monde, et c'est pour cela que les gens l'acceptent.
