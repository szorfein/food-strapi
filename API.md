All this can be made with Postman or [Atac](https://atac.julien-cpsn.com/)

## /api/recipes

PUBLIC:

GET - /api/recipes -> all recipes
GET - /api/recipes?locale=fr -> all recipes in french
GET - /api/recipes?populate=\* -> all recipes in all locales
GET - /api/recipes/:documentId

PRIVATE:

POST - /api/recipes -> { "data": { "Name": "Couscous", "Description": "Super Couscous" } }
PUT - /api/recipes/:documentId -> { "data": { "Name": "Couscous", "Description": "Super change" } }
PUT - /api/recipes/:documentId?locale=fr -> { "data": { "Name": "Couscous", "Description": "En Francais" } }
DELETE - /api/recipes/:documentId
