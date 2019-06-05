El servicio de **MINIMIZA - WASTE REMOVAL** entrega una lista con los retiros ya ingresados en el sistema. Permite además guardar y/o actualizar información. Muestra resultados de acuerdo a lo requerido por el usuario, tanto en columnas y filtros.

## TABLA DE CONTENIDOS
<ul>
	<li><code><a href="#solicitudes">SOLICITUDES</a></code></li>
	<li><code><a href="#responses">RESPONSES</a></code></li>
	<li><code><a href="#filtros">FILTROS</a></code></li>
	<li><code><a href="#fields">FIELDS</a></code></li>
	<li><code><a href="#ejemplos">EJEMPLOS</a></code></li>
</ul>

## SOLICITUDES
<table>
	<tbody>
		<tr>
			<td>
				<code><a href="#index">INDEX</a></code>
			</td>
			<td>
				Lista todas los retiros de residuos ya ingresados.
			</td>
		</tr>
		<tr>
			<td>
				<code><a href="#get">GET</a></code>
			</td>
			<td>
				Obtiene los datos de un retiro de residuo especificado por su id.
			</td>
		</tr>
		<tr>
			<td>
				<code><a href="#post">POST</a></code>
			</td>
			<td>
				Permite agregar un nuevo retiro de residuo al sistema.
			</td>
		</tr>
		<tr>
			<td>
				<code><a href="#put">PUT</a></code>
			</td>
			<td>
				Permite actualizar un retiro de residuo en el sistema.
			</td>
		</tr>
	</tbody>
</table>

## INDEX

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/minimiza/waste-removal/

### PARÁMETROS DE SOLICITUD
<table>
	<tbody>
		<tr>
			<td>
				<code><a href="#fields">fields (opcional)</a></code>
			</td>
			<td>
				<p>Array</p>
				<p>o</p>
				<p>String</p>
			</td>
			<td>
				<p>Array con nombre de las columnas que se desea mostrar</p>
				<p>o</p>
				<p>String, separados por coma, con el nombre de las columnas que se desea mostrar.</p>
				<p>En caso de no especificar, se mostrará todos los campos del servicio.</p>
			</td>
		</tr>
		<tr>
			<td>
				<code>formatDate (opcional)</code>
			</td>
			<td>
				<p>Boolean</p>
			</td>
			<td>
				<p>Si se especifica, los campos de fecha se formatean a dd/mm/yyyy.</p>
			</td>
		</tr>
		<tr>
			<td>
				<code>offset (opcional)</code>
			</td>
			<td>
				<p>Numeric</p>
			</td>
			<td>
				<p>Especifica desde qué número de row se comenzará a mostrar los resultados. Uso funcional para paginación, etc.</p>
			</td>
		</tr>
		<tr>
			<td>
				<code>limit (opcional)</code>
			</td>
			<td>
				<p>Numeric</p>
			</td>
			<td>
				<p>Especifica qué límite en cantidad de resultados se debe mostrar. Uso funcional para paginación, etc.</p>
			</td>
		</tr>
		<tr>
			<td>
				<code>counter (opcional)</code>
			</td>
			<td>
				<p>Boolean</p>
			</td>
			<td>
				<p>Si se especifica, en los resultados se agrega el parámetro de **total** con la cantidad total de resultados existentes. Uso funcional para paginación, etc.</p>
			</td>
		</tr>
		<tr>
			<td>
				<code>order (opcional)</code>
			</td>
			<td>
				<p>String</p>
			</td>
			<td>
				<p>Nombre del campo (field) que se desea ordenar los resultados.</p>
			</td>
		</tr>
		<tr>
			<td>
				<code>orderdir (opcional)</code>
			</td>
			<td>
				<p>String</p>
			</td>
			<td>
				<p>Dirección del order del campo (field) entregado. Obedece a 'asc' o 'desc'.</p>
			</td>
		</tr>
	</tbody>
</table>

### RESPONSE 200

#### application/json
```javascript
{
  "status": 200,
  "total": 1000,
  "results": [
    {
      "id": xx,
      "planningId": xx,
      "status": xx,
      "date": "xxxx-xx-xx",
      "responsableId": xx,
      "containerAmount": false,
      "containerMeasureId": false,
      "amount": false,
      "amountMeasureId": false,
      "validateId": xx,
      "wasteId": xxx,
      "wasteName": "xxx",
      "ownerId": xx,
      "ownerName": "xxxx",
      "validateName": "xxxx"
    }
  ]
}
```

