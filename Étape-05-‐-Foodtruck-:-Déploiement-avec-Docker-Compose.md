## 1. Objectif

Faire évoluer le projet **Node.js 24, Express et SQLite** pour déployer les deux API indépendantes dans des conteneurs Docker avec **Docker Compose**.

- Construire une image Docker pour l'API Pizzas et une pour l'API Ingrédients.
- Permettre la communication HTTP entre les deux conteneurs avec le DNS interne de Compose.
- Conserver les données SQLite grâce à des volumes nommés.
- Vérifier l'état des API avec `/health` et définir une politique de redémarrage.
- Tester la communication et la persistance après recréation des conteneurs.

## 2. Installation du projet

Installer **Node.js 24 LTS**, Git et Docker Desktop, puis vérifier que Docker est démarré.

Cloner le nouveau starter :

```bash
git clone https://github.com/CPNV-KMI-I321/I321-StarterCode-5.git
cd I321-StarterCode-5
npm run setup
```

Pour lancer les API en local, utiliser deux terminaux :

**Terminal 1 — API Ingrédients**

```bash
npm run start:ingredients
```

**Terminal 2 — API Pizzas**

```bash
npm run start:pizzas
```

- Swagger Pizzas : `http://localhost:3001/docs`
- Swagger Ingrédients : `http://localhost:3002/docs`
- Les bases SQLite sont créées automatiquement par les applications.
- Pour personnaliser une API exécutée en local, copier son `.env.example` vers `.env` dans son propre dossier.

**Important :** ne pas réutiliser les bases SQLite ou les fichiers `.env` des étapes précédentes. Dans les conteneurs, la configuration est définie par `compose.yaml`.

## 3. Structure du projet

```text
I321-StarterCode-5/
├── compose.yaml
├── .env.example
├── ingredients-api/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── package.json
│   ├── package-lock.json
│   └── src/
│       ├── app.js
│       ├── server.js
│       ├── config/
│       ├── controllers/
│       ├── entities/
│       ├── routes/
│       └── services/
├── pizzas-api/
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── package.json
│   ├── package-lock.json
│   └── src/
│       ├── app.js
│       ├── server.js
│       ├── clients/
│       │   └── ingredientsClient.js
│       ├── config/
│       ├── controllers/
│       ├── entities/
│       ├── routes/
│       └── services/
├── docs/
│   └── a-completer.puml
├── scripts/
│   └── test-docker.mjs
└── tests/
```

- **Dockerfile** : décrit la construction de l'image de chaque API.
- **Compose** : configure les conteneurs, le réseau, les ports, les variables d'environnement et les volumes.
- **Healthcheck** : vérifie si le serveur HTTP répond via `/health`.
- **Volumes nommés** : conservent les fichiers SQLite même après suppression et recréation des conteneurs.

## 4. Étapes de réalisation

### Étape 1 — Compléter les Dockerfile

Dans `ingredients-api/Dockerfile` :

```dockerfile
FROM node:24-bookworm-slim
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY src ./src

RUN mkdir -p /app/data && chown -R node:node /app/data

ENV NODE_ENV=production
ENV PORT=3002
ENV DB_PATH=./data/ingredients.sqlite

EXPOSE 3002
USER node
CMD ["node", "src/server.js"]
```

Dans `pizzas-api/Dockerfile` :

```dockerfile
FROM node:24-bookworm-slim
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY src ./src

RUN mkdir -p /app/data && chown -R node:node /app/data

ENV NODE_ENV=production
ENV PORT=3001
ENV DB_PATH=./data/pizzas.sqlite

EXPOSE 3001
USER node
CMD ["node", "src/server.js"]
```

Les deux images installent les dépendances avec `npm ci`, copient le code source, préparent un dossier accessible à l'utilisateur `node` et démarrent le serveur Express.

### Étape 2 — Configurer Docker Compose

Dans `compose.yaml`, déclarer les deux services et leurs paramètres :

```yaml
services:
  ingredients-api:
    build: ./ingredients-api
    ports:
      - "${INGREDIENTS_PORT:-3002}:3002"
    environment:
      PORT: "3002"
      DB_PATH: ./data/ingredients.sqlite
    volumes:
      - ingredients-data:/app/data
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://127.0.0.1:3002/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s
    restart: unless-stopped

  pizzas-api:
    build: ./pizzas-api
    ports:
      - "${PIZZAS_PORT:-3001}:3001"
    environment:
      PORT: "3001"
      DB_PATH: ./data/pizzas.sqlite
      INGREDIENTS_API_URL: http://ingredients-api:3002
      HTTP_TIMEOUT_MS: "${HTTP_TIMEOUT_MS:-2000}"
    volumes:
      - pizzas-data:/app/data
    depends_on:
      ingredients-api:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://127.0.0.1:3001/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s
    restart: unless-stopped

volumes:
  ingredients-data:
  pizzas-data:
```

### Étape 3 — Utiliser le DNS interne de Compose

L'API Pizzas communique avec l'API Ingrédients à l'adresse :

```text
http://ingredients-api:3002
```

`ingredients-api` est le **nom DNS du service** sur le réseau Docker Compose. Dans un conteneur, `localhost` désigne ce conteneur lui-même, pas l'autre API.

