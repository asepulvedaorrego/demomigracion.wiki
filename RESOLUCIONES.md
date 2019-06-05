El servicio de **RESOLUCIONES** entrega una lista de las resoluciones existentes en el sistema. Muestra resultados de acuerdo a lo requerido por el usuario, tanto en columnas y filtros.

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
				Lista todas las resoluciones que existan actualmente en el sistema.
			</td>
		</tr>
		<tr>
			<td>
				<code><a href="#get">GET</a></code>
			</td>
			<td>
				Obtiene los datos de una resolución especificada por su id.
			</td>
		</tr>
	</tbody>
</table>

## INDEX

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/resolucion/index/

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
				<code>clients (opcional)</code>
			</td>
			<td>
				<p>Array</p>
				<p>o</p>
				<p>String</p>
			</td>
			<td>
				<p>Array con id de los clientes asociados a una resolución</p>
				<p>o</p>
				<p>String, separados por coma, con id de los clientes asociados a una resolución.</p>
			</td>
		</tr>
		<tr>
			<td>
				<code>ambit (opcional)</code>
			</td>
			<td>
				<p>Array</p>
				<p>o</p>
				<p>String</p>
			</td>
			<td>
				<p>Array con id de los ámbitos de un cliente asociados a una resolución</p>
				<p>o</p>
				<p>String, separados por coma, con id de los ámbitos de un cliente asociados a una resolución.</p>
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
      "id": 2,
      "ownerId": 1,
      "ownerName": "XXXX",
      "legalBodyId": 3,
      "legalBodyName": "XXXX XX XXXX",
      "number": 10,
      "isValidUntil": 3,
      "description": "<p>XXXXXXX XX XXXXXXX</p>",
      "isRenewable": 0,
      "status": 0,
      "diffDate": 219,
      "publicationDate": "2013-01-11",
      "outOfDate": "2016-01-10"
    },
    {
      "id": 3,
      "ownerId": 1,
      "ownerName": "XXXX",
      "legalBodyId": 3,
      "legalBodyName": "XXXX XX XXXX",
      "number": 25,
      "isValidUntil": 3,
      "description": "<p>XXXXXXX XX XXXXXXX</p>",
      "isRenewable": 0,
      "status": 1,
      "diffDate": 236,
      "publicationDate": "2014-04-10",
      "outOfDate": "2017-04-09"
    }
  ]
}
```

## GET

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/resolucion/index/id/:id/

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
				<code>clients (opcional)</code>
			</td>
			<td>
				<p>Array</p>
				<p>o</p>
				<p>String</p>
			</td>
			<td>
				<p>Array con id de los clientes asociados a una resolución</p>
				<p>o</p>
				<p>String, separados por coma, con id de los clientes asociados a una resolución.</p>
			</td>
		</tr>
		<tr>
			<td>
				<code>ambit (opcional)</code>
			</td>
			<td>
				<p>Array</p>
				<p>o</p>
				<p>String</p>
			</td>
			<td>
				<p>Array con id de los ámbitos de un cliente asociados a una resolución</p>
				<p>o</p>
				<p>String, separados por coma, con id de los ámbitos de un cliente asociados a una resolución.</p>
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
				<code>defaultDocument (opcional)</code>
			</td>
			<td>
				<p>Boolean</p>
			</td>
			<td>
				<p>Si se especifica, en el array documents de la respuesta json, sólo mostrará el documento predeterminado de la resolución.</p>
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
    "id": 2,
    "ownerId": 1,
    "ownerName": "XXXX",
    "legalBodyId": 3,
    "legalBodyName": "XXXX XX XXXX",
    "number": 10,
    "isValidUntil": 3,
    "description": "<p>XXXXXXX XX XXXXXXX</p>",
    "isRenewable": 0,
    "status": 0,
    "diffDate": 219,
    "publicationDate": "2013-01-11",
    "outOfDate": "2016-01-10",
    "clients": [
      {
        "id": 187,
        "name": "XXXX XX XXXXX"
      }
    ],
    "documents": [
      {
        "id": 319,
        "isDefault": 1,
        "name": "XXXXX_XXX_XXX.PDF",
        "url": "https://xxxx/xxxxxxxx.pdf",
        "docType": "application/pdf",
        "size": 2473300,
        "uploadedDate": "02/05/2016",
        "uploaderId": 2
      }
    ]
  }
}
```

## RESPONSES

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

### RESPONSE 409
No se puede realizar la consulta debido a que el o los parámetros entregados no coinciden con el establecido en el servicio.

#### application/json
```javascript
{
  "status": 409,
  "developerMessage": "Faltan parámetros necesarios para ejecutar la acción solicitada.",
  "userMessage": "Faltan parámetros necesarios para ejecutar la acción solicitada.",
  "errorCode": 5
}
```

## FILTROS

Los filtros le permiten al desarrollador discriminar entre las diferentes respuestas que pueda otorgar el servicio. Por ejemplo si se desea mostrar sólo las resoluciones al día, con diferencia en días superior a 10 y menores o iguales a 335 sería:<br/>

```http
GET /resolucion/index/?diffDate[gt]=10&diffDate[lte]=335&status=1
```

Si se quisiera realizar una paginación de los datos, se debería entregar un <code>offset, limit y counter</code> como parámetros de solicitud:<br/>

```http
GET /resolucion/index/?offset=0&limit=10&counter=true
```

Si se utiliza el parámetro <a href="#fields">fields</a>, es necesario incluir al interior el filtro que se desea utilizar, es decir, si se quiere filtrar por diffDate y se ocupa también el parámetro <a href="#fields">fields</a>, se debe incluir diffDate a este último:<br/>