## GET

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/minimiza/waste-removal/id/:id/

### PARÁMETROS DE SOLICITUD
<table>
	<tbody>
		<tr>
			<td>
				<a href="#fields">fields (opcional)</a>
			</td>
			<td>
				<p>Array</p>
				<p>o</p>
				<p>String</p>
			</td>
			<td>
				<p>Array con nombre de las columnas que se desea mostrar</p>
				<p>o</p>
				<p>String, separados por coma, con el nombre de las columnas que se desea mostrar.</p>
				<p>En caso de no especificar, se mostrará todos los campos del servicio.</p>
			</td>
		</tr>
		<tr>
			<td>
				<code>formatDate (opcional)</code>
			</td>
			<td>
				<p>Boolean</p>
			</td>
			<td>
				<p>Si se especifica, los campos de fecha se formatean a dd/mm/yyyy.</p>
			</td>
		</tr>
		<tr>
			<td>
				<code>order (opcional)</code>
			</td>
			<td>
				<p>String</p>
			</td>
			<td>
				<p>Nombre del campo (field) que se desea ordenar los resultados.</p>
			</td>
		</tr>
		<tr>
			<td>
				<code>orderdir (opcional)</code>
			</td>
			<td>
				<p>String</p>
			</td>
			<td>
				<p>Dirección del order del campo (field) entregado. Obedece a 'asc' o 'desc'.</p>
			</td>
		</tr>
	</tbody>
</table>

### RESPONSE 200

#### application/json
```javascript
{
  "status": 200,
  "results": {
    "id": xx,
    "planningId": xx,
    "status": x,
    "date": "xxxx-xx-xx",
    "responsableId": x,
    "containerAmount": false,
    "containerMeasureId": false,
    "amount": false,
    "amountMeasureId": false,
    "validateId": x,
    "wasteId": xxx,
    "wasteName": "xxx",
    "ownerId": x,
    "ownerName": "xxxx",
    "validateName": "xxxx"
  }
}
```

## POST

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/minimiza/waste-removal/

### PARÁMETROS DE SOLICITUD
<table>
	<tbody>
		<tr>
			<td>
				<code>data</code>
			</td>
			<td>
				<p>String</p>
			</td>
			<td>
				<p>Campo que contiene un json encode o serialize con los <a href="#fields">fields</a> que se desean guardar en el sistema. Si el guardado fue satisfactorio, el sistema retorna un status code 201 Created y el id del nuevo retiro de residuo.</p>
<p>Existen campos obligatorios para realizar la petición:<ul><li>planningId (Id del retiro)</li><li>date (Fecha del retiro)</li><li>responsableId (Id de la entidad persona que realiza el retiro)</li><li>wasteId (Id del residuo)</li><li>containerMeasureId (Id unidad eliminación del contenedor)</li><li>amountMeasureId (Id unidad de medida de la cantidad a retirar de residuo)</li><li>containerAmount (cantidad de contenedores)</li><li></li>amount (cantidad de residuos a retirar)</ul></p><p>* El detalle y tipo de dato se puede revisar en la sección <a href="#fields">fields</a></p>
			</td>
		</tr>
	</tbody>
</table>

### RESPONSE 201

#### application/json
```javascript
{
  "status": 201,
  "id": "3708"
}
```

## PUT

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/minimiza/waste-removal/id/:id/

### PARÁMETROS DE SOLICITUD
<table>
	<tbody>
		<tr>
			<td>
				<code>id</code>
			</td>
			<td>
				<p>Number</p>
			</td>
			<td>
				<p>Id del ingreso de retiro que se desea rectificar.</p>
			</td>
		</tr>
		<tr>
			<td>
				<code>data</code>
			</td>
			<td>
				<p>String</p>
			</td>
			<td>
				<p>Campo que contiene un json encode o serialize con los <a href="#fields">fields</a> que se desean modificar en el sistema. Si el guardado fue satisfactorio, el sistema retorna un status code 204 No Content.</p>
			</td>
		</tr>
	</tbody>
