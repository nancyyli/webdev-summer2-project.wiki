# API Documentation

## Get a user
`GET /api/user/:userId`

### Response
```
{
	"id": 2,
	"facebookId": 104687157146447,
	"name": "Jennifer Albhaedhheiii Greenestein",
	"role": "DEFAULT"
}
```

## Get the authenticated user
`GET /api/user/me`

### Response
```
{
	"id": 1,
	"facebookId": 1855502208090029,
	"name": "Michael Smith",
	"role": "DEFAULT"
}
```

## Change the authenticated user's role
`PUT /api/user/me/role`
```
{
    "role": "ADMIN"
}
```

## List the other users followed by a user
`GET /api/user/:userId/following`

### Response 
```
[
	{
		"id": 2,
		"facebookId": 104687157146447,
		"name": "Jennifer Albhaedhheiii Greenestein",
		"role": "DEFAULT"
	},
        ...
]
```

## Follow a user
`PUT /api/user/me/following/:userId`

## Unfollow a user
`DELETE /api/user/me/following/:userId`

## List the followers of a user
`GET /api/user/:userId/followers`

### Response
```
[
	{
		"id": 1,
		"facebookId": 1855502208090029,
		"name": "Michael Smith",
		"role": "DEFAULT"
	},
        ...
]
```

## Get an ingredient
`GET /api/ingredient/:ingredientId`

### Response
```
{
	"id": 1,
	"name": "Garlic"
}
```

## Search for ingredients
`GET /api/ingredient?search=<search term>`

### Response
```
[
	{
		"id": 6,
		"name": "Salt"
	},
	{
		"id": 7,
		"name": "Kosher Salt"
	}
]
```

## Create an ingredient
`POST /api/ingredient`
```
{
	"name": "Thyme"
}
```
### Response
```
{
	"id": 8,
	"name": "Thyme"
}
```

## List all recipes
`GET /api/recipe`

### Response

```
[
	{
		"id": 1,
		"title": "Garlic Salt",
		"author": {
			"id": 1,
			"name": "Michael Smith",
			"role": "DEFAULT"
		},
		"duration": "5 min",
		"yield": "Some salt",
		"ingredients": [
			{
				"ingredientId": 1,
				"ingredient": "Garlic",
				"quantity": "2 cloves",
				"modifier": "minced"
			}
		],
		"steps": [
			{
				"text": "Combine the garlic and salt",
				"sortOrder": 0
			},
			{
				"text": "Store in the fridge",
				"sortOrder": 1
			}
		]
	},
        ...
]
```

## Get a specific recipe
`GET /api/recipe/:recipeId`

### Response

```
{
	"id": 4,
	"title": "Garlic Butter",
	"author": {
		"id": 1,
		"name": "Michael Smith",
		"role": "DEFAULT"
	},
	"duration": "10 min",
	"yield": "8 tbsp",
	"ingredients": [
		{
			"ingredientId": 1,
			"ingredient": "Garlic",
			"quantity": "2 cloves",
			"modifier": "minced"
		},
		{
			"ingredientId": 9,
			"ingredient": "Butter",
			"quantity": "1 stick",
			"modifier": "soft"
		}
	],
	"steps": [
		{
			"text": "Combine the garlic and butter",
			"sortOrder": 0
		},
		{
			"text": "Stir until well mixed",
			"sortOrder": 1
		}
	]
}
```

## Create a recipe
`POST /api/recipe`

```
{
	"title": "Garlic Butter",
	"duration": "10 min",
	"yield": "8 tbsp",
	"ingredients": [
		{
			"ingredientId": 1,
			"quantity": "2 cloves",
			"modifier": "minced"
		},
		{
			"ingredientId": 9,
			"quantity": "1 stick",
			"modifier": "soft"
		}
	],
	"steps": [
		{
			"text": "Combine the garlic and butter"
		},
		{
			"text": "Stir until well mixed"
		}
	]
}
```

### Response
```
{
	"id": 4,
	"title": "Garlic Butter",
	"author": {
		"id": 1,
		"name": "Michael Smith",
		"role": "DEFAULT"
	},
	"duration": "10 min",
	"yield": "8 tbsp",
	"ingredients": [
		{
			"ingredientId": 1,
			"ingredient": "Garlic",
			"quantity": "2 cloves",
			"modifier": "minced"
		},
		{
			"ingredientId": 9,
			"ingredient": "Butter",
			"quantity": "1 stick",
			"modifier": "soft"
		}
	],
	"steps": [
		{
			"text": "Combine the garlic and butter",
			"sortOrder": 0
		},
		{
			"text": "Stir until well mixed",
			"sortOrder": 1
		}
	]
}
```

## Update a recipe
`PUT /api/recipe/:recipeId`
```
{
	"title": "Garlic Butter (new and improved)",
	"duration": "15 min",
	"yield": "16 tbsp",
	"ingredients": [
		{
			"ingredientId": 1,
			"ingredient": "Garlic",
			"quantity": "4 cloves",
			"modifier": "minced finely"
		},
		{
			"ingredientId": 9,
			"ingredient": "Butter",
			"quantity": "2 sticks",
			"modifier": "room temperature"
		}
	],
	"steps": [
		{
			"text": "Bring the butter up to room temperature"
		},
		{
			"text": "Combine the garlic and butter"
		},
		{
			"text": "Stir until well mixed"
		}
	]
}
```

### Response
```
{
	"id": 5,
	"title": "Garlic Butter (new and improved)",
	"author": {
		"id": 1,
		"name": "Michael Smith",
		"role": "DEFAULT"
	},
	"duration": "15 min",
	"yield": "16 tbsp",
	"ingredients": [
		{
			"ingredientId": 1,
			"ingredient": "Garlic",
			"quantity": "4 cloves",
			"modifier": "minced finely"
		},
		{
			"ingredientId": 9,
			"ingredient": "Butter",
			"quantity": "2 sticks",
			"modifier": "room temperature"
		}
	],
	"steps": [
		{
			"text": "Bring the butter up to room temperature",
			"sortOrder": 0
		},
		{
			"text": "Combine the garlic and butter",
			"sortOrder": 1
		},
		{
			"text": "Stir until well mixed",
			"sortOrder": 2
		}
	]
}
```

## Delete a recipe
`DELETE /api/recipe/:recipeId`