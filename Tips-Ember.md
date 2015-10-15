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

### Recibir errores del backend

```ruby
render status: 422, json: la respuesta
```

http://suffix.be/blog/ember-data-error-handling

parte frontend:

http://emberjs.com/api/data/classes/DS.Errors.html