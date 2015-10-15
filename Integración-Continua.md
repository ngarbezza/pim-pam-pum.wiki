Estamos usando TravisCI. Los proyectos de backend y frontend tienen sus propios builds, y se corren por cada branch y pull requests.

En el caso del backend, el build corre los tests de RSpec. En el caso del frontend, se usa una tarea que ya provee Ember para correr tests de Jasmine, y el JSLint.

Los links a los proyectos en Travis son los siguientes:

- https://travis-ci.org/ngarbezza/pim-pam-pum-backend
- https://travis-ci.org/ngarbezza/pim-pam-pum