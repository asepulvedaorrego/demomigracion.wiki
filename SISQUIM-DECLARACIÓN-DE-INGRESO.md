# SERVICIO: SISQUIM - DECLARACIÓN DE INGRESO

**URL**: http://159.89.47.120/sisquim/declaracion-ingreso

El servicio **DECLARACION-INGRESO** permite obtener las solicitudes de dosímetro

## SOLICITUDES
<table>
  <tbody>
    <tr>
      <td>
        <code><a href="#get">GET</a></code>
      </td>
      <td>
        Obtiene el listado de solicitudes por revisar
      </td>
    </tr>
    <tr>
      <td>
        <code><a href="#put">PUT</a></code>
      </td>
      <td>
        Permite marcar el la solicitud de faena como revisada.
      </td>
    </tr>
  </tbody>
</table>

## GET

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
      <td>Ide EMPRESA principal del usuario para validación de token</td>
    </tr>
    <tr>
      <td>id</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide de la declaracion a solicitar</td>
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
      <td>ARRAY|OBJECT</td>
      <td>SI</td>
      <td>Lista con las solicitude por revisar</td>
    </tr>
      </tbody>
</table>

###### RESULTS

<table width="100%">
  <thead>
    <tr>
      <th>CAMPO</th>
      <th>TIPO</th>
      <th>COMENTARIO</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>INTEGER</td>
      <td>Ids de la solicitud</td>
    </tr>
    <tr>
      <td>possibleDateOfEntry</td>
      <td>STRING</td>
      <td>fecha del posible día de ingreso definido en la declaración</td>
    </tr>
    <tr>
      <td> thereIsCommunication </td>
      <td>INTEGER | NULL</td>
      <td> -- </td>
    </tr>
    <tr>
      <td> statusId </td>
      <td> INTEGER </td>
      <td> estado de la solicitud</td>
    </tr>
    <tr>
      <td> rejectionFileRoute </td>
      <td>STRING | NULL</td>
      <td>ruta del archivo de rechazo</td>
    </tr>
    <tr>
      <td> rejectionComment </td>
      <td>STRING | NULL</td>
      <td>comentario del rechazo</td>
    </tr>
    <tr>
      <td> rejectionDate </td>
      <td> STRING | NULL</td>
      <td> fecha en que se generó el rechazo </td>
    </tr>
    <tr>
      <td> rejectionAuthorId </td>
      <td>INTEGER | NULL</td>
      <td>autor del rechazo</td>
    </tr>
    <tr>
      <td> companyId </td>
      <td>INTEGER | NULL</td>
      <td> Ide de la compañia a la cual pertenece la solicitud  </td>
    </tr>
    <tr>
      <td> contractorId </td>
      <td>INTEGER | NULL</td>
      <td> Id de la empresa contratista </td>
    </tr>
    <tr>
      <td> driveId </td>
      <td>INTEGER | NULL </td>
      <td> Ide del conductor </td>
    </tr>
    <tr>
      <td> vehicleId </td>
      <td>INTEGER | NULL</td>
      <td>Ide del vehiculo</td>
    </tr>
	<tr>
      <td> contratista_nombre </td>
      <td>String | NULL</td>
      <td>nombre del contratista a cargo de la solicitud</td>
    </tr>
	<tr>
      <td> sentryId </td>
      <td>String | NULL</td>
      <td>Ide de la garita asociada</td>
    </tr>
	<tr>
      <td> sentryAuthorId </td>
      <td>INTEGER</td>
      <td>Ide del autor de garita</td>
    </tr>
	<tr>
      <td> sentryDate </td>
      <td>STRING | NULL</td>
      <td> fecha de asociacion de garita </td>
    </tr>
	<tr>
      <td> confirmationDateEntry </td>
      <td>STRING | NULL</td>
      <td> fecha de confirmación de la declaración </td>
    </tr>
	<tr>
      <td> commentaryEntry </td>
      <td>STRING | NULL</td>
      <td>comentario asociado a la declaración de ingreso</td>
    </tr>
	<tr>
      <td> rejectionReasonId </td>
      <td>INTEGER | NULL</td>
      <td>razon de rechaso de la declaración</td>
    </tr>
	<tr>
      <td> driverModifies </td>
      <td>INTEGER | NULL</td>
      <td>--</td>
    </tr>
	<tr>
      <td> vehicle_patent </td>
      <td>STRING | NULL</td>
      <td>patente de vehiculo</td>
    </tr>
	<tr>
      <td> vehicle_typeName </td>
      <td>STRING | NULL</td>
      <td>tipo de vehiculo</td>
    </tr>
	<tr>
      <td> driver_name </td>
      <td>STRING | NULL</td>
      <td> nombre del conductor de vehiculo format 'nombre (rut)'</td>
    </tr>
	<tr>
      <td> sentry_name </td>
      <td>STRING | NULL</td>
      <td> nombre de la garita</td>
    </tr>
	<tr>
      <td> chemical_request </td>
      <td>ARRAY</td>
      <td>array de solicitudes de sustancias de la declaración de ingreso</td>
    </tr>
	<tr>
      <td> chemical </td>
      <td>ARRAY</td>
      <td>array de solicitudes de sustancias de la declaración de ingreso</td>
    </tr>
      </tbody>
