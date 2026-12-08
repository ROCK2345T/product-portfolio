# Cheick Sidath N'Diaye — Product Builder (SaaS B2B, data, agents IA)

> Je conçois, je priorise et je livre des produits B2B en production, de la discovery au déploiement, avec des agents IA dans ma boucle de delivery tous les jours.
> Ce dépôt présente ma réalisation la plus récente, **Samalid**, ainsi que le produit et la méthode qui l'entourent.

**Contact :** cheick@cheickstudio.com · **Site :** [cheickstudio.com](https://cheickstudio.com) · **Produit en ligne :** [samalid.com](https://samalid.com)
**Disponibilité :** janvier à juin 2027, en freelance, à distance (Dakar, GMT : 1 h de décalage avec Paris en hiver).

---

## En 30 secondes

| | |
|---|---|
| **Réalisation récente** | **Samalid**, un SaaS B2B de prospection (recherche d'entreprises, vérification de numéros, recherche de décideurs, carnet d'appels, paiement mobile). Il est en production depuis le 16/11/2026. |
| **Mon rôle** | Product owner et builder, seul de bout en bout : problème, PRD, priorisation, architecture, intégrations API, pricing, SEO, data, mise en production, run. |
| **Rythme** | 90 commits en 3 semaines, plus de 350 tests automatisés, 2 audits de sécurité, 1 test de charge (200 utilisateurs simultanés, 0 erreur). |
| **Intégrations** | 10+ API tierces : données (DataForSEO, OpenStreetMap), vérification télécom (HLR), enrichissement (Firecrawl, Leadsforge, Enrow, BounceBan), LLM, paiement (Wave, Orange Money, carte via agrégateur, webhooks signés), e-mail transactionnel (Resend), OAuth Google. |
| **Méthode** | Les décisions sont écrites avec leur raison (decision log), les métriques sont mesurées avant d'être promises, et les sous-agents IA servent aux audits, aux tests et à l'exécution. |

## Ce que l'offre demande, et où le trouver ici

| Attendu de la mission | Preuve dans ce dépôt |
|---|---|
| Structurer une roadmap et prioriser les livraisons | [Decision log et priorisation de Samalid](docs/01-samalid-produit-et-decisions.md) |
| Coordonner Produit, Tech et Design | [Travail en équipe sur un CRM mobile](docs/05-equipe-et-delivery.md) : PR par tâche, maquette de 33 écrans comme référence, revues |
| Intégrations API, architecture technique | [Architecture et intégrations](docs/02-samalid-architecture-et-api.md) |
| Équivalents PIM / OMS / CMS | Catalogue de données d'entreprises normalisé, cycle commande → paiement → activation, contenu programmatique ([doc 02](docs/02-samalid-architecture-et-api.md), [doc 03](docs/03-samalid-data-seo-pricing.md)) |
| SEO | [Pages programmatiques, données structurées, indexation par vagues](docs/03-samalid-data-seo-pricing.md#seo) |
| Data et outils data | [Métriques mesurées, funnel, coûts unitaires](docs/03-samalid-data-seo-pricing.md#data) |
| Pratique quotidienne de l'IA, agents pour accélérer le delivery | [Delivery avec agents IA](docs/04-delivery-avec-agents-ia.md) et [Relais, un outil piloté par agent](docs/06-relais.md) |
| Migration de 20+ sites vers une plateforme commune | [Ma façon d'aborder la migration](docs/07-approche-migration-multi-sites.md) (hypothèses à valider avec vos équipes) |

## Les produits

| Produit | Ce que c'est | État |
|---|---|---|
| **[Samalid](https://samalid.com)** | SaaS B2B de prospection pour l'Afrique de l'Ouest francophone : des numéros qui passent, le bon décideur, le suivi des appels. | En production depuis le 16/11/2026, paiement mobile actif depuis le 01/12/2026 |
| **Relais** | Mon outil de prospection par e-mail piloté par agent : collecte, rédaction encadrée, séquences, délivrabilité, lecture des réponses. | Utilisé tous les jours, 261 tests |
| **[Kanaga](https://getkanaga.com)** | Détection d'arnaques et d'usurpation de marque sur TikTok, vidéos en wolof comprises (tri par règles, puis modèles IA en cascade). | En ligne depuis le 07/12/2026 |
| **CRM mobile pour commerçants** | Développement front-end en équipe de 3, sur un dépôt partagé. | Depuis octobre 2026 |

Le code des produits reste privé : il contient des données de prospects et des intégrations de paiement. Ce dépôt documente le **produit**, les **décisions** et la **méthode**. Je peux faire une démonstration en direct et un parcours du code en visio.

## Pourquoi ce profil pour cette mission

- **Je livre du concret.** Un produit B2B complet est passé de l'idée à la production en quelques jours, puis s'est amélioré chaque semaine sur des mesures réelles.
- **Je parle la langue de la Tech.** Je lis le code, je choisis l'architecture, j'écris les tests d'acceptation et je sais pourquoi une version de librairie est épinglée.
- **J'arbitre avec des chiffres.** Le coût unitaire, le taux de réussite et le coût d'un appel d'API sont mesurés avant chaque décision.
- **L'IA est mon outil de travail, pas un slogan.** J'orchestre des agents pour auditer, tester, rechercher et exécuter. Je sais aussi quand ne pas en mettre, par exemple quand un seul appel coûte 3 fois moins qu'une boucle d'agents.

Ce que je n'ai pas encore fait, je le dis : je n'ai pas piloté de migration de 20 sites. J'en ai décrit [ma façon de l'aborder](docs/07-approche-migration-multi-sites.md), à confronter à votre contexte dès la première semaine.
