El servicio de DOCU - DLCUMENTOS entrega una lista de los documentos de la empresa existentes en el sistema. Muestra resultados de acuerdo a lo requerido por el usuario, tanto en columnas y filtros.

Para consumir los datos de este servicio, es obligatorio enviar por parámetros el API Key y Token respectivamente. Revise la sección de ejemplos para obtener más información de cómo realizar la consulta.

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
				Lista todos las areas que existen actualmente en el sistema.
			</td>
		</tr>
		<tr>
			<td>
				<code><a href="#get">GET</a></code>
			</td>
			<td>
				Obtiene los datos de un area especificado por su id.
			</td>
		</tr>
	</tbody>
</table>

## INDEX

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/docu/index/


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
				<code>companyId (opcional)</code>
			</td>
			<td>
				<p>Numeric</p>
			</td>
			<td>
				<p>Específica la empresa que necesito filtrar para traer los documentos respectivos.</p>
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
    "results": [
        {
            "id": 99999,
            "idVersion": 88888,
            "code": "XXX-XXX-XXX-XXX",
            "name": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
            "companyId": 77,
            "typeId": 66,
            "threeId": 55,
            "formatId": 44,
            "contentFile": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
            "contentHtml": {
                "section": [
                    {
                        "id": 3333333,
                        "title": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
                        "attributes": [
                            {
                                "content": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
                                "fileRoute": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
                            }
                        ],
                        "subSection": [
                            {
                                "content": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
                                "fileRoute": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
                            }
                        ]
                    }
                ],
                "binnacle": [
                    {
                        "content": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
                    }
                ]
            }
        },
        {
            "id": 99999,
            "idVersion": 88888,
            "code": "XXX-XXX-XXX-XXX",
            "name": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
            "companyId": 77,
            "typeId": 66,
            "threeId": 55,
            "formatId": 44,
            "contentFile": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
            "contentHtml": {
                "section": [
                    {
                        "id": 3333333,
                        "title": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
                        "attributes": [
                            {
                                "content": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
                                "fileRoute": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
                            }
                        ],
                        "subSection": [
                            {
                                "content": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
                                "fileRoute": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
                            }
                        ]
                    }
                ],
                "binnacle": [
                    {
                        "content": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
                    }
                ]
            }
        }
    ]
}
```

## GET

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/docu/index/id/:id/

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
            "id": 99999,
            "idVersion": 88888,
            "code": "XXX-XXX-XXX-XXX",
            "name": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
            "companyId": 77,
            "typeId": 66,
            "threeId": 55,
            "formatId": 44,
            "contentFile": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
            "contentHtml": {
                "section": [
                    {
                        "id": 3333333,
                        "title": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
                        "attributes": [
                            {
                                "content": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
                                "fileRoute": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
                            }
                        ],
                        "subSection": [
                            {
                                "content": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
                                "fileRoute": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
                            }
                        ]
                    }
                ],
                "binnacle": [
                    {
                        "content": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
                    }
                ]
            }
        }
    ]
}
```

## RESPONSES

El servicio **DOCU - DOCUMENTO** utiliza responses comunes para devolver ciertos casos de uso.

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

Los filtros le permiten al desarrollador discriminar entre las diferentes respuestas que pueda otorgar el servicio.

Si se quisiera realizar una paginación de los datos, se debería entregar un <code>offset, limit y counter</code> como parámetros de solicitud:<br/>

```http
GET /docu/index/?offset=0&limit=10&counter=true
```

Si se quisiera filtrar por una columna que tenga, por ejemplo, valores y que además permita NULL, se puede utilizar <code>or</code> en los parámetros de la solicitud:<br/>

