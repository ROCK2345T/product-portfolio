# Travail en équipe : CRM mobile pour commerçants

Depuis octobre 2026, je travaille comme développeur front-end dans une équipe produit de 3 personnes à Dakar. Le produit est un CRM mobile pour les vendeurs et les commerçants.

## L'organisation

| Rôle | Périmètre |
|---|---|
| Lead / intégrations | Mise en production, services externes (WhatsApp, paiement mobile, SMS) |
| Back-end | API et données |
| **Moi** | Écrans et parcours utilisateur |

## Ce que j'ai livré

Parcours et écrans livrés en pull requests :
- modèles de messages WhatsApp ;
- boîte de réception WhatsApp ;
- accueil après une vente ;
- écrans d'entrée ;
- corrections issues d'un audit.

Au moment de la répartition des rôles, le dépôt comptait 98 PR fusionnées.

## Comment je coordonne Produit, Tech et Design

- **Une PR par tâche**, liée à son issue, avec une description lisible par un non-développeur.
- **La maquette comme contrat.** Une maquette de 33 écrans sert de référence. Les écarts sont **signalés** dans la PR, jamais masqués.
- **Des tests en local** dans un environnement Docker identique à la production avant chaque PR, plus une relecture critique avant la demande de revue.
- **Un rapport quotidien** envoyé à l'équipe : ce qui est livré, ce qui bloque et qui doit débloquer.
- **Le respect du travail des autres.** Pas de push sur la branche d'un collègue sans son accord.
- **Sécurité par défaut.**
  - Aucune donnée client dans les URL.
  - L'envoi de campagnes est derrière un interrupteur, éteint par défaut.
- **Un prototype cliquable public** pour aligner l'équipe et les parties prenantes : [karnet.cheickstudio.com](https://karnet.cheickstudio.com).

## Ce que j'en retire pour un rôle de PM

Les blocages les plus longs n'étaient pas dans le code, mais dans les dépendances externes : comptes Meta Business, prestataires de paiement, facturation de la CI. Je les fais apparaître tôt, avec un responsable et une date, plutôt que de les découvrir le jour de la mise en production.
