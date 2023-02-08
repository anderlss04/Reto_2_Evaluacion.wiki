# Documentación general del Reto
![Ibex35](https://github.com/anderlss04/Reto_2_Evaluacion/blob/main/web2.0/imagenes/ibex35.png)

## DWC
### En la parte lógica de mi Aplicación Web tenemos:
Archivo routes.js
Este archivo es el encargado de definir las rutas de la aplicación web. Esto se hace mediante la creación de objetos con los siguientes atributos:

path: representa la ruta de la página.
template: representa el HTML que se mostrará en la página correspondiente a la ruta.
Se crean 5 objetos: home, login, registro, operar y grafico. Cada objeto representa una página en la aplicación.

Además, se encuentra la función getHTML, la cual se encarga de obtener el HTML de cada página. La función recibe dos argumentos:

file: representa la ruta del archivo HTML a obtener.
callback: representa una función que se ejecutará una vez que se haya obtenido el HTML.
La función utiliza el objeto XMLHttpRequest para realizar una petición GET al archivo HTML correspondiente a cada objeto. Si la petición es exitosa, se asigna el HTML obtenido al atributo template del objeto correspondiente.