```http
GET /docu/index/?nu[lt]=100&&nu[or][isnull]
````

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
			<td>?name[like]=Empresa</td>
		</tr>
		<tr>
			<td>likel</td>
			<td>Igual, como</td>
			<td>?name[likel]=Empresa</td>
		</tr>
		<tr>
			<td>liker</td>
			<td>Igual, como</td>
			<td>?name[liker]=Empresa</td>
		</tr>
		<tr>
			<td>notlike</td>
			<td>No igual, como</td>
			<td>?name[notlike]=Empresa</td>
		</tr>
		<tr>
			<td>notlikel</td>
			<td>No igual, como</td>
			<td>?name[notlikel]=Empresa</td>
		</tr>
		<tr>
			<td>notliker</td>
			<td>No igual, como</td>
			<td>?name[notliker]=Empresa</td>
		</tr>
		<tr>
			<td>in</td>
			<td>En el grupo de</td>
			<td>?companyId[in]=1,2,3,4</td>
		</tr>
		<tr>
			<td>notin</td>
			<td>No en el grupo de</td>
			<td>?companyId[notin]=1,2,3,4</td>
		</tr>
		<tr>
			<td>isnull</td>
			<td>Es nula la respuesta</td>
			<td>?companyId[isnull]</td>
		</tr>
		<tr>
			<td>notnull</td>
			<td>Es nula la respuesta</td>
			<td>?companyId[isnull]</td>
		</tr>
		<tr>
			<td>or</td>
			<td>Permite agregar un OR al filtro de columna entregado</td>
			<td>?companyId[or][isnull]</td>
		</tr>
	</tbody>
</table>

## FIELDS
Le permite al desarrollador especificar qué campos retornar y así evitar un resultado extremadamente largo o un tiempo de respuesta fuera de lo esperado. Los campos soportados actualmente por el servicio de minimiza - waste son:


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
                <code>idVersion</code>
            </td>
            <td>Integer</td>
            <td>Id de la versión vigente del documento</td>
        </tr>
        <tr>
            <td>
                <code>code</code>
            </td>
            <td>String</td>
            <td>Código del Documento y de la versión del documento</td>
        </tr>
        <tr>
            <td>
                <code>name</code>
            </td>
            <td>String</td>
            <td>Nombre del Documento</td>
        </tr>
        <tr>
            <td>
                <code>companyId</code>
            </td>
            <td>Integer</td>
            <td>Empresa a la que pertenece el Documento</td>
        </tr>
        <tr>
            <td>
                <code>typeId</code>
            </td>
            <td>Integer</td>
            <td>Id de Tipo de Documento</td>
        </tr>
        <tr>
            <td>
                <code>threeId</code>
            </td>
            <td>Integer</td>
            <td>Id de Área donde pertenece el Documento</td>
        </tr>
        <tr>
            <td>
                <code>formatId</code>
            </td>
            <td>Integer</td>
            <td>Formato del tipo de documento, si el valor es 1 es HTML, si es valor es 2 es FILE. En el caso de que sea HTML, el campo contentHtml viene con datos, en el caso que venga el valor 2, el campo contentFile viene con información.</td>
        </tr>
        <tr>
            <td>
                <code>contentFile</code>
            </td>
            <td>String</td>
            <td>Corresponde a la ruta del archivo del documento. Este valor viene con información en caso de formatId es 2</td>
        </tr>
        <tr>
            <td>
                <code>contentHtml</code>
            </td>
            <td>Array</td>
            <td>
Corresponde al contenido en HTML del documento. Este valor viene con información en caso de formatId es 1. Se recomienda revisar POSTMAN para entender de mejora forma la estructura.

<table><tbody>
		<tr>
			<td>
				<code>section</code>
			</td>
			<td>Array</td>
			<td>
Corresponde a las secciones principales del documento. Esto viene dado por la plantilla asociada al tipo de documento del documento.

<table><tbody>
    <tr>
        <td>id</td>
        <td>Integer</td>
        <td>Id de la sección del documento</td>
    </tr>
    <tr>
        <td>title</td>
        <td>String</td>
        <td>Título de la sección del documento</td>
    </tr>
    <tr>
        <td>attributes</td>
        <td>Array</td>
        <td>
             Título de la sección del documento
             <table>
             <tbody>
                 <tr>
                    <td>content</td>
                    <td>String</td>
                    <td>Contenido de la Sección</td>
                 </tr>
                 <tr>
                    <td>fileRoute</td>
                    <td>String</td>
                    <td>Archivo de la Sección</td>
                 </tr>
             </tbody>
             </table>
        </td>
    </tr>
    <tr>
        <td>subSection</td>
        <td>Array</td>
        <td>
             Título de la sección del documento
             <table>
             <tbody>
                 <tr>
                    <td>content</td>
                    <td>String</td>
                    <td>Contenido de la Sub Sección</td>
                 </tr>
                 <tr>
                    <td>fileRoute</td>
                    <td>String</td>
                    <td>Archivo de la Sub Sección</td>
                 </tr>
             </tbody>
             </table>
        </td>
    </tr>
</tbody>
</table>
</td>
		</tr>
		<tr>
			<td>
				<code>binnacle</code>
			</td>
			<td>Array</td>
			<td>
Corresponde a la Bitácora del Documento, esta Bitácora es independiente la versión que tenga el documento.

<table><tbody>
		<tr>
			<td>
				<code>content</code>
			</td>
			<td>String</td>
			<td>Texto escrito por el usuario indicando las modificaciones del documento.</td>
		</tr>
</tbody></table>
</td>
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
  "url": "https://apiv1.ecosistemavalora.com/docu/index/?k=api_key&t=token_key&counter=true&offset=0&limit=5&order=name&orderdir=asc&fields=id%2Cname",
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
$request->setUrl('https://apiv1.ecosistemavalora.com/docu/index/');
$request->setMethod(HTTP_METH_GET);

$request->setQueryData(array(
  'k' => 'api_key',
  't' => 'token_key',
  'counter' => 'true',
  'offset' => '0',
  'limit' => '5',
  'order' => 'name',
  'orderdir' => 'asc',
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