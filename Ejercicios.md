Ejercicio HTML 3
Maquetar el siguiente documento HTML para que tenga una estructura semántica según lo visto en clase.
Recordad con que etiquetas se establece un orden jerárquico y con cuales se enumeran series de elementos. En que casos importa el orden y en cuales no.
```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>Quick hummus recipe</title>
  </head>
  <body>
	  <h1>Quick hummus recipe</h1>

	  <a href="#Traduccionf">Página en castellano</a>
	  <p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; This recipe makes quick, tasty hummus, with no messing. It has been adapted from a number of different recipes that I have read over the years.</p>

	  <p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Hummus is a delicious thick paste used heavily in Greek and Middle Eastern dishes. It is very tasty with salad, grilled meats and pitta breads.</p>

	  <p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<strong> Ingredients</strong></p>
	  <table>
	  	<tr>
		  <td>

    <ul>
		<li>1 can (400g) of chick peas (garbanzo beans)</li>
		<li>175g of tahini</li>
    	<li>6 sundried tomatoes</li>
    	<li>Half a red pepper</li>
    	<li>A pinch of cayenne pepper</li>
    	<li>1 clove of garlic</li>
    	<li>A dash of olive oil</li>
	  </ul>
			</td>
			<td>
				<img src="https://www.eroski.es/wp-content/uploads/2018/11/4-humus.jpg" style="width:150px;height:150px;">
			</td>
	</table>
		
	  <p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<strong> Instructions</strong>
 
	<ol>
    	<li>Remove the skin from the garlic, and chop coarsely</li>
    	<li>Remove all the seeds and stalk from the pepper, and chop coarsely</li>
    	<li>Add all the ingredients into a food processor</li>
    	<li>Process all the ingredients into a paste.</li>
    	<ul>
		<li>If you want a coarse "chunky" hummus, process it for a short time</li>
    	<li>If you want a smooth hummus, process it for a longer time</li>
		</ul>
	   </ol>	

	   <p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; For a different flavour, you could try blending in a small measure of lemon and coriander, chili pepper, lime and chipotle, harissa and mint, or spinach and feta cheese. Experiment and see what works for you.</p>

		  <p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<strong> Storage</strong></p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

    Refrigerate the finished hummus in a sealed container. You should be able to use it for about a week after you've made it. If it starts to become fizzy, you should definitely discard it.

    Hummus is suitable for freezing; you should thaw it and use it within a couple of months.
		<hr>
		  <h1>Receta rápida de hummus</h1>

	  <p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Esta receta hace un hummus rápido y sabroso, sin complicaciones. Ha sido adaptada de varias recetas diferentes que he leído a lo largo de los años.</p>

	  <p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; El hummus es una deliciosa pasta espesa que se utiliza mucho en los platos griegos y de Oriente Medio. Es muy sabrosa con ensalada, carnes a la parrilla y panes de pitta.</p>

	  <p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<strong> Ingredientes</strong></p>

    <ul>
		<li>1 lata (400 g) de garbanzos</li>
		<li>175 g de tahini</li>
    	<li>6 tomates secos</li>
    	<li>Medio pimiento rojo</li>
    	<li>Una pizca de cayena</li>
    	<li>1 diente de ajo</li>
    	<li>Un chorrito de aceite de oliva</li>
	  </ul>
	  <p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<strong> Instrucciones</strong>
 
	<ol>
    	<li>Quitar la piel al ajo y picarlo en trozos grandes</li>
    	<li>Retirar todas las semillas y el tallo del pimiento y picarlo en trozos grandes</li>
    	<li>Añadir todos los ingredientes en un procesador de alimentos</li>
    	<li>Procesar todos los ingredientes hasta obtener una pasta.</li>
    	<ul>
		<li>Si quieres un hummus grueso y con trozos, procésalo durante poco tiempo</li>
    	<li>Si quieres un hummus suave, procésalo durante más tiempo</li>
		</ul>
	   </ol>	

	   <p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Para obtener un sabor diferente, puedes probar a mezclar una pequeña medida de limón y cilantro, chile, lima y chipotle, harissa y menta, o espinacas y queso feta. Experimente y vea lo que funciona para usted.</p>

		  <p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<strong> Almacenamiento</strong></p>
		  <p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

			  Refrigera el hummus terminado en un recipiente cerrado. Deberías poder utilizarlo durante una semana después de haberlo hecho. Si empieza a estar espumoso, deberías desecharlo.</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    El hummus se puede congelar; deberías descongelarlo y utilizarlo en un par de meses. </p>
  </body>
</html>
```

