El servicio de **APRUEBA- CLASSROOM VIDEOS** entrega una lista de los videos existentes en un curso encapsulado (versión) para un cliente. Muestra resultados de acuerdo a lo requerido por el usuario, tanto en columnas y filtros.

Para consumir los datos de este servicio, es obligatorio enviar por parámetros el <a href="https://github.com/VIDALYCONTRERASLIMITADA/API/wiki" rel="nofollow" target="_blank">API Key</a> y <a href="https://github.com/VIDALYCONTRERASLIMITADA/API/wiki/LOGIN" rel="nofollow" target="_blank">Token</a> respectivamente. Revise la sección de ejemplos para obtener más información de cómo realizar la consulta.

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
				Lista todos los residuos que existen actualmente en el sistema.
			</td>
		</tr>
		<tr>
			<td>
				<code><a href="#get">GET</a></code>
			</td>
			<td>
				Obtiene los datos de un residuos especificado por su id.
			</td>
		</tr>
	</tbody>
</table>

## INDEX

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/aprueba/classroom-videos/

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
				<p>Si se especifica, los campos de fecha si existieran, se formatean a dd/mm/yyyy.</p>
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
    "total": 1,
    "results": [
        {
            "id": xx,
            "classId": xx,
            "moduleId": x,
            "moduleName": "Lorem Ipsum",
            "videoOrder": x,
            "videoId": xxx,
            "videoCode": "Lorem Ipsum",
            "videoName": "Lorem Ipsum",
            "videoUrl": "https://lorem-ipsum.com/videoid",
            "videoVimeoId": xxxx,
            "videoAudioUrl": "https://lorem-ipsum.com/videoid.mp3",
            "videoPptUrl": "https://lorem-ipsum.com/videoid/embed",
            "videoThumbnail": "https://lorem-ipsum.com/videoid.jpg",
            "videoCreatedOn": "2014-02-11 17:05:00",
            "videoActivatedOn": "2014-10-29 11:36:57",
            "videoUpdatedOn": "2017-10-18 12:30:45",
            "videoStatusId":x
        }
    ]
}
```

## GET

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/aprueba/classroom-videos/id/:id/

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
				<p>Si se especifica, los campos de fecha si existieran, se formatean a dd/mm/yyyy.</p>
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
    "results": [
        {
            "id": xx,
            "classId": xx,
            "moduleId": x,
            "moduleName": "Lorem Ipsum",
            "videoOrder": x,
            "videoId": xx,
            "videoCode": "Lorem Ipsum",
            "videoName": "Lorem Ipsum",
            "videoUrl": "https://lorem-ipsum.com/videoid",
            "videoVimeoId": xxxx,
            "videoAudioUrl": "https://lorem-ipsum.com/videoid.mp3",
            "videoPptUrl": "https://lorem-ipsum.com/videoid/embed",
            "videoThumbnail": "https://lorem-ipsum.com/videoid.jpg",
            "videoCreatedOn": "2016-02-22 14:33:07",
            "videoActivatedOn": "2016-02-22 14:34:41",
            "videoUpdatedOn": "2017-10-18 12:30:45",
            "videoStatusId": 1
        }
    ]
}
```

## RESPONSES

El servicio utiliza responses comunes para devolver ciertos casos de uso.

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

Los filtros le permiten al desarrollador discriminar entre las diferentes respuestas que pueda otorgar el servicio. Por ejemplo si se desea mostrar sólo los residuos donde sus dueños sean las empresas con ID 1 y 2 sería:<br/>

```http
GET /aprueba/classroom-videos/?companyId[in]=1,2
```

Si se quisiera realizar una paginación de los datos, se debería entregar un <code>offset, limit y counter</code> como parámetros de solicitud:<br/>

```http
GET /aprueba/classroom-videos/?offset=0&limit=10&counter=true
```

Si se quisiera filtrar por una columna que tenga, por ejemplo, valores y que además permita NULL, se puede utilizar <code>or</code> en los parámetros de la solicitud:<br/>

