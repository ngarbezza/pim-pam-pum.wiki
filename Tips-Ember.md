### Propiedad computada de un array

```javascript
isInvalid: function () {
  return this.get('invitadosAAgregar').length == 0;
}.property('invitadosAAgregar.[]')
```

### Traer siempre datos actualizados del server

Usando ember-data, hay que tener cuidado con `findAll` y `findRecord` que cachean resultados y no siempre hacen requests al server. Para forzarlo, se puede usar `query`. Por ejemplo, para reemplazar un `findAll`: `return this.store.query('evento', {});`

### Crear rutas anidadas

`ember generate route eventos/crear`

Esto va a agregar `crear` como ruta dentro de eventos:

```javascript
this.route('eventos', function() {
  this.route('crear');
});
```

Y va a crear archivos de ruta y de template.

### Redirect si no está autenticado

Existe el mixin `AuthenticatedRoute` que si se incluye en la ruta deseada, redirige al login. Ejemplo:

```javascript
import Ember from 'ember';
import AuthenticatedRoute from './authenticated-route';

export default Ember.Route.extend(AuthenticatedRoute, {

  model: function () {
    return this.store.findAll('invitacion');
  }
});

```

En la ruta de ember, se puede hacer en el `beforeModel`, la propiedad `session.isAuthenticated` devuelve `true` si el usuario está autenticado, y se puede usar acá y en los controllers.

```javascript
  beforeModel: function () {
    if (!this.get('session.isAuthenticated')) {
      this.transitionTo('login');
    }
  },
```

### instalar un packete npm, y que se guarde en el proyecto se agrega '--save-dev'
Ejemplo: 
```javascript
npm install ember-validations --save-dev

```

###Info de validaciones:

https://www.npmjs.com/package/ember-validations

### Manejar sucess/error al crear entidades

#### Backend

Para el caso success, se devuelve el objeto creado, junto con el status `:ok` (200)

```ruby
render status: :ok, json: objeto.to_json
```

Y para el caso de error:

```ruby
render status: 422, json: la respuesta
```

#### Frontend

Se handlea con los promises que retorna el `save()`. Ejemplo:

```javascript
var user = self.store.createRecord('user', {
  username: self.get('username'),
  email: self.get('userEmail'),
  password: self.get('userPassword')
});

user.save().then(function (user) {
  // caso success
}, function (error) {
  // caso error
});
```

#### Más info:

- http://suffix.be/blog/ember-data-error-handling
- http://emberjs.com/api/data/classes/DS.Errors.html