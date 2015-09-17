### Redirect si no está autenticado

En la ruta de ember, se puede hacer en el `beforeModel`, la propiedad `session.isAuthenticated` devuelve `true` si el usuario está autenticado, y se puede usar acá y en los controllers.

```javascript
  beforeModel: function () {
    if (!this.get('session.isAuthenticated')) {
      this.transitionTo('login');
    }
  },
```