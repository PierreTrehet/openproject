# AGENT – Environnement de dev local et dépannage

Ce document résume les versions, la configuration et les étapes pour faire tourner OpenProject en développement (Rails + Angular) ainsi que les actions de dépannage que nous avons appliquées.

## Versions conseillées

- Ruby: 3.4.5 (cf. `.ruby-version`)
- Bundler: 2.7.x
- Rails: 8.0.2.1+
- Node.js: 22.15.x (package.json engines)
- npm: 10.1.x+
- PostgreSQL: 14–17 (exemples avec 17)
- Foreman ≥ 0.90.0 ou Overmind (+ tmux) pour `bin/dev`
- Angular CLI: 20.1.x (via dépendances frontend)

## Pré‑requis système

- PostgreSQL accessible en local (ou via Docker) avec un utilisateur ayant accès à une base de dev.
- Ruby installé (via rbenv/rvm) + `gem install bundler`.
- Node 22 + npm 10.
- Optionnel: `gem install foreman` pour `bin/dev` (ou Overmind).

## Configuration locale

Créer `.env.development.local` à la racine (adapter valeurs):

```
OP_DB_HOST=127.0.0.1
OP_DB_USER=<votre_user_pg>
OP_DB_PASS=<votre_mot_de_passe_pg>

# WSL/Windows: force Puma à écouter sur toutes les interfaces
HOST=0.0.0.0

# Frontend dev server
FE_HOST=localhost
FE_PORT=4200
OPENPROJECT_CLI_PROXY=http://localhost:4200
```

Remarques:
- Ne pas mettre `FE_HOST=0.0.0.0` (les navigateurs ne chargeront pas les assets correctement).
- Si vous utilisez un autre port pour Node, adaptez `FE_PORT` et `OPENPROJECT_CLI_PROXY`.

## Installation des dépendances

- Ruby gems et DB:
  - `gem install bundler --conservative`
  - `bundle install`
  - `bin/rails db:prepare`

- Frontend:
  - `cd frontend && npm ci`

Alternative tout‑en‑un (recommandé la première fois):
- `bin/setup_dev`

## Lancer l’application en développement

Option A – Deux terminaux (recommandé)
- Terminal 1 (frontend):
  - `cd frontend`
  - `FE_HOST=localhost FE_PORT=4200 npm run serve`
  - Attendre le message « http://localhost:4200/assets/frontend »
- Terminal 2 (Rails):
  - `rm -f tmp/pids/server.pid` (au cas où)
  - `HOST=0.0.0.0 bundle exec rails s -p 3000`
- Navigateur: http://localhost:3000

Option B – Foreman/Overmind (un seul terminal)
- Installer un des deux:
  - `gem install foreman` (simple), ou
  - Overmind (requiert tmux)
- Démarrer: `./bin/dev`

## Dépannage rapide

- « Ce site est inaccessible » sur 127.0.0.1:3000
  - Assurez‑vous que Puma écoute sur 0.0.0.0:
    - `HOST=0.0.0.0 bundle exec rails s -p 3000`
  - Supprimez un PID bloqué: `rm -f tmp/pids/server.pid`

- Page blanche/HTML sans styles
  - Vérifiez que le frontend tourne: http://localhost:4200/assets/frontend/main.js doit se télécharger.
  - Vérifiez la config assets:
    - `FE_HOST=localhost`, `OPENPROJECT_CLI_PROXY=http://localhost:4200`
  - Hard reload (Ctrl+F5).

- Assets Angular inaccessibles ou 404
  - Ne pas définir `FE_HOST=0.0.0.0`.
  - Redémarrer `npm run serve` après modification d’env.

- Avancer sans serveur Angular (fallback)
  - `export OPENPROJECT_DISABLE_DEV_ASSET_PROXY=1`
  - `cd frontend && npm run build && cd ..`
  - `HOST=0.0.0.0 bundle exec rails s -p 3000`

- Foreman quitte avec code 1
  - Identifiez le service fautif en lançant séparément:
    - Rails: `bundle exec rails server`
    - Frontend: `npm run serve`
    - Worker: `bundle exec good_job start`
  - Si DB invalide: ajustez `OP_DB_*` dans `.env.development.local` et `bin/rails db:prepare`.

## Configuration PostgreSQL (si besoin de créer l’utilisateur/DB)

Exemple (Ubuntu/WSL):

```
sudo -u postgres psql -c "DO $$ BEGIN IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname='op_user') THEN CREATE ROLE op_user LOGIN PASSWORD 'op_pass'; END IF; END $$;"
sudo -u postgres psql -c "ALTER ROLE op_user CREATEDB;"
sudo -u postgres createdb -O op_user openproject_dev
```

Adapter ensuite `.env.development.local` avec `OP_DB_USER`/`OP_DB_PASS`.

## Promotion d’un compte en administrateur

- Ouvrir la console Rails: `bin/rails c`
- Trouver l’utilisateur: `u = User.find_by(login: 'pierre')`
- Le rendre admin: `u.update!(admin: true)`
- S’assurer qu’il est actif:
  - `u.active?` ; sinon `u.activate; u.save!`
- Quitter: `exit`

## Ports et endpoints utiles

- Rails (Puma): http://localhost:3000
- Frontend assets dev: http://localhost:4200/assets/frontend/

## Divers

- Le worker GoodJob (Procfile.dev: `worker`) tourne en parallèle pour les tâches en arrière‑plan.
- En WSL/Windows, préférez `HOST=0.0.0.0` pour exposer Puma au navigateur Windows.

