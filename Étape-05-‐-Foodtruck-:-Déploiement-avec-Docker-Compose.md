## 1. Objectif

Déployer les deux API **Node.js 24, Express et SQLite** du Foodtruck dans des conteneurs Docker indépendants.

- Créer une image Docker pour chaque microservice.
- Faire communiquer les conteneurs sur le réseau Docker Compose.
- Conserver les bases SQLite grâce à des volumes nommés.
- Mettre en place les contrôles de santé et le redémarrage automatique.

## 2. Installation du projet

Cloner le nouveau starter :

```bash
git clone https://github.com/CPNV-KMI-I321/I321-StarterCode-5.git
cd I321-StarterCode-5
npm run setup
```

Pour lancer les API hors Docker, utiliser deux terminaux :

```bash
npm run start:ingredients
```

```bash
npm run start:pizzas
```

- API Ingrédients : `http://localhost:3002` — Swagger : `http://localhost:3002/docs`.
- API Pizzas : `http://localhost:3001` — Swagger : `http://localhost:3001/docs`.
- Docker Desktop doit être démarré pour les tests Docker.
- Les bases SQLite et les configurations `.env` des anciennes étapes ne doivent pas être réutilisées.

## 3. Structure du projet

```text
I321-StarterCode-5/
├── ingredients-api/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── package.json
│   ├── package-lock.json
│   └── src/
├── pizzas-api/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── package.json
│   ├── package-lock.json
│   └── src/
├── compose.yaml
├── docs/
│   └── a-completer.puml
├── scripts/
│   └── test-docker.mjs
└── package.json
```

- **Dockerfile** : construit l'image de chaque API.
- **Compose** : configure les deux services, leurs ports, le réseau, les volumes et les contrôles de santé.
- **Volumes** : conservent les fichiers SQLite indépendamment des conteneurs.

## 4. Étapes de réalisation

### Étape 1 — Compléter les Dockerfile

Dans `ingredients-api/Dockerfile` et `pizzas-api/Dockerfile` :

1. Partir de `node:24-bookworm-slim`.
2. Copier `package.json` et `package-lock.json`.
3. Installer les dépendances avec `npm ci --omit=dev`.
4. Copier le dossier `src`.
5. Créer `/app/data` et donner les droits à l'utilisateur `node`.
6. Exposer le bon port, puis démarrer `src/server.js` sans privilèges administrateur.

Exemple pour l'API Ingrédients :

```dockerfile
FROM node:24-bookworm-slim
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY src ./src
RUN mkdir -p /app/data && chown -R node:node /app/data
ENV PORT=3002
ENV DB_PATH=./data/ingredients.sqlite
EXPOSE 3002
USER node
CMD ["node", "src/server.js"]
```

Pour Pizzas, utiliser le port `3001` et `DB_PATH=./data/pizzas.sqlite`.

### Étape 2 — Configurer les services Docker Compose

Dans `compose.yaml`, déclarer les services `ingredients-api` et `pizzas-api` avec leurs images construites localement et leurs ports.

| Service | Port sur l'hôte | Port dans Docker | Base SQLite |
|---|---|---|---|
| ingredients-api | 3002 | 3002 | `/app/data/ingredients.sqlite` |
| pizzas-api | 3001 | 3001 | `/app/data/pizzas.sqlite` |

Dans la configuration du service Pizzas, utiliser :

```yaml
environment:
  PORT: "3001"
  DB_PATH: ./data/pizzas.sqlite
  INGREDIENTS_API_URL: http://ingredients-api:3002
  HTTP_TIMEOUT_MS: "${HTTP_TIMEOUT_MS:-2000}"
```

**Important :** entre conteneurs, `localhost` désigne le conteneur lui-même. Il faut donc utiliser le nom DNS Compose `ingredients-api`.

### Étape 3 — Ajouter les volumes persistants

Monter un volume sur `/app/data` pour chacune des bases :

```yaml
volumes:
  - ingredients-data:/app/data
```

Pour le service Pizzas, utiliser `pizzas-data:/app/data`.

Déclarer les deux volumes à la fin de `compose.yaml` :

```yaml
volumes:
  ingredients-data:
  pizzas-data:
```

