## 1. Objectif

Compléter le **CRUD des ingrédients** d'une API REST avec **Node.js 24, Express et SQLite**, sans casser le CRUD des pizzas réalisé à l'étape précédente.

- Implémenter les opérations de consultation, création, modification et suppression.
- Valider les données et retourner les bons codes HTTP.
- Garder les tables `pizzas` et `ingredients` indépendantes.
- Réaliser un diagramme de classes et un modèle logique de données (MLD).

## 2. Installation du projet

Cloner le starter fourni :

```bash
git clone https://github.com/CPNV-KMI-I321/I321-StarterCode-2.git
cd I321-StarterCode-2
npm ci
npm run dev
```

- API : `http://localhost:3000`
- Swagger : `http://localhost:3000/docs`
- La base SQLite est créée automatiquement.
- Facultatif : copier `.env.example` vers `.env` pour personnaliser la configuration.

## 3. Structure du projet

```text
src/
├── config/
│   └── database.js
├── controllers/
│   ├── pizzasController.js
│   └── ingredientsController.js
├── entities/
│   ├── Pizza.js
│   └── Ingredient.js
├── routes/
│   ├── pizzas.js
│   └── ingredients.js
├── middleware/
│   └── errorHandler.js
└── validation.js
docs/
└── a-completer.puml
```

- **Routes** : définissent les URL.
- **Controllers** : valident les entrées et construisent les réponses HTTP.
- **Entities** : exécutent les requêtes SQL paramétrées.

## 4. Implémentation du CRUD

### Étape 1 — Compléter `src/entities/Ingredient.js`

Implémenter les cinq méthodes avec SQL paramétré :

| Méthode | SQL | Rôle |
|---|---|---|
| `findAll()` | SELECT | Lister les ingrédients |
| `findById(id)` | SELECT | Consulter un ingrédient |
| `create(data)` | INSERT | Créer un ingrédient |
| `update(id, data)` | UPDATE | Modifier un ingrédient |
| `remove(id)` | DELETE | Supprimer un ingrédient |

Exemple pour la création (conserver **`data`** comme paramètre) :

```javascript
export function create(data) {
    // Les valeurs sont fournies séparément de la requête SQL.
    const result = db.prepare(
        'INSERT INTO ingredients (name, price) VALUES (?, ?)'
    ).run(data.name, data.price);

    // Retourne la ligne insérée avec l'identifiant généré.
    return findById(Number(result.lastInsertRowid));
}
```

Ne mettre **aucun `req` ou `res`** dans les entités.

### Étape 2 — Compléter `src/controllers/ingredientsController.js`

Implémenter `list`, `get`, `create`, `update` et `remove` en appelant les méthodes de l'entité.

| Méthode HTTP | Route | Code attendu |
|---|---|---|
| GET | `/api/ingredients` | 200 |
| GET | `/api/ingredients/:id` | 200 |
| POST | `/api/ingredients` | 201 + en-tête `Location` |
| PUT | `/api/ingredients/:id` | 200 |
| DELETE | `/api/ingredients/:id` | 204, sans corps |

Exemple du contrôleur POST :

```javascript
export function create(req, res) {
    // Vérifie les données avant toute insertion (400 si invalides).
    const data = validateIngredient(req.body);

    // Délègue l'insertion à l'entité.
    const ingredient = Ingredient.create(data);

    // Retourne l'adresse et le contenu de la ressource créée.
    res.location(`/api/ingredients/${ingredient.id}`);
    res.status(201).json(ingredient);
}
```

Ne mettre **aucun SQL** dans les contrôleurs ni dans les routes.

## 5. Validation des données

Réutiliser les fonctions existantes dans `src/validation.js` :

- `validateIngredient(req.body)` : vérifie le nom et le prix.
- `validateId(req.params.id)` : vérifie l'identifiant.
- `fail(404, 'Ingrédient introuvable.')` : signale une ressource absente.

| Situation | Code HTTP |
|---|---|
| Nom vide ou absent | 400 Bad Request |
| Prix absent, négatif ou non numérique | 400 Bad Request |
| Identifiant invalide (`abc`, `0`, etc.) | 400 Bad Request |
| Ingrédient inexistant | 404 Not Found |

Exemple de requête valide :

```json
{
  "name": "Mozzarella",
  "price": 2
}
```

Attention : dans `create(data)`, utiliser **`data.name`** et **`data.price`** pour éviter l'erreur `name is not defined`.

## 6. Diagramme de classes et MLD

Compléter `docs/a-completer.puml` :

```plantuml
@startuml
class Pizza {
  +id : INTEGER
  +name : TEXT
  +description : TEXT
  +price : REAL
  +imageUrl : TEXT
}

class Ingredient {
  +id : INTEGER
  +name : TEXT
  +price : REAL
}

note bottom of Pizza
  Table pizzas
  PK : id
end note

note bottom of Ingredient
  Table ingredients
  PK : id
end note
@enduml
```

**MLD :**

```text
PIZZAS(id PK, name, description, price, imageUrl)
INGREDIENTS(id PK, name, price)
```

Aucune relation entre les deux tables n'est demandée à cette étape.

## 7. Tests fonctionnels

### Étape 1 — Démarrer le serveur

```bash
npm run dev
```

### Étape 2 — Tester dans Swagger

Ouvrir `http://localhost:3000/docs`, puis tester :

1. `POST /api/ingredients` avec `{"name":"Mozzarella","price":2}` : **201**.
2. `GET /api/ingredients` et `GET /api/ingredients/:id` : **200**.
3. `PUT /api/ingredients/:id` avec un prix modifié : **200**.
4. `POST /api/ingredients` avec un prix négatif : **400**.
5. `DELETE /api/ingredients/:id` : **204** ; nouvel accès à cet ID : **404**.

### Étape 3 — Lancer les tests automatisés

```bash
npm test
npm run test:acceptance
```

- `npm test` vérifie le starter et les fonctionnalités déjà acquises.
- `npm run test:acceptance` vérifie le CRUD des ingrédients et la non-régression des pizzas.
- Ne pas modifier les tests pour les faire passer.

## 8. Validation du laboratoire

- [ ] `findAll`, `findById`, `create`, `update` et `remove` implémentés.
- [ ] Requêtes SQL paramétrées.
- [ ] Contrôleurs des ingrédients fonctionnels.
- [ ] `validateIngredient`, `validateId` et `fail` réutilisés.
- [ ] Erreurs HTTP 400 et 404 correctement gérées.
- [ ] POST retourne 201 avec `Location`.
- [ ] DELETE retourne 204 sans corps.
- [ ] CRUD des pizzas toujours fonctionnel.
- [ ] Diagramme de classes et MLD réalisés sans association.
- [ ] Tests d'acceptation réussis.
- [ ] Travail commité et publié sur GitHub.
