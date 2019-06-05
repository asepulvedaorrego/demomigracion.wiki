# SERVICIO: SISQUIM COLUMNAS

**URL**: https://apiv1.ecosistemavalora.com/sisquim/columnas/

El servicio **SISQUIM COLUMNAS** generar una lista de todas las columnas que tiene permitido visualizar un usuario específico de acuerda a la empresa a la cual pertenece.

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
			<td>SÍ</td>
			<td>Ide EMPRESA</td>
		</tr>
		<tr>
			<td>c</td>
			<td>INTEGER</td>
			<td>NO</td>
			<td>Ide de la columna que se desea saber si se tiene acceso.</td>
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
			<td>Lista con los permisos a de columnas. Retorna false en caso de no tener permiso</td>
		</tr>
       </tbody>
</table>

###### JSON

```javascript
{
  "status": 200,
  "results": [
    1,
    2,
    3,
    5,
    6,
    7,
    8,
    9,
    10,
    11,
    12,
    14,
    18,
    19,
    21,
    22,
    23
  ]
}