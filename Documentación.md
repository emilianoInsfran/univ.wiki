## Procedimiento para levantar la webpage localmente 

* Instalar Node: https://nodejs.org/es/download/
* Instalar angular CLI: https://angular.io/cli
* bajarse el proyecto, ejecutar npm install y luego npm run start

### Crear componentes:
* https://angular.io/guide/two-way-binding

## Instalar heroku para poder deployar al servidor:
* https://devcenter.heroku.com/articles/heroku-cli (instalar heroku local)
* https://dashboard.heroku.com/apps/univproyect/deploy/heroku-git (documentación deploy)
1. heroku login
2. si no configuraste donde apunta el deploy : heroku git:clone -a univproyect (sino pasar directo a 3)
3. git add .
4. git commit -am "make it better"
5. git push heroku master
6. https://univproyect.herokuapp.com/