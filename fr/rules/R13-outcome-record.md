# R13. Compte rendu de décision

> Chaque réunion produit un court compte rendu de décision écrit, publié dans un canal partagé dans
> les 2 heures. Une réunion sans compte rendu n'a jamais eu lieu.

**Niveau :** DOIT · **Preuves :** Pratique · [Spécification](../SPEC.md#r13-compte-rendu-de-décision--doit)

## Pourquoi ça marche

Les décisions prises à voix haute s'effacent vite. Une semaine plus tard, deux participants se
souviennent de deux résultats différents, et les personnes qui n'étaient pas invitées ne savent
rien. Un court compte rendu écrit fixe la décision, informe toutes les personnes concernées, et
transforme des intentions vagues en actions avec un responsable et une date.

Le format est strict à dessein :

- **La décision** vient en premier, parce qu'une réunion existe pour décider. Si elle indique
  sans cesse « Aucune », cette réunion aurait dû se faire par écrit.
- **Un seul responsable par action.** Quand une équipe est responsable d'une action, personne ne
  l'est.
- **Une date, jamais « au plus vite ».** Une date peut être vérifiée ; « au plus vite », non.
- **Moins de 150 mots**, pour qu'il soit écrit en deux minutes et lu en une.

La clause 4 (« une réunion sans compte rendu n'a jamais eu lieu ») est ce qui pousse les gens à
l'écrire réellement.

## Ce que disent les preuves

- **Les plans précis sont réalisés.** Une méta-analyse de 94 tests a montré que les plans qui
  précisent quand, où et comment améliorent l'atteinte des objectifs, avec une taille d'effet de
  d = 0.65 (Gollwitzer & Sheeran, 2006). Une action avec un seul responsable et une seule date est
  ce type de plan.
  <https://www.socmot.uni-konstanz.de/publications/implementation-intentions-and-goal-achievement-meta-analysis-effects-and-processes>
- **37signals :** « L'écrit consolide, le chat dissout. » <https://37signals.com/how-we-communicate>
- **Le manuel de GitLab.** Les réunions sont documentées pour que les personnes absentes puissent
  suivre et contribuer.
  <https://handbook.gitlab.com/handbook/company/culture/all-remote/meetings/>

**Limites.** Le format est le nôtre. Les preuves appuient les plans précis et les traces écrites en
général, pas ce modèle en particulier.

## Avantages

- Fini les « qu'est-ce qu'on a décidé ? »
- Les personnes qui n'étaient pas invitées restent informées, ce qui permet de garder des réunions
  petites (R6).
- Les actions sont réalisées, parce que chacune a un seul responsable et une seule date.
- Avec le temps, la ligne Décision montre quelles réunions étaient vraiment nécessaires.

## Comment l'appliquer

Utilisez le [modèle de compte rendu de décision](../templates/outcome-record.md) :

```
COMPTE RENDU · <Sujet> · <AAAA-MM-JJ> · <minutes> · <participants>

Décision :  <une ligne, ou « Aucune : <raison> »>
Détails :   - <au plus 3 puces de contexte nécessaire pour agir>
Actions :   - <tâche> · @responsable · échéance <date>
Blocages :  - <ce qui est bloqué> · @qui débloque · requis avant le <date>
```

1. L'organisateur le rédige, sauf s'il désigne quelqu'un d'autre au début.
2. Publiez-le dans le canal partagé dans les 2 heures. Jamais en message privé.
3. Écrivez « Aucun » dans les sections vides au lieu de les supprimer.
4. Liez-le depuis le fil où le sujet a commencé (R4).

## Objections

**« C'est de la bureaucratie. »** Cela prend deux minutes. Comparez avec une deuxième réunion pour
se rappeler ce que la première a décidé.
