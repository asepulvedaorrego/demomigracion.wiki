El servicio de **MINIMIZA - WASTE** entrega una lista de los residuos existentes en el sistema. Muestra resultados de acuerdo a lo requerido por el usuario, tanto en columnas y filtros.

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
https://apiv1.ecosistemavalora.com/minimiza/waste/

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
            "name": "xxxx",
            "synonym": "Lorem ipsum dolor sit amet, consectetur adipisicing elit. Commodi incidunt dicta in, ratione laborum ab voluptatum perspiciatis tempore officiis? Nisi quisquam non commodi animi, iusto sint aut earum provident veritatis!",
            "firstClassNames": "XXXXXXXX",
            "firstClassImgs": "http://server.com/url_to_file.png,http://server.com/url_to_file.png",
            "secondClassName": "xxxx",
            "nu": xx,
            "ownerId": xx,
            "hdstFtrUrl": "http://server.com/url_to_file.pdf",
            "ownerName": "xxxx",
            "epp": [
                {
                    "id": xx,
                    "name": "xxxx",
                    "imageUrl": "http://server.com/url_to_file.png",
                    "type": xx,
                    "sType": "xxxx"
                },
                {
                    "id": xx,
                    "name": "xxxx",
                    "imageUrl": "http://server.com/url_to_file.png",
                    "type": xx,
                    "sType": "xxxx"
                }
            ],
            "documents": [
                {
                    "id": xx,
                    "name": "xxxx",
                    "fileUrl": "http://server.com/url_to_file.pdf",
                    "status": xx,
                    "typeId": xx,
                    "typeName": "xxxx"
                }
            ],
            "listIAndIIAndIII": [
                {
                    "id": 16,
                    "code": "I.9"
                }
            ],
            "listListAOrB": [
                {
                    "id": 90,
                    "code": "A4060"
                }
            ]
        }
    ]
}
```

## GET

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/minimiza/waste/id/:id/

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
    "results": {
        "id": xx,
        "name": "xxxx",
        "synonym": "Lorem ipsum dolor sit amet, consectetur adipisicing elit. Commodi incidunt dicta in, ratione laborum ab voluptatum perspiciatis tempore officiis? Nisi quisquam non commodi animi, iusto sint aut earum provident veritatis!",
        "firstClassNames": "XXXXXXXX",
        "firstClassImgs": "http://server.com/url_to_file.png,http://server.com/url_to_file.png",
        "secondClassName": "xxxx",
        "nu": xx,
        "ownerId": xx,
        "hdstFtrUrl": "http://server.com/url_to_file.pdf",
        "ownerName": "xxxx",
        "epp": [
            {
                "id": xx,
                "name": "xxxx",
                "imageUrl": "http://server.com/url_to_file.png",
                "type": xx,
                "sType": "xxxx"
            },
            {
                "id": xx,
                "name": "xxxx",
                "imageUrl": "http://server.com/url_to_file.png",
                "type": xx,
                "sType": "xxxx"
            }
        ],
        "documents": [
            {
                "id": xx,
                "name": "xxxx",
                "fileUrl": "http://server.com/url_to_file.pdf",
                "status": xx,
                "typeId": xx,
                "typeName": "xxxx"
            }
        ],
        "listIAndIIAndIII": [
            {
                "id": 16,
                "code": "I.9"
            }
        ],
        "listListAOrB": [
            {
                "id": 90,
                "code": "A4060"
            }
        ]
    }
}
```

## RESPONSES

El servicio **MINIMIZA - WASTE** utiliza responses comunes para devolver ciertos casos de uso.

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
GET /minimiza/waste/?ownerId[in]=1,2
```

Si se quisiera realizar una paginación de los datos, se debería entregar un <code>offset, limit y counter</code> como parámetros de solicitud:<br/>

```http
GET /minimiza/waste/?offset=0&limit=10&counter=true
```

Si se quisiera filtrar por una columna que tenga, por ejemplo, valores y que además permita NULL, se puede utilizar <code>or</code> en los parámetros de la solicitud:<br/>

```http
GET /minimiza/waste/?nu[lt]=100&&nu[or][isnull]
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
Le permite al desarrollador especificar qué campos retornar y así evitar un resultado extremadamente largo o un tiempo de respuesta fuera de lo esperado. Los campos soportados actualmente por el servicio de minimiza - waste son:

