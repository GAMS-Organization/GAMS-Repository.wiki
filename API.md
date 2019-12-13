Welcome to the GAMS-Repository wiki!

Acá se pueden visualizar los cuerpos de las peticiones y respuestas que tiene disponible la API con sus respectivos endpoints.

# **Stock**

### GET  
**http://localhost:3001/api/stock**

```
{
  "items": [
    {
      "id": number,
      "product": string,
      "quantity": number,
      "minimunQuantity": number,
      "state": string
    }
  ],
  "itemCount": number,
  "total": number,
  "pageCount": number
}
```

_example_
```
{
  "items": [
    {
      "id": 1,
      "product": "Clavos",
      "quantity": 5,
      "minimunQuantity": 0,
      "state": "sufficient"
    },
    {
      "id": 2,
      "product": "Tornillos",
      "quantity": 2,
      "minimunQuantity": 0,
      "state": "sufficient"
    }
  ],
  "itemCount": 2,
  "total": 2,
  "pageCount": 1
}
```

### PUT  
**http://localhost:3001/api/stock/?Id**

```
{
  "quantity": number,
  "minimunQuantity": number
}
```

```
{
  "data": {
     "id": number,
     "quantity": number,
     "minimunQuantity": number,
     "state": string
  },
  "details": string
}
```

_example_

**Request**

http://localhost:3001/api/stock/1

```
{
  "quantity": 8,
  "minimunQuantity":4
}
```

**Response**
```
{
  "data": {
     "id": 1,
     "quantity": 8,
     "minimunQuantity": 4,
     "state": "sufficient"
  },
  "details": "UpdateStockAction: Stock has been updated"
}
```

# **Entry**

### GET  
**http://localhost:3001/api/entry**
```
{
  "items": [
    {
      "id": number,
      "date": string,
      "observations": string,
      "purchases": [
        {
          "id": number,
          "quantity": number,
          "provider": string,
          "product": {
              "id": number,
              "name": string
          }
      },
  ],
  "itemCount": number,
  "total": number,
  "pageCount": number
}
```

_example_

```
{
  "items": [
    {
      "id": 1,
      "date": "05/12/19",
      "observations": "prueba 1",
      "purchases": [
        {
          "id": 1,
          "quantity": 5,
          "provider": "Vale",
          "product": {
            "id": 1,
            "name": "Clavos"
          }
        },
        {
          "id": 2,
          "quantity": 2,
          "provider": "Tornilleria",
          "product": {
          "id": 2,
          "name": "Tornillos"
        }
      }
    ]
  },
  {
    "id": 2,
    "date": "05/12/19",
    "observations": "prueba 2",
    "purchases": [
      {
        "id": 3,
        "quantity": 2,
        "provider": "Tornilleria",
        "product": {
          "id": 2,
          "name": "Tornillos"
        }
      },
      {
        "id": 4,
        "quantity": 5,
        "provider": "Vale",
        "product": {
          "id": 1,
          "name": "Clavos"
        }
      }
    ]
  }
  ],
  "itemCount": 2,
  "total": 2,
  "pageCount": 1
}
```

### POST  
**http://localhost:3001/api/stock/**


**Request**
```
{
  "date": string,
  "observations": string,
  "products":[string],
  "quantities":[number],
  "providers":[string]
}
```
**Response**
```
{
  "data": {
    "id": number,
    "date": string,
    "observations": string
  },
  "details": string
}
```

_example_


**Request**

http://localhost:3001/api/entry/
```
{
  "date":"05/12/19",
  "observations":"prueba 4",
  "products":["Clavos", "Tornillos"],
  "quantities":[1, 3],
  "providers":["Facu", "Seba"]
}
```

**Response**
```
{
  "data": {
    "id": 8,
    "date": "13/12/19",
    "observations": "prueba 4"
  },
  "details": "StoreEntryAction: Entry has been created"
}
```