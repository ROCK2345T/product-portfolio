# Samalid : data, SEO et pricing

## Data

### Ce qui est mesuré

| Mesure | Valeur | Ce qu'elle a déclenché |
|---|---|---|
| Fiches avec téléphone (test réel : 100 pharmacies à Dakar) | 95 % pour 0,002 $ | Validation du fournisseur de données |
| Complétion de l'onboarding | 19 % | Passage de 5 à 3 écrans |
| Décideur trouvé (test sur 20 entreprises) | 18/20 trouvés, 16/20 confirmés en poste, 12/20 avec e-mail vérifié ou probable | Taux non affiché tant qu'il n'est pas confirmé sur 100 entreprises |
| Décideur, v2 en labo (40 vraies entreprises) | Réussite de **25 % → 85 %**, téléphone du dirigeant de 0 → 18 %, ≈ 0,14 $ par entreprise | Mise en production prévue |
| Couverture HLR au Sénégal | ≈ 3 % des numéros vérifiables | Révision de la promesse marketing |
| Coût d'un décideur trouvé | ≈ 83 FCFA, dont 62 % de LLM | Recherche d'un modèle moins cher sur les étapes simples |

### Instrumentation

- **Attribution.** La source de chaque inscription est tracée (réseau, vidéo, partenaire) et gardée 60 jours.
- **Funnel.** Le back-office suit le funnel étape par étape, de l'inscription au paiement.
- **Coûts fournisseurs.** Les soldes sont relevés chaque jour, avec une alerte sous un seuil : une recherche ne doit jamais échouer faute de crédit.
- **Garde-fous de coût.** Des plafonds par compte et par jour protègent la marge contre les abus.

### Règle

> Une promesse ne s'affiche pas avant d'être mesurée.

Les mesures sur de petits échantillons sont signalées comme telles et refaites à plus grande échelle avant d'entrer dans le marketing.

## SEO

**Objectif :** qu'un commercial qui cherche « entreprises Dakar » ou « imprimeries Abidjan » trouve Samalid.

### Ce qui est en place

- **Balises par page.** Titre, description, canonical et Open Graph pour chaque page.
- **Données structurées (JSON-LD).**
  - Accueil : Organization, WebSite, SoftwareApplication (prix en XOF) et FAQPage.
  - Pages internes : BreadcrumbList.
- **Pages programmatiques.**
  - Arborescence : `/entreprises/{pays}/{ville}/{secteur}`, soit 15 secteurs × 2 villes.
  - Chiffres recalculés chaque nuit.
  - Texte éditorial écrit à la main pour chaque secteur.
- **Seuil de qualité.** Une page n'existe (200, et entrée dans le sitemap) qu'à partir de 15 entreprises récentes. En dessous, elle renvoie un vrai 404, pour éviter le contenu mince.
- **Données personnelles.** Les pages publiques n'affichent jamais de nom, de numéro ni de dirigeant, seulement des agrégats. Chaque page propose un lien de retrait.
- **Technique.**
  - Sitemap dynamique avec un vrai `lastmod`.
  - `robots.txt` revu : les pages en `noindex` restent accessibles pour que Google lise la directive.
  - Redirections http → https et www → apex.
  - IndexNow à chaque déploiement.
  - `llms.txt` pour les moteurs IA.
- **Suivi.** Search Console et Bing Webmaster sont branchés.
  - Les alertes de couverture ont été traitées : 3 fausses URL en 404 (des modèles de route lus comme des liens) redirigées en 301, et des `Disallow` retirés.

### Stratégie de déploiement

La publication se fait **par vagues**. La vague 2 n'est lancée que si plus de 60 % de la vague 1 est indexée après 4 à 6 semaines de lecture de Search Console (relecture prévue début janvier 2027).

Certaines pages sont exclues volontairement :
- les intentions grand public (restaurants, hôtels) ;
- les pages par entreprise (données personnelles, contenu mince).

## Pricing

**Méthode :**
1. Prix des concurrents reconnus moins 30 %.
2. Contrôle de la marge avec les coûts unitaires mesurés, en comptant 3 % de frais de paiement.
3. Une échelle à 4 offres avec une offre leurre et une ancre haute.

| Offre | Prix par mois | Rôle |
|---|---|---|
| Starter | 13 000 FCFA | Entrée |
| Pro | 27 000 FCFA | Leurre |
| **Business** | **45 000 FCFA** | Recommandée |
| Équipe | 139 000 FCFA | Ancre haute |

**Règles d'usage :**
- Les décideurs se paient à l'usage, et rien n'est débité si rien n'est trouvé.
- Une fiche sans contact n'est pas décomptée.
- Les crédits n'expirent pas.
- Programme partenaires : 30 % de commission, portée à 40 % dès 10 clients actifs, pendant 12 mois.
