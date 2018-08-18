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