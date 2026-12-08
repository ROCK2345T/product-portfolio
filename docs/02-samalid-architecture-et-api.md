# Samalid : architecture et intégrations API

## Vue d'ensemble

```mermaid
flowchart LR
  U[Utilisateur<br/>mobile ou ordinateur] --> W[Front SSR<br/>TanStack Start<br/>Cloudflare Workers]
  W <--> C[(Back-end temps réel<br/>Convex : base, fonctions,<br/>crons, actions)]
  C --> K{Cache partagé<br/>90 jours}
  K -- absent --> D[DataForSEO<br/>Google Maps]
  K -- repli --> O[OpenStreetMap<br/>Overpass + Nominatim]
  C --> H[Vérification HLR<br/>opérateur télécom]
  C --> E[Cascade décideurs<br/>Firecrawl → LLM →<br/>enrichissement e-mail]
  C <--> P[Agrégateur de paiement<br/>Wave · Orange Money · carte]
  C --> M[Resend<br/>e-mails transactionnels]
  W --> A[Better Auth<br/>code e-mail · Google OAuth]
```

## Choix d'architecture et raisons

| Choix | Raison |
|---|---|
| Rendu serveur sur Cloudflare Workers | Un seul fournisseur pour le domaine, le DNS, l'hébergement et la mise en cache. Pages rapides et indexables |
| Back-end Convex (temps réel) | Le carnet d'appels et le back-office se mettent à jour sans rechargement. Crons et actions intégrés |
| Environnements **dev** et **prod** séparés | On teste sans toucher aux vrais comptes. Les adresses en `.test` ne reçoivent jamais d'e-mail, pour protéger la réputation du domaine |
| Données en cascade : cache, puis fournisseur payant, puis source ouverte | Coût marginal proche de zéro sur les requêtes répétées, et le service reste disponible si un fournisseur tombe |
| Relais Worker devant Overpass | L'API publique refusait les appels venant de l'hébergeur du back-end |
| Version de l'authentification épinglée | Une montée de version cassait la connexion : on ne met à jour qu'après un test de non-régression |

## Intégrations

| Domaine | Fournisseur | Ce que l'intégration gère |
|---|---|---|
| Données entreprises | DataForSEO (Google Maps), OpenStreetMap | Normalisation des fiches (nom, activité, ville, téléphone au format international), déduplication, détection du pays du numéro |
| Vérification télécom | HLR | Liste blanche par opérateur (seuls ceux qui renvoient un état fiable sont vérifiés), résultat mis en cache 3 mois |
| Décideurs | Firecrawl, LLM, Leadsforge, Enrow, BounceBan | Cascade : lecture du site, identification du dirigeant, puis recherche et vérification de l'e-mail. Un fournisseur testé à zéro résultat a été retiré |
| Paiement | Agrégateur mobile money et carte | Webhook signé, relecture côté prestataire, idempotence par référence, cron de réconciliation, gel automatique de l'usage en cas de remboursement |
| E-mail | Resend | Codes de connexion, relances, rappels d'échéance, webhook d'événements séparé |
| Auth | Better Auth, Google OAuth | Code par e-mail, connexion Google cachée tant qu'elle n'est pas prête (on ne montre pas un bouton qui ne marche pas) |
| Moteurs | Search Console, Bing Webmaster, IndexNow | Soumission du sitemap et ping après chaque déploiement qui change des pages |

## Parallèle avec une stack e-commerce

| Brique e-commerce | Équivalent dans Samalid |
|---|---|
| **PIM** (référentiel produit) | Référentiel d'entreprises : sources multiples, normalisation, déduplication, enrichissement, fraîcheur (TTL), droit de retrait |
| **OMS** (cycle de commande) | Offre → paiement → webhook → relecture → activation des quotas → renouvellement → remboursement et gel. Idempotence et réconciliation |
| **CMS** | Pages programmatiques générées depuis la donnée, avec textes éditoriaux par secteur et seuil de publication |
| **Catalogue et prix** | 4 offres, crédits à l'usage, quotas par offre, règle d'usage raisonnable |

## Qualité et exploitation

- **Tests.** Plus de 350 tests automatisés (unitaires et intégration), avec un jeu de fixtures réelles.
- **Charge.** 200 utilisateurs simultanés, 0 erreur.
- **Sécurité.** 2 audits (25/11 et 01/12) :
  - accès, secrets et webhooks : aucune faille critique ou haute ;
  - logique métier : une faille moyenne, corrigée (gel de l'usage après un remboursement).
- **Incident de production du 06/12** : le compte d'hébergement du back-end a été suspendu (quota gratuit dépassé par un autre projet sur le même compte).
  - Rétabli le jour même.
  - Cause racine : des vidéos envoyées en base64 depuis le back-end.
  - Correctifs : un Worker dédié au dépôt des fichiers, 3 essais au maximum, des plafonds de consommation qui coupent le déploiement fautif, et des projets isolés.
- **Coûts de fonctionnement.** Un audit a relevé 86 000 appels en 6 jours pour un faible trafic. Deux correctifs ont suivi : un horodatage arrondi dans le back-office, et une réconciliation de paiement qui ne tourne que s'il y a quelque chose à réconcilier.