<table>
	<tbody>
		<tr>
			<td>
				<code>id</code>
			</td>
			<td>Integer</td>
			<td>Id del residuo</td>
		</tr>
		<tr>
			<td>
				<code>name</code>
			</td>
			<td>String</td>
			<td>Nombre del residuo</td>
		</tr>
        <tr>
            <td>
                <code>synonym</code>
            </td>
            <td>String</td>
            <td>Sinonimo del residuo</td>
        </tr>
        <tr>
            <td>
                <code>firstClassNames</code>
            </td>
            <td>String</td>
            <td>Nombres de la clase primaria. Es un string separado por comas ya que puede devolver más de un resultado</td>
        </tr>
        <tr>
            <td>
                <code>firstClassImgs</code>
            </td>
            <td>String</td>
            <td>Url de imágenes de la clase primaria. Es un string separado por comas ya que puede devolver más de un resultado</td>
        </tr>
        <tr>
            <td>
                <code>secondClassName</code>
            </td>
            <td>String</td>
            <td>Nombre de la clase secundaria</td>
        </tr>
        <tr>
            <td>
                <code>nu</code>
            </td>
            <td>Integer</td>
            <td>NU del residuo</td>
        </tr>
		<tr>
			<td>
				<code>ownerId</code>
			</td>
			<td>Integer</td>
			<td>Id del dueño del residuo</td>
		</tr>
		<tr>
			<td>
				<code>ownerName</code>
			</td>
			<td>String</td>
			<td>Nombre del dueño del residuo</td>
		</tr>
		<tr>
			<td>
				<code>hdstFtrUrl</code>
			</td>
			<td>String</td>
			<td>Ruta hacia el archivo PDF de la HDST o FTR del residuo</td>
		</tr>
		<tr>
			<td>
				<code>epp</code>
			</td>
			<td>
				<p>Array</p>
			</td>
			<td>
				<p>Incluye la relación de elementos de protección personal del residuo. Se debe incluir los campos id completar la relación. Devuelve un array con los siguientes parámetros:</p>

<table><tbody>
		<tr>
			<td>
				<code>id</code>
			</td>
			<td>Integer</td>
			<td>Id del EPP</td>
		</tr>
		<tr>
			<td>
				<code>name</code>
			</td>
			<td>String</td>
			<td>Nombre del EPP</td>
		</tr>
		<tr>
			<td>
				<code>imageUrl</code>
			</td>
			<td>String</td>
			<td>URL hacia la imagen del EPP</td>
		</tr>
        <tr>
            <td>
                <code>type</code>
            </td>
            <td>Integer</td>
            <td>Id del tipo de EPP</td>
        </tr>
        <tr>
            <td>
                <code>sType</code>
            </td>
            <td>String</td>
            <td>Nombre del tipo de EPP</td>
        </tr>
</tbody></table>
			</td>
		</tr>
        <tr>
            <td>
                <code>documents</code>
            </td>
            <td>
                <p>Array</p>
            </td>
            <td>
                <p>Incluye la relación hacia los documentos cargados al residuo. Se debe incluir los campos id y ownerId para completar la relación. Devuelve un array con los siguientes parámetros:</p>

<table><tbody>
        <tr>
            <td>
                <code>id</code>
            </td>
            <td>Integer</td>
            <td>Id del documento</td>
        </tr>
        <tr>
            <td>
                <code>name</code>
            </td>
            <td>String</td>
            <td>Nombre del documento</td>
        </tr>
        <tr>
            <td>
                <code>fileUrl</code>
            </td>
            <td>String</td>
            <td>URL hacia el archivo</td>
        </tr>
        <tr>
            <td>
                <code>date</code>
            </td>
            <td>String</td>
            <td>Entrega la fecha de la carga de la carga del archivo</td>
        </tr>
        <tr>
            <td>
                <code>status</code>
            </td>
            <td>Integer</td>
            <td>Muestra el estado del archivo cargado. El predeterminado siempre es 1. Simbología: 1 = activo, 0 = inactivo.</td>
        </tr>
        <tr>
            <td>
                <code>typeId</code>
            </td>
            <td>Integer</td>
            <td>Id del tipo de documento cargado</td>
        </tr>
        <tr>
            <td>
                <code>typeName</code>
            </td>
            <td>String</td>
            <td>Nombre del tipo de documento cargado</td>
        </tr>
</tbody></table>
            </td>
        </tr>
        <tr>
            <td>
                <code>listIAndIIAndIII</code>
            </td>
            <td>
                <p>Array</p>
            </td>
            <td>
                <p>Incluye la relación de las listas I, II y III del residuo. Se debe incluir los campos id completar la relación. Devuelve un array con los siguientes parámetros:</p>

<table><tbody>
        <tr>
            <td>
                <code>id</code>
            </td>
            <td>Integer</td>
            <td>Id de la Lista</td>
        </tr>
        <tr>
            <td>
                <code>code</code>
            </td>
            <td>String</td>
            <td>Nombre de la Lista</td>
        </tr>
</tbody></table>
            </td>
        </tr>
        <tr>
            <td>
                <code>listListAOrB</code>
            </td>
            <td>
                <p>Array</p>
            </td>
            <td>
                <p>Incluye la relación de las listas A o B del residuo. Se debe incluir los campos id completar la relación. Devuelve un array con los siguientes parámetros:</p>

<table><tbody>
        <tr>
            <td>
                <code>id</code>
            </td>
            <td>Integer</td>
            <td>Id de la Lista</td>
        </tr>
        <tr>
            <td>
                <code>code</code>
            </td>
            <td>String</td>
            <td>Nombre de la Lista</td>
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
  "url": "https://apiv1.ecosistemavalora.com/minimiza/waste/?k=api_key&t=token_key&counter=true&offset=0&limit=5&order=name&orderdir=asc&ownerId=1&fields=id%2Cname",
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
$request->setUrl('https://apiv1.ecosistemavalora.com/minimiza/waste/');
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