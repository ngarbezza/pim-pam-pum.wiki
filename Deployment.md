# Proceso de deployment

* Branch `develop`: deploy automático a [staging](http://ppp-stg.herokuapp.com)
* Branch `master`: deploy automático a [producción](http://pim-pam-pum.herokuapp.com), sólo si pasa el build en CI

En ambos casos, el deploy automático es responsabilidad de Heroku.

**Nota**: en el caso del backend, si es necesario correr alguna migración o tarea, ésta no se va a correr automáticamente, y, hasta el momento, esta parte sigue siendo manual.

## Deploy manual

Para disparar un nuevo build en Heroku, sin cambios en el codigo:

`git commit --allow-empty -m "empty commit"`
`git push heroku <branch>:master`

## Tareas after-deploy

* Correr alguna tarea rake: `heroku run rake <nombre-tarea> -a <nombre-app>`
* Correr migraciones: `heroku run rake db:migrate -a <nombre-app>`

# Para agregar un nuevo server

## Frontend

1. Crear aplicación en Heroku
2. Agregar el buildpack de Ember: `heroku buildpacks:set https://github.com/tonycoco/heroku-buildpack-ember-cli.git -a <nombre-app-de-heroku>`
3. Setear la variable de entorno `EMBER_ENV`: `heroku config:set EMBER_ENV=<nombre-env> -a <nombre-app-de-heroku>`, donde `<nombre-env>` es un entorno configurado en `config/environment.js` (ej, `production`, `development`)

## Backend

1. Crear aplicación en Heroku
2. Setear las siguientes variables de entorno (reemplazar `<nombre-env>` por el environment de Rails -production, staging, etc-):
  - `heroku config:set RAILS_ENV=<nombre-env> -a <nombre-app-de-heroku>`
  - `heroku config:set RACK_ENV=<nombre-env> -a <nombre-app-de-heroku>`
3. Agregar addon de postgres: `heroku addons:create heroku-postgresql:hobby-dev -a <nombre-app-de-heroku>`
4. Deployar con un `git push` al remote de esta aplicación
5. Setup de la base de datos: `heroku run rake db:setup -a <nombre-app-de-heroku>`
heroku addons:create sendgrid:starter -a pim-pam-pum-backend