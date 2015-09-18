## Setup de backend

* `git clone https://github.com/ngarbezza/pim-pam-pum-backend.git`
* `cd` a la carpeta del proyecto
* instalar Ruby 2.2.2 (se recomienda usar [RVM](https://rvm.io/rvm/install) o [rbenv](https://github.com/sstephenson/rbenv)) y Bundler (`gem install bundler`)
* `bundle install` (instala las dependencias del proyecto)
* `bundle exec rake db:migrate` (ejecuta los cambios en las entidades)
* `bundle exec rake db:setup` (crea datos de prueba)
* `bundle exec rails server` (para levantar el server, corre en el puerto `3000`)

## Setup de frontend

* `git clone https://github.com/ngarbezza/pim-pam-pum.git`
* `cd` a la carpeta del proyecto
* Instalar Node >= 0.12 (puede usarse [nvm](https://github.com/creationix/nvm))
* Instalar Ember-CLI:

        npm install -g ember-cli
        npm install -g phantomjs
* `npm install && bower install` (descarga las dependencias)
* `ember server` (levanta la aplicación en el puerto `4200`)