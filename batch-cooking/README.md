# 🍳 Cuisinez Malin — Batch Cooking Personnalisé

Un site statique pour créer un programme de batch cooking personnalisé en 5 minutes, avec liste de courses intelligente anti-gaspillage.

## ✨ Fonctionnalités

- **Questionnaire en 6 étapes** : personnes, repas par semaine, régime, cuisines préférées, aversions, temps disponible
- **14 recettes filtrées** selon vos réponses (régime, allergies, temps de cuisson)
- **Planning hebdomadaire** visuel sur 7 jours
- **Liste de courses intelligente** :
  - Ingrédients consolidés et regroupés par catégorie
  - Quantités calculées selon le nombre de personnes
  - Ingrédients partagés entre recettes fusionnés (zéro doublon)
  - Cases à cocher interactives avec barre de progression
  - Copier la liste en un clic / Impression optimisée
  - Astuce anti-gaspillage dynamique

## 🚀 Déploiement sur GitHub Pages

### 1. Créer le dépôt GitHub
```bash
# Initialiser git dans le dossier
git init
git add .
git commit -m "Initial commit — Cuisinez Malin"

# Créer le repo sur GitHub puis :
git remote add origin https://github.com/VOTRE_USERNAME/batch-cooking.git
git branch -M main
git push -u origin main
```

### 2. Activer GitHub Pages
1. Aller dans **Settings** → **Pages** du dépôt
2. Source : **Deploy from a branch**
3. Branch : `main` / `/ (root)`
4. Cliquer **Save**

Votre site sera disponible sur :
`https://VOTRE_USERNAME.github.io/batch-cooking/`

## 📁 Structure du projet

```
batch-cooking/
├── index.html      # Application complète (HTML + CSS + JS)
└── README.md       # Ce fichier
```

Tout est en un seul fichier `index.html`, aucune dépendance externe (sauf Google Fonts).

## 🛠 Technologies

- HTML5 / CSS3 / JavaScript vanilla
- Google Fonts (Playfair Display + DM Sans)
- Aucun framework, aucune dépendance npm
- Compatible mobile

## 📝 Personnaliser les recettes

Les recettes sont dans le tableau `RECIPES` dans le `<script>` de `index.html`. Chaque recette a :
- `name`, `emoji`, `color`, `desc` — affichage
- `time`, `portions`, `difficulty` — métadonnées
- `tags` — régimes et temps compatibles
- `cuisines` — origines culinaires
- `avoid` — ingrédients à exclure si l'utilisateur les rejette
- `badges` — étiquettes colorées
- `ingredients` — liste avec `name`, `qty`, `unit`, `cat` (pour la liste de courses)

## 📄 Licence

MIT — libre d'utilisation et de modification.
