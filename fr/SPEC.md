# Focus First Protocol : spécification

| | |
|---|---|
| Version | 1.0.1 |
| Statut | Publiée |
| Date | 2026-12-03 |
| Licence | [CC BY 4.0](../LICENSE) |

> Ceci est une traduction. La version anglaise fait foi ; en cas de divergence, le texte anglais prévaut.

## 1. Objet

Le Focus First Protocol (FFP) est un ensemble de règles pour les réunions. Il fait du travail
concentré la norme et des réunions l'exception. Quand des personnes se réunissent, la réunion est
courte, commence à l'heure, a un objectif écrit et se termine par un résultat écrit.

Le protocole repose sur une idée : **chaque personne commence la journée par un bloc de travail
ininterrompu qui dure jusqu'au déjeuner.** Toutes les autres règles protègent ce bloc, ou maintiennent
les réunions restantes assez petites pour tenir dans l'après-midi.

## 2. Conventions

Les mots clés DOIT, NE DOIT PAS, DEVRAIT, NE DEVRAIT PAS et PEUT sont employés au sens de
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) et [RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)
lorsque, et seulement lorsque, ils apparaissent en majuscules.

Le texte anglais fait foi. Les traductions sont fournies par commodité ; en cas de divergence, le
texte anglais prévaut.

Chaque règle renvoie à une page qui explique pourquoi elle existe, ce que disent les preuves et
comment l'appliquer. Les niveaux de preuve sont définis à la [section 8](#8-niveaux-de-preuve).

## 3. Champ d'application

Le protocole régit les **réunions internes** : les réunions dont tous les participants appartiennent
à l'équipe ou à l'organisation qui l'adopte.

- Les réunions externes (clients, partenaires, fournisseurs, candidats à un poste) sont hors du champ
  d'application. Une équipe qui adopte le protocole DEVRAIT leur appliquer R1 chaque fois qu'elle
  maîtrise l'horaire.
- Les rencontres sociales qui ne portent pas sur le travail (déjeuners, célébrations) sont hors du
  champ d'application.

## 4. Définitions

- **Réunion** : toute conversation synchrone sur le travail entre deux personnes ou plus, planifiée
  ou non, en personne, par téléphone ou en vidéo.
- **Appel impromptu** : une réunion qui commence sans invitation de calendrier.
- **Organisateur** : la personne qui réserve la réunion. L'organisateur est aussi un participant.
- **Participant** : toute personne invitée à une réunion. Chaque participant est requis ; il n'y a
  pas de participants facultatifs.
- **Pause déjeuner** : l'horaire que chaque personne déclare pour déjeuner. Si aucun n'est déclaré,
  elle va de 12:00 à 13:00 dans le fuseau horaire local de la personne.
- **Bloc du matin** : le temps compris entre le début de la journée de travail d'une personne et la
  fin de sa pause déjeuner.
- **Note préalable** : le document écrit qui justifie une réunion ([modèle](templates/meeting-brief.md)).
- **Compte rendu de décision** : le résultat écrit d'une réunion ([modèle](templates/outcome-record.md)).
- **Canal partagé** : un espace écrit que toute l'équipe peut lire, comme un canal de discussion
  d'équipe, un document partagé ou un ticket. Un message direct n'est pas un canal partagé.
- **Échange écrit** : un message et sa réponse.
- **Urgence** : telle que définie en R16.

## 5. Règles

### R1. Bloc du matin · DOIT

1. Une réunion NE DOIT PAS être planifiée, demandée ou tenue avant la fin de la pause déjeuner de
   l'un quelconque de ses participants.
2. Chaque personne DOIT déclarer sa pause déjeuner à un endroit visible par ses collègues, comme les
   heures de travail de son calendrier.
3. Chaque personne PEUT commencer sa journée de travail quand elle le souhaite. Son Bloc du matin
   commence avec elle.
4. Entre fuseaux horaires, une réunion PEUT être placée uniquement là où le Bloc du matin de chaque
   participant est terminé et où la journée de travail d'aucun participant ne l'est.

Pourquoi : [rules/R01-morning-block.md](rules/R01-morning-block.md)

### R2. Limite de quinze minutes · DOIT

1. Une réunion DOIT être réservée pour 15 minutes ou moins.
2. Une réunion DOIT se terminer à l'heure prévue, qu'elle soit finie ou non. Les sujets non terminés
   se poursuivent par écrit.
3. Seule une session prolongée (R15) peut durer plus longtemps.

Pourquoi : [rules/R02-fifteen-minute-cap.md](rules/R02-fifteen-minute-cap.md)

### R3. Règle des cinq minutes · DOIT

1. Une réunion commence à l'heure prévue. Personne n'attend les retardataires.
2. Si un participant, organisateur compris, n'a pas rejoint la réunion 5 minutes après le début, la
   réunion est annulée.
3. Une réunion annulée NE DOIT PAS être replanifiée. Le sujet se poursuit par écrit : l'organisateur
   DOIT publier la note préalable dans un canal partagé dans les 2 heures, et la décision y est prise.