La commande `docker compose down` supprime les conteneurs, mais conserve les volumes nommés. Ne pas utiliser `--volumes` pour vérifier la persistance.

### Étape 4 — Configurer la santé et le démarrage

Chaque API expose déjà la route `/health`.

Définir un contrôle de santé qui vérifie un code HTTP réussi :

```yaml
healthcheck:
  test: ["CMD", "node", "-e", "fetch('http://127.0.0.1:3002/health').then(r => { if (!r.ok) process.exit(1); }).catch(() => process.exit(1))"]
  interval: 5s
  timeout: 3s
  retries: 10
  start_period: 10s
restart: unless-stopped
```

Pour Pizzas, utiliser `3001`.

Lancer Pizzas uniquement lorsque l'API Ingrédients est saine :

```yaml
depends_on:
  ingredients-api:
    condition: service_healthy
```

### Étape 5 — Démarrer les conteneurs

Depuis la racine du projet :

```bash
docker compose up --build -d
```

Contrôler leur état et leurs journaux :

```bash
docker compose ps
docker compose logs -f
```

Consulter les deux documentations Swagger :

- `http://localhost:3002/docs` pour les ingrédients.
- `http://localhost:3001/docs` pour les pizzas.

## 5. Diagramme de déploiement

Créer le diagramme dans `docs/a-completer.puml`. Il représente l'hôte, le réseau Compose, les ports publiés, les deux conteneurs, la communication HTTP par DNS et les volumes de données.

```plantuml
@startuml
title Déploiement des microservices Foodtruck
left to right direction
actor Client
node "Hôte Docker" {
  frame "Réseau Docker Compose" {
    node "ingredients-api\nPort 3002" as I
    node "pizzas-api\nPort 3001" as P
  }
  database "Volume ingredients-data" as VI
  database "Volume pizzas-data" as VP
}
Client --> I : localhost:3002
Client --> P : localhost:3001
P --> I : HTTP GET\nhttp://ingredients-api:3002
I --> VI : /app/data
P --> VP : /app/data
@enduml
```

## 6. Tests fonctionnels

### Étape 1 — Créer un ingrédient

Dans Swagger Ingrédients (`http://localhost:3002/docs`), utiliser `POST /api/ingredients` :

```json
{
  "name": "Tomate",
  "price": 1
}
```

Noter l'identifiant renvoyé, par exemple `1`.

### Étape 2 — Créer une pizza

Dans Swagger Pizzas (`http://localhost:3001/docs`), utiliser `POST /api/pizzas` :

```json
{
  "name": "Margherita",
  "price": 14.5,
  "ingredientIds": [1]
}
```

Vérifier le statut `201`, le champ `ingredientIds` et l'en-tête `Location`.

### Étape 3 — Vérifier la persistance

```bash
docker compose down
docker compose up -d
```

Vérifier que l'ingrédient et la pizza sont toujours présents avec leurs routes GET. Les volumes doivent avoir conservé leurs données.

### Étape 4 — Lancer les tests automatisés

```bash
npm test
npm run test:api
npm run test:docker
npm run test:acceptance
```

- `npm test` vérifie les fonctionnalités de départ.
- `npm run test:api` vérifie les API locales.
- `npm run test:docker` vérifie le déploiement et la persistance dans un projet Docker temporaire.
- `npm run test:acceptance` exécute les tests d'API et Docker.

Ne pas modifier les assertions. Docker doit être démarré avant les tests Docker.

## 7. Validation du laboratoire

- [ ] Dockerfile des deux API terminés.
- [ ] Dépendances installées avec `npm ci`.
- [ ] Utilisateur `node` autorisé à écrire dans `/app/data`.
- [ ] Ports et variables d'environnement configurés.
- [ ] Communication interne avec `http://ingredients-api:3002`.
- [ ] Deux volumes nommés déclarés.
- [ ] Contrôles de santé et `depends_on` configurés.
- [ ] Politique de redémarrage définie.
- [ ] Diagramme de déploiement réalisé.
- [ ] Données conservées après `docker compose down` et `up`.
- [ ] Tests automatisés exécutés avec succès.
