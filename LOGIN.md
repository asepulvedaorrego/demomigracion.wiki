# SERVICIO: LOGIN

**URL**: https://apiv1.ecosistemavalora.com/login/index/

El servicio **LOGIN** es el encargado de autentificar al usuario y entregar al desarrollador un **TOKEN** e **ID** para trabajar con los servicios de **API VALORA**.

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
			<td>API KEY entregada por el equipo TI de VALORA</td>
		</tr>
		<tr>
			<td>rut</td>
			<td>STRING</td>
			<td>SI</td>
			<td>-</td>
		</tr>
		<tr>
			<td>password</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Sin encriptación, tenemos nuestro propio método en VALORA.</td>
		</tr>
	</tbody>
</table>

#### DATOS SALIDA

###### ENTIDAD PERSONA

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
			<td>token</td>
			<td>STRING</td>
			<td>SI</td>
			<td>-</td>
		</tr>
		<tr>
			<td>id</td>
			<td>INTEGER</td>
			<td>SI</td>
			<td>-</td>
		</tr>
		<tr>
			<td>name</td>
			<td>STRING</td>
			<td>SI</td>
			<td>-</td>
		</tr>
		<tr>
			<td>companies</td>
			<td>ARRAY</td>
			<td>SI</td>
			<td>Lista EMPRESA de USUARIO</td>
		</tr>
	</tbody>
</table>

###### COMPANIES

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
			<td>-</td>
		</tr>
		<tr>
			<td>name</td>
			<td>STRING</td>
			<td>SI</td>
			<td>-</td>
		</tr>
		<tr>
			<td>logo</td>
			<td>STRING</td>
			<td>SI</td>
			<td>-</td>
		</tr>
		<tr>
			<td>principal</td>
			<td>BOOLEAN</td>
			<td>SI</td>
			<td>false: NO PRINCIPAL, true: PRINCIPAL</td>
		</tr>
                <tr>
			<td>externalCorp</td>
			<td>BOOLEAN</td>
			<td>SI</td>
			<td>false: ESTÁ ASOCIADO DIRECTAMENTE A LA EMPRESA MANDANTE, true: ES UNA EMPRESA CONTRATISTA CONTRATADO POR LA EMPRESA MANDANTE</td>
		</tr>
                <tr>
			<td>isCorporate</td>
			<td>BOOLEAN</td>
			<td>SI</td>
			<td>false: NO ES CORPORATIVA, true: ES CORPORATIVA</td>
		</tr>
		<tr>
			<td>acl</td>
			<td>ARRAY</td>
			<td>SI</td>
			<td>Lista SERVICIO de USUARIO en la EMPRESA</td>
		</tr>
                <tr>
			<td>ea</td>
			<td>ARRAY / BOOLEAN</td>
			<td>SI</td>
			<td>Lista de EMPRESAS pertenecientes a la EMPRESA corporativa, false en caso de no existir empresa</td>
		</tr>
                <tr>
			<td>profile</td>
			<td>ARRAY / BOOLEAN</td>
			<td>SI</td>
			<td>Lista con los ID (en formato string) de los perfiles asociados a este usuario en esta empresa</td>
		</tr>
                <tr>
			<td>plans</td>
			<td>ARRAY / BOOLEAN</td>
			<td>SI</td>
			<td>Lista con las ID (en formato string) de los planes asociados a esta empresa</td>
		</tr>
	</tbody>
</table>

###### ACL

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
			<td>name</td>
			<td>STRING</td>
			<td>SI</td>
			<td>-</td>
		</tr>
		<tr>
			<td>icon</td>
			<td>STRING</td>
			<td>SI</td>
			<td>-</td>
		</tr>
		<tr>
			<td>appavailable</td>
			<td>BOOLEAN</td>
			<td>SI</td>
			<td>Muestra si el servicio está disponible para la utilización</td>
		</tr>
	</tbody>
</table>

###### EA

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
			<td>principal</td>
			<td>STRING</td>
			<td>SI</td>
			<td>id de la empresa principal a la cual pertenece esta empresa</td>
		</tr>
		<tr>
			<td>id</td>
			<td>STRING</td>
			<td>SI</td>
			<td>id de la empresa</td>
		</tr>
		<tr>
			<td>name</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Nombre de la empresa</td>
		</tr>
	</tbody>
</table>
###### JSON

```javascript
{
	"status": 200,
	"token": "e4jQqEnPgkZPYbWWDzwl",
	"id": 99999,
	"name": "JUANITO PEREZ",
	"companies": [{
		"id": 1,
		"name": "Juanito Perez Ltda",
		"principal": true,
                "isCorporate": false,
		"logo": "https://pbs.twimg.com/profile_images/3757181863/08b1c82a747e32ba06bb5bc11139b20e.jpeg",
		"acl": [{
			"name": "DOCU",
			"icon": "fa fa-folder-open",
			"appavailable": false
		}, {
			"name": "SISQUIM",
			"icon": "fa fa-folder-open",
			"appavailable": true
		}, {
			"name": "MINIMIZA",
			"icon": "fa fa-folder-open",
			"appavailable": false
		}],
                "ea": false,
        
                "profile": false,
                "plans": [
                       "4",
                       "5"
                    ]
	}, {
		"id": 2,
		"name": "Marcelo Perez Ltda",
		"principal": false,
                "isCorporate": true,
		"logo": "https://pbs.twimg.com/profile_images/3757181863/08b1c82a747e32ba06bb5bc11139b20e.jpeg",
		"acl": [{
			"name": "DOCU",
			"icon": "fa fa-folder-open",
			"appavailable": false
		}, {
			"name": "SISQUIM",
			"icon": "fa fa-folder-open",
			"appavailable": true
		}, {
			"name": "MINIMIZA",
			"icon": "fa fa-folder-open",
			"appavailable": false
		}],
                "ea": [
                {
                    "principal": "2",
                    "id": "9991",
                    "name": "Marcelo Perez Ltda - ARGENTINA"
                },
                {
                    "principal": "2",
                    "id": "9992",
                    "name": "Marcelo Perez Ltda - COLOMBIA"
                }],
                "profile": [
                    "3",
                    "4"
                  ],
                "plans": false
        }
}
```