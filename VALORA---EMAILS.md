El servicio de **VALORA - EMAILS** permite a los desarrolladores enviar correos electrónicos de acuerdo al estándar de ecosistema Valora.

## TABLA DE CONTENIDOS
<ul>
	<li><code><a href="#solicitudes">SOLICITUDES</a></code></li>
	<li><code><a href="#responses">RESPONSES</a></code></li>
	<li><code><a href="#fields">FIELDS</a></code></li>
	<li><code><a href="#ejemplos">EJEMPLOS</a></code></li>
</ul>

## SOLICITUDES
<table>
	<tbody>
		<tr>
			<td>
				<code><a href="#post">POST</a></code>
			</td>
			<td>
				Permite enviar, mediante parámetros, un correo establecido a uno o más usuarios.
			</td>
		</tr>
	</tbody>
</table>

## INDEX

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/valora/email/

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
				<p>Campo que contiene un json encode o serialize con los <a href="#fields">fields</a> que se utilizarán en el envío de correo. Si el envío fue satisfactorio, el sistema retorna un status code 200 y un response de tipo arrays object.</p>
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
        "email": "recipient.email@example.com",
        "status": "sent",
        "reject_reason": "hard-bounce",
        "_id": "abc123abc123abc123abc123abc123"
    }
  ]
}
```

## RESPONSES

El servicio **VALORA - EMAILS** utiliza responses comunes para devolver ciertos casos de uso.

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

## FIELDS
Le permite al desarrollador especificar qué campos desea enviar al API de correo. Se especifican los requeridos y/o opcionales. Actualmente los campos soportados por el envío de correos son:

<table>
	<tbody>
		<tr>
			<td>
				<code>templateName</code>
			</td>
			<td>String</td>
			<td>Opcional</td>
			<td>Permite especificar el nombre de la plantilla que se desea utilizar. La plantilla viene dada por el servicio Mandrill. El predeterminado es "TEMPLATE_TI_TEXTO_LARGO_NO_BORRAR".</td>
		</tr>
		<tr>
			<td>
				<code>fromName</code>
			</td>
			<td>String</td>
			<td>Opcional</td>
			<td>Permite especificar el nombre de quién envió el correo. El predeterminado es "Ecosistema Valora"</td>
		</tr>
		<tr>
			<td>
				<code>subject</code>
			</td>
			<td>String</td>
			<td>Requerido</td>
			<td>Permite especificar el nombre de quién envió el correo. El predeterminado es "Ecosistema Valora"</td>
		</tr>
		<tr>
			<td>
				<code>body</code>
			</td>
			<td>String</td>
			<td>Requerido</td>
			<td>Permite especificar el cuerpo del correo. Se recomienda utilizar <a href="http://php.net/manual/es/function.addslashes.php" target="_blank">addslashes</a> si se llama por medio de PHP o el método <a href="https://www.w3schools.com/jsref/jsref_escape.asp">escape</a> si se llama por medio de JavaScript.</td>
		</tr>
		<tr>
			<td>
				<code>companyLogo</code>
			</td>
			<td>String</td>
			<td>Requerido</td>
			<td>Permite especificar la ruta (url) del logo de la empresa. El ancho y alto predeterminado está dato en las dimensiones de 120x30</td>
		</tr>
		<tr>
			<td>
				<code>to</code>
			</td>
			<td>Arrays Object</td>
			<td>Requerido</td>
			<td>Permite especificar, en un array de objetos, a los usuarios que se les desea enviar el correo electrónico. La API espera que el objeto contenga las siguientes variables:
<table>
		<tr>
			<td>
				<code>name</code>
			</td>
			<td>String</td>
			<td>Requerido</td>
			<td>Permite especificar el nombre del usuario que recepcionará el correo.</td>
		</tr>
		<tr>
			<td>
				<code>email</code>
			</td>
			<td>String</td>
			<td>Opcional</td>
			<td>Permite especificar la dirección de correo electrónico del usuario al que se le enviará el correo..</td>
		</tr>
</table>
</td>
		</tr>
		<tr>
			<td>
				<code>images</code>
			</td>
			<td>Arrays Object</td>
			<td>Opcional</td>
			<td>Permite especificar, en un array de objetos, las imágenes que desea adjuntar en el correo electrónico. La API espera que el objeto contenga las siguientes variables:
<table>
		<tr>
			<td>
				<code>type</code>
			</td>
			<td>String</td>
			<td>Requerido</td>
			<td>Permite especificar el <a href="https://en.wikipedia.org/wiki/Media_type">MIME TYPE</a> de la imagen que se adjuntará. Debe comenzar con <code>image/</code></td>
		</tr>
		<tr>
			<td>
				<code>name</code>
			</td>
			<td>String</td>
			<td>Requerido</td>
			<td>Permite especificar el nombre de la imagen que se adjuntará.</td>
		</tr>
		<tr>
			<td>
				<code>content</code>
			</td>
			<td>String</td>
			<td>Requerido</td>
			<td>Especifica el contenido de la imagen en un string de base64encode.</td>
		</tr>
</table></td>
		</tr>
		<tr>
			<td>
				<code>attachments</code>
			</td>
			<td>Arrays Object</td>
			<td>Opcional</td>
			<td>Permite especificar, en un array de objetos, los archivos que desea adjuntar en el correo electrónico. La API espera que el objeto contenga las siguientes variables:
<table>
		<tr>
			<td>
				<code>type</code>
			</td>
			<td>String</td>
			<td>Requerido</td>
			<td>Permite especificar el <a href="https://en.wikipedia.org/wiki/Media_type">MIME TYPE</a> del archivo que se adjuntará.</td>
		</tr>
		<tr>
			<td>
				<code>name</code>
			</td>
			<td>String</td>
			<td>Requerido</td>
			<td>Permite especificar el nombre del archivo adjunto.</td>
		</tr>
		<tr>
			<td>
				<code>content</code>
			</td>
			<td>String</td>
			<td>Requerido</td>
			<td>Especifica el contenido del archivo adjunto en un string de base64encode.</td>
		</tr>
</table></td>
		</tr>
	</tbody>
</table>

## EJEMPLOS

### JavaScript Jquery AJAX
```javascript
var settings = {
  "async": true,
  "crossDomain": true,
  "url": "https://apiv1.ecosistemavalora.com/valora/email/?k=api_key&t=token_key&data=%7B%22templateName%22%3A%22TEMPLATE_TI_TEXTO_LARGO_NO_BORRAR%22%2C%22fromName%22%3A%22%22%2C%22subject%22%3A%22%22%2C%22body%22%3A%22%22%2C%22companyLogo%22%3A%22%22%2C%22to%22%3A%5B%7B%22name%22%3A%22%22%2C%22email%22%3A%22%22%7D%5D%7D",
  "method": "POST",
  "headers": {
    "cache-control": "no-cache",
    "postman-token": "5d601247-ad27-62a2-ce30-89171d415406"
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
$request->setUrl('https://apiv1.ecosistemavalora.com/valora/email/');
$request->setMethod(HTTP_METH_POST);

$request->setQueryData(array(
  'k' => 'api_key',
  't' => 'token_key',
  'data' => '{"templateName":"TEMPLATE_TI_TEXTO_LARGO_NO_BORRAR","fromName":"","subject":"","body":"","companyLogo":"","to":[{"name":"","email":""}]}'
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
