# Relais : un outil de prospection piloté par agent

Relais est mon outil de prospection B2B par e-mail. Un agent IA le pilote de bout en bout :
- collecte des prospects (Google Maps, sites web) ;
- rédaction encadrée ;
- séquences avec relances ;
- envoi depuis plusieurs domaines ;
- lecture des réponses et alertes.

**Stack :** TanStack Start, Convex, moteur SMTP/IMAP côté serveur, scraper local. **261 tests automatisés.**

## Ce qui en fait un produit, pas un script

| Sujet | Mise en œuvre |
|---|---|
| **Délivrabilité** | SPF, DKIM 2048 bits, DMARC, en-tête de désinscription en un clic. Une boîte se met en pause automatiquement après 2 rebonds durs en 24 h ou sur un refus du serveur. Une page Santé fait des relevés horaires |
| **Qualité du contenu** | Un vérificateur automatique refuse tout message hors cadre (prix annoncé, question manquante…). Un message refusé est corrigé, jamais contourné |
| **Conformité par pays** | Les règles de prospection sont adaptées au pays du destinataire. Un « stop » exclut tout le domaine |
| **Langue** | Chaque e-mail est rédigé dans la langue officielle du pays du prospect |

## Un exemple d'itération pilotée par la data

1. **Mesure.** Le taux de réponse était faible. L'analyse du 23/11 a montré qu'aucun des 46 premiers e-mails ne posait de question.
2. **Hypothèse.** Un e-mail qui commence par l'entreprise du prospect et finit par **une seule question** obtient plus de réponses.
3. **Changement.** Le cadre de rédaction a été refait, puis 162 e-mails en attente ont été réécrits automatiquement et revérifiés.
4. **Suivi.**
   - Sur 7 jours, 1,7 % de réponses et 0,6 % de rebonds.
   - Une première réponse positive est arrivée après la 2ᵉ relance.
   - Le modèle de capacité a été recalculé : à 2 % de réponses, il faut environ 3,9 e-mails par prospect avec 3 relances.

Prochaine décision ouverte : réallouer l'effort entre l'e-mail et WhatsApp selon le canal qui convertit le mieux. Les données sont collectées pour trancher.
