Endpoint mapping:


POST /user/

Request:
```JSON
{
    "firstName": "vitor",
    "lastName": "marques",
    "shortName": "vitor",
    "password": "vitor",
    "email": "vitor",
    "birthDate": "1995-10-10",
    "preferences": null,
    "initialScore": 10,
    "work": true
}
````

Response:
```JSON
{
    "id": "2689b85c-9d7f-4311-b0f9-ecd8de0bc321",
    "firstName": "vitor",
    "lastName": "marques",
    "shortName": "vitor",
    "email": "vitor",
    "birthDate": "1995-10-10T00:00:00.000+0000",
    "work": true,
    "preferences": null,
    "token": "a2af6fa0-ac62-4410-8660-28f400965f12"
}
```

GET /user/me

```JSON
{
    "id": "2689b85c-9d7f-4311-b0f9-ecd8de0bc321",
    "firstName": "vitor",
    "lastName": "marques",
    "shortName": "vitor",
    "email": "vitor",
    "birthDate": "1995-10-10T00:00:00.000+0000",
    "work": true,
    "preferences": null,
    "token": "a2af6fa0-ac62-4410-8660-28f400965f12"
}
```