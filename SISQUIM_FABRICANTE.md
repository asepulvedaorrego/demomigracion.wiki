# SERVICIO: SISQUIM FABRICANTE

**URL**: https://apiv1.ecosistemavalora.com/sisquim/fabricante/

El servicio **SISQUIM FABRICANTE** generar una lista de todos los **Fabricantes de SQ**, los cuales están asociados a un cliente de **SISQUIM**

#### DATOS ENTRADA

<table width="100%">
	<thead>
		<tr>
			<th>CAMPO</th>
			<th>TIPO</th>
			<th>REQUERIDO</th>
			<th>COMENTARIO</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>k</td>
			<td>STRING</td>
			<td>SI</td>
			<td>API KEY entregada por el equipo TI de VALORA.</td>
		</tr>
		<tr>
			<td>t</td>
			<td>STRING</td>
			<td>SI</td>
			<td>TOKEN generado por medio del servicio LOGIN</td>
		</tr>
		<tr>
			<td>u</td>
			<td>INTEGER</td>
			<td>SI</td>
			<td>Ide USUARIO</td>
		</tr>
		<tr>
			<td>e</td>
			<td>INTEGER</td>
			<td>NO</td>
			<td>Ide EMPRESA</td>
		</tr>
	</tbody>
</table>

#### DATOS SALIDA

###### RESULTADOS

<table width="100%">
	<thead>
		<tr>
			<th>CAMPO</th>
			<th>TIPO</th>
			<th>REQUERIDO</th>
			<th>COMENTARIO</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>status</td>
			<td>INTEGER</td>
			<td>SI</td>
			<td>HTTP STATUS CODE</td>
		</tr>
		<tr>
			<td>results</td>
			<td>ARRAY|BOOLEAN</td>
			<td>SI</td>
			<td>Lista FABRICANTE</td>
		</tr>
       </tbody>
</table>

###### FABRICANTE (results)

<table width="100%">
	<thead>
		<tr>
			<th>CAMPO</th>
			<th>TIPO</th>
			<th>REQUERIDO</th>
			<th>COMENTARIO</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>id</td>
			<td>INTEGER</td>
			<td>SI</td>
			<td>Ide FABRICANTE</td>
		</tr>
		<tr>
			<td>name</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Nombre FABRICANTE</td>
		</tr>
       </tbody>
</table>

###### JSON

```javascript
{
	"status": 200,
	"results": [{
		"id": "28",
		"name": " 31 INCORPORATED"
	}, {
		"id": "29",
		"name": " 3M CHILE S.A."
	}]
}