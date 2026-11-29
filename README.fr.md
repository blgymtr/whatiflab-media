<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="What If Lab media"></p>

[English](README.md) · **Français** · [Español](README.es.md) · [Deutsch](README.de.md)

# What If Lab media

Hébergement des vidéos des reels @whatiflab.science. Le dépôt sert 22 courtes vidéos MP4 du dossier `v/` via GitHub Pages, afin qu'elles puissent être récupérées par URL directe.

**Site en ligne :** https://blgymtr.github.io/whatiflab-media/

## Pourquoi ce projet

Publier un reel sur Instagram par un flux automatisé exige que la vidéo soit accessible à une URL directe publique. Un hébergement statique gratuit règle cela : chaque vidéo terminée est ajoutée à ce dépôt et servie par GitHub Pages. Le dépôt est ce stockage pour les reels @whatiflab.science.

## Ce que ça fait

- Sert 22 courtes vidéos MP4 verticales depuis le dossier `v/`, chacune accessible par une URL directe.
- Nomme les fichiers avec un numéro d'ordre et un sujet, par exemple `01_moon-disappears.mp4`, `02_black-hole.mp4` et `22_magnetic-field.mp4`.
- Contient une page d'attente d'une ligne (`index.html`) pour que la racine du site réponde.

## À quoi ça sert

- Transmettre une URL vidéo publique à une étape de publication Instagram.
- Garder une archive des reels scientifiques « et si » terminés.
- Réutiliser les mêmes fichiers ailleurs, puisque chacun a une adresse stable.
- Vérifier rapidement quels sujets ont déjà été publiés grâce aux noms de fichiers numérotés.

## Pistes d'amélioration

- Ajouter un fichier manifeste (par exemple JSON) qui relie chaque fichier à sa légende, son sujet et son état de publication.
- Ajouter des images d'aperçu pour voir une vidéo sans la télécharger.
- Remplacer la page d'attente par un index qui liste les vidéos.
- Ajouter un petit script qui vérifie que chaque fichier de `v/` est un MP4 lisible de la taille attendue.
- Prévoir un schéma simple de versions, au cas où une vidéo est refaite alors que l'URL doit rester la même.
- Documenter la règle de nommage et la façon d'ajouter de nouvelles vidéos.

## Aperçu

![Images de six vidéos de What If Lab](docs/images/contact-sheet.png)

*Une image de chacune de six vidéos (01_moon-disappears, 02_black-hole, 05_earth-stops, 12_hole-through-earth, 17_earth-rings, 22_magnetic-field) : une question « What if » en titre avec une illustration simple en dessous.*

## Contenu

- `index.html` : une page d'espace réservé d'une seule ligne
- `v/` : les vidéos MP4 (22 fichiers, numérotés et nommés selon le sujet, environ 170 MB au total)

Ce dépôt ne contient que des fichiers média. Il n'y a ni code, ni données personnelles, ni clés.
