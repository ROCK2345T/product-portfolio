# Samalid : produit, roadmap et decisions

## Le problème

Un commercial B2B en Afrique de l'Ouest francophone passe des heures à chercher des prospects, puis tombe sur des numéros qui ne passent plus. Les outils du marché (Apollo, Lusha, Hunter…) posent quatre problèmes :
- ils couvrent mal la région ;
- ils se paient en dollars, par carte ;
- ils coûtent 35 à 50 $ par mois en entrée de gamme ;
- ils vendent surtout des e-mails, alors qu'ici on prospecte **au téléphone et sur WhatsApp**.

Aucun concurrent direct n'est apparu en Afrique francophone lors de la recherche de marché (15/11/2026).

## La promesse

> Des numéros qui passent et le bon décideur, en quelques clics, pour le prix d'un forfait téléphonique, payable en mobile money.

Deux règles servent de filtre à chaque arbitrage :
1. **Utilité quotidienne.** Chaque fonctionnalité doit être si utile que l'utilisateur la recommande.
2. **Simplicité.** Quelqu'un qui n'a jamais utilisé ce genre d'outil comprend l'écran du premier coup.

## Périmètre de la V1 (6 fonctionnalités, livrées)

| # | Fonctionnalité | Pourquoi dans la V1 |
|---|---|---|
| 1 | Recherche d'entreprises par activité et ville | Le cœur du besoin |
| 2 | Numéro qui passe (vérification opérateur HLR) | La promesse différenciante |
| 3 | Recherche du décideur (jusqu'à 3 postes, e-mail, LinkedIn) | Appeler la bonne personne, pas l'accueil |
| 4 | Carnet d'appels (6 statuts, rappels, écran « Aujourd'hui ») | Ce qui fait revenir chaque jour, donc la rétention |
| 5 | Historique | Ne jamais payer deux fois le même prospect |
| 6 | Import et export Excel | La cible travaille sur Excel : on la rejoint là où elle est |

Autour de ces fonctions :
- onboarding guidé ;
- paywall avec comparatif des offres ;
- back-office temps réel ;
- alertes de solde des fournisseurs ;
- programme partenaires ;
- relances par e-mail à J+1 ;
- pages légales et formulaire de retrait d'entreprise.

## Decision log (extrait)

Chaque décision est écrite au moment où elle est prise, **avec sa raison**. Quand une décision est annulée, la ligne est barrée et datée, pas effacée. C'est le document que je relis avant toute priorisation.

| Date | Décision | Raison |
|---|---|---|
| 14/11 | Paiement par agrégateur (Wave, Orange Money, carte) plutôt que des intégrations directes | Une seule intégration pour plusieurs moyens de paiement et plusieurs pays |
| 15/11 | Pas de prélèvement automatique : paiement ponctuel, renouvelé par lien chaque mois | Le mobile money ne se prélève pas ; le client valide chaque paiement sur son téléphone |
| 15/11 | L'e-mailing automatisé est **hors périmètre** | Le besoin réel, ce sont des numéros qui passent. L'e-mailing est un autre produit |
| 16/11 | Facturation des décideurs à l'usage : rien n'est débité si rien n'est trouvé | « Payé seulement si trouvé » est la norme saluée du marché, et elle rassure |
| 16/11 | Pas de résolution de CAPTCHA : au premier blocage, la recherche bascule sur un fournisseur de secours | Conformité et risque pour le client |
| 16/11 | Librairie d'authentification épinglée à une version précise | La version suivante cassait la connexion. On ne monte de version qu'après un test de non-régression |
| ~~16/11~~ 19/11 | Collecte côté serveur (fournisseur de données, cache partagé) à la place d'une extension Chrome, **abandonnée le 22/11** | ≈ 30 FCFA pour 2 000 entreprises contre ≈ 6 800 FCFA avec la solution alternative, et l'installation de l'extension était une étape de friction de trop |
| 19/11 | Vérification HLR gardée 3 mois dans un cache partagé | Le HLR est le vrai coût unitaire ; le cache le mutualise entre clients |
| 24/11 | Encaissement manuel avant l'automatisation | Sans moyen de payer, augmenter la visibilité ne produit que des essais |
| 25/11 | Onboarding raccourci de 5 à 3 écrans | Taux de complétion mesuré à 19 % |
| 25/11 | Première recherche limitée à 30 résultats sur les 100 de l'essai | Plusieurs moments « aha » plutôt qu'un seul |
| 25/11 | Anti-abus : plafonds journaliers, 180 domaines jetables bloqués, alias e-mail normalisés | Un robot ouvrait des essais en série pour aspirer la base |
| 27/11 | Choix d'un agrégateur de paiement qui accepte un vendeur individuel | Débloquer l'encaissement sans attendre une structure juridique |
| 01/12 | Webhook de paiement « non confiant » : il déclenche une relecture chez le prestataire, chaque référence n'active qu'une fois, et un cron rattrape les oublis toutes les 15 min | Un webhook peut être rejoué, falsifié ou perdu |
| 02/12 | Nouvelle grille à 4 offres (13 000 / 27 000 / **45 000 recommandée** / 139 000 FCFA par mois) | Ancrage par le haut et offre leurre, construits à partir du prix des concurrents moins 30 % |
| 05/12 | Repositionnement de la cible : du commercial vers le dirigeant qui a une équipe commerciale | Le commercial ne paie pas de sa poche un outil qui sert son manager : le payeur n'est pas l'utilisateur |

## Comment je priorise

1. **Le payeur d'abord.** Qui sort la carte, ou le téléphone ? (décision du 05/12)
2. **Le coût unitaire mesuré** avant la fonctionnalité : coût par entreprise, par décideur trouvé, par vérification.
3. **Ce qui bloque le revenu passe avant ce qui l'augmente.** Le paiement avant l'acquisition, l'activation avant le SEO.
4. **Les promesses suivent les mesures.** Exemple : la vérification HLR ne couvre qu'environ 3 % des numéros sénégalais (l'opérateur principal ne renvoie pas un état fiable). La promesse « numéros vérifiés » est donc en cours de révision, plutôt que de rester affichée.
5. **Couper sans regret.** Extension Chrome, fournisseurs testés à zéro résultat : retirés et notés dans le log.

## Roadmap (état au 08/12/2026)

| Horizon | Contenu |
|---|---|
| **Maintenant** | Premiers clients payants, entretiens clients, alignement du site sur la nouvelle cible (dirigeants) |
| **Ensuite** | Révision de la promesse « numéro vérifié » selon l'opérateur ; recherche de décideurs v2 en production (85 % de réussite en labo) |
| **Plus tard** | Vague 2 des pages SEO (seulement si plus de 60 % de la vague 1 est indexée) ; interface en anglais (le code est prêt) |