</table>

###### JSON

```
{
    "status": 200,
    "results": {
        "id": 184,
        "possibleDateOfEntry": "08/02/2019",
        "thereIsCommunication": 0,
        "statusId": 1,
        "rejectionFileRoute": null,
        "rejectionComment": null,
        "rejectionDate": null,
        "rejectionAuthorId": null,
        "companyId": 21,
        "contractorId": 1513,
        "driveId": 9367,
        "vehicleId": 18,
        "sentryId": 18,
        "sentryAuthorId": null,
        "sentryDate": null,
        "confirmationDateEntry": null,
        "commentaryEntry": null,
        "rejectionReasonId": null,
        "driverModifies": 1,
        "vehicle_patent": "xx3133",
        "vehicle_typeName": "Camioneta",
        "contratista_nombre": "ANTOLIN CISTERNAS",
        "driver_name": "MANUEL VÁSQUEZ (16.601.153-1)",
        "sentry_name": "dos",
        "chemical_request": [
        		{
                "id": 827,
                "quantity": null,
                "chemicalId": 9,
                "containerId": null,
                "unitOfMeasurementId": null,
                "entryId": 184,
                "requestId": null,
                "companyOriginId": null,
                "companyDestinationId": null,
                "stateId": null,
                "stateName": null
            }
            ],
        "chemical": {
            "columns": [
                1,
                2,
                5,
                6,
                7,
                8,
                9,
                10,
                11,
                12,
                13,
                14,
                15,
                16,
                17,
                18,
                19,
                22
            ],
            "sqs": [
                [
                    {
                        "field": "ID",
                        "column": 1,
                        "value": 9
                    },
                    {
                        "field": "NOMBRE COMERCIAL (O QUÍMICO)",
                        "column": 2,
                        "value": "ACTION DAF"
                    },
                    {
                        "field": "FABRICANTE",
                        "column": 3,
                        "value": "ORICA CHEMICALS CHILE S.A"
                    },
                    {
                        "field": "PALABRAS CLAVES",
                        "column": 4,
                        "value": "MEZCLA DE ALCOHOL ETILICO, ESENCIAS, FIJADOR, COLORANTE E INERTES."
                    },
                    {
                        "field": "SP?",
                        "column": 5,
                        "value": "SI"
                    },
                    {
                        "field": "SAL",
                        "column": 9,
                        "value": "0"
                    },
                    {
                        "field": "INF",
                        "column": 10,
                        "value": "3"
                    },
                    {
                        "field": "REA",
                        "column": 11,
                        "value": "0"
                    },
                    {
                        "field": "OTR",
                        "column": 12,
                        "value": "-"
                    },
                    {
                        "field": "HDS",
                        "column": 14,
                        "value": "https://www.ecosistemavalora.com/archivos_locales/sq/documentos/hds/h_9.pdf"
                    },
                    {
                        "field": "FST",
                        "column": 16,
                        "value": null
                    },
                    {
                        "field": "FTP",
                        "column": 13,
                        "value": null
                    },
                    {
                        "field": "UN",
                        "column": 6,
                        "value": "1170"
                    },
                    {
                        "field": "GRE",
                        "column": 18,
                        "value": "https://static.ecosistemavalora.com/armadillo/archivos-generico/20160810155140gua_127.pdf"
                    },
                    {
                        "field": "CLASE",
                        "column": 7,
                        "value": {
                            "code": "3",
                            "name": "Líquido Inflamable",
                            "description": "Son líquidos inflamables, los líquidos, mezclas de líquidos o líquidos que contienen sustancias sólidas en solución o suspensión (por ejemplo, pinturas, barnices, lacas, etc.), siempre que no se trate de sustancias incluidas en otras Clases por sus características peligrosas que desprenden vapores inflamables a una temperatura menor que 60°C en ensayos en copa cerrada o menor que 65,6°C en ensayos en copa abierta, comúnmente conocida como punto de inflamación.",
                            "image": "https://static.ecosistemavalora.com/armadillo/entidad/logo-empresa/201504200001553-lquido-inflamable.png",
                            "color": "e4d354"
                        }
                    },
                    {
                        "field": "R.SEC.",
                        "column": 8,
                        "value": null
                    },
                    {
                        "field": "EPP",
                        "column": 19,
                        "value": [
                            {
                                "id": "109",
                                "name": "Guantes Neopreno",
                                "image": "https://static.ecosistemavalora.com/armadillo/epp/imagenes/109.png",
                                "category": "Botas",
                                "protection": "Cuerpo",
                                "type": "Normal"
                            },
                            {
                                "id": "201",
                                "name": "Filtro Vapores Orgánicos",
                                "image": "https://static.ecosistemavalora.com/armadillo/epp/imagenes/201.png",
                                "category": "Botas",
                                "protection": "Cuerpo",
                                "type": "Especial"
                            }
                        ]
                    },
                    {
                        "field": "CÓD.INT.",
                        "column": 21,
                        "value": null
                    }
                ]
            ]
        }
    }
}

```


