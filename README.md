[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/rfUMV4LG)
# R111-2025-TP3 — Intégration CSS modulaire

Ce dépôt contient un site statique (HTML + assets) à styliser en CSS en suivant une architecture modulaire. L’objectif du TP est d’organiser le CSS proprement, d’importer Normalize, d’ajouter la police Inter, et de centraliser les variables issues de Figma.

## Sommaire

- Aperçu du projet
- Structure du dépôt
- Démarrage rapide
- Étapes demandées (détaillées)
- Exemples de code
- Liens utiles

## Aperçu du projet

Pages HTML déjà présentes (contenu statique) à styliser via votre feuille de style principale.

## Structure du dépôt

Structure actuelle (extrait) :

```
.
├── 404.html
├── about.html
├── contact.html
├── index.html
├── portfolio.html
├── project.html
├── assets/
│   ├── favicons/
│   ├── icons/
│   ├── img/
│   └── video/
└── README.md
```

Structure CSS à créer pour le TP :

```
src/
└── css/                                  # Ensemble des styles du projet
    ├── base/                             # Styles fondamentaux appliqués à tout le site
    │   ├── main.css                      # Règles globales (body, titres, liens, paragraphes…)
    │   └── media.css                     # Styles pour les médias : images, vidéos…
    ├── components/                       # Styles des composants réutilisables (boutons, cartes, modales…)
    ├── layout/                           # Styles liés à la structure du site
    │   ├── footer.css                    # Styles du pied de page
    │   └── header.css                    # Styles de l’en-tête
    ├── utils/                            # Fichiers utilitaires globaux
    │   ├── variables.css                 # Variables globales (couleurs, typos, espacements) exportées depuis Figma
    ├── vendors/                          # Fichiers tiers externes
    │   └── normalize.css                 # Copie locale de Normalize pour uniformiser le rendu entre navigateurs
    └── style.css                         # Fichier principal : point d’entrée qui importe tous les autres styles
```

## Démarrage rapide

- Ouvrez `index.html` à l'aide de l’extension VS Code « Live Server ».
- Reliez votre CSS principal depuis chaque page HTML : `src/css/style.css`.

Exemple dans l’`<head>` :

```html
<link rel="stylesheet" href="src/css/style.css" />
```

## Étapes demandées

1. Créer la structure CSS

- Créez `src/` puis `src/css/`.
- Ajoutez les fichiers listés dans « Structure CSS à créer ».

2. Ajouter la police Inter (Google Fonts) dans chaque page HTML (dans `<head>`)  en vous basant sur le code fourni par Google Fonts.

3. Importer Normalize.css

- Téléchargez `normalize.css` et placez-le dans `src/css/vendors/`.
- Importez-le en premier dans `style.css`.

4. Importer les variables depuis Figma

- Avec le plugin Figma « variables2css », exportez vos variables.
- Collez-les dans `src/css/variables.css` à l’intérieur de `:root { ... }`.

5. Écrire les styles globaux

- Dans `main.css` : body, titres, paragraphes, liens (typographies, tailles, couleurs, espacements).
- Dans `media.css` : règles pour les images, médias…

6. Styliser les composants

- `footer.css` puis éventuellement `header.css`.

## Liens utiles

- Normalize.css : https://necolas.github.io/normalize.css/
- Google Fonts — Inter : https://fonts.google.com/specimen/Inter
- Plugin Figma « variables2css »  : cherchez « variables2css » dans la communauté Figma

---

Conseil : gardez des imports propres, centralisez vos variables, et vérifiez le rendu sur toutes les pages (`index.html`, `about.html`, `portfolio.html`, etc.).
