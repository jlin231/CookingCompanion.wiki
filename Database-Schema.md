# Database Schema

![dbdiagram](https://user-images.githubusercontent.com/108918692/220207965-593ead98-a3db-463a-981f-832577bbe9e6.png)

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
