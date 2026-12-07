## 1. Objectif

Faire communiquer deux API REST indépendantes : **Pizzas** (port 3001) et **Ingrédients** (port 3002). L'API Pizzas doit vérifier l'existence des ingrédients via HTTP avant de créer ou modifier une pizza.

Chaque API possède sa propre base SQLite. L'API Pizzas ne doit jamais accéder directement à la base de l'API Ingrédients.

## 2. Installation du projet

### Étape 1 — Cloner le dépôt

```bash
git clone https://github.com/CPNV-KMI-I321/I321-StarterCode-4.git
cd I321-StarterCode-4
npm run setup
```

Utiliser **Node.js 24 LTS**. Les bases SQLite sont créées automatiquement. Copier chaque `.env.example` en `.env` uniquement si une personnalisation est nécessaire.

### Étape 2 — Démarrer les deux API

Dans deux terminaux différents :

```bash
npm run start:ingredients
```

```bash
npm run start:pizzas
```

- Swagger Ingrédients : `http://localhost:3002/docs`
- Swagger Pizzas : `http://localhost:3001/docs`

## 3. Structure et fonctionnement

```text
I321-StarterCode-4/
├── ingredients-api/
│   ├── src/
│   └── .env.example
├── pizzas-api/
│   ├── src/
│   │   ├── clients/
│   │   │   └── ingredientsClient.js   # À compléter
│   │   └── services/
│   │       └── pizzasService.js      # Déjà fourni
│   └── .env.example
├── docs/
│   └── a-completer.puml              # Diagrammes à réaliser
└── tests/
```

Le contrôleur appelle `pizzasService`, qui valide les données, contacte `ingredientsClient` par HTTP, puis effectue une transaction SQLite locale uniquement si la vérification a réussi.

## 4. Implémentation du client HTTP

### Étape 3 — Configurer le service distant

Dans `pizzas-api/.env.example` :

```env
PORT=3001
DB_PATH=./data/pizzas.sqlite
INGREDIENTS_API_URL=http://localhost:3002
HTTP_TIMEOUT_MS=2000
```

### Étape 4 — Compléter `ingredientsClient.js`

Dans `pizzas-api/src/clients/ingredientsClient.js`, compléter `ensureExist(ids)` pour :

1. Lire `INGREDIENTS_API_URL` (valeur par défaut : `http://localhost:3002`).
2. Parcourir chaque identifiant reçu.
3. Effectuer `GET /api/ingredients/:id` avec `fetch()`.
4. Appliquer `AbortSignal.timeout()` avec la durée de `HTTP_TIMEOUT_MS` (2000 ms par défaut).
5. Transformer un statut 404 en erreur métier 400.
6. Retourner 503 lors d'une panne réseau, d'un timeout, d'un statut HTTP inattendu ou d'un JSON invalide.
7. Vérifier que `ingredient.id` correspond exactement à l'identifiant demandé.

Exemple du contrôle de l'identifiant :

```javascript
if (!ingredient || ingredient.id !== id) {
    fail(503, 'Identifiant incohérent dans la réponse du service Ingrédients.');
}
```

### Étape 5 — Respecter les transactions

Dans `pizzasService.js`, la vérification HTTP est effectuée **avant** la transaction locale :

```javascript
await ingredientsClient.ensureExist(ids);
return transaction(() => {
    // Création ou modification de la pizza et de sa composition.
});
```

Ne pas ouvrir de transaction SQLite pendant un appel HTTP. Ne pas modifier la base Ingrédients depuis Pizzas.

## 5. Réponses HTTP attendues

| Situation | Code HTTP |
|---|---|
| Création d'une pizza valide | 201 Created |
| Identifiant d'ingrédient inexistant | 400 Bad Request |
| Données de pizza invalides | 400 Bad Request |
| Nom de pizza déjà utilisé | 409 Conflict |
| API Ingrédients arrêtée | 503 Service Unavailable |
| Timeout de l'API Ingrédients | 503 Service Unavailable |
| Réponse interservice invalide | 503 Service Unavailable |

## 6. Diagrammes

### Étape 6 — Compléter PlantUML

Dans `docs/a-completer.puml`, produire :

- Un diagramme de composants présentant les deux API, leurs bases SQLite séparées et la frontière HTTP.
- Un diagramme de séquence de création, incluant les cas 400, 503 et le début de la transaction après validation.

## 7. Tests fonctionnels

### Étape 7 — Tester avec Swagger

Créer d'abord un ingrédient avec `POST /api/ingredients` :

```json
{"name":"Tomate","price":1}
```

Créer ensuite une pizza avec `POST /api/pizzas` :

```json
{"name":"Margherita","price":14.5,"ingredientIds":[1]}
```

L'identifiant `1` doit correspondre à l'ingrédient réellement créé.

### Étape 8 — Tester les erreurs

- Utiliser un identifiant d'ingrédient inexistant : attendre 400.
- Arrêter l'API Ingrédients et garder Pizzas active, puis essayer de créer une pizza : attendre 503.
- Tester une réponse invalide et un délai dépassé : attendre 503.
- Vérifier qu'aucune pizza n'est créée lorsque la validation interservice échoue.

### Étape 9 — Exécuter les tests automatisés

```bash
npm test
npm run test:acceptance
```

`npm test` vérifie le fonctionnement initial ; `npm run test:acceptance` vérifie la nouvelle étape. Ne pas modifier les assertions.