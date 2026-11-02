## 1. Objectif

Modéliser les routes REST et la future base de données permettant au pizzaïolo de gérer la carte des pizzas.

La gestion des commandes n'est pas incluse dans cette étape.

## 2. Analyse des besoins

Le pizzaïolo doit pouvoir :

- Consulter la liste des pizzas.
- Ajouter une nouvelle pizza.
- Modifier une pizza existante.
- Supprimer une pizza.
- Définir la pizza du moment.
- Associer des ingrédients aux pizzas.

**Particularité :** seule la pizza du moment possède une image.

## 3. Modélisation des routes REST

Les routes suivantes permettent de gérer la ressource `pizzas`.

| Méthode | Route | Description |
|---|---|---|
| GET | `/api/pizzas` | Lister les pizzas |
| GET | `/api/pizzas/:id` | Consulter une pizza |
| POST | `/api/pizzas` | Ajouter une pizza |
| PUT | `/api/pizzas/:id` | Modifier une pizza |
| DELETE | `/api/pizzas/:id` | Supprimer une pizza |
| PATCH | `/api/pizzas/:id/featured` | Définir la pizza du moment |

Les opérations de modification seront réservées au pizzaïolo après la mise en place de l'authentification.

## 4. Modélisation de la base de données

### Table `pizzas`

| Champ | Type | Description |
|---|---|---|
| id | INT (PK) | Identifiant unique |
| name | VARCHAR(100) | Nom de la pizza |
| description | TEXT | Description |
| price | DECIMAL(8,2) | Prix |
| image_url | VARCHAR(255), NULL | Image éventuelle |
| is_featured | BOOLEAN | Pizza du moment |

### Table `ingredients`

| Champ | Type | Description |
|---|---|---|
| id | INT (PK) | Identifiant unique |
| name | VARCHAR(100) | Nom de l'ingrédient |

### Table `pizza_ingredients`

| Champ | Type | Description |
|---|---|---|
| pizza_id | INT (FK) | Référence de la pizza |
| ingredient_id | INT (FK) | Référence de l'ingrédient |

La clé primaire de `pizza_ingredients` est composée de `pizza_id` et `ingredient_id`.

### Relations

- Une pizza possède plusieurs ingrédients.
- Un ingrédient peut appartenir à plusieurs pizzas.
- La table `pizza_ingredients` permet cette relation plusieurs-à-plusieurs.

## 5. Exemple de ressource JSON

Exemple de réponse pour `GET /api/pizzas/1` :

```json
{
  "id": 1,
  "name": "Margherita",
  "description": "Pizza traditionnelle italienne",
  "price": 12.50,
  "ingredients": [
    "Tomate",
    "Mozzarella",
    "Basilic"
  ],
  "is_featured": false,
  "image_url": null
}
```

Pour la pizza du moment, `is_featured` vaut `true` et `image_url` contient l'adresse de son image.

## 7. Conclusion

La modélisation repose sur trois tables : `pizzas`, `ingredients` et `pizza_ingredients`.

Les routes REST permettent de gérer la carte des pizzas indépendamment d'un système de commande.

La prochaine étape sera l'implémentation de ces routes avec Node.js et Express.