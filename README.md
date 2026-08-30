# Portfolio — Manel Benchenni

Site vitrine statique (HTML/CSS/JS pur, aucune dépendance à installer) présentant
le profil, l'expérience et les projets de Manel Benchenni. Compatible mode clair
et mode sombre (bouton en haut à droite, mémorisé automatiquement).

## Structure

```
portfolio/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── images/
│   ├── school-management/   → 1.jpg, 2.jpg, 3.jpg
│   ├── bakery-system/       → 1.jpg, 2.jpg, 3.jpg
│   └── dzeat/                → 1.jpg, 2.jpg, 3.jpg
└── README.md
```

## 1. Ajouter vos photos

Pour chaque projet, déposez jusqu'à 3 images dans le dossier correspondant
sous `images/`, en les nommant **exactement** `1.jpg`, `2.jpg`, `3.jpg`.

- Si vous n'avez que 1 ou 2 photos, c'est très bien : les emplacements
  manquants afficheront simplement un repère discret tant qu'ils ne sont
  pas remplis.
- Pour utiliser des `.png`, ouvrez `index.html` et remplacez `1.jpg` par
  `1.png` (etc.) dans les balises `<img>` du projet concerné.
- Compressez vos captures avant import (TinyPNG, Squoosh...) pour un
  chargement rapide — visez moins de 500 Ko par image.

Un fichier `LISEZ-MOI.txt` rappelle ces instructions dans chaque dossier ;
vous pouvez le supprimer une fois vos photos en place.

## 2. Personnaliser le contact

Dans `index.html`, section `id="contact"`, remplacez les liens LinkedIn et
GitHub (actuellement `href="#"`) par vos vraies URLs.

## 3. Tester en local

Ouvrez simplement `index.html` dans votre navigateur, ou lancez un petit
serveur local (recommandé pour que les images se chargent sans souci) :

```bash
cd portfolio
python3 -m http.server 8000
```

Puis rendez-vous sur `http://localhost:8000`.

## 4. Publier sur GitHub

```bash
cd portfolio
git init
git add .
git commit -m "Portfolio initial"
git branch -M main
git remote add origin https://github.com/<votre-nom-utilisateur>/<nom-du-repo>.git
git push -u origin main
```

## 5. Activer GitHub Pages (hébergement gratuit)

1. Sur GitHub, ouvrez le dépôt → onglet **Settings**.
2. Menu **Pages** (dans la barre latérale gauche).
3. Sous **Build and deployment** → **Source**, choisissez **Deploy from a
   branch**.
4. Branche : `main`, dossier : `/ (root)` → **Save**.
5. Après une à deux minutes, votre site est en ligne à l'adresse :
   `https://<votre-nom-utilisateur>.github.io/<nom-du-repo>/`

Cette adresse est celle à envoyer aux entreprises.
