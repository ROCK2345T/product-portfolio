# Delivery avec agents IA

J'utilise des agents IA (Claude Code et ses sous-agents) tous les jours, sur tous mes produits. Le but : livrer plus vite **sans baisser la barre de qualité**.

## Le cadre de travail

| Élément | Rôle |
|---|---|
| **PRD vivant** | Le problème, la cible, le périmètre et un decision log daté. L'agent le lit avant toute tâche, et chaque nouvelle décision y est ajoutée avec sa raison. |
| **Fichier de règles par dépôt** | Conventions, commandes, interdits (secrets, données personnelles, envois). C'est la « definition of done » lisible par l'agent. |
| **Skills** (procédures réutilisables) | Une procédure expliquée deux fois devient une compétence écrite. Exemples : déploiement, revue de PR, production quotidienne de PR sur un dépôt d'équipe. |
| **Boucle de vérification** | Créer, tester dans un vrai navigateur, corriger, retester. Une tâche n'est pas finie tant qu'elle n'a pas été vue en marche. |

## Les usages concrets

- **Audits multi-agents.**
  - Sur Samalid, 6 agents en parallèle (25/11), puis 5 (01/12), chacun sur un angle : accès, secrets, webhooks, logique métier, coûts.
  - Une faille moyenne de logique métier a été trouvée et corrigée.
- **Laboratoire de prompts et de cascades.**
  - 4 agents sur 40 entreprises réelles pour la recherche de décideurs.
  - La réussite est passée de 25 % à 85 %, avec un coût mesuré par entreprise.
- **Recherche produit.** Concurrents, prestataires de paiement, réglementation des données par pays : chaque recherche est rendue en document sourcé qui alimente le decision log.
- **Exécution.** Code, tests, migrations de données, déploiement, puis vérification dans le navigateur.
- **Opérations.** Prospection pilotée par agent ([Relais](06-relais.md)), avec des garde-fous écrits : cadre de rédaction vérifié automatiquement, plafonds d'envoi, pause automatique sur les signaux de délivrabilité.

## Quand **ne pas** mettre d'agent

Dans la cascade de recherche de décideurs de Samalid, j'ai choisi **un seul appel LLM par recherche** plutôt qu'une boucle multi-agents. Un agent qui fait plusieurs allers-retours relit tout son contexte à chaque tour, ce qui coûtait 2 à 3 fois plus cher pour un gain nul.

Même logique pour la détection d'arnaques de Kanaga : un tri par règles d'abord, puis un petit modèle, et le modèle le plus cher seulement sur les cas restants. Au premier passage réel, sur 29 vidéos collectées, 17 ont été écartées au tri et 4 seulement sont allées jusqu'au jugement final, pour environ 0,21 $.

## Garde-fous

- Les secrets restent hors du code et hors des documents. Un scan des secrets tourne en CI sur les nouveaux projets.
- Chaque projet a des plafonds de dépense et un coupe-circuit sur ses appels IA.
- Aucun message à un client ou à un prospect ne part sans un cadre validé, ou sans mon accord.
- Les fonctions sensibles (envoi de campagnes, par exemple) sont derrière un interrupteur, éteint par défaut.
