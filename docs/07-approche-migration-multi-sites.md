# Comment j'aborderais la migration de 20+ sites B2B vers une plateforme commune

> Ce document est une **hypothèse de travail**, écrite sans accès à votre contexte. Son but est de montrer comment je raisonne, pas de prescrire. Je le confronterais à vos équipes dès la première semaine.

## Le principe : une plateforme, N vitrines

Un socle commerce headless commun (par exemple MedusaJS) porte les fonctions partagées : catalogue, prix B2B, stock, commandes, comptes clients. Chaque marque garde sa vitrine, son contenu et son SEO, branchés sur ce socle par API.

```mermaid
flowchart TB
  PIM[("PIM<br/>référentiel produit")] --> CAT
  CMS[("CMS<br/>contenu par marque")] --> F1
  CMS --> F2
  CMS --> F3
  subgraph CORE["Socle commerce commun"]
    CAT["Catalogue et canaux de vente"]
    PRI["Prix B2B, listes de prix, remises"]
    ORD["Commandes"]
    CUS["Comptes entreprises et acheteurs"]
  end
  ORD <--> OMS[("OMS / ERP<br/>exécution, facturation")]
  CORE --> F1["Vitrine marque 1"]
  CORE --> F2["Vitrine marque 2"]
  CORE --> F3["Vitrine marque N"]
```

## Les 30 premiers jours : cadrer avant de migrer

1. **Inventaire des 20+ sites.** Pour chaque site, je relève :
   - le chiffre d'affaires en ligne et le trafic organique ;
   - les spécificités B2B (devis, prix négociés, multi-acheteurs, paiement à terme) ;
   - les intégrations (PIM, OMS, ERP, transporteurs) ;
   - la dette technique et la date de fin de contrat de la plateforme actuelle.
2. **Cartographie des écarts.** Je classe les besoins en trois groupes :
   - communs à tous les sites (le socle) ;
   - partagés par quelques marques (des modules configurables) ;
   - propres à une seule marque (à challenger, ou à garder en extension).
3. **Le contrat d'API entre le socle, le PIM, l'OMS et le CMS.** Il fixe la source de vérité de chaque donnée (produit, prix, stock, client) et le sens de synchronisation de chacune.
4. **Une definition of done de la migration d'un site**, la même pour tous :
   - parité fonctionnelle validée ;
   - plan de redirections 301 testé ;
   - métriques de référence capturées (avant/après) ;
   - procédure de retour arrière prête.

## L'ordre de migration : par vagues, pilote d'abord

| Vague | Sites | Objectif |
|---|---|---|
| **Pilote** | 1 marque à faible risque et représentative | Éprouver le socle, l'outillage et la check-list |
| **Vague 1** | 3 à 5 marques proches du pilote | Industrialiser, mesurer la vélocité réelle |
| **Vagues suivantes** | Regroupées par similarité fonctionnelle | Réutiliser au maximum, réduire le spécifique |
| **En dernier** | Les sites les plus spécifiques ou les plus critiques en CA | Migrer quand le socle est mature |

Une vague suivante ne démarre que si la précédente a passé ses critères de sortie : trafic organique stable, taux de conversion stable, aucune régression critique ouverte. C'est la même logique que pour mes pages SEO : on n'étend que ce qui a fait ses preuves.

## Le risque n°1 : le SEO

Une migration de plateforme est le moment où l'on perd le plus de trafic organique. Pour chaque site :
- crawl complet avant la migration et table de redirections 301 URL par URL ;
- reprise des balises, des données structurées (Product, BreadcrumbList, Organization) et des canonicals ;
- soumission du sitemap le jour J, suivi de la Search Console pendant 4 à 6 semaines ;
- seuil d'alerte défini à l'avance (par exemple −15 % de clics en semaine 2), avec un plan d'action.

## Les agents IA pour accélérer le delivery

Ils interviennent là où la migration est répétitive et vérifiable :
- **Inventaire automatique** de chaque site existant (pages, gabarits, champs produit, URL) par crawl, puis analyse.
- **Mapping des données** de l'ancien modèle vers le nouveau, avec un rapport d'écarts relu par un humain.
- **Génération et vérification des redirections 301** : test automatique de chaque ancienne URL après la bascule.
- **Tests de non-régression** des parcours B2B clés (connexion acheteur, prix négocié, devis, commande) sur chaque vitrine.
- **Enrichissement du PIM** (descriptions, attributs manquants), toujours avec une validation humaine avant la publication.

## Le pilotage

- **Roadmap** à deux niveaux :
  - le socle : les capacités communes, livrées en continu ;
  - les migrations : un calendrier par vague.
- **Priorisation** par la valeur (CA en ligne, fin de contrat de l'ancienne plateforme) et par le risque (dépendances, spécificités).
- **Un tableau de bord** unique par site : statut, parité fonctionnelle, métriques avant/après, incidents.
- **Les décisions écrites avec leur raison**, comme dans mes propres produits. Elles sont relues avant chaque arbitrage.
