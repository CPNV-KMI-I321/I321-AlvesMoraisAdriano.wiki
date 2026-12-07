## 1. Objectif

Faire évoluer le projet **Node.js 24, Express et SQLite** en séparant les pizzas et les ingrédients dans **deux API indépendantes** qui communiquent par HTTP.

- Vérifier l'existence des ingrédients avant de créer ou modifier une pizza.
- Utiliser `fetch()` pour les appels entre les deux services.
- Gérer les erreurs réseau, les délais d'attente et les réponses invalides.
- Conserver une base SQLite distincte pour chaque API.

## 2. Installation du projet

Cloner le nouveau starter :

```bash
git clone https://github.com/CPNV-KMI-I321/I321-StarterCode-4.git
cd I321-StarterCode-4
npm run setup
```

Démarrer chaque API dans **un terminal différent** :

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
- Les bases SQLite sont créées automatiquement, séparément pour chaque API.
- Pour personnaliser une API, copier son propre `.env.example` vers `.env` dans le même dossier.

**Important :** ne pas réutiliser les bases ou les fichiers `.env` des étapes précédentes. Les chemins des bases sont relatifs aux dossiers des applications.

## 3. Structure du projet

```text
I321-StarterCode-4/
├── pizzas-api/
│   ├── src/
│   │   ├── clients/
│   │   │   └── ingredientsClient.js
│   │   ├── config/
│   │   │   └── database.js
│   │   ├── controllers/
│   │   ├── entities/
│   │   ├── routes/
│   │   ├── services/
│   │   │   └── pizzasService.js
│   │   └── validation.js
│   └── .env.example
├── ingredients-api/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── entities/
│   │   ├── routes/
│   │   └── services/
│   │       └── ingredientsService.js
│   └── .env.example
├── docs/
│   └── a-completer.puml
└── tests/
```

- **Controllers** : gèrent les requêtes et les réponses HTTP.
- **Services** : appliquent les règles métier et coordonnent les traitements.
- **Clients HTTP** : communiquent avec une API externe.
- **Entities** : effectuent les requêtes SQL sur la base propre à leur API.

## 4. Étapes de réalisation

### Étape 1 — Lire le service Pizzas

Dans `pizzas-api/src/services/pizzasService.js`, observer les méthodes `create` et `update`.

Le service appelle déjà `await ingredientsClient.ensureExist(ids)` **avant** la transaction SQLite locale. Il ne faut pas déplacer l'appel HTTP à l'intérieur de cette transaction.

### Étape 2 — Configurer les appels interservices

Dans `pizzas-api/.env.example`, les paramètres sont prévus :

```env
PORT=3001
DB_PATH=./data/pizzas.sqlite
INGREDIENTS_API_URL=http://localhost:3002
HTTP_TIMEOUT_MS=2000
```

- `INGREDIENTS_API_URL` : adresse de l'API Ingrédients.
- `HTTP_TIMEOUT_MS` : délai maximal d'une requête HTTP, en millisecondes.
- En l'absence de configuration, utiliser `http://localhost:3002` et `2000` ms.

### Étape 3 — Compléter `ingredientsClient.js`

Dans `pizzas-api/src/clients/ingredientsClient.js`, implémenter `ensureExist(ids)`.

Pour chaque identifiant, appeler :

```javascript
const response = await fetch(
    `${baseUrl}/api/ingredients/${id}`,
    { signal: AbortSignal.timeout(timeout) }
);
```

Le client doit :

1. Lire l'URL et le délai depuis les variables d'environnement.
2. Effectuer un `GET /api/ingredients/:id` pour chaque identifiant.
3. Convertir une réponse `404` en erreur métier `400`.
4. Convertir un timeout, une panne réseau ou une réponse HTTP/JSON invalide en `503`.
5. Vérifier que le JSON est un objet dont `id` correspond exactement à celui demandé.

Réutiliser `fail(status, message)` depuis `pizzas-api/src/validation.js`.

### Étape 4 — Conserver les bases indépendantes

L'API Pizzas utilise sa propre base SQLite. Elle **ne doit jamais lire directement la base Ingrédients**.

La communication entre les services passe exclusivement par HTTP :

```text
API Pizzas (3001) -- HTTP GET --> API Ingrédients (3002)
      |                                 |
  SQLite Pizzas                  SQLite Ingrédients
```

### Étape 5 — Conserver les transactions locales

La vérification HTTP doit être terminée **avant** de commencer une transaction SQLite dans le service Pizzas.

```text
Valider les données
    ↓
Vérifier les ingrédients via HTTP
    ↓
BEGIN IMMEDIATE
    ↓
Créer/modifier la pizza et sa composition
    ↓
COMMIT (ou ROLLBACK en cas d'erreur)
```

Il ne s'agit pas d'une transaction distribuée. La suppression d'un ingrédient référencé par une pizza dans l'autre service n'est pas gérée dans ce laboratoire.

