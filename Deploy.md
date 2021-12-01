Para entrar al server ejecutar en consola:
ssh grupoutn@gams.frsfco.utn.edu.ar -p 9024

meterse en /var/www/GAMS-Repository/ y pullear rama

Buildear front (cambiar api de localhost por dominio de utn (usar comando nano)): 
yarn run build 
en /var/www/GAMS-Repository/packages/website

buildear back: 
yarn run build (esto era antes).... ahora (11-09-21) eliminar dist( rm -r dist) y correr yarn run tsc
(ignorar webpack-cli) en /var/www/GAMS-Repository/packages/api

Revisar .env (en /var/www/GAMS-Repository)
```
SKIP_PREFLIGHT_CHECK=true

APP_NAME=GAMS
MODE=development
NODE_ENV=development
API_PORT=3001
WEBSITE_PORT=3000
RATE_LIMIT=5

KEY_ENVIRONMENT=production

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
```

Revisar .env (en /var/www/GAMS-Repository/packages/api)

```
APP_ENVIRONMENT=production

SENDGRID_API_KEY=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

RECIPIENT_EMAIL_TEST=alevierminardi@gmail.com
EMAIL_SENDER=alevierminardi@gmail.com

MAIL_TEMPLATE_CREATE_ID=d-347fbd29956c4dc49c675457e5acb432
MAIL_TEMPLATE_TAKE_ID=d-23024ce2d68c4423b1dede371c7533cb
MAIL_TEMPLATE_ASSIGN_ID=d-22187c08619b4426af5b2070d1a1414a
MAIL_TEMPLATE_CANCEL_ID=d-c77acf8e51124c368062668d7b82eebe
MAIL_TEMPLATE_COMPLETE_ID=d-15b3e6c1d1a84f0a8067ab70f2f7b4ae
MAIL_TEMPLATE_UPDATE_ID=d-ec1cb8c15c7f4e48b8191144e2e175e4
MAIL_TEMPLATE_WEEKLY_ID=d-568a8e066b43490fa8bd1037d6fc5a4c
MAIL_TEMPLATE_TOOL_AND_ELEMENT_ID=d-b6ecd529d05e432fbd11d85b30a4feda

PAGINATED_RESULTS=10
```
Si se necesita modificar la base de datos, hay que borrarla desde mysql
(DROP DATABASE gams;) y crearla de nuevo (CREATE DATABASE gams;)

Hacer pm2 status, si api no existe hacer 
NODE_ENV=production pm2 start dist/server.js --name api

si api existe, hacer
NODE_ENV=production pm2 restart api

si se quiere ver el proceso, hacer pm2 logs