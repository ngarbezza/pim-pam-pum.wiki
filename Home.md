## Setup de backend

* git clone repo
* cd a la carpeta del proyecto
* instalar ruby 2.2.2
* `bundle install` (instala las dependencias del proyecto)
* `rake db:migrate` (ejecuta los cambios en las entidades)
* `rake db:setup` (crea datos de prueba)
* `rails server` (para levantar el server, corre en el puerto 3000)

## Setup de frontend

* git clone repo
* cd a la carpeta del proyecto
* `npm install -g ember-cli` (instala los ejecutables de ember)
* `npm install`
* `bower install`
* `ember server` (levanta la aplicación en el puerto 4200)