### Étape 6 — Gérer les erreurs HTTP

| Situation | Code HTTP |
|---|---|
| Création d'une pizza réussie | 201 |
| Modification d'une pizza réussie | 200 |
| Données de pizza ou `ingredientIds` invalides | 400 |
| Ingrédient demandé inexistant (réponse 404 interservice) | 400 |
| Pizza demandée inexistante | 404 |
| Nom de pizza déjà utilisé | 409 |
| API Ingrédients arrêtée ou inaccessible | 503 |
| Délai HTTP dépassé | 503 |
| Réponse non JSON, identifiant incorrect ou autre réponse HTTP en erreur | 503 |

## 5. Diagramme de composants

Le diagramme montre la **frontière réseau** entre les deux API, chacune disposant de sa propre base SQLite.

```mermaid
flowchart LR
    C[Client / Swagger] --> P[API Pizzas : 3001]
    P --> SP[Service Pizzas]
    SP --> EP[Entités Pizzas]
    EP --> DBP[(SQLite Pizzas)]
    SP --> IC[ingredientsClient]
    IC -->|HTTP GET + timeout| I[API Ingrédients : 3002]
    I --> SI[Service Ingrédients]
    SI --> EI[Entité Ingrédient]
    EI --> DBI[(SQLite Ingrédients)]
```

La version PlantUML peut être conservée dans `docs/a-completer.puml`.

## 6. Diagramme de séquence

Le diagramme représente la création d'une pizza et les erreurs possibles. Il peut être placé dans `docs/a-completer.puml`.

```plantuml
@startuml
title Création d'une pizza - communication interservices
actor Client
participant "API Pizzas\nController" as C
participant "PizzasService" as S
participant "ingredientsClient" as IC
participant "API Ingrédients\n:3002" as I
database "SQLite Pizzas" as DB

Client -> C : POST /api/pizzas
C -> S : create(body)
S -> S : validatePizza + validateIngredientIds

alt Données invalides
    S --> C : Erreur 400
    C --> Client : HTTP 400
else Données valides
    loop Pour chaque ingredientId
        S -> IC : ensureExist(ids)
        IC -> I : GET /api/ingredients/:id\n(timeout 2000 ms par défaut)
        alt Ingrédient inexistant
            I --> IC : 404
            IC --> S : Erreur 400
        else Service indisponible / timeout / réponse invalide
            IC --> S : Erreur 503
        else Ingrédient valide
            I --> IC : 200 + JSON avec id attendu
        end
    end
    alt Erreur de validation interservice
        S --> C : Erreur 400 ou 503
        C --> Client : HTTP 400 ou 503
    else Ingrédients vérifiés
        S -> DB : BEGIN IMMEDIATE
        S -> DB : INSERT pizza + composition
        alt Nom déjà utilisé
            DB --> S : Conflit
            S -> DB : ROLLBACK
            S --> C : Erreur 409
            C --> Client : HTTP 409
        else Erreur SQLite
            DB --> S : Erreur
            S -> DB : ROLLBACK
            S --> C : Erreur serveur
            C --> Client : HTTP 500
        else Succès
            S -> DB : COMMIT
            S --> C : Pizza avec ingredientIds
            C --> Client : HTTP 201 + Location
        end
    end
end
@enduml
```

## 7. Tests fonctionnels

### Étape 1 — Créer un ingrédient

Dans Swagger Ingrédients (`http://localhost:3002/docs`), exécuter `POST /api/ingredients` :

```json
{
  "name": "Tomate",
  "price": 1
}
```

Noter l'identifiant retourné, par exemple `1`.

### Étape 2 — Créer une pizza

Dans Swagger Pizzas (`http://localhost:3001/docs`), exécuter `POST /api/pizzas` :

```json
{
  "name": "Margherita",
  "price": 14.5,
  "ingredientIds": [1]
}
```

Vérifier la réponse `201 Created`, l'en-tête `Location` et la présence de `ingredientIds`.

### Étape 3 — Tester les erreurs réseau

- Utiliser un identifiant d'ingrédient inexistant : résultat attendu `400`.
- Arrêter l'API Ingrédients en laissant l'API Pizzas active, puis tenter de créer une nouvelle pizza valide : résultat attendu `503`.
- Tester le timeout et une réponse JSON invalide avec les tests d'acceptation.
- Vérifier qu'aucune pizza n'est enregistrée lorsqu'un appel interservice échoue.

### Étape 4 — Lancer les tests automatisés

Depuis la racine du projet :

```bash
npm test
npm run test:acceptance
```

`npm test` contrôle les fonctionnalités de départ. `npm run test:acceptance` vérifie les nouveaux comportements, notamment les erreurs réseau et les délais d'attente. Ne pas modifier les assertions des tests.