Pourquoi : [rules/R03-five-minute-rule.md](rules/R03-five-minute-rule.md)

### R4. L'écrit d'abord · DOIT

1. Chaque sujet DOIT commencer par écrit, dans un canal partagé.
2. Une réunion PEUT être réservée uniquement lorsque :
   1. trois échanges écrits n'ont pas résolu le sujet, ou
   2. le sujet est sensible et personnel (retour, conflit, bien-être), et le mettre par écrit
      nuirait aux personnes concernées.

Pourquoi : [rules/R04-async-first.md](rules/R04-async-first.md)

### R5. Pas de note préalable, pas de réunion · DOIT

1. Chaque invitation à une réunion DOIT indiquer, en une phrase, la décision que la réunion prendra,
   et DOIT contenir le lien vers une note préalable.
2. Une note préalable DOIT tenir sur une page et suivre le
   [modèle de note préalable](templates/meeting-brief.md).
3. Chaque participant DOIT lire la note préalable avant la réunion. Le temps de réunion sert à
   décider, pas à présenter.

Pourquoi : [rules/R05-no-brief-no-meeting.md](rules/R05-no-brief-no-meeting.md)

### R6. Cinq participants au maximum · DOIT

1. Une réunion NE DOIT PAS compter plus de 5 participants, organisateur compris.
2. La note préalable DOIT désigner exactement un décideur et indiquer pourquoi chacun des autres
   participants est nécessaire.
3. Une personne qui a seulement besoin de connaître le résultat NE DOIT PAS être invitée. Elle lit
   le compte rendu de décision.

Pourquoi : [rules/R06-five-attendees.md](rules/R06-five-attendees.md)

### R7. Pas de réservation le jour même · DOIT

1. Une réunion DOIT être réservée avant la fin de la journée de travail précédente de chaque
   participant.
2. Un appel impromptu NE DOIT PAS commencer sans le consentement écrit de toutes les personnes
   concernées. Pas de réponse vaut refus. Un appel impromptu avec consentement est exempté de la
   clause 1 uniquement ; toutes les autres règles s'y appliquent.

Pourquoi : [rules/R07-no-same-day-booking.md](rules/R07-no-same-day-booking.md)

### R8. Créneau de l'après-midi · DEVRAIT

1. Chaque équipe DEVRAIT déclarer un créneau de réunions quotidien après le Bloc du matin, par
   exemple de 14:00 à 16:00.
2. L'équipe DEVRAIT placer les réunions les unes à la suite des autres dans le créneau, par tranches
   de 20 minutes : 15 minutes de réunion et 5 minutes de pause, commençant à :00, :20 et :40.
3. Le temps en dehors du créneau DEVRAIT être traité comme du temps de concentration.

Pourquoi : [rules/R08-afternoon-window.md](rules/R08-afternoon-window.md)

### R9. Journée sans réunion · DEVRAIT

1. Chaque équipe DEVRAIT déclarer au moins une journée de travail complète par semaine sans réunion,
   sessions prolongées comprises.
2. Une équipe PEUT en déclarer jusqu'à trois.

Pourquoi : [rules/R09-meeting-free-day.md](rules/R09-meeting-free-day.md)

### R10. Les points d'avancement sont écrits · DOIT

1. Tout point d'avancement, rapport de progression ou annonce DOIT être partagé par écrit, jamais en
   réunion. Cela inclut les réunions quotidiennes (stand-up).

Pourquoi : [rules/R10-status-is-written.md](rules/R10-status-is-written.md)

### R11. Caméras éteintes par défaut · DOIT

1. Chaque caméra DOIT être éteinte par défaut.
2. Un participant PEUT allumer sa caméra parce qu'il le souhaite, ou parce que la réunion l'exige,
   par exemple pour montrer un objet physique ou un tableau blanc.
3. Un participant NE DOIT PAS demander à quiconque d'allumer sa caméra, ni s'attendre à ce qu'il le
   fasse.

Pourquoi : [rules/R11-cameras-off.md](rules/R11-cameras-off.md)

### R12. Droit de refuser et de partir · DOIT

1. Toute personne PEUT refuser une invitation qui enfreint une règle DOIT de ce protocole. Nommer la
   règle est la seule justification nécessaire, par exemple "Refusé : R5".
2. Tout participant PEUT quitter une réunion dès qu'il n'y apporte plus de valeur.
3. Refuser ou partir en vertu de cette règle NE DOIT PAS être reproché à qui que ce soit.

Pourquoi : [rules/R12-right-to-decline-and-leave.md](rules/R12-right-to-decline-and-leave.md)

### R13. Compte rendu de décision · DOIT

1. Chaque réunion qui a lieu DOIT produire un compte rendu de décision, publié dans un canal partagé
   dans les 2 heures suivant sa fin.
2. L'organisateur le rédige, sauf s'il désigne quelqu'un d'autre au début de la réunion.
3. Il DOIT suivre le [modèle de compte rendu de décision](templates/outcome-record.md) : moins de
   150 mots, une section vide indique "Aucun", et chaque action a un seul responsable et une seule
   échéance.
