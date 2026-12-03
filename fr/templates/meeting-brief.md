# Modèle de note préalable

Exigée par [R5](../rules/R05-no-brief-no-meeting.md). Une page au maximum. Mettez-en le lien dans
l'invitation, et placez la ligne "Décision attendue" dans l'invitation elle-même.

```
NOTE · <Sujet> · <AAAA-MM-JJ HH:MM> · 15 min

Décision attendue :  <une question qui se conclut par une décision>
Décideur :           @nom
Participants :       @nom (pourquoi nécessaire), @nom (pourquoi nécessaire)   ← 5 au maximum, décideur compris
Contexte :           - <5 puces au maximum dont un lecteur a besoin pour décider>
Options :            1. <option> 2. <option>
Recommandation :     <option et pourquoi, ou "Aucune">
Fil écrit :          <lien vers le fil où le sujet a commencé (R4)>
```

## Exemple

```
NOTE · Relances de paiement · 2026-12-04 14:20 · 15 min

Décision attendue :  Relançons-nous automatiquement les paiements par carte échoués, et combien de fois ?
Décideur :           @ana
Participants :       @luis (responsable du service de facturation), @marta (données sur le volume du support)
Contexte :           - 4% des renouvellements échouent à la première tentative de prélèvement
                     - Le support traite ~120 tickets de paiement échoué par mois
                     - Notre prestataire de paiement permet des relances planifiées sans coût supplémentaire
Options :            1. Pas de relance (aujourd'hui)  2. 3 relances sur 7 jours  3. 5 relances sur 14 jours
Recommandation :     2 : récupère la plupart des échecs sans garder des comptes ouverts pendant deux semaines
Fil écrit :          fil #billing, 2026-12-02
```
