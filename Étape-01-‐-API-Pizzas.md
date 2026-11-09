## 1. Objectif

Compléter une API REST avec **Node.js 24, Express et SQLite** pour gérer les pizzas d'un foodtruck.

L'objectif est d'implémenter les opérations CRUD en respectant l'architecture du projet et les codes HTTP.

## 2. Installation du projet

Cloner le dépôt fourni par l'enseignant :

```bash
git clone https://github.com/CPNV-KMI-I321/I321-StarterCode-1.git
cd I321-StarterCode-1
```

Installer les dépendances et démarrer le serveur :

```bash
npm ci
npm run dev
```

L'API est accessible à l'adresse `http://localhost:3000` et Swagger à `http://localhost:3000/docs`.

## 3. Structure du projet

```text
src/
├── config/
│   └── database.js
├── controllers/
│   └── pizzasController.js
├── entities/
│   └── Pizza.js
├── middleware/
│   └── errorHandler.js
├── routes/
│   └── pizzas.js
├── validation.js
├── app.js
└── server.js
```

- **Routes :** définissent les URL et méthodes HTTP.
- **Controllers :** gèrent les validations et réponses HTTP.
- **Entities :** exécutent les requêtes SQL.
- **SQLite :** stocke les pizzas.

## 4. Implémentation du CRUD

### Étape 1 — Compléter l'entité Pizza

Dans `src/entities/Pizza.js`, compléter les méthodes suivantes :

| Méthode | SQL | Fonction |
|---|---|---|
| `findById()` | SELECT | Rechercher une pizza |
| `create()` | INSERT | Ajouter une pizza |
| `update()` | UPDATE | Modifier une pizza |
| `remove()` | DELETE | Supprimer une pizza |

Utiliser des requêtes SQL paramétrées :

```javascript
const pizza = db.prepare(
    "SELECT * FROM pizzas WHERE id = ?"
).get(id);
```

### Étape 2 — Compléter les contrôleurs

Dans `src/controllers/pizzasController.js`, compléter les fonctions `get`, `create`, `update` et `remove`.

| Méthode HTTP | Route | Code attendu |
|---|---|---|
| GET | `/api/pizzas` | 200 |
| GET | `/api/pizzas/:id` | 200 |
| POST | `/api/pizzas` | 201 |
| PUT | `/api/pizzas/:id` | 200 |
| DELETE | `/api/pizzas/:id` | 204 |

Pour POST, retourner la pizza créée avec l'en-tête `Location`.

Pour DELETE, retourner `204 No Content`, sans corps de réponse.

## 5. Validation des données

Réutiliser les fonctions `validateId()`, `validatePizza()` et `fail()` du fichier `src/validation.js`.

- **400 Bad Request :** données ou identifiant invalides.
- **404 Not Found :** pizza inexistante.

Exemple :

```javascript
// Vérification des données.
const data = validatePizza(req.body);

// Création de la pizza.
const pizza = Pizza.create(data);
```

Exemple de données invalides :

```json
{
  "name": "",
  "price": -5
}
```

Le serveur doit retourner une erreur HTTP **400**.

## 6. Diagramme de l'architecture

Créer le diagramme dans `docs/a-completer.puml` :

```plantuml
@startuml
actor Client
participant "Route Express" as Route
participant "Controller" as Controller
participant "Entity Pizza" as Entity
database SQLite

Client -> Route : Requête HTTP
Route -> Controller : Appel de la fonction
Controller -> Entity : Appel de la méthode
Entity -> SQLite : Requête SQL paramétrée
SQLite --> Entity : Résultat
Entity --> Controller : Données
Controller --> Route : Réponse
Route --> Client : Réponse HTTP
@enduml
```

Aucune requête SQL ne doit se trouver dans les routes ou les contrôleurs.

## 7. Tests fonctionnels

### Étape 1 — Démarrer le serveur

```bash
npm run dev
```

### Étape 2 — Tester avec Swagger

Ouvrir `http://localhost:3000/docs`.

Tester les opérations GET, POST, PUT et DELETE.

Exemple de pizza :

```json
{
  "name": "Margherita",
  "description": "Classique",
  "price": 14.5
}
```

### Étape 3 — Lancer les tests automatisés

```bash
npm test
npm run test:acceptance
```

- `npm test` vérifie les fonctionnalités initiales.
- `npm run test:acceptance` vérifie le CRUD et les erreurs HTTP.
