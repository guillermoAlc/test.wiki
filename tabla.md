```html
<!DOCTYPE html>
<html>
<head>
<title>Page Title</title>

<style>

.horario {background-color: grey;
color:  white;
text-align:center;}

table, th, td {
  border: 1px solid black;
 
}

th {
	background-color: grey;
 	color:white;    
}

th, td {
  padding: 15px;
  text-align: left;    
}

#recreo{
	background-color:Lavender;
	text-align: center;
}

tr:nth-child(even){
  background-color: #dddddd;
}

</style>
</head>
<body>

<h1>My First Heading</h1>
<p>My first paragraph.</p>

<table>

<caption> Horario </caption>

<thead>
	<tr>
		<th>Día / Hora</th>
        <th> LUNES </th>
        <th> MARTES </th>
        <th> MIERCOLES</th>
        <th>JUEVES</th>
        <th>VIERNES</th>
	</tr>
</thead>

<tfoot>
	<tr>
		<td class="horario">12:00</td>
        <td id="recreo" colspan="5">RECREO</td>
       
	</tr>
</tfoot>

<tbody>
	<tr>
    	<td class="horario">9:00</td>
		<td>Lengua</td>
        <td>Sociales</td>
        <td>E.Fisica</td>
        <td>Lengua</td>
        <td>Lengua</td>
	</tr>
    <tr>
		<td class="horario">9:45</td>
        <td>Naturales</td>
        <td>Lengua</td>
        <td>Lengua</td>
        <td>Sociales</td>
        <td>Naturales</td>
	</tr>
    <tr>
		<td class="horario">10:30</td>
        <td>E.Fisica</td>
        <td>Inglés</td>
        <td>Lengua</td>
        <td>Alternativa</td>
        <td>Mates</td>
	</tr>
    <tr>
		<td class="horario">11:15</td>
        <td>Inglés</td>
        <td>Plástica</td>
        <td>Naturales</td>
        <td>Inglés</td>
        <td>Inglés</td>
	</tr>
    
   
</tbody>

</table>


</body>
</html>


```

 https://www.w3schools.com/code/tryit.asp?filename=GPI7TPA3V6AC