Welcome to the GAMS-Repository wiki!

Acá se pueden visualizar los cuerpos de las peticiones y respuestas que tiene disponible la API con sus respectivos endpoints.

# **Stock**

### GET  
**http://localhost:3001/api/stock**

`{`
     `"items": [`
         `{`
             `"id": number,`
             `"product": string,`
             `"quantity": number,`
             `"minimunQuantity": number,`
             `"state": string`
         `}`
     `],`
     `"itemCount": number,`
     `"total": number,`
     `"pageCount": number`
 `}`

_example_

`{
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
}`

### PUT  
**http://localhost:3001/api/stock/?Id**

`{
    "quantity": number,
    "minimunQuantity": number
}`

`{
    "data": {
        "id": number,
        "quantity": number,
        "minimunQuantity": number,
        "state": string
    },
    "details": string
}`


_example_

**Request**
http://localhost:3001/api/stock/1

`{
    "quantity": 8,
    "minimunQuantity":4
}`

**Response**
{
    "data": {
        "id": 1,
        "quantity": 8,
        "minimunQuantity": 4,
        "state": "sufficient"
    },
    "details": "UpdateStockAction: Stock has been updated"
}


(new entry)

`{
	"date":"05/12/19",
	"observations":"prueba 4",
	"products":["Clavos", "Tornillos"],
	"quantities":[1, 3],
	"providers":["Facu", "Seba"]
}`