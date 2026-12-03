# R16. Dérogation d'urgence

> En cas de véritable urgence (une panne ou un incident de sécurité qui touche les utilisateurs, ou
> un risque pour la sécurité ou la santé de quelqu'un), les personnes qui la gèrent peuvent
> suspendre les règles de calendrier. Chaque dérogation est consignée et examinée chaque mois.

**Niveau :** PEUT · **Preuves :** Choix de conception · [Spécification](../SPEC.md#r16-dérogation-durgence--peut)

## Pourquoi elle existe

Des règles strictes sans issue de secours cèdent à la première vraie crise. Les gens en concluent
alors que les règles n'ont jamais été sérieuses, et ils cessent de les suivre. Une dérogation
étroite et explicite permet au protocole de traverser les urgences intact.

La définition est volontairement étroite. « Le client est mécontent » ou « l'échéance a changé » ne
sont pas des urgences ; ce sont des problèmes de planification, et ils passent par les règles
normales. Seules deux situations sont admises : des utilisateurs ou des clients sont touchés par une
panne ou un incident de sécurité, ou la sécurité ou la santé de quelqu'un est en danger.

## Ce qui peut être suspendu

| Suspendu pendant une urgence | S'applique toujours |
|---|---|
| R1 Bloc du matin, R2 limite de 15 minutes, R3 règle des cinq minutes, R4 l'écrit d'abord, R5 note préalable, R6 limite de participants, R7 réservation le jour même, R8 créneau, R9 journée sans réunion, R15 limites de la session prolongée | R10 les points d'avancement sont écrits, R11 caméras éteintes, R12 droit de partir dès que vous n'êtes plus nécessaire, R13 compte rendu de décision, R14 expiration des réunions récurrentes |

Le compte rendu de décision s'applique toujours. Après un incident, il devient le point de départ
de la revue post-incident.

## Preuves

Aucune n'est revendiquée. Cette règle existe pour que le reste du protocole reste crédible.

## Comment l'appliquer

1. La personne qui déclare l'urgence la publie dans le registre des dérogations partagé :

   ```
   DÉROGATION (R16) · <AAAA-MM-JJ HH:MM> · @qui
   Urgence :            <panne / sécurité informatique / sécurité des personnes>, <une ligne>
   Règles suspendues :  <règles>
   ```

2. Quand l'urgence prend fin, publiez l'heure de fin et le compte rendu de décision.
3. Une fois par mois, l'équipe examine le registre. Des dérogations fréquentes signalent un problème
   de planification ou de fiabilité qui mérite d'être corrigé. Elles ne sont pas une raison
   d'abandonner le protocole.
