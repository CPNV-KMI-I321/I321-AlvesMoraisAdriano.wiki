## 1. Objectif

Faire évoluer l'API REST **Node.js 24, Express et SQLite** en ajoutant une couche **services** et la composition des pizzas avec plusieurs ingrédients.

- Séparer les contrôleurs des traitements métier.
- Associer plusieurs ingrédients à une pizza (relation N à N).
- Garantir l'intégrité des données et gérer les erreurs HTTP.

## 2. Installation du projet

Cloner le nouveau starter :

```bash
git clone https://github.com/CPNV-KMI-I321/I321-StarterCode-3.git
cd I321-StarterCode-3
npm ci
npm run dev
```

- API : `http://localhost:3000`
- Swagger : `http://localhost:3000/docs`
- Base de données : `data/starter-3.sqlite` (créée automatiquement).
- Pour modifier les paramètres, copier `.env.example` vers `.env` dans le dossier du projet.

**Important :** utiliser une nouvelle base pour cette étape, sans réutiliser les fichiers `.env` ou SQLite des étapes précédentes.

## 3. Structure du projet

```text
src/
├── config/
│   └── database.js
├── controllers/
│   ├── pizzasController.js
│   └── ingredientsController.js
├── services/
│   ├── pizzasService.js
│   └── ingredientsService.js
├── entities/
│   ├── Pizza.js
│   ├── Ingredient.js
│   └── PizzaComposition.js
├── routes/
├── validation.js
├── app.js
└── server.js
docs/
└── a-completer.puml
```

- **Routes** : définissent les URL HTTP.
- **Controllers** : utilisent `req`/`res` et délèguent aux services.
- **Services** : réalisent les contrôles métier et les transactions.
- **Entities** : exécutent les requêtes SQL paramétrées.

## 4. Étapes de réalisation

### Étape 1 — Ajouter la couche services

Compléter :

- `src/services/pizzasService.js` : `list`, `get`, `create`, `update`, `remove`.
- `src/services/ingredientsService.js` : `list`, `get`, `create`, `update`, `remove`, `ensureExist`.

Déplacer la logique métier des contrôleurs dans ces services. Les contrôleurs conservent la gestion des requêtes et réponses HTTP (`req`, `res`) et appellent uniquement les services.

### Étape 2 — Modifier la base SQLite

Dans `src/config/database.js`, ajouter un index unique sur le nom des pizzas, sans distinction de majuscules/minuscules :

```sql
CREATE UNIQUE INDEX IF NOT EXISTS idx_pizzas_name_nocase
ON pizzas(name COLLATE NOCASE);
```

Créer ensuite la table d'association :

```sql
CREATE TABLE IF NOT EXISTS pizza_ingredients (
    pizza_id INTEGER NOT NULL,
    ingredient_id INTEGER NOT NULL,
    PRIMARY KEY (pizza_id, ingredient_id),
    FOREIGN KEY (pizza_id) REFERENCES pizzas(id) ON DELETE CASCADE,
    FOREIGN KEY (ingredient_id) REFERENCES ingredients(id)
);
```

La suppression d'une pizza supprime ses associations. Un ingrédient utilisé par une pizza ne doit pas pouvoir être supprimé.

### Étape 3 — Compléter les entités

Dans `src/entities/Pizza.js`, implémenter `findByName(name)` pour rechercher un nom indépendamment de la casse.

Dans `src/entities/PizzaComposition.js`, implémenter :

| Méthode | Rôle |
|---|---|
| `ingredientIds(pizzaId)` | Récupérer les identifiants des ingrédients d'une pizza |
| `replace(pizzaId, ids)` | Remplacer toutes les associations d'une pizza |
| `isUsed(ingredientId)` | Vérifier si un ingrédient est utilisé |

Effectuer les accès SQL uniquement dans les entités.

### Étape 4 — Valider la composition

Réutiliser les validations fournies dans `src/validation.js`, notamment `validateId`, `validatePizza`, `validateIngredient`, `validateIngredientIds` et `fail`.

Pour créer ou modifier une pizza :

- Exiger **au moins un ingrédient**.
- Accepter entre **1 et 100 identifiants** entiers positifs distincts.
- Vérifier que chaque ingrédient existe avec `ensureExist(ids)`.
- Vérifier que le nom de la pizza est unique sans tenir compte de la casse.
- Restituer `ingredientIds` dans les réponses GET des pizzas.

Exemple JSON :

```json
{
  "name": "Margherita",
  "price": 14.5,
  "ingredientIds": [1]
}
```