```http
GET /resolucion/index/?diffDate[gt]=10&fields=id,ownerId,diffDate
```

### OPERADORES DE FILTROS 
Operadores de filtros actualmente sorportados por la API.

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
			<td>?diffDate[gt]=10</td>
		</tr>
		<tr>
			<td>gte</td>
			<td>Mayor o igual a</td>
			<td>?diffDate[gte]=10</td>
		</tr>
		<tr>
			<td>lt</td>
			<td>Menor a</td>
			<td>?diffDate[lt]=10</td>
		</tr>
		<tr>
			<td>lte</td>
			<td>Menor o igual a</td>
			<td>?diffDate[lte]=10</td>
		</tr>
		<tr>
			<td>eq</td>
			<td>Igual a</td>
			<td>?diffDate[eq]=10</td>
		</tr>
		<tr>
			<td>neq</td>
			<td>No igual a</td>
			<td>?diffDate[neq]=10</td>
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
	</tbody>
</table>

## FIELDS
Le permite al desarrollador especificar qué campos retornar y así evitar un resultado extremadamente largo o un tiempo de respuesta fuera de lo esperado. Los campos soportados actualmente por el servicio de resoluciones son:

<table>
	<tbody>
		<tr>
			<td>
				<code>id</code>
			</td>
			<td>Integer</td>
			<td>Id de la resolución</td>
		</tr>
		<tr>
			<td>
				<code>ownerId</code>
			</td>
			<td>Integer</td>
			<td>Id del dueño, perteneciente, de la resolución</td>
		</tr>
		<tr>
			<td>
				<code>ownerName</code>
			</td>
			<td>String</td>
			<td>Nombre del dueño, perteneciente, de la resolución</td>
		</tr>
		<tr>
			<td>
				<code>legalBodyId</code>
			</td>
			<td>Integer</td>
			<td>Id del ministerio de la resolución</td>
		</tr>
		<tr>
			<td>
				<code>legalBodyName</code>
			</td>
			<td>String</td>
			<td>Nombre del ministerio de la resolución</td>
		</tr>
		<tr>
			<td>
				<code>number</code>
			</td>
			<td>Integer</td>
			<td>Número de la resolución</td>
		</tr>
		<tr>
			<td>
				<code>isValidUntil</code>
			</td>
			<td>Integer</td>
			<td>Vigencia de la resolución dada en años</td>
		</tr>
		<tr>
			<td>
				<code>description</code>
			</td>
			<td>Text</td>
			<td>Descripción de la resolución</td>
		</tr>
		<tr>
			<td>
				<code>isRenewable</code>
			</td>
			<td>Boolean</td>
			<td>Indica si la resolución es renovable</td>
		</tr>
		<tr>
			<td>
				<code>status</code>
			</td>
			<td>Integer</td>
			<td>
				Indica el estado de la resolución.<br/>
				2 para por vencer<br/>
				1 para al día<br/>
				0 para vencida
			</td>
		</tr>
		<tr>
			<td>
				<code>statusColor</code>
			</td>
			<td>String</td>
			<td>
				Devuelve el color a utilizar en bootstrap.
			</td>
		</tr>
		<tr>
			<td>
				<code>statusName</code>
			</td>
			<td>String</td>
			<td>
				Devuelve el nombre del estado. Puede ser Vencido, Al día, Por vencer.
			</td>
		</tr>
		<tr>
			<td>
				<code>diffDate</code>
			</td>
			<td>Integer</td>
			<td>
				Indica la diferencia, en días, de la fecha de publicación más los años de vigencia.
				Aplica sólo a las resoluciones NO renovables.<br/>
				Si el status de la resolución es 2, el valor es X días al días.<br/>
				Si el status de la resolución es 1, el valor es X días al días.<br/>
				Si el status de la resolución es 0, el valor es X días vencida.
			</td>
		</tr>
		<tr>
			<td>
				<code>publicationDate</code>
			</td>
			<td>Date</td>
			<td>Muestra la fecha de publicación de la resolución</td>
		</tr>
		<tr>
			<td>
				<code>outOfDate</code>
			</td>
			<td>Date</td>
			<td>Muestra la fecha de vencimiento de la resolución</td>
		</tr>
		<tr>
			<td>
				<code>clients (sólo en solicitud GET)</code>
			</td>
			<td>Objects Array</td>
			<td>Muestra la relación de clientes de esta resolución</td>
		</tr>
		<tr>
			<td>
				<code>documents (sólo en solicitud GET)</code>
			</td>
			<td>Objects Array</td>
			<td>Muestra la relación de documentos de esta resolución</td>
		</tr>
	</tbody>
</table>

## EJEMPLOS

### JavaScript Jquery AJAX
```javascript
var settings = {
  "async": true,
  "crossDomain": true,
  "url": "https://apiv1.ecosistemavalora.com/resolucion/index/?k=api_key&offset=0&limit=2&counter=true&formatDate=true&fields=id%2CownerId%2CownerName%2CpublicationDate%2CdiffDate%2Cstatus&diffDate%5Bgt%5D=10&status=1",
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
$request->setUrl('https://apiv1.ecosistemavalora.com/resolucion/index/');
$request->setMethod(HTTP_METH_GET);

$request->setQueryData(array(
  'k' => 'api_key',
  'offset' => '0',
  'limit' => '2',
  'counter' => 'true',
  'formatDate' => 'true',
  'fields' => 'id,ownerId,ownerName,publicationDate,diffDate,status',
  'diffDate[gt]' => '10',
  'status' => '1'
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