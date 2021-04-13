```html
<!DOCTYPE html>
<html>
<head>
<title>Page Title</title>

<style>
table, th, td {
  border: 1px solid black;
 
}
th, td {
  padding: 5px;
  text-align: left;    
}
#recreo{

	text-align: center;
}
tr:nth-child(even), th {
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
		<td>12:00</td>
        <td id="recreo" colspan="5">RECREO</td>
       
	</tr>
</tfoot>

<tbody>
	<tr>
    	<td>9:00</td>
		<td>Lengua</td>
        <td>Sociales</td>
        <td>E.Fisica</td>
        <td>Lengua</td>
        <td>Lengua</td>
	</tr>
    <tr>
		<td>9:45</td>
        <td>Naturales</td>
        <td>Lengua</td>
        <td>Lengua</td>
        <td>Sociales</td>
        <td>Naturales</td>
	</tr>
    <tr>
		<td>10:30</td>
        <td>E.Fisica</td>
        <td>Inglés</td>
        <td>Lengua</td>
        <td>Alternativa</td>
        <td>Mates</td>
	</tr>
    <tr>
		<td>11:15</td>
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