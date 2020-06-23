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
**http://localhost:3001/api/entry/**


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

Para la creación de sectores, áreas, servicios, elementos y activos hay que tener en cuenta:

Los sectores son independientes de los demas, al igual que los servicios...

Para crear un sector se necesita enviar solamente el nombre y el codigo.
Para crear un servicio se necesita enviar solamente el nombre y el codigo.
Para crear un área se necesita enviar nombre, codigo, sector (el nombre del sector) y un array con todos los nombres de los servicios que tiene.
Para crear un elemento se necesita enviar solamente el nombre, codigo, servicio (el nombre del servicio) y una descripcion.
Para crear un activo se necesita enviar el sector, area, servicio y elemento (solamente sus nombres)

Para ver que tipo de datos hay que enviar, revisar los schemmas dentro de api/src/Http/Validations/Schemas/

### POST  
**http://localhost:3001/api/sector/**
```
{
  "name": "Edificio Principal",
  "code": "E01",
}
```

**http://localhost:3001/api/service/**
```
{
  "name": "Energia Electrica",
  "code": "EE",
}
```

**http://localhost:3001/api/area/**
```
{
  "name": "Aula 13",
  "code": "A13",
  "sector": "Edificio Principal",
  "services": [ "Energia Electrica", "Agua Potable" ],
}
```

**http://localhost:3001/api/element/**
```
{
  "name": "Foco 65W",
  "code": "FCO65",
  "service": "Energia Electrica",
  "description": "Foco de marca atomlux",
}
```

**http://localhost:3001/api/asset/**
```
{
  "sector": "Edificio Principal",
  "area": "Aula 13",
  "service": "Energia Electrica",
  "element": "Foco 65W",
}
```


# **WorkOrders**

Las órdenes de trabajo poseen 7 endpoints.
 * Listar órdenes de trabajo
 * Crear órdenes de trabajo
 * Actualizar órdenes de trabajo
 * Cancelar órdenes de trabajo
 * Tomar órdenes de trabajo
 * Asignar órdenes de trabajo
 * Completar órdenes de trabajo

Tener en cuenta que el atributo _authorId_ se toma automáticamente desde el token, por ende no es necesario agregarlo en la petición.

## Listar órdenes de trabajo
### GET  
**http://localhost:3001/api/workorder**

**Response**
```
{
  "items": [
    {
      "id": number,
      "orderDate": string,
      "priority": string,
      "comment": string,
      "user": User,
      "asset": Asset,
      "state": string,
      "startDate": string,
      "realizationDate": string,
      "workers" User[]
    }
  ],
  "itemCount": number,
  "total": number,
  "pageCount": number
}
```

## Crear órdenes de trabajo
### POST  
**http://localhost:3001/api/workorder**

**Request**
```
{
  "orderDate": string,
  "priority": string,
  "comment": string,
  "assetId": number,
  "authorId":number,
}
```

## Actualizar órdenes de trabajo
### PUT
**http://localhost:3001/api/workorder/?id**

**Request**
```
{
     "orderDate": string,
     "startDate": string,
     "realizationDate": string,
     "priority": string,
     "comment": string,
     "taskDescription": string,
     "state": string,
     "assetId": number,
     "userId": number,
     "workersId": number[],
}
```

## Cancelar órdenes de trabajo
### PUT  
**http://localhost:3001/api/workorder/cancel/?id**

**Request**
```
{
     "taskDescription": string,
     "authorId": number,
}
```

## Tomar órdenes de trabajo
### PUT  
**http://localhost:3001/api/workorder/take/?id**

**Request**
```
{
     "startDate": string,
     "authorId": number,
}
```

## Asignar órdenes de trabajo
### PUT  
**http://localhost:3001/api/workorder/assign/?id**

**Request**
```
{
     "startDate": string,
     "workersId": number[],
}
```

## Completar órdenes de trabajo
### POST  
**http://localhost:3001/api/workorder/complete/?id**

**Request**
```
{
     "realizationDate": string,
     "taskDescription": string,
     "productId": number[],
     "quantities": number[],
}
```
