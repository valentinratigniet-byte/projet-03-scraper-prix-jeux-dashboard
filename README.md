# Projet 03 — Suivi de prix de jeux vidéo + mini web app

[![CI](https://github.com/valentinratigniet-byte/projet-03-scraper-prix-jeux-dashboard/actions/workflows/ci.yml/badge.svg)](https://github.com/valentinratigniet-byte/projet-03-scraper-prix-jeux-dashboard/actions/workflows/ci.yml)

> Suivre les prix et repérer les meilleures affaires demande de **collecter,
> structurer et visualiser** une donnée qui n'existe pas sous forme de dataset
> propre. Ce projet collecte des bons plans jeux, les stocke, et les expose dans une
> **web app** avec filtres réactifs et mise en avant des meilleures offres.

**👉 App en ligne : https://projet-03-scraper-prix-jeux-dashboard.onrender.com**
*(plan gratuit Render : le service s'endort après 15 min d'inactivité — la
première visite prend ~30-50 s pour se réveiller)*

Aperçu figé (secours) : https://claude.ai/code/artifact/d5f09fe5-d4a7-4c49-ab40-51487d80077c

🗺️ **[Schéma du dépôt (GitDiagram)](https://gitdiagram.com/valentinratigniet-byte/projet-03-scraper-prix-jeux-dashboard)** : vue d'ensemble générée automatiquement à partir du code.

## 🧩 Ce que fait le projet

```mermaid
flowchart LR
    API["API CheapShark<br/>bons plans multi-boutiques"] -->|fetch_deals.py| DB[("SQLite<br/>data/deals.db")]
    DB --> APP["App Flask<br/>filtres réactifs + Chart.js"]
    APP --> USER["Utilisateur<br/>repère les bonnes affaires"]
    CRON["GitHub Actions<br/>cron quotidien 6h UTC"] -.->|redeploy| BUILD["Build Render<br/>= rejoue la collecte"]
    BUILD -.-> DB

    style APP fill:#137A8B,color:#fff
    style API fill:#E4A93C,color:#1a1a1a
```

1. **Collecte** ([`src/fetch_deals.py`](src/fetch_deals.py)) — API publique **CheapShark**
   (bons plans multi-boutiques, sans clé). Choix **éthique** vs scraping fragile —
   voir [docs/ethique-scraping.md](docs/ethique-scraping.md).
2. **Stockage** — **SQLite** (`data/deals.db`), rejouable et planifiable.
3. **Web app** ([`app.py`](app.py) + Flask) — page avec **filtres réactifs**
   (recherche, prix max, réduction min, boutique), **KPIs**, graphique par boutique
   (Chart.js), et cartes d'offres avec **jeux gratuits mis en avant**.

Identité visuelle « Petrol & Ambre », cohérente avec le portfolio.

## 🧭 Méthodologie : la démarche, étape par étape

**1. Chercher une API avant de scraper.** La donnée (des prix dans plusieurs boutiques) n'existe pas en jeu de
données. Avant d'écrire un scraper, j'ai cherché une source prévue pour ça : l'API publique CheapShark, sans clé.
C'est légal, stable (pas de casse au moindre changement de HTML) et sans charge inutile sur un site marchand. Les
règles à suivre s'il fallait scraper sont dans [docs/ethique-scraping.md](docs/ethique-scraping.md).

**2. Collecter peu, poliment.** 3 pages de 60 offres triées par réduction, avec un User-Agent identifiable, une
fois par jour. Les noms de boutiques sont lus dans l'API plutôt que codés en dur.

**3. Nettoyer à la collecte.** Un même jeu apparaît dans plusieurs boutiques : on garde une ligne par titre, celle
qui a la meilleure réduction. Les notes absentes (Metacritic, Steam) deviennent 0 au lieu de faire planter la page.

**4. Stocker simplement.** Une table SQLite remplacée à chaque collecte : l'app montre l'état du jour. Pour
180 lignes, un serveur de base de données n'apporterait rien.

**5. Montrer ce qui aide à décider.** Les filtres (prix max, réduction min, boutique, recherche) répondent à la
seule question de l'utilisateur : « est-ce le bon moment pour acheter, et où ? ». Les jeux gratuits sont mis en avant.

**6. Vérifier à chaque push, sur la vraie API.** La CI lance une vraie collecte puis vérifie que la base n'est pas
vide, que les champs attendus sont là, que le tri est bon et que les pages répondent.

**Ce que j'ai écarté et pourquoi :** le scraping d'un site marchand (fragile et souvent contraire à ses
conditions), un historique des prix (hors du besoin de départ, c'est la limite principale : on voit le prix du
jour, pas sa courbe).

## 🚀 Lancer en local

```bash
pip install -r requirements.txt
python src/fetch_deals.py     # collecte -> data/deals.db (~160 offres)
python app.py                 # -> http://localhost:5000
```

## ☁️ Déployer (Render)

Le repo contient un **Blueprint** [`render.yaml`](render.yaml) : build =
`pip install -r requirements.txt && python src/fetch_deals.py` (régénère
`data/deals.db`, gitignoré, à chaque déploiement), start = `gunicorn app:app`.

1. Sur [render.com](https://render.com) → **New → Blueprint** → connecter ce repo GitHub.
   Render lit `render.yaml` et configure tout automatiquement (plan gratuit).
2. Une fois le service créé → **Settings → Deploy Hook**, copier l'URL.
3. Dans le repo GitHub → **Settings → Secrets and variables → Actions** → nouveau secret
   `RENDER_DEPLOY_HOOK_URL` avec cette URL.
4. Le workflow [`.github/workflows/refresh-deploy.yml`](.github/workflows/refresh-deploy.yml)
   déclenche un redeploy chaque jour à 6h UTC (+ bouton manuel dans l'onglet *Actions*) —
   chaque redeploy rejoue la collecte CheapShark, donc les prix se rafraîchissent.

*(Railway fonctionne aussi via le `Procfile` fourni, sans le Blueprint Render.)*

## 🗂️ Structure

```
projet-03-scraper-prix-jeux-dashboard/
├── app.py                 ← web app Flask (page + /api/deals)
├── src/fetch_deals.py     ← collecte CheapShark -> SQLite
├── test_app.py            ← self-check : donnees valides, triees, routes OK
├── templates/index.html   ← dashboard (filtres réactifs + Chart.js)
├── requirements.txt · Procfile · render.yaml
├── .github/workflows/
│   ├── ci.yml                 ← fetch reel + self-check a chaque push
│   └── refresh-deploy.yml     ← redeploy quotidien (rafraîchit les prix)
└── docs/ethique-scraping.md
```

## 💡 Insight

Le tri par réduction fait remonter les meilleures affaires du moment (dont des jeux
**gratuits à 100 %**) ; le filtre « réduction min » + « prix max » aide à repérer
la fenêtre d'achat idéale par boutique.

---

*Projet 03 du [Portfolio Data](https://github.com/valentinratigniet-byte). Collecter → structurer → visualiser une donnée
qui n'existait pas, dans une petite app déployable.*
