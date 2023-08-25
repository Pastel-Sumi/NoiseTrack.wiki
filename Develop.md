# GitFlow

Las ramas de dividen de la siguiente manera, cada uno creará su rama dependiendo de la feature en la que esté trabajando. 
* **Master**: Rama que almacena el historial de versiones del proyecto. Cada commit en esta rama es una nueva versión.

* **Develop**: Esta es la rama de desarrollo principal. Contiene el estado más reciente del código en desarrollo.

* **Feature**: Estas ramas se utilizan para desarrollar nuevas características. Cada rama feature se ramifica desde 'develop' y se fusiona de nuevo en 'develop'.

# Commits
Para realizar un commit es con la siguiente estructura: 

`<Tipo>(<alcance>): <resumen>`

* **feat**: Nueva característca para el usuario.
* **fix**: Corrección de un bug.
* **docs**: Cambios en la documentación.
* **style**: Corrección de formato, falta de punto y coma, etc.
* **refactor**: Cambio en el código que no agrega una funcionalidad ni corrige un bug.
* **test**: Añadir pruebas faltantes, refactorización de pruebas.
* **chore**: Cambios al proceso de build y herramientas auxiliares.