4. Une réunion sans compte rendu de décision est traitée comme si elle n'avait jamais eu lieu :
   aucune de ses décisions n'est contraignante.

Pourquoi : [rules/R13-outcome-record.md](rules/R13-outcome-record.md)

### R14. Les réunions récurrentes expirent · DOIT

1. Chaque réunion récurrente DOIT prendre fin au plus tard 30 jours après son début ou son dernier
   renouvellement.
2. Le renouvellement exige une nouvelle note préalable expliquant pourquoi la réunion est toujours
   nécessaire. Chaque participant PEUT la refuser en vertu de R12.

Pourquoi : [rules/R14-recurring-meetings-expire.md](rules/R14-recurring-meetings-expire.md)

### R15. Session prolongée · PEUT

1. Une réunion PEUT durer plus longtemps que ne le permet R2, jusqu'à 60 minutes, en tant que
   session prolongée.
2. Une session prolongée DOIT être signalée comme telle dans son invitation, DOIT avoir une note
   préalable et NE DOIT PAS avoir lieu lors d'une journée sans réunion.
3. Chaque personne PEUT participer à une session prolongée par semaine au maximum.
4. Toutes les autres règles s'y appliquent.

Pourquoi : [rules/R15-extended-session.md](rules/R15-extended-session.md)

### R16. Dérogation d'urgence · PEUT

1. Une urgence est soit :
   1. une panne de production ou un incident de sécurité qui touche des utilisateurs ou des clients,
      soit
   2. un risque pour la sécurité ou la santé d'une personne.
   
   Rien d'autre n'est une urgence.
2. Pendant une urgence, chaque personne qui y travaille PEUT suspendre R1 à R9 et R15.
3. Chaque dérogation DOIT être consignée dans un canal partagé : qui, quand, quelles règles et
   pourquoi.
4. L'équipe DEVRAIT examiner son registre des dérogations chaque mois.

Pourquoi : [rules/R16-emergency-override.md](rules/R16-emergency-override.md)

## 6. Conformité et adoption

1. Une équipe ou une organisation est conforme au FFP v1.0 lorsqu'elle applique toutes les règles
   DOIT.
2. Une équipe PEUT ajuster toute règle en publiant l'ajustement et sa raison dans une
   [déclaration d'adoption](templates/adoption.md). Elle déclare alors "Nous suivons le FFP v1.0 avec
   ajustements" et renvoie vers la déclaration.
3. Lorsqu'une équipe adopte le protocole, elle DEVRAIT annuler toutes les réunions récurrentes
   existantes, attendre deux semaines et ne replanifier que celles qui sont encore nécessaires,
   selon ces règles.
4. Une personne PEUT adopter le protocole pour son propre calendrier, même si son équipe ne l'a pas
   fait.
5. La formulation de référence est : "Nous suivons le Focus First Protocol v1.0", avec un lien vers
   ce document.

## 7. Gestion des versions

Les versions sont numérotées `MAJOR.MINOR.PATCH`. Les équipes citent `MAJOR.MINOR` (par exemple
"FFP v1.0"), car seuls ces numéros modifient les règles.

- **MAJOR** augmente lorsqu'une règle est supprimée, ou lorsque son sens change d'une manière qui
  peut rompre une adoption existante (par exemple, un DEVRAIT devient un DOIT, ou une limite change).
- **MINOR** augmente pour les nouvelles règles DEVRAIT ou PEUT, les clarifications qui conservent le
  sens et les mises à jour des preuves.
- **PATCH** augmente pour les modifications qui ne touchent aucune règle : traductions, corrections
  de coquilles et liens cassés.
- Chaque version est étiquetée dans le dépôt (par exemple `v1.0.1`) et publiée sous forme de
  release, avec son entrée du journal des modifications.
- Les numéros de règle ne sont jamais réutilisés. Une règle supprimée conserve son numéro et est
  marquée comme retirée.

## 8. Niveaux de preuve

Chaque page de règle évalue ses preuves. Les niveaux sont volontairement prudents.

| Niveau | Signification |
|---|---|
| Modérée | Des recherches évaluées par des pairs ou portant sur de grands échantillons soutiennent l'effet de la règle, mais personne n'a testé la règle elle-même. |
| Indirecte | La recherche soutient le mécanisme sur lequel repose la règle. La règle n'a pas été testée. |
| Pratique | Des entreprises documentent son usage avec de bons résultats, mais il n'existe pas de données contrôlées. |
| Faible | Repose sur une heuristique ou sur des études de petite taille ou menées par des fournisseurs. |
| Choix de conception | Aucune preuve n'est revendiquée. La règle existe pour faire fonctionner les autres règles. |

Aucune règle de la v1.0 n'est notée "Solide", car aucune n'a été testée directement. Voir
[docs/evidence.md](docs/evidence.md) pour toutes les sources et la liste des affirmations populaires
que nous n'utilisons délibérément pas.