</table>

## RESPONSES

El servicio **MINIMIZA - WASTE REMOVAL** utiliza responses comunes para devolver ciertos casos de uso.

### RESPONSE 201
Se creó el contenido en el sistema satisfactoriamente.

### RESPONSE 204
Se actualizó el contenido en el sistema satisfactoriamente.

### RESPONSE 400
No se puede realizar la consulta debido a que él o los parámetros entregados no coinciden con el establecido en el servicio.

#### application/json
```javascript
{
  "status": 400,
  "developerMessage": "Faltan parámetros necesarios para ejecutar la acción solicitada.",
  "userMessage": "Faltan parámetros necesarios para ejecutar la acción solicitada.",
  "errorCode": 5
}
```

### RESPONSE 401
El API Key no tiene los privilegios suficientes para realizar la acción. Puede devolver alguno de los 4 errorCode mostrados.

#### application/json
```javascript
{
  "status": 401,
  "developerMessage": "La key proporcionada no tiene privilegios para realizar la acción solicitada.",
  "userMessage": "La key proporcionada no tiene privilegios para realizar la acción solicitada.",
  "errorCode": [1,2,3,4]
}
```

## FILTROS

Los filtros le permiten al desarrollador discriminar entre las diferentes respuestas que pueda otorgar el servicio. Por ejemplo si se desea mostrar sólo los centros de generación activos y que sus dueños sean las empresas con ID 1 y 2 sería:<br/>

```http
GET /minimiza/waste-removal/?status=1&&ownerId[in]=1,2
```

Si se quisiera realizar una paginación de los datos, se debería entregar un <code>offset, limit y counter</code> como parámetros de solicitud:<br/>

```http
GET /minimiza/waste-removal/?offset=0&limit=10&counter=true
```

Si se quisiera filtrar por una columna que tenga, por ejemplo, valores y que además permita NULL, se puede utilizar <code>or</code> en los parámetros de la solicitud:<br/>

```http
GET /minimiza/waste-removal/?ownerBuildingCode[lt]=100&&ownerBuildingCode[or][isnull]
```

### OPERADORES DE FILTROS 
Operadores de filtros actualmente soportados por la API.

<table>
	<thead>
		<tr>
			<th>Operador</th>
			<th>Descripción</th>
			<th>Ejemplo</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>gt</td>
			<td>Mayor a</td>
			<td>?status[gt]=10</td>
		</tr>
		<tr>
			<td>gte</td>
			<td>Mayor o igual a</td>
			<td>?status[gte]=10</td>
		</tr>
		<tr>
			<td>lt</td>
			<td>Menor a</td>
			<td>?status[lt]=10</td>
		</tr>
		<tr>
			<td>lte</td>
			<td>Menor o igual a</td>
			<td>?status[lte]=10</td>
		</tr>
		<tr>
			<td>eq</td>
			<td>Igual a</td>
			<td>?status[eq]=10</td>
		</tr>
		<tr>
			<td>neq</td>
			<td>No igual a</td>
			<td>?status[neq]=10</td>
		</tr>
		<tr>
			<td>like</td>
			<td>Igual, como</td>
			<td>?ownerName[like]=Empresa</td>
		</tr>
		<tr>
			<td>likel</td>
			<td>Igual, como</td>
			<td>?ownerName[likel]=Empresa</td>
		</tr>
		<tr>
			<td>liker</td>
			<td>Igual, como</td>
			<td>?ownerName[liker]=Empresa</td>
		</tr>
		<tr>
			<td>notlike</td>
			<td>No igual, como</td>
			<td>?ownerName[notlike]=Empresa</td>
		</tr>
		<tr>
			<td>notlikel</td>
			<td>No igual, como</td>
			<td>?ownerName[notlikel]=Empresa</td>
		</tr>
		<tr>
			<td>notliker</td>
			<td>No igual, como</td>
			<td>?ownerName[notliker]=Empresa</td>
		</tr>
		<tr>
			<td>in</td>
			<td>En el grupo de</td>
			<td>?ownerId[in]=1,2,3,4</td>
		</tr>
		<tr>
			<td>notin</td>
			<td>No en el grupo de</td>
			<td>?ownerId[notin]=1,2,3,4</td>
		</tr>
		<tr>
			<td>isnull</td>
			<td>Es nula la respuesta</td>
			<td>?ownerId[isnull]</td>
		</tr>
		<tr>
			<td>notnull</td>
			<td>Es nula la respuesta</td>
			<td>?ownerId[isnull]</td>
		</tr>
		<tr>
			<td>or</td>
			<td>Permite agregar un OR al filtro de columna entregado</td>
			<td>?ownerId[or][isnull]</td>
		</tr>
	</tbody>