## PUT

### URL DE SOLICITUD
**URL**: http://159.89.47.120/sisquim/declaracion-ingreso

### PARÁMETROS DE SOLICITUD
<table>
  <tbody>
  <tr>
      <td>k</td>
      <td>STRING</td>
      <td>API KEY entregada por el equipo TI de VALORA.</td>
    </tr>
    <tr>
      <td>t</td>
      <td>STRING</td>
      <td>TOKEN generado por medio del servicio LOGIN</td>
    </tr>
    <tr>
      <td>u</td>
      <td>INTEGER</td>
      <td>Ide USUARIO</td>
    </tr>
    <tr>
      <td>e</td>
      <td>INTEGER</td>
      <td>Ide EMPRESA</td>
    </tr>
    <tr>
      <td>
        <code>data</code>
      </td>
      <td>
        <p>String</p>
      </td>
      <td>
        <p>Campo que contiene un json encode o serialize con los <a href="#fields">fields</a> que se desean guardar en el sistema. Si el guardado fue satisfactorio, el sistema retorna un status code 201 Created y un objeto result con la resolución de la acción.</p>
<p>Existen campos obligatorios para realizar la petición:
<ul>
<li>id = ID de la solicitud a revisar</li>
<li>entity = ID del la entidad que realiza la acción, se utiliza el mismo valor que en 'U'</li>
<li>makeAction = define la acción a realizar desde la pantalla de evaluación, los valores de ingreso son
	<ul>
		<li>
		validarIngreso = se utiliza cuando se valida el ingreso de la declaración
		</li>
		<li>
		noIngresado = se utiliza cuando se notifica que el contratista no realizó un ingreso segun lo estipulado en la declaración
		</li>
		<li>
		rechazar = se utiliza para marcar la declaración como rechazada
		</li>
	</ul>
</li>
</ul>
</p>
<p>Los campos opcionales para ésta acción son :
<ul>
<li>comment (comentario realizado en los casos de rechazar o validarIngreso)</li>
<li>motivo_recha_descarte = Ide del motivo seleccionado para rechazo/descarte</li>
</ul>

</p>
      </td>
    </tr>
  </tbody>
</table>

### RESPONSE 201

#### application/json
```javascript
ejemplo de respuesta para noIngresado, se usa el mismo formato para todas las acciones
{
    "status": 201,
    "results": {
        "respuesta": 1,
        "message": "Declaración se notificó que ANTOLIN CISTERNAS no ingresó."
    }
}
```