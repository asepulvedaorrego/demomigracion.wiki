# SERVICIO: MENÚ

**URL**: https://apiv1.ecosistemavalora.com/valora/menu/

El servicio **MENÚ** genera una lista de todos los **SERVICIOS** en **VALORA**

#### DATOS ENTRADA

###### TABLA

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
			<td>Lista MENÚ</td>
		</tr>
       </tbody>
</table>

###### MENÚ (results)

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
			<td>Ide MENÚ</td>
		</tr>
		<tr>
			<td>name</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Nombre MENÚ</td>
		</tr>
		<tr>
			<td>icon</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Ícono de Fonts Awesome MENÚ</td>
		</tr>
       </tbody>
</table>

###### JSON

```javascript
{
	"status": 200,
	"results": [{
		"id": "349",
		"name": "AULA VIRTUAL",
		"icon": "fa fa-graduation-cap"
	}, {
		"id": "280",
		"name": "CERO FALTAS - Requisitos Legales",
		"icon": "fa fa-gavel"
	}]
}
```