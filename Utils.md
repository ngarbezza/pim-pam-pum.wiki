### Auntenticacion token backend info:
http://lucatironi.net/tutorial/2015/08/23/rails_api_authentication_warden/

*levantar el server : rails serve

*actuaizar la base: rake db:setup

* login por curl: 

curl -i -X POST -H "Content-Type:application/json" -d '{ "user": { "email": "admin@pim-pam-pum.com", "password": "password" } }' http://localhost:3000/api/sessions

* devuelve algo asi:
{"user_email":"admin@pim-pam-pum.com","auth_token":"lala"}

* usar el token para mirar los eventos existentes :


curl -i -X GET -H "Content-Type:application/json" -H "X-User-Email:admin@pim-pam-pum.com" -H "X-Auth-Token:lala" http://localhost:3000/api/eventos



###Autenticacion parte ember

https://adibsaad.com/blog/setting-up-ember-cli-with-a-rails-back-end-and-token-authentication-authorization

libreria: https://github.com/jpadilla/ember-cli-simple-auth-token
issue con request: https://github.com/jpadilla/ember-cli-simple-auth-token/issues/83

codigo fuente del ejemplo:

https://github.com/givanse/ember-cli-simple-auth-devise

para hacer el request correcto al server, modificar `node_modules/ember-cli-simple-auth-token/addon/authenticators/token.js`:

    //return authentication;
    return { 'user': authentication };

##registracion

http://discuss.emberjs.com/t/best-way-to-implement-a-signup-form-with-ember-and-rails/8240

You should treat user registration as simply creating another record in the store for the model and persisting this data to the Rails API.

Suppose you have the next User (the name of the model should correspond to your Rails user model) model:

```javascript
// app/models/user.js
import DS from 'ember-data';

export default DS.Model.extend(  
  email: DS.attr('string'),  
  password: DS.attr('string')  
});
```

Then you would have a simple registration form in your Handlebars template:

```html
// app/templates/signup.hbs
<form {{action 'createUser' on="submit"}}>
  {{input type="text" value=userEmail placeholder="Email"}}
  {{input type="password" value=userPassword placeholder="Password"}}
  <button type="submit">Sign up</button>
</form>
```

And in your controller implement the action to create a user.

```javascript
// app/controllers/signup.js
import Ember from 'ember';
 
export default Ember.Controller.extend({
  actions: {
    createUser: function() {
      var email = this.get('userEmail');
      var password = this.get('userPassword');
       
      var user = this.store.createRecord('user', {
        email: email,
        password: password
      });

      user.save();
     }
   }
});
```

That's it. You only need to implement an action in controller in Rails to handle the incoming POST data and saving it to the database. You mentioned that you're using Devise, so it should be working by default then.

The registration process can be also rewritten to use Ember Component but this one is also a clean and easy solution.