# Database Schema

![Capture](https://user-images.githubusercontent.com/108918692/220224549-bedb2b8f-06e4-4665-9d35-b69c5304e51d.PNG)

# Backend Routes

## Sessions

```GET /api/auth```

* Returns information for logged in user

```POST /api/signup```

* Signs up a new user

```POST /api/auth/login```

* Logs in a user

```DELETE /api/auth```

* Logs out a user


## Recipes

```GET /api/recipes```

* Returns all recipes

```GET /api/recipes/:recipeId```

* Returns details on specific recipe based on id

```POST /api/recipes```

* Creates a new recipe

```PUT /api/recipes```

* Updates a recipe

```DELETE /api/recipes```

* Deletes a recipe

```GET /api/ingredients```

* Returns ingredients and details for a specific recipe

```POST /api/recipes/ingredient```

* Creates a new ingredient for specific recipe


## Ingredients

```GET /api/ingredients```

* Returns all ingredients

```PUT /api/ingredients/:ingredientId```

* Updates an ingredient by id

```DELETE /api/ingredient```

* Deletes an ingredient
