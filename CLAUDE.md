# Steeven Studio : site de l'agence

Ce dépôt est le site public de Steeven Studio (création de sites web pour artisans, commerces et indépendants, basé à Lormont près de Bordeaux).

## Comment le site est publié
- Hébergé par GitHub Pages, branche `main`, dossier racine.
- Tout ce qui arrive sur `main` est en ligne environ une minute plus tard.
- Pas de build, pas de framework : des fichiers statiques.

## Fichiers
- `index.html` : tout le site (HTML, CSS dans `<style>`, JavaScript en bas de page).
- `assets/` : captures des réalisations, deux par site :
  - `xxx-ordi.jpg` : 1200 px de large ;
  - `xxx-mobile.jpg` : 390 × 844 px.
- `apercu.jpg` : image d'aperçu (1200 × 630) affichée quand on partage le lien sur WhatsApp. Elle contient aussi les prix.

## Modifications courantes
- **Prix** (249 € / 490 € / 790 €, suivi 29 €/mois) : chercher `249`, `490`, `790` et `29` dans `index.html`. Ils apparaissent dans :
  - les cartes Tarifs ;
  - le texte du haut de page ;
  - la balise meta description et `og:description` ;
  - les attributs `data-plan` et la liste « Formule » du formulaire.
  - `apercu.jpg` affiche aussi les prix : la refaire si les prix changent.
- **Ajouter une réalisation** :
  1. Ajouter une entrée dans `const WORKS` (script en bas de `index.html`) : nom, sous-titre, catégorie `auto` | `pneus` | `services`, lien, nom d'image, couleur de fond.
  2. Mettre les deux captures dans `assets/`.
- **Numéro WhatsApp / téléphone** : `const PHONE` dans le script. Chercher aussi `652851067` pour les liens `wa.me` et `tel:`.
- Le formulaire n'envoie rien à un serveur : il prépare un message WhatsApp vers Steeven.

## Règles
- Le propriétaire parle français, tutoie, et ne code pas. Expliquer simplement ce qui a été changé, sans jargon.
- Garder le style :
  - couleurs : noir `#0e0f11`, papier `#f5f4ef`, menthe `#b8f5d0`, vert `#17704c` ;
  - polices : Space Grotesk pour les titres, Inter pour le texte.
- Toujours vérifier l'affichage en largeur téléphone (375 px) : la plupart des visiteurs sont sur mobile.
- Ne pas inventer de promesses : pas de délais, de chiffres ou d'avis clients qui ne sont pas fournis.
- Ne jamais mettre en ligne la maquette d'un prospect sans son accord.
