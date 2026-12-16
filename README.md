# Lunéa — Soins & Cosmétiques (démo)

Site de vente **imaginaire** de soins visage, capillaires et cosmétiques, **Femme & Homme**,
centré sur la **disponibilité** : le stock de chaque produit est visible par format et par boutique.

> Démo : Lunéa est une marque inventée. Rien n'est vraiment vendu ni payé.

## Ouvrir le site

Deux pages : `index.html` (les produits) et `contact.html` (« Nous écrire »). HTML + CSS + JavaScript, sans installation.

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

## « Nous écrire » : les messages arrivent par e-mail

La page `contact.html` (bouton « ✉️ Nous écrire », et « Poser une question » dans chaque fiche)
envoie le message du visiteur **sur ton e-mail** via Web3Forms. Ton adresse e-mail et ton numéro
de téléphone ne sont **jamais écrits** dans le site (le téléphone est affiché masqué).
Dans l'e-mail reçu, clique sur « Répondre » : tu réponds directement au visiteur.

Même clé que pour les likes : `lunea-cle` (elle se règle dans les deux pages).

## Espace propriétaire : changer produits, prix et stock sans code

Lien « Espace propriétaire » en bas du site (ou tape `lunea-gestion`).

1. **Une seule fois** : tape `lunea-mdp` et choisis ton mot de passe.
   Il n'est jamais écrit en clair : seule son empreinte (SHA-256) est gardée dans `gestion.html`.
2. Ouvre la page, entre ton mot de passe : change les prix, le stock (boutons − / +),
   ajoute, modifie, masque ou supprime des produits.
3. Clique sur **💾 Enregistrer** puis **⬇️ Télécharger produits.js**.
4. Tape `lunea-produits` : le nouveau catalogue remplace l'ancien et part sur GitHub.

Tous les produits sont dans `produits.js`. Réinstaller Lunéa ne l'écrase pas, et garde ton mot de passe.
Attention : le site est public et sans serveur. Le mot de passe protège la page, pas les données
(le catalogue est de toute façon visible par tous sur le site).

## Nouveautés

- **Tout le site en 3D** : chaque produit (catalogue, univers, Femme/Homme, accueil, vus récemment) est dessiné en 3D et tourne. Le produit survolé tourne plus vite.
- **Ordre alphabétique** : les produits, univers et filtres sont rangés de A à Z (tri Z → A possible).
- **Vitrine 3D** et **fiches produit en 3D** : les flacons tournent tout seuls, on les fait tourner à la souris ou au doigt (Three.js).
- **Vus récemment** : les derniers produits ouverts par le visiteur.
- **Toutes les langues** : menu 🌐 avec plus de 120 langues (traduction automatique Google). Le choix est gardé.
- **Mode clair / sombre** : bouton 🌙 / ☀️, le choix est gardé sur les deux pages.

La 3D et les traductions ont besoin d'Internet.
