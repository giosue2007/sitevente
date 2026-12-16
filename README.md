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