```http
GET /aprueba/classroom-videos/?nu[lt]=100&&nu[or][isnull]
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
Le permite al desarrollador especificar qué campos retornar y así evitar un resultado extremadamente largo o un tiempo de respuesta fuera de lo esperado. Los campos soportados actualmente por el servicio son:

<table>
	<tbody>
		<tr>
			<td>
				<code>id</code>
			</td>
			<td>Integer</td>
			<td>Id de la versión del curso</td>
		</tr>
		<tr>
			<td>
				<code>classId</code>
			</td>
			<td>Integer</td>
			<td>Id del repositorio curso</td>
		</tr>
		<tr>
			<td>
				<code>moduleId</code>
			</td>
			<td>Integer</td>
			<td>Id del módulo al que pertenece el vídeo</td>
		</tr>
		<tr>
			<td>
				<code>moduleName</code>
			</td>
			<td>String</td>
			<td>Nombre del módulo al que pertenece el vídeo</td>
		</tr>
		<tr>
			<td>
				<code>videoOrder</code>
			</td>
			<td>Integer</td>
			<td>Orden de muestra del vídeo por módulo</td>
		</tr>
		<tr>
			<td>
				<code>videoId</code>
			</td>
			<td>Integer</td>
			<td>Id interno del vídeo</td>
		</tr>
		<tr>
			<td>
				<code>videoCode</code>
			</td>
			<td>String</td>
			<td>Código interno del vídeo dado por equipo Charlas</td>
		</tr>
		<tr>
			<td>
				<code>videoName</code>
			</td>
			<td>String</td>
			<td>Nombre del vídeo dado por equipo Charlas</td>
		</tr>
		<tr>
			<td>
				<code>videoUrl</code>
			</td>
			<td>String</td>
			<td>Url del vídeo hacia Vimeo</td>
		</tr>
		<tr>
			<td>
				<code>videoVimeoId</code>
			</td>
			<td>Integer</td>
			<td>Id único del vídeo en Vimeo</td>
		</tr>
		<tr>
			<td>
				<code>videoAudioUrl</code>
			</td>
			<td>String</td>
			<td>Url de la audioreflexión</td>
		</tr>
		<tr>
			<td>
				<code>videoPptUrl</code>
			</td>
			<td>String</td>
			<td>Url de la presentación alternativa en ppt</td>
		</tr>
		<tr>
			<td>
				<code>videoThumbnail</code>
			</td>
			<td>String</td>
			<td>Url de la miniatura del vídeo. Es una imagen JPG.</td>
		</tr>
		<tr>
			<td>
				<code>videoCreatedOn</code>
			</td>
			<td>String</td>
			<td>Fecha de creación del vídeo</td>
		</tr>
		<tr>
			<td>
				<code>videoActivatedOn</code>
			</td>
			<td>String</td>
			<td>Fecha de activación del vídeo</td>
		</tr>
		<tr>
			<td>
				<code>videoUpdatedOn</code>
			</td>
			<td>String</td>
			<td>Fecha de la actualización del vídeo</td>
		</tr>
		<tr>
			<td>
				<code>videoStatusId</code>
			</td>
			<td>Integer</td>
			<td>Estado del vídeo. 1 activo, 0 inactivo</td>
		</tr>
	</tbody>
</table>

## EJEMPLOS

### JavaScript Jquery AJAX
```javascript
var settings = {
  "async": true,
  "crossDomain": true,
  "url": "https://apiv1.ecosistemavalora.com/aprueba/classroom-videos/?k=api_key&t=token_key&u=user_id&counter=true&offset=0&limit=5&order=name&orderdir=asc&fields=id%2Cname",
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
$request->setUrl('https://apiv1.ecosistemavalora.com/aprueba/classroom/');
$request->setMethod(HTTP_METH_GET);

$request->setQueryData(array(
  'k' => 'api_key',
  't' => 'token_key',
  'u' => 'user_id',
  'counter' => 'true',
  'offset' => '0',
  'limit' => '5',
  'order' => 'name',
  'orderdir' => 'asc',
  'ownerId' => '1',
  'fields' => 'id,name'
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