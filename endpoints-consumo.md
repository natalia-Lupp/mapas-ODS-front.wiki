## Endpoints database

### List/Search (consumo)

```
GET

/api/collections/consumo/records
```

exemplo de retorno

```
{
  "page": 1,
  "perPage": 30,
  "totalPages": 1,
  "totalItems": 2,
  "items": [
    {
      "collectionId": "pbc_1328500389",
      "collectionName": "consumo",
      "id": "test",
      "mes_ano": "2022-01-01 10:00:00.123Z",
      "consumo": 123,
      "usuarios": 123,
      "consumo_por_pessoa": 123,
      "created": "2022-01-01 10:00:00.123Z",
      "updated": "2022-01-01 10:00:00.123Z"
    },
    {
      "collectionId": "pbc_1328500389",
      "collectionName": "consumo",
      "id": "test2",
      "mes_ano": "2022-01-01 10:00:00.123Z",
      "consumo": 123,
      "usuarios": 123,
      "consumo_por_pessoa": 123,
      "created": "2022-01-01 10:00:00.123Z",
      "updated": "2022-01-01 10:00:00.123Z"
    }
  ]
}

```
### View (consumo)
Path Parameters <id>

|id|type|description|
|--|----|-----------|
|1|string|ID of the record to view.

```
GET

/api/collections/consumo/records/:id
```

exemplo retorno 

```
{
  "collectionId": "pbc_1328500389",
  "collectionName": "consumo",
  "id": "test",
  "mes_ano": "2022-01-01 10:00:00.123Z",
  "consumo": 123,
  "usuarios": 123,
  "consumo_por_pessoa": 123,
  "created": "2022-01-01 10:00:00.123Z",
  "updated": "2022-01-01 10:00:00.123Z"
}

```

### Create (consumo)

```
POST
/api/collections/consumo/records

```
#### body 
```
{
  "mes_ano": "2022-01-01 10:00:00.123Z",
  "consumo": 123,
  "usuarios": 123,
  "consumo_por_pessoa": 123
}
```

### Update (consumo)

Path Parameters <id>

|id|type|description|
|--|----|-----------|
|1|string|ID of the record to update.

```
PATCH
/api/collections/consumo/records/:id
```
#### body
```
{
  "consumo": 200,
  "usuarios": 150,
  "consumo_por_pessoa": 1.33
}

```
### Delete (consumo)
Path Parameters <id>

|id|type|description|
|--|----|-----------|
|1|string|ID of the record to delete.

```
DELETE

/api/collections/consumo/records/:id
```
exemplo retorno

```

{
  "message": "Record deleted successfully",
  "id": "test"
}
```

