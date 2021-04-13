```
<!--ETIQUETEA NECESARIA PARA INTERPRETACION HTML5-->
<!DOCTYPE html>
<html>

<!--ETIQUETA TABLE PARA DEFINIR LA ESTRUCTURA DE LA TABLA-->
<table>

<!--TITULO DE LA TABLA DESPUES DEL TABLE-->
<caption>HORARIO DE CLASE</caption> 

<!--DEFINO ESTILOS EN LA CABECERA PORQUE ES LO PRIMERO QUE CARGA-->
<style>
table {
	width:100%;
    }
    
table, th, td {
  border: 1px solid black;
  border-collapse: collapse;
  padding: 10px;
  text-align: center;
  color: black;
  }
  
th{
  font-family:courier;
  font-size:110%;
  }
td{
  font-family:verdana;
  font-size:100%;
  }
caption{	
  font-size: 2rem;
  font-weight: bold; 
  margin-bottom: 1rem;
  }
  
#Lengua {
  background-color: #4C2882; 
}
#Sociales {
  background-color: #FFFF00; 
}
#EF {
  background-color: #008Fff; 
}
#Alternativa {
  background-color: #0000FF; 
}
#Mates {
  background-color: #008F39; 
}
#Inglés {
  background-color: #555; 
}
#Naturales {
  background-color: #ff8000; 
}

#Plastica {
  background-color: #ff0000; 
}
</style>
  <thead>
    <tr>
    <!--COMENZAMOS CON LAS CABECERAS DE LA TABLA CON LOS DÍAS DE LA SEMANA-->
      <th>Hora/Día</th>
      <th>Lunes</th>
      <th>Martes</th>
      <th>Miércoles</th>
      <th>Jueves</th>
      <th>Viernes</th>
    </tr>
  </thead>
  
  <!--CONTENIDO DE LA TABLA EN EL TBODY-->
  <tbody>
    <tr>
	  <td>9:00</td>
      <td id="Lengua">Lengua</td>
      <td id="Sociales">Sociales</td>
      <td id="EF">E.F.</td>
      <td id="Lengua">Lengua</td>
      <td id="Lengua">Lengua</td>
    </tr>
      <tr>
	  <td>9:45</td>
      <td id="Naturales">Naturales</td>
      <td id="Lengua">Lengua</td>
      <td id="Lengua" rowspan="2">Lengua</td>
      <td id="Sociales">Sociales</td>
      <td id="Naturales">Naturales</td>
    </tr>
      <tr>
	  <td>10:30</td>
      <td id="EF">E.F.</td>
      <td id="Inglés">Inglés</td>
      <td id="Alternativa">Alternativa</td>
      <td id="Mates">Mates</td>
    </tr>
    <tr>
	  <td>11:15</td>
      <td id="Inglés">Inglés</td>
      <td id="Plastica">Plástica</td>
      <td id="Naturales">Naturales</td>
      <td id="Inglés">Inglés</td>
      <td id="Inglés">Inglés</td>
    </tr>
      <tr>
      <td>12:00</td>
	  <td colspan="5" style="color:red">RECREO</td>
    </tr>
  </tbody>
  
  <!--PIE DE PAGINA DE LA TABLA-->
  <tfoot id="footer">
  	<tr>
    	<td colspan="5">TOTAL de asignaturas</td>
        <td>8</td>
  </tfoot>
  
</table>