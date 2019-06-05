El servicio de **MINIMIZA - BUILDINGS** entrega una lista de los centros de generación existentes en el sistema. Muestra resultados de acuerdo a lo requerido por el usuario, tanto en columnas y filtros.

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
				Lista todos centros de generación que existen actualmente en el sistema.
			</td>
		</tr>
		<tr>
			<td>
				<code><a href="#get">GET</a></code>
			</td>
			<td>
				Obtiene los datos de un centro de generación especificado por su id.
			</td>
		</tr>
	</tbody>
</table>

## INDEX

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/minimiza/buildings/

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
      "name": "xxxx",
      "ownerId": xx,
      "ownerName": "xxxx",
      "ownerBuildingCode": false,
      "gpsLatitude": false,
      "gpsLongitude": false,
      "status": xx,
      "statusName": "xxxx",
      "wastes": [
        {
          "wasteId": xx,
          "wasteName": "xxxx",
          "wasteTypeId": xx
        },
        {
          "wasteId": xx,
          "wasteName": "xxxx",
          "wasteTypeId": xx
        }
      ]
    },
    {
      "id": xx,
      "name": "xxxx",
      "ownerId": xx,
      "ownerName": "xxxx",
      "ownerBuildingCode": false,
      "gpsLatitude": false,
      "gpsLongitude": false,
      "status": xx,
      "statusName": "xxxx",
      "wastes": [
        {
          "wasteId": xx,
          "wasteName": "xxxx",
          "wasteTypeId": xx
        },
        {
          "wasteId": xx,
          "wasteName": "xxxx",
          "wasteTypeId": xx
        }
      ]
    }
  ]
}
```

## GET

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/minimiza/buildings/id/:id/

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
    "name": "xxxx",
    "ownerId": xx,
    "ownerName": "xxxx",
    "ownerBuildingCode": false,
    "gpsLatitude": false,
    "gpsLongitude": false,
    "status": xx,
    "statusName": "xxxx",
    "wastes": [
      {
        "wasteId": xx,
        "wasteName": "xxxx",
        "wasteTypeId": xx
      },
      {
        "wasteId": xx,
        "wasteName": "xxxx",
        "wasteTypeId": xx
      }
    ]
  }
}
```

## RESPONSES

El servicio **MINIMIZA - BUILDINGS** utiliza responses comunes para devolver ciertos casos de uso.

### RESPONSE 400
No se puede realizar la consulta debido a que el o los parámetros entregados no coinciden con el establecido en el servicio.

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
GET /minimiza/buildings/?status=1&&ownerId[in]=1,2
```

Si se quisiera realizar una paginación de los datos, se debería entregar un <code>offset, limit y counter</code> como parámetros de solicitud:<br/>

```http
GET /minimiza/buildings/?offset=0&limit=10&counter=true
```

Si se quisiera filtrar por una columna que tenga, por ejemplo, valores y que además permita NULL, se puede utilizar <code>or</code> en los parámetros de la solicitud:<br/>

```http
GET /minimiza/buildings/?ownerBuildingCode[lt]=100&&ownerBuildingCode[or][isnull]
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
Le permite al desarrollador especificar qué campos retornar y así evitar un resultado extremadamente largo o un tiempo de respuesta fuera de lo esperado. Los campos soportados actualmente por el servicio de minimiza - buildings son:

<table>
	<tbody>
		<tr>
			<td>
				<code>id</code>
			</td>
			<td>Integer</td>
			<td>Id del centro de generación</td>
		</tr>
		<tr>
			<td>
				<code>name</code>
			</td>
			<td>String</td>
			<td>Nombre del centro de generación</td>
		</tr>
		<tr>
			<td>
				<code>ownerId</code>
			</td>
			<td>Integer</td>
			<td>Id del dueño del centro de generación</td>
		</tr>
		<tr>
			<td>
				<code>ownerName</code>
			</td>
			<td>String</td>
			<td>Nombre del dueño del centro de generación</td>
		</tr>
		<tr>
			<td>
				<code>ownerBuildingCode</code>
			</td>
			<td>String / Boolean</td>
			<td>Código interno que maneja el dueño del centro de generación. Retorna false en caso de no disponer</td>
		</tr>
		<tr>
			<td>
				<code>gpsLatitude</code>
			</td>
			<td>Float</td>
			<td>Coordenada de latitud de la ubicación del centro</td>
		</tr>
		<tr>
			<td>
				<code>gpsLatitude</code>
			</td>
			<td>Float</td>
			<td>Coordenada de longitud de la ubicación del centro</td>
		</tr>
		<tr>
			<td>
				<code>status</code>
			</td>
			<td>Integer</td>
			<td>
				Indica el estado del centro de generación<br/>
				1 para activo<br/>
				2 para inactivo<br/>
			</td>
		</tr>
		<tr>
			<td>
				<code>statusName</code>
			</td>
			<td>String</td>
			<td>
				Devuelve el nombre del estado. Puede ser Activo o Inactivo.
			</td>
		</tr>
		<tr>
			<td>
				<code>wastes</code>
			</td>
			<td>
				<p>Array</p>
			</td>
			<td>
				<p>Incluye la relación de residuos con el centro de generación. Se debe incluir los campos id y ownerId para completar la relación. Devuelve un array con los siguientes parámetros:</p>

<table><tbody>
		<tr>
			<td>
				<code>wasteId</code>
			</td>
			<td>Integer</td>
			<td>Id del residuo</td>
		</tr>
		<tr>
			<td>
				<code>wasteName</code>
			</td>
			<td>String</td>
			<td>Nombre del residuo</td>
		</tr>
		<tr>
			<td>
				<code>wasteTypeId</code>
			</td>
			<td>Integer</td>
			<td>Identifica el tipo de residuo categorizado en la empresa.</td>
		</tr>
</tbody></table>
			</td>
		</tr>
	</tbody>
</table>

## EJEMPLOS

### JavaScript Jquery AJAX
```javascript
var settings = {
  "async": true,
  "crossDomain": true,
  "url": "https://apiv1.ecosistemavalora.com/minimiza/buildings/?k=api_key&t=token_key&counter=true&offset=0&limit=5&order=name&orderdir=asc&ownerId=1&status=1&fields=id%2Cname%2Cstatus",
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
$request->setUrl('https://apiv1.ecosistemavalora.com/minimiza/buildings/');
$request->setMethod(HTTP_METH_GET);

$request->setQueryData(array(
  'k' => 'api_key',
  't' => 'token_key',
  'counter' => 'true',
  'offset' => '0',
  'limit' => '5',
  'order' => 'name',
  'orderdir' => 'asc',
  'ownerId' => '1',
  'status' => '1',
  'fields' => 'id,name,status'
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
