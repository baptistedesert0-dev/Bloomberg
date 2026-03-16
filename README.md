# ⬛ VEILLE TERMINAL — Guide de déploiement complet

> Terminal de veille financière style Bloomberg Terminal
> Stack: Next.js · Vercel · Anthropic Claude · RSS · CoinGecko · Twelvedata

---

## 🗂️ STRUCTURE DU PROJET

```
veille-terminal/
├── pages/
│   ├── _app.js              ← Point d'entrée React
│   ├── index.js             ← Interface principale (terminal)
│   └── api/
│       ├── news.js          ← Agrégateur RSS (14 sources)
│       ├── markets.js       ← Cotations (CoinGecko + Twelvedata)
│       ├── ai.js            ← Résumés Claude AI + récap quotidien
│       ├── calendar.js      ← Calendrier économique
│       └── digest-email.js  ← Envoi email quotidien
├── lib/
│   └── config.js            ← Configuration sources RSS et marchés
├── styles/
│   ├── globals.css
│   └── terminal.module.css  ← Styles Bloomberg-style
├── .env.example             ← Template des variables d'environnement
├── next.config.js
└── package.json
```

---

## 🔑 ÉTAPE 1 — Obtenir les clés API (toutes gratuites ou quasi-gratuites)

### 1. Anthropic (Claude AI) — $5 de crédit offert
1. Va sur https://console.anthropic.com
2. Crée un compte
3. Menu gauche → "API Keys" → "Create Key"
4. Copie la clé (commence par `sk-ant-...`)
5. Coût réel : ~$0.003/résumé ≈ moins de 1€/mois en usage normal

### 2. NewsAPI — 100 requêtes/jour GRATUIT
1. Va sur https://newsapi.org
2. Clique "Get API Key" → crée un compte gratuit
3. Ta clé apparaît dans le dashboard

### 3. Alpha Vantage — 25 requêtes/jour GRATUIT
1. Va sur https://alphavantage.co
2. Clique "Get your free API key" → remplis l'email
3. Clé reçue immédiatement

### 4. Twelvedata — 800 requêtes/jour GRATUIT
1. Va sur https://twelvedata.com
2. "Start for free" → crée un compte
3. Dashboard → "API Keys"

### 5. CoinGecko — GRATUIT sans inscription
- Aucune clé nécessaire ! L'API est publique.

---

## 🚀 ÉTAPE 2 — Déploiement sur Vercel (15 minutes, gratuit)

### Option A — Via GitHub (recommandé, le plus simple)

1. **Crée un compte GitHub** sur https://github.com (si pas déjà fait)

2. **Upload le projet** :
   - Va sur https://github.com/new
   - Nomme le repo "veille-terminal"
   - Clique "Create repository"
   - Glisse-dépose le dossier `veille-terminal/` dans GitHub Desktop
     OU utilise la commande :
     ```bash
     cd veille-terminal
     git init
     git add .
     git commit -m "Initial commit"
     git remote add origin https://github.com/TON-USERNAME/veille-terminal.git
     git push -u origin main
     ```

3. **Déploie sur Vercel** :
   - Va sur https://vercel.com
   - "Add New Project" → "Import Git Repository"
   - Sélectionne ton repo "veille-terminal"
   - Clique "Deploy" — Vercel détecte Next.js automatiquement

4. **Configure les variables d'environnement** :
   - Dans Vercel : Settings → Environment Variables
   - Ajoute chaque variable une par une :

   | Variable | Valeur |
   |----------|--------|
   | `ANTHROPIC_API_KEY` | sk-ant-ta-cle-ici |
   | `NEWS_API_KEY` | ta-cle-newsapi |
   | `ALPHA_VANTAGE_KEY` | ta-cle-alphavantage |
   | `TWELVEDATA_KEY` | ta-cle-twelvedata |
   | `EMAIL_FROM` | ton@gmail.com |
   | `EMAIL_PASSWORD` | mot-de-passe-app-gmail |
   | `EMAIL_TO` | destinataire@email.com |
   | `NEXT_PUBLIC_APP_URL` | https://ton-projet.vercel.app |

5. **Redéploie** : Vercel → Deployments → "Redeploy"

6. **Ton terminal est en ligne !** URL type : `https://veille-terminal.vercel.app`

---

### Option B — Test local d'abord (si tu veux tester avant de déployer)

```bash
# 1. Installer Node.js depuis https://nodejs.org (version LTS)

# 2. Dans le dossier du projet :
npm install

# 3. Créer le fichier de config :
cp .env.example .env.local
# Ouvre .env.local et remplace les valeurs

# 4. Lancer en local :
npm run dev

# 5. Ouvre http://localhost:3000
```

---

## 📧 ÉTAPE 3 — Configurer l'envoi email automatique

### Créer un "App Password" Gmail (obligatoire, le mot de passe normal ne marche pas)
1. Va sur https://myaccount.google.com/security
2. Active la "Validation en 2 étapes" si pas déjà fait
3. Va sur "Mots de passe des applications"
4. Sélectionne "Autre" → nomme-le "Veille Terminal"
5. Copie le mot de passe généré (16 caractères)
6. Colle-le comme valeur de `EMAIL_PASSWORD`

### Récap automatique chaque matin (Vercel Cron Jobs)
Ajoute ce fichier `vercel.json` à la racine du projet :
```json
{
  "crons": [
    {
      "path": "/api/cron-digest",
      "schedule": "0 7 * * 1-5"
    }
  ]
}
```
Puis crée `pages/api/cron-digest.js` — je te le génère sur demande.

---

## 🔄 MISES À JOUR

Pour mettre à jour le terminal, je t'enverrai des fichiers mis à jour.
Tu n'auras qu'à :
1. Remplacer les fichiers dans ton repo GitHub
2. Vercel redéploie automatiquement en 1-2 minutes

---

## 🛠️ PROCHAINES FONCTIONNALITÉS PRÉVUES

- [ ] Graphiques de prix intégrés (Chart.js)
- [ ] Screener d'actions (critères filtres)
- [ ] Portefeuille suivi en temps réel
- [ ] Export PDF du récap quotidien
- [ ] Mode mobile optimisé
- [ ] Notifications push navigateur
- [ ] Intégration TradingView widget
- [ ] Scoring de sentiment par article (positif/négatif/neutre)
- [ ] Multi-utilisateurs avec authentification
- [ ] Historique des récaps IA (base de données)

---

## ❓ SUPPORT

Si tu as un problème, dis-moi :
- Le message d'erreur exact
- L'étape où tu es bloqué
- Et je te guide étape par étape

---

*Veille Terminal v1.0 — Généré avec Claude Sonnet*