Ejercicio 4
```
<!DOCTYPE html>
<html>
	<head>
    <meta charset="utf-8">
    <title>Carta</title>
<style>
body {
  max-width: 800px;
  margin: 0 auto;
}

.sender-column {
  text-align: right;
}

h1 {
  font-size: 1.5em;
}

h2 {
  font-size: 1.3em;
}

p,ul,ol,dl,address {
  font-size: 1.1em;
}

p, li, dd, dt, address {
  line-height: 1.5;
}
	
</style>
  
 

<p class="sender-column">
<em>
	<strong>Dr. Eleanor Gaye</strong><br>
Awesome Science faculty<br>
University of Awesome<br>
Bobtown, CA 99999,<br>
USA<br>
	<strong>Tel:</strong> 123-456-7890<br>
	<strong>Email:</strong> no_reply@example.com<br><br>

20 January 2016<br>
	  </p>

	<p><strong>Miss Eileen Dover</strong><br>
4321 Cliff Top Edge<br>
Dover, CT9 XXX<br>
	UK<br><br></p>

</em>
		 </head>
  <body>
	  <h1>Re: Eileen Dover university application</h1>
	  <p>

Dear Eileen,<br><br>

Thank you for your recent application to join us at the University of Awesome's science faculty to study as part<br> of your PhD next year. I will answer your questions one by one, in the following sections.<br><br>
<h2>
	Starting dates</h2>

		  <p>We are happy to accommodate you starting your study with us at any time, however it would suit us better if you<br> could start at the beginning of a semester; the start dates for each one are as follows:<br><br></p>

	<ul>
		<li>First semester: 9 September 2016</li>
		<li>Second semester: 15 January 2017</li>
		<li>Third semester: 2 May 2017</li>
	</ul>
Please let me know if this is ok, and if so which start date you would prefer.<br>

You can find more information about important university dates on our website.


Subjects of study

At the Awesome Science Faculty, we have a pretty open-minded research facility — as long as the subjects fall somewhere in the realm of science and technology. You seem like an intelligent, dedicated researcher, and just the kind of person we'd like to have on our team. Saying that, of the ideas you submitted we were most intrigued by are as follows, in order of priority:

Turning H2O into wine, and the health benefits of Resveratrol (C14H12O3.)
Measuring the effect on performance of funk bassplayers at temperatures exceeding 30°C (86°F), when the audience size exponentially increases (effect of 3 × 103 increasing to 3 × 104.)
HTML and CSS constructs for representing musical scores.

So please can you provide more information on each of these subjects, including how long you'd expect the research to take, required staff and other resources, and anything else you think we'd need to know? Thanks.


Exotic dance moves

Yes, you are right! As part of my post-doctorate work, I did study exotic tribal dances. To answer your question, my favourite dances are as follows, with definitions:

Polynesian chicken dance
A little known but very influential dance dating back as far as 300BC, a whole village would dance around in a circle like chickens, to encourage their livestock to be "fruitful".
Icelandic brownian shuffle
Before the Icelanders developed fire as a means of getting warm, they used to practice this dance, which involved huddling close together in a circle on the floor, and shuffling their bodies around in imperceptibly tiny, very rapid movements. One of my fellow students used to say that he thought this dance inspired modern styles such as Twerking.
Arctic robot dance
An interesting example of historic misinformation, English explorers in the 1960s believed to have discovered a new dance style characterized by "robotic", stilted movements, being practiced by inhabitants of Northern Alaska and Canada. Later on however it was discovered that they were just moving like this because they were really cold.

For more of my research, see my exotic dance research page.

Yours sincerely,
Dr Eleanor Gaye

University of Awesome motto: "Be awesome to each other." -- The memoirs of Bill S Preston, Esq
	  </body>
	</html>

```
Ejercicio 5- formulario

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formulario</title>
</head>
<body>
    <form>
        <fieldset>
            <legend>Preferencias:</legend>
        <input type="checkbox" id="asignatura" name="asignatura" value="asignaturageografia">
        <label for="asignatura"> Geografía</label>
        <input type="checkbox" id="asignatura" name="asignatura" value="asignaturalengua">
        <label for="asignatura"> Lengua</label>
        <input type="checkbox" id="asignatura" name="asignatura" value="asignaturamatematicas">
        <label for="asignatura"> Matemáticas</label>
        <input type="checkbox" id="asignatura" name="asignatura" value="asignaturahistoria">
        <label for="asignatura"> Historia</label><br>
        <textarea name="message" rows="8" cols="56">Escribe aquí, por favor.</textarea><br>

        <label for="dni">DNI</label>
        <input type="text" id="dni" name="dni">
        <label for="nombre">Nombre</label>
        <input type="text" id="nombre" name="nombre">
        <label for="apellidos">Apellidos</label>
        <input type="text" id="apellidos" name="apellidos"><br>
        
        <label for="fecha">Elija una fecha</label>
        <input type="date" id="fecha"><br>
        <label for="color">Elija un color</label>
        <input type="color" id="color"><br>
        <label for="hora">Elija una hora</label>
        <input type="time" id="hora"><br>

        <label for="velocidad"></label>
        <select name="velocidad" id="velocidad">
            <option value="100_mbits">100 Mbits</option>
            <option value="1000_mbits">1000 Mbits</option>
        </select>
        <br>
        <input type="radio" id="lenguaje" name="lenguaje" value="lenguaje_python">
        <label for="lenguaje">Python</label>
        <input type="radio" id="lenguaje" name="lenguaje" value="lenguaje_html">
        <label for="lenguaje">HTML</label>
        <input type="radio" id="lenguaje" name="lenguaje" value="lenguaje_java">
        <label for="lenguaje">JAVA</label>
        <input type="radio" id="lenguaje" name="lenguaje" value="lenguaje_visual">
        <label for="lenguaje">Visual Basic</label><br>

        </fieldset>
    </form>
</body>
</html>