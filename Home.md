# Documentación general del Reto
![Ibex35](https://github.com/anderlss04/Reto_2_Evaluacion/blob/main/web2.0/imagenes/ibex35.png)

# DWC
## En la parte lógica de mi Aplicación Web tenemos:

***

## Archivo routes.js

Este archivo es el encargado de definir las rutas de la aplicación web. Esto se hace mediante la creación de objetos con los siguientes atributos:

* **_path_:** representa la ruta de la página.
* **_template_:** representa el HTML que se mostrará en la página correspondiente a la ruta.
Se crean 5 objetos: home, login, registro, operar y grafico. Cada objeto representa una página en la aplicación.

Además, se encuentra la función getHTML, la cual se encarga de obtener el HTML de cada página. La función recibe dos argumentos:

* **_file_**: representa la ruta del archivo HTML a obtener.
* **_callback_**: representa una función que se ejecutará una vez que se haya obtenido el HTML.

La función utiliza el objeto **XMLHttpRequest** para realizar una petición **GET** al archivo HTML correspondiente a cada objeto. Si la petición es exitosa, se asigna el HTML obtenido al atributo **template** del objeto correspondiente.

## Archivo validaciones.js
Este archivo es el encargado de realizar las validaciones de los formularios de la aplicación web. Se encuentran dos funciones:

### Función validacionLogin
* Esta función realiza la validación del formulario de inicio de sesión. Para esto, se utiliza el plugin jQuery Validate.

* El formulario se asocia a la función validate mediante su ID #loginForm. Luego, se definen las reglas y mensajes de error para los campos de email y password.

* Una vez realizadas las validaciones, se verifica si el formulario es válido y, en caso afirmativo, se ejecuta la función apiLogin.

### Función validacionRegistro
* Esta función realiza la validación del formulario de registro de usuarios. Para esto, también se utiliza el plugin jQuery Validate.

* El formulario se asocia a la función validate mediante su ID #registrationForm. Luego, se definen las reglas y mensajes de error para los campos de nombre, email, password y password_confirmation.

* Una vez realizadas las validaciones, se verifica si el formulario es válido y, en caso afirmativo, se ejecuta la función apiRegistro.

Es importante destacar que antes de ejecutar la función validate, se detiene el comportamiento por defecto del formulario al hacer submit mediante la función preventDefault().



