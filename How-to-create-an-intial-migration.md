Para crear una migración con la estructura base de la base de datos se deben realziar los siguientes pasos:

* Borrar la base de datos y la carpeta dist de api
* Configurar el .env para que no utilice el sync ni las migraciones.
* Levantar el server
* Ingresar dentro del bash de api_1 con sudo docker exec -ti /gamsdocker_api_1 /bin/bash
* Ejecutar el comando yarn run migration:generate nombre-de-la-migracion