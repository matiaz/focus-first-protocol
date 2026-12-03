# Modèle de compte rendu de décision

Exigé par [R13](../rules/R13-outcome-record.md). Publiez-le dans un canal partagé dans les 2 heures
suivant la réunion.

```
COMPTE RENDU · <Sujet> · <AAAA-MM-JJ> · <minutes> · <participants>

Décision :  <une ligne, ou "Aucune : <raison>">
Détails :   - <3 puces au maximum, le contexte nécessaire pour agir>
Actions :   - <tâche> · @responsable · échéance <date>
Blocages :  - <ce qui est bloqué> · @qui débloque · requis avant le <date>
```

## Règles

- Moins de 150 mots.
- Écrivez "Aucun" dans une section vide ; ne supprimez jamais la section.
- Chaque action a **un seul** responsable (une personne, jamais une équipe) et **une seule** date
  (jamais "dès que possible").
- Chaque blocage nomme la personne qui peut le lever.
- Publiez-le dans un canal partagé, jamais dans un message direct, et mettez-en le lien dans le fil
  d'origine.

## Exemple

```
COMPTE RENDU · Relances de paiement · 2026-12-04 · 15 min · @ana @luis @marta

Décision :  3 relances automatiques sur 7 jours (jours 1, 3, 7), puis un e-mail au client.
Détails :   - S'applique uniquement aux renouvellements, pas aux premiers achats
            - Les comptes restent actifs pendant la période de relance
Actions :   - Configurer le calendrier de relances chez le prestataire de paiement · @luis · échéance 2026-12-09
            - Mettre à jour le texte de l'e-mail de paiement échoué · @marta · échéance 2026-12-08
Blocages :  - Accès au bac à sable du prestataire pour les tests · @ana · requis avant le 2026-12-05
```
