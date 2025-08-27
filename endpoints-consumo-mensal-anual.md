### Visualizar Registro (View)

Parâmetros de Caminho (Path Parameters):

|id| parametro | descricao |
|--|-----------|-----------|
| 1| string    | id banco  |

```
GET

/api/collections/consumo_mensal_anual/records/:id
```

#### exemplo de resposta

```
{
  "collectionId": "pbc_consumo_anual_5678",
  "collectionName": "consumo_mensal_anual",
  "id": "anual_record_xyz",
  "ano": 2023,
  "consumo_total": 25000,
  "media_anual": 2083.33,
  "created": "2023-12-31 23:59:59.000Z",
  "updated": "2023-12-31 23:59:59.000Z"
}
```

### Criar Registro (Create)

```
POST
/api/collections/consumo_mensal_anual/records
```
body
```
{
  "ano": 2024,
  "consumo_total": 28500,
  "media_anual": 2375.00
}

```


### Atualizar Registro (Update)

Parâmetros de Caminho (Path Parameters):

|id| parametro | descricao |
|--|-----------|-----------|
| 1| string    | id banco  |


```
PATCH
/api/collections/consumo_mensal_anual/records/:id
```
body
```
{
  "ano": 2024,
  "consumo_total": 28500,
  "media_anual": 2375.00
}

```

### DeletarRegistro (Delete)

Parâmetros de Caminho (Path Parameters):

|id| parametro | descricao |
|--|-----------|-----------|
| 1| string    | id banco  |

```
DELETE

/api/collections/consumo_mensal_anual/records/:id
```
