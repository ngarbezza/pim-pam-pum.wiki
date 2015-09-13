## Setup de backend

* `git clone https://github.com/ngarbezza/pim-pam-pum.git`
*  cd a la carpeta del proyecto
*  instalar ruby 2.2.2
* `bundle install` (instala las dependencias del proyecto)
* `rake db:migrate` (ejecuta los cambios en las entidades)
* `rake db:setup` (crea datos de prueba)
* `rails server` (para levantar el server, corre en el puerto 3000)

## Setup de frontend

* `git clone https://github.com/ngarbezza/pim-pam-pum-backend.git`
*  cd a la carpeta del proyecto
*  instalar ember 2.0:
`npm install -g ember-cli`
`npm install -g phantomjs`
* `npm install`
* `bower install`
* `ember server` (levanta la aplicación en el puerto 4200)