Aquí se detalla el proceso de autenticación:

1. El usuario visita la página de login (`/login`)
2. El usuario ingresa sus credenciales en el formulario (email y password)
3. Ember (por medio del plugin simple-auth-token) genera un request de tipo `POST` al server donde está el backend, con path `/api/sessions`.
4. TODO