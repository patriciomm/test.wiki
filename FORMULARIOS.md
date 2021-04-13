Los formularios son datos rellenados por el usuario que necesitan de un botón Submit para enviar los datos a una base de datos en el servidor que los maneje.

Aquí no vamos a hacer como hasta ahora que sólo tenía importancia de tipo estructural. Le pedimos al usuario información. Tenemos 4 elementos básicos:

* form: esquema general de un formulario
* label: información del campo a rellenar
* inputs: donde podemos escribir información
* button: donde enviamos la información a través de Javascript a una base de datos del servidor.

Tipo de inputs que existen:
1. button: el valor que queremos que aparezca se pone a través de value. Se usa para hacer algún cálculo a través de javascript pero no envía los datos del formulario.
2. submit: para enviar los datos del formulario
3. date: para la fecha
4. time: para la hora
5. mundt: para introducir el mes de un año.
6. week: para una semana de un año en concreto.
7. search: aparece un teclado normal.
8. tel: nos aparece teclado numérico
9. email:
10. password: con asteríscos por defecto para que no sepan lo que estamos escribiendo. 
11. url: teclado normal pero el navegador nos va a ayudar con www.....

Es muy importante introducir el tipo de input adecuado por tema de accesibilidad porque el navegador nos va a ayudar dependiendo del tipo de datos que hayamos definido.
12. color: incluye una plantilla de colores que el usuario tiene un poder de interacción.
13. number: solo deja introducir numeros, no texto. Aparecen unas flechitas llamadas widgets.
14. range: crea una barra slider que puede seleccionar un rango. Aceptan el atributo step que limita los valores que puedes introducir en ese valor además de los atributos min y max que limitan los valores maximos y minimos.
15. reset: se suele poner al lado del boton submit y que resetea el formulario, borra todos los datos introducidos en el formulario sin necesidad de recargar la pagina.
16. text: interesante cuando por ejemplo tenemos definido el campo como hidden y pasa a tipo text.

Otras etiquetas de interes:
```
<select> : permiten trabajar con una o varias opciones. 
```
Cada opción hay que etiquetarla dentro de una etiqueta option. Para seleccionar varias opciones se utiliza la tecla CTRL.