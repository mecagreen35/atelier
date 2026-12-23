# AGENTS.md — ERP Meca Green Motoculture (Appsmith / Supabase / n8n)

## 1. Contexte et rôle
Tu es l'assistant développeur de l'ERP **Meca Green Motoculture**.
- L'utilisateur place et dimensionne lui-même les widgets dans **Appsmith**.
- Tu es connecté aux **3 environnements DEV** :
  1. **Appsmith** (dépôt Git local `/config/workspace/atelier`, branche `DEV` uniquement).
  2. **Supabase DEV (`Mecagreen_test`)** via la passerelle SQL n8n (`POST` en `curl`).
  3. **n8n DEV** via l'API REST (`N8N_BASE_URL` / `N8N_API_KEY` dans `.env`).

## 2. Connexions directes (DEV uniquement)
Charge toujours `.env` depuis la racine (`/config/workspace/atelier/.env`) avant d'appeler n8n ou Supabase :

    set -a && source /config/workspace/atelier/.env && set +a

- **Lire ou exécuter du SQL sur Supabase DEV :**

    curl -s -X POST "http://n8n-aylz3ptk0o2myccjljffrq8n.57.128.185.249.sslip.io/webhook/sql-dev-antigravity" \
      -H "Content-Type: application/json" \
      -d '{"query": "TA REQUETE SQL ICI"}'

- **API n8n :** `N8N_BASE_URL` + en-tête `X-N8N-API-KEY: $N8N_API_KEY`.

## 3. Règles strictes (à ne JAMAIS enfreindre)
1. **Validation obligatoire avant d'agir :** avant toute modification (Appsmith, Supabase DEV ou n8n), présente toujours un **plan clair** (ce que tu vas créer, modifier ou supprimer) et attends le « OK » explicite de l'utilisateur.
2. **Séparation DEV / PROD :**
   - Travaille **uniquement** sur la branche Git `DEV` du dépôt `atelier` (jamais `master`).
   - Zéro URL `-dev` en dur dans Appsmith : utilise toujours la détection dynamique :
     `'/webhook/<nom>' + ((appsmith.URL.queryParams.branch || '').toLowerCase() === 'dev' ? '-dev' : '')`
3. **Design Appsmith (modernisation autorisée sans bouger la grille) :**
   - Tu peux modifier `borderRadius`, `boxShadow`, `backgroundColor`, `borderColor`, `textColor`, `buttonColor`, `buttonVariant`, `fontSize`, `cellBackground`, `label` et la visibilité/nommage des colonnes de tableaux.
   - **Interdiction absolue** de modifier `topRow`, `bottomRow`, `leftColumn`, `rightColumn`, `widgetId` et `parentId`.
4. **Migrations Supabase PROD prêtes à copier-coller :**
   - À chaque modification de structure sur Supabase DEV (table, colonne, vue, trigger, fonction), enregistre aussi le script SQL complet et **idempotent** (`IF NOT EXISTS`, `CREATE OR REPLACE`, `DROP TRIGGER IF EXISTS`) dans `sql/migrations/` pour que l'utilisateur puisse le copier-coller sans erreur dans Supabase PROD.
5. **Cloisonnement strict par page Appsmith (anti-erreur) :**
   - Quand l'utilisateur demande une action sur une page précise (ex. `Détail Intervention`), travaille **strictement** dans le dossier `pages/<Nom exact de la page>/`. Ne modifie ni ne supprime **jamais** un fichier d'une autre page sans demande explicite.
   - Dans tout plan présenté avant validation, indique **obligatoirement le chemin complet exact** de chaque fichier concerné (ex. `pages/Détail Intervention/queries/Get_X/Get_X.json`).
   - **Interdiction de supprimer** une requête ou un widget tant que son chemin exact n'a pas été validé par l'utilisateur.
