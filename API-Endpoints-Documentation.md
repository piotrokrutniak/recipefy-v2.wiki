# API Endpoints Documentation

## Usage

Since this is a private API, you will need to use the `Authorization` header with your API key.
Most of the communication between the frontend and backend is handled by translated Server Actions and Server Components.
Thus, the API is not meant to be used by external applications and might be subject to change at any given moment.

## Authentication

All endpoints except `/api/auth/*` require authentication via NextAuth.js session.

## Users

### Current User

- **GET** `/api/users/current`

  - Returns the currently authenticated user
  - Response: User object

- **PUT** `/api/users/current`
  - Updates the current user's profile
  - Body: `UpdateUserDto`
  - Response: Updated user object

### User Recipe Preferences

- **GET** `/api/users/current/recipe-preferences`

  - Returns user's recipe preferences
  - Response: `UserRecipePreferences` object

- **PUT** `/api/users/current/recipe-preferences`
  - Updates user's recipe preferences
  - Body: `UserRecipePreferences`
  - Response: Updated preferences object

### Liked Recipes

- **GET** `/api/users/current/liked-recipes`

  - Returns all recipes liked by the current user
  - Response: Array of liked recipes

- **PUT** `/api/users/current/liked-recipes/{id}`
  - Toggles like status for a specific recipe
  - Response: Status 201

### Blacklisted Ingredients

- **GET** `/api/users/current/blacklisted-ingredients`

  - Returns all ingredients blacklisted by the user
  - Response: Array of `Ingredient` objects

- **POST** `/api/users/current/blacklisted-ingredients`

  - Adds an ingredient to user's blacklist
  - Body: `Ingredient`
  - Response: Created blacklist entry

- **DELETE** `/api/users/current/blacklisted-ingredients`
  - Removes an ingredient from user's blacklist
  - Body: `Ingredient`
  - Response: Deleted blacklist entry

## Recipes

### Recipe Collection

- **GET** `/api/recipes`

  - Returns paginated list of recipes
  - Query Parameters:
    - `skip`: number (default: 0)
    - `take`: number (default: 25)
    - `query`: string
    - `cookTime`: number
    - `prepTime`: number
    - `calories`: number
    - `ingredients`: string
    - `vegan`: boolean
    - `vegetarian`: boolean
    - `includeBlacklistedRecipes`: boolean
  - Response: Array of recipes

- **POST** `/api/recipes`
  - Creates a new recipe
  - Body: Recipe creation data (validated by `createRecipeSchema`)
  - Response: Created recipe object

### Individual Recipes

- **GET** `/api/recipes/{id}`

  - Returns a specific recipe
  - Response: Recipe object

- **PATCH** `/api/recipes/{id}`

  - Updates a specific recipe
  - Body: Recipe update data (validated by `createRecipeSchema`)
  - Response: Updated recipe object

- **DELETE** `/api/recipes/{id}`
  - Deletes a specific recipe
  - Response: Success message

### Recipe Details

- **GET** `/api/recipes/{id}/details`
  - Returns detailed recipe information including author and ingredients
  - Response: Detailed recipe object

### Recipe Notes

- **GET** `/api/recipes/{id}/add-note`

  - Returns user's note for a specific recipe
  - Response: Note object

- **PATCH** `/api/recipes/{id}/add-note`
  - Creates or updates a note for a recipe
  - Body: `{ note: string }`
  - Response: Created/updated note object

## Ingredients

### Ingredient Collection

- **GET** `/api/ingredients`
  - Returns paginated list of ingredients
  - Query Parameters:
    - `skip`: number (default: 0)
    - `take`: number (default: 25)
    - `query`: string
  - Response: Array of ingredients

### Error Responses

All endpoints may return the following error responses:

- 401 Unauthorized: User is not authenticated
- 403 Forbidden: User doesn't have permission
- 404 Not Found: Requested resource doesn't exist
- 400 Bad Request: Invalid input data
- 500 Internal Server Error: Server-side error