La communication est donc :

```text
Client → localhost:3001 → Conteneur Pizzas
                                  |
                                  | GET http://ingredients-api:3002/api/ingredients/:id
                                  v
                           Conteneur Ingrédients
```

### Étape 4 — Rendre les bases SQLite persistantes

Chaque API conserve son fichier SQLite dans `/app/data`, relié à un volume nommé :

| Service | Fichier SQLite | Volume Docker |
|---|---|---|
| Pizzas | `/app/data/pizzas.sqlite` | `pizzas-data` |
| Ingrédients | `/app/data/ingredients.sqlite` | `ingredients-data` |

La commande `docker compose down` supprime les conteneurs mais **ne supprime pas les volumes nommés**. Il ne faut pas utiliser `--volumes` pendant le test manuel de persistance.

### Étape 5 — Configurer la santé et l'ordre de démarrage

Les deux applications fournissent déjà la route `GET /health` :

```json
{"status":"ok"}
```

Le `healthcheck` exécute une requête HTTP locale dans chaque conteneur. Un **code de sortie 0** indique la réussite du contrôle, tandis qu'un **code de sortie 1** indique un échec.

- `interval: 5s` : contrôler l'API toutes les 5 secondes.
- `timeout: 3s` : considérer le contrôle comme échoué après 3 secondes.
- `retries: 10` : attendre plusieurs échecs avant de marquer le conteneur `unhealthy`.
- `depends_on: condition: service_healthy` : attendre que l'API Ingrédients soit saine avant de démarrer Pizzas.
- `restart: unless-stopped` : redémarrer un conteneur après une interruption inattendue, sauf s'il a été arrêté volontairement.

L'ordre de démarrage ne garantit pas une disponibilité permanente de l'autre service : les erreurs réseau restent gérées par `ingredientsClient.js` de l'étape 4.

### Étape 6 — Démarrer les conteneurs

Depuis la racine du projet :

```bash
docker compose config
docker compose up --build -d
docker compose ps
```

Les deux services doivent démarrer et devenir `healthy`.

## 5. Diagramme UML de déploiement

Créer le diagramme dans `docs/a-completer.puml` :

```plantuml
@startuml
title Etape 05 - Deploiement Docker Compose
left to right direction

actor "Client / Swagger" as Client

node "Hote Docker" {
    frame "Reseau Docker Compose" {
        node "Conteneur Pizzas\nNode.js 24 / Express\nPort 3001" as Pizzas
        node "Conteneur Ingredients\nNode.js 24 / Express\nPort 3002" as Ingredients
    }

    folder "Volume pizzas-data\n/app/data" as VP
    folder "Volume ingredients-data\n/app/data" as VI
}

Client --> Pizzas : HTTP localhost:3001
Client --> Ingredients : HTTP localhost:3002
Pizzas --> Ingredients : GET /api/ingredients/:id\nhttp://ingredients-api:3002
Pizzas --> VP : pizzas.sqlite
Ingredients --> VI : ingredients.sqlite

note bottom of Ingredients
  GET /health
  restart: unless-stopped
end note

note bottom of Pizzas
  depends_on: ingredients-api healthy
  GET /health
  restart: unless-stopped
end note
@enduml
```

Le diagramme fait apparaître l'hôte Docker, le réseau commun, les ports publiés, les conteneurs, l'appel HTTP entre services et les volumes SQLite.

## 6. Tests fonctionnels

### Étape 1 — Construire et démarrer les conteneurs

```bash
docker compose up --build -d
docker compose ps
```

- Swagger Pizzas : `http://localhost:3001/docs`
- Swagger Ingrédients : `http://localhost:3002/docs`

### Étape 2 — Créer un ingrédient

Dans Swagger Ingrédients, effectuer `POST /api/ingredients` :

```json
{
  "name": "Tomate",
  "price": 1
}
```

Vérifier le code **201 Created** et relever l'identifiant renvoyé.

### Étape 3 — Créer une pizza

Dans Swagger Pizzas, effectuer `POST /api/pizzas` en utilisant l'identifiant de l'ingrédient :

```json
{
  "name": "Margherita",
  "price": 14.5,
  "ingredientIds": [1]
}
```

Vérifier le code **201 Created**, l'en-tête `Location` et le tableau `ingredientIds`.

### Étape 4 — Vérifier la persistance

Arrêter puis recréer les conteneurs **sans supprimer les volumes** :

```bash
docker compose down
docker compose up -d
```

Faire un `GET` sur la pizza et l'ingrédient précédemment créés. Les données doivent toujours être présentes.

**Ne pas utiliser `docker compose down --volumes` pour ce test.**

### Étape 5 — Exécuter les tests automatisés

Depuis la racine du projet, avec Docker démarré :

```bash
npm test
npm run test:api
npm run test:docker
npm run test:acceptance
```

- `npm test` : vérifie les fonctionnalités déjà acquises.
- `npm run test:api` : vérifie les API locales.
- `npm run test:docker` : teste la communication interservices et la persistance dans des conteneurs temporaires.
- `npm run test:acceptance` : lance les tests API et Docker de cette étape.

Ne pas modifier les assertions des tests. Le script Docker utilise un projet temporaire et nettoie uniquement ses propres conteneurs et volumes.
