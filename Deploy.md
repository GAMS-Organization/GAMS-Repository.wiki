Para entrar al server ejecutar en consola:
ssh grupoutn@gams.frsfco.utn.edu.ar -p 9024

meterse en /var/www/GAMS-Repository/ y pullear rama

Buildear front (cambiar api de localhost por dominio de utn (usar comando nano)): 
yarn run build 
en /var/www/GAMS-Repository/packages/website

buildear back: 
yarn run build (esto era antes).... ahora (11-09-21) eliminar dist( rm -r dist) y correr yarn run tsc
(ignorar webpack-cli) en /var/www/GAMS-Repository/packages/api

Revisar .env (en /var/www/GAMS-Repository/packages/api)

(PEGA ACA .ENV DE PRODUCCION)

```
TYPEORM_CONNECTION=mysql
TYPEORM_HOST=127.0.0.1
TYPEORM_USERNAME=root
TYPEORM_PASSWORD=gams2020
TYPEORM_DATABASE=gams
TYPEORM_PORT=3306
TYPEORM_SYNCHRONIZE=false
TYPEORM_MIGRATIONS_RUN=true
TYPEORM_LOGGING=true
TYPEORM_ENTITIES=./dist/Domain/Entities/*.js
TYPEORM_MIGRATIONS=./dist/Persistence/TypeORM/Migrations/*.js
TYPEORM_MIGRATIONS_TABLE_NAME=migrations

PAGINATED_RESULTS=10
```
Si se necesita modificar la base de datos, hay que borrarla desde mysql
(DROP DATABASE gams;) y crearla de nuevo (CREATE DATABASE gams;)

Hacer pm2 status, si api no existe hacer 
NODE_ENV=production pm2 start dist/server.js --name api

si api existe, hacer
NODE_ENV=production pm2 restart api

si se quiere ver el proceso, hacer pm2 logs