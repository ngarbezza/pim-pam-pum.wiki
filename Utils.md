### Auntenticacion token backend info:
http://lucatironi.net/tutorial/2015/08/23/rails_api_authentication_warden/

* login por curl: 
rake db:setup

curl -i -X POST -H "Content-Type:application/json" -d '{ "user": { "email": "admin@pim-pam-pum.com", "password": "password" } }' http://localhost:3000/api/sessions

* devuelve algo asi:
{"user_email":"admin@pim-pam-pum.com","auth_token":"lala"}

* usar el token para mirar los eventos existentes :


curl -i -X GET -H "Content-Type:application/json" -H "X-User-Email:admin@pim-pam-pum.com" -H "X-Auth-Token:lala" http://localhost:3000/api/eventos



###Autenticacion parte ember

https://adibsaad.com/blog/setting-up-ember-cli-with-a-rails-back-end-and-token-authentication-authorization

codigo fuente del ejemplo:

https://github.com/givanse/ember-cli-simple-auth-devise