Le prix de la pizza reste saisi manuellement : il n'est pas calculé à partir des ingrédients.

### Étape 5 — Utiliser une transaction SQLite

Lors de la création ou de la modification d'une pizza, enregistrer **la pizza et sa composition dans une seule transaction synchrone** :

```sql
BEGIN IMMEDIATE;
-- Création ou modification de la pizza
-- Remplacement des associations pizza_ingredients
COMMIT;
```

En cas d'erreur, exécuter `ROLLBACK` pour annuler toutes les modifications de cette transaction. La gestion de `BEGIN IMMEDIATE`, `COMMIT` et `ROLLBACK` appartient au service.

### Étape 6 — Gérer les erreurs HTTP

| Situation | Code HTTP |
|---|---|
| Lecture ou modification réussie | 200 |
| Création réussie | 201 |
| Suppression réussie | 204 |
| Données ou identifiants invalides | 400 |
| Pizza ou ingrédient inexistant | 404 |
| Nom de pizza déjà utilisé | 409 |
| Suppression d'un ingrédient utilisé | 409 |

Pour `POST`, renvoyer la ressource créée et l'en-tête `Location`. Pour `DELETE`, renvoyer `204` sans corps.

## 5. Modélisation MCD / MLD

Une pizza possède un ou plusieurs ingrédients et un ingrédient peut être utilisé dans plusieurs pizzas.

**MCD (cardinalités)**

```text
PIZZA (1,N) ─── COMPOSER ─── (0,N) INGREDIENT
```

**MLD**

```text
PIZZAS(id PK, name UNIQUE NOCASE, description, price, imageUrl)
INGREDIENTS(id PK, name, price)
PIZZA_INGREDIENTS(pizza_id PK/FK, ingredient_id PK/FK)
```

Les deux champs de `PIZZA_INGREDIENTS` forment ensemble la clé primaire composée.

## 6. Diagramme de séquence

Ajouter le diagramme dans `docs/a-completer.puml` :

```plantuml
@startuml
actor Client
participant "Route Express" as Route
participant "PizzasController" as Controller
participant "PizzasService" as Service
participant "Pizza / PizzaComposition" as Entity
database SQLite

Client -> Route : POST /api/pizzas
Route -> Controller : create(req, res)
Controller -> Service : create(body)
Service -> Service : Valider pizza et ingredientIds
Service -> Entity : Vérifier nom et ingrédients
Entity -> SQLite : SELECT
SQLite --> Entity : Résultats
Entity --> Service : Résultats
alt Données invalides
    Service --> Controller : Erreur 400
else Nom déjà utilisé
    Service --> Controller : Erreur 409
else Ingrédient inexistant
    Service --> Controller : Erreur 404
else Données valides
    Service -> SQLite : BEGIN IMMEDIATE
    Service -> Entity : Créer pizza + associations
    Entity -> SQLite : INSERT paramétrés
    alt Erreur d'enregistrement
        Service -> SQLite : ROLLBACK
        Service --> Controller : Erreur
    else Succès
        Service -> SQLite : COMMIT
        Service --> Controller : Pizza avec ingredientIds
        Controller --> Client : 201 Created + Location
    end
end
@enduml
```

## 7. Tests fonctionnels

### Étape 1 — Créer un ingrédient

Dans Swagger (`http://localhost:3000/docs`), effectuer un `POST /api/ingredients` avant de créer une pizza :

```json
{
  "name": "Mozzarella",
  "price": 2
}
```

Relever l'identifiant renvoyé, par exemple `1`.

### Étape 2 — Créer une pizza

Effectuer `POST /api/pizzas` :

```json
{
  "name": "Margherita",
  "price": 14.5,
  "ingredientIds": [1]
}
```

Vérifier le code `201`, l'en-tête `Location` et la présence de `ingredientIds` dans la pizza créée.

### Étape 3 — Tester les contraintes

- Créer une pizza sans `ingredientIds` : erreur `400`.
- Fournir deux fois le même identifiant : erreur `400`.
- Fournir un identifiant d'ingrédient inexistant : erreur `404`.
- Créer `Margherita` puis `margherita` : erreur `409`.
- Supprimer un ingrédient utilisé : erreur `409`.
- Supprimer une pizza, puis vérifier que ses associations sont supprimées.

### Étape 4 — Lancer les tests automatisés

```bash
npm test
npm run test:acceptance
```

`npm test` vérifie les acquis précédents. `npm run test:acceptance` contrôle les objectifs de cette étape. Ne pas modifier les assertions des tests.
