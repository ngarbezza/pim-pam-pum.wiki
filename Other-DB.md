## Trabajar con postgres en heroku
https://devcenter.heroku.com/articles/heroku-postgresql

version default 9.4

## Comunicar la db de heroku, con una app en ruby
https://devcenter.heroku.com/articles/heroku-postgresql#connecting-in-ruby

## Docker postgres imagen 
(por ahora la 9.3, despues veo si puedo modificar correctamente el dockerfile)
 https://docs.docker.com/examples/postgresql_service/

## comunicar la imagen docker con la app rails
(pareceria q la papa esta en las conf yml)
Este ejemplo comunica un continer rails, con un container postgress
https://robots.thoughtbot.com/rails-on-docker

otros ejemplos dicen que lo que hay que hacer es linkear el docker db , con la web-app
http://www.thagomizer.com/blog/2015/05/12/basic-docker-rails-app.html