</table>

## FIELDS
Le permite al desarrollador especificar qué campos retornar y así evitar un resultado extremadamente largo o un tiempo de respuesta fuera de lo esperado. Los campos soportados actualmente por el servicio de Minimiza - Waste Removal son:

<table>
	<tbody>
		<tr>
			<td>
				<code>id</code>
			</td>
			<td>Integer</td>
			<td>Id del retiro de residuo.</td>
		</tr>
		<tr>
			<td>
				<code>planningId</code>
			</td>
			<td>Integer</td>
			<td>Id de la planificación de retiro.</td>
		</tr>
		<tr>
			<td>
				<code>status</code>
			</td>
			<td>Integer</td>
			<td>Estado del retiro de residuo.</td>
		</tr>
		<tr>
			<td>
				<code>date</code>
			</td>
			<td>Date</td>
			<td>Fecha en que se debió haber realizado el retiro.</td>
		</tr>
		<tr>
			<td>
				<code>responsableId</code>
			</td>
			<td>Integer</td>
			<td>Identifica la entidad responsable del retiro de residuo.</td>
		</tr>
		<tr>
			<td>
				<code>containerAmount</code>
			</td>
			<td>Integer</td>
			<td>Cantidad de contenedores que se ocuparon en este retiro de residuo.</td>
		</tr>
		<tr>
			<td>
				<code>containerMeasureId</code>
			</td>
			<td>Integer</td>
			<td>Identificador de la unidad / nombre del contenedor.</td>
		</tr>
		<tr>
			<td>
				<code>amount</code>
			</td>
			<td>Float</td>
			<td>Cantidad de residuos que se retiró.</td>
		</tr>
		<tr>
			<td>
				<code>amountMeasureId</code>
			</td>
			<td>Integer</td>
			<td>Identificador de la unidad de medida a utilizar.</td>
		</tr>
		<tr>
			<td>
				<code>wasteId</code>
			</td>
			<td>Integer</td>
			<td>Identificador del residuo.</td>
		</tr>
		<tr>
			<td>
				<code>wasteName</code>
			</td>
			<td>String</td>
			<td>Nombre del residuo.</td>
		</tr>
		<tr>
			<td>
				<code>ownerId</code>
			</td>
			<td>Integer</td>
			<td>Identificador del dueño del retiro de residuos.</td>
		</tr>
		<tr>
			<td>
				<code>ownerName</code>
			</td>
			<td>String</td>
			<td>Nombre del dueño del planificación de retiro</td>
		</tr>
	</tbody>
</table>

## EJEMPLOS

### JavaScript Jquery AJAX
```javascript
var settings = {
  "async": true,
  "crossDomain": true,
  "url": "https://apiv1.ecosistemavalora.com/minimiza/waste-removal/?k=api_key&t=token_key&counter=true&offset=0&limit=5&order=name&orderdir=asc&ownerId=1",
  "method": "GET",
  "headers": {
    "cache-control": "no-cache",
  }
}

$.ajax(settings).done(function (response) {
  console.log(response);
});
```

### PHP HttpRequest
```php
<?php

$request = new HttpRequest();
$request->setUrl('https://apiv1.ecosistemavalora.com/minimiza/waste-removal/');
$request->setMethod(HTTP_METH_GET);

$request->setQueryData(array(
  'k' => 'api_key',
  't' => 'token_key',
  'counter' => 'true',
  'offset' => '0',
  'limit' => '5',
  'order' => 'name',
  'orderdir' => 'asc',
  'ownerId' => '1'
));

$request->setHeaders(array(
  'cache-control' => 'no-cache'
));

try {
  $response = $request->send();

  echo $response->getBody();
} catch (HttpException $ex) {
  echo $ex;
}
```
