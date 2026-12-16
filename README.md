# Lunéa — Soins & Cosmétiques (démo)

Site de vente **imaginaire** de soins visage, capillaires et cosmétiques, **Femme & Homme**,
centré sur la **disponibilité** : le stock de chaque produit est visible par format et par boutique.

> Démo : Lunéa est une marque inventée. Rien n'est vraiment vendu ni payé.

## Ouvrir le site

C'est une seule page : `index.html` (HTML + CSS + JavaScript, sans installation).

- Double-clique sur `index.html`, **ou**
- dans Ubuntu (WSL) : `lunea`

## Ce qu'il y a dedans

- 21 produits (visage, capillaire, corps, maquillage, barbe & rasage), Femme / Homme / Mixte
- État du stock : En stock · Stock faible · Précommande · Rupture (avec date de retour)
- Tableau de disponibilité, filtres (pour qui, univers, type de peau/cheveux, besoin, prix), recherche, tri
- Fiche produit : formats, ingrédients, utilisation, disponibilité en boutique, alerte « Me prévenir »
- Diagnostic beauté, click & collect, panier avec livraison offerte dès 49 €
- Téléphone + mode sombre

## Modifier

- Produits : cherche `var P = [` dans `index.html` (nom, prix, formats, **stock**)
- Boutiques : `var STORES`
- Couleurs : `:root { ... }` en haut du fichier

## Les « J'aime » : tu reçois un message

Quand un visiteur clique sur ♥, il écrit son prénom une fois, puis tu reçois :
« Sarah a liké « Masque Boucles Karité » (Femme · Capillaire · 24,00 €) ».

- **Sur ton téléphone** : installe l'appli gratuite **ntfy**, puis abonne-toi au sujet
  `lunea-i5krlezd1dl8uz` (bouton +). Rien d'autre à faire.
- **Par e-mail** : crée une clé gratuite sur web3forms.com (avec ton e-mail), puis tape
  `lunea-cle` dans Ubuntu et colle la clé.

Les réglages sont en haut du script, dans `LIKE_SETTINGS`.
Un même visiteur ne t'envoie qu'un message par produit.
