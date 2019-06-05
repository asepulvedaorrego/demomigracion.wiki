# SERVICIO: ERRORES

#### MANEJO DE ERRORES

Al generarse un error, la **API VALORA** devuelve la siguiente estructura **JSON**:

```javascript
{
	"status": 400,
	"developerMessage": "Ejemplo de developer Message",
	"userMessage": "Ejemplo de user Message",
	"errorCode": "1",
}
```

El detalle de cada variable de nuestra respuesta es el siguiente:

* **status**: la respuesta "HTTP status code".
* **developerMessage**: mensaje de excepción en un lenguaje técnico, dentro de lo posible, mostrado al desarrollador.
* **userMessage**: mensaje predeterminado del error o excepción para presentarlo en pantalla.
* **errorCode**: código del error, variable por servicio, que sirve para determinar lo ocurrido y realizar un seguimiento en caso de ser necesario.

#### HTTP STATUS CODE

A continuación un breve resumen de los **HTTP STATUS CODE** más comunes:

<table width="100%">
	<thead>
		<tr>
			<th>CÓDIGO</th>
			<th>DESCRIPCIÓN</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>200</td>
			<td>Todos somos felices <strong>:)</strong></td>
		</tr>
		<tr>
			<td>401</td>
			<td>No existe autorización de acceso <strong>:S</strong></td>
		</tr>
		<tr>
			<td>404</td>
			<td>La petición solicitada no fue encontrada <strong>:|</strong></td>
		</tr>
		<tr>
			<td>409</td>
			<td>Se generó un conflicto con la solicitud <strong>:S</strong></td>
		</tr>
		<tr>
			<td>500</td>
			<td>Problema interno del servidor <strong>:(</strong></td>
		</tr>
	</tbody>
</table>
