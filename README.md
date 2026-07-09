# Galerie Grid

Composant de galerie responsive realise pour le projet 4.2 de la phase HTML/CSS/Git.

## Demo

- GitHub Pages : https://osiris-balonga.github.io/galerie-grid/
- Repository : https://github.com/Osiris-Balonga/galerie-grid

## Objectif

Creer une galerie de paysages en CSS Grid avec une image mise en avant, des overlays au hover et une adaptation mobile/tablette/desktop.

## Apercu

![Apercu de la galerie](assets/images/readme-preview.png)

## Fonctionnalites

- Grille CSS en 3 colonnes sur desktop
- Premiere image sur 2 colonnes et 2 lignes
- 9 photos locales optimisees de paysages
- Animation de reveal des images au chargement
- Overlay fluide au hover avec titre et description en bas dans un shadow
- Responsive: 1 colonne mobile, 2 colonnes tablette, 3 colonnes desktop
- HTML semantique avec `figure`, `figcaption`, `main` et `section`
- Chargement `lazy` sur les images secondaires
- Aucun JavaScript

## Structure

```text
galerie-grid/
+-- assets/
|   +-- images/
|       +-- credits.json
|       +-- *.jpg
+-- index.html
+-- style.css
+-- README.md
```

## Lancer le projet

Ouvrir `index.html` dans le navigateur.

## Sources des images

Les photos sont stockees localement et documentees dans `assets/images/credits.json`.
