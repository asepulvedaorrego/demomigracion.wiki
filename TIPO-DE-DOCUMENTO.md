# SERVICIO: TIPO DE DOCUMENTO

**URL**: https://apiv1.ecosistemavalora.com/valora/tipo-documento/

El servicio **TIPO DE DOCUMENTO** genera una lista de todos los **TIPOS DE DOCUMENTOS** por **SERVICIO** en **VALORA**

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
		<tr>
			<td>s</td>
			<td>INTEGER</td>
			<td>SI</td>
			<td>Ide de MENÚ</td>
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
			<td>Lista TIPO DOCUMENTO</td>
		</tr>
       </tbody>
</table>

###### TIPO DE DOCUMENTO (results)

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
			<td>Ide TIPO DOCUMENTO</td>
		</tr>
		<tr>
			<td>name</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Nombre TIPO DOCUMENTO</td>
		</tr>
       </tbody>
</table>

###### JSON

```javascript
{
	"status": 200,
	"results": [{
		"id": "7",
		"name": "INSCRIPCIÓN"
	}, {
		"id": "4",
		"name": "MEMORIA O ESTUDIO"
	}]
}
```