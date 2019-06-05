# SERVICIO: RADIA - INGRESO DIARIO

**URL**: http://159.89.47.120/minimiza/plan-request

El servicio **PLAN-REQUEST** permite obtener las solicitudes de retiro

## SOLICITUDES
<table>
  <tbody>
    <tr>
      <td>
        <code><a href="#get">GET</a></code>
      </td>
      <td>
        Obtiene el listado de solicitudes por aprobar
      </td>
    </tr>
    <tr>
      <td>
        <code><a href="#put">PUT</a></code>
      </td>
      <td>
        Permite marcar el la solicitud de faena como aprobada y oficializada.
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
      <td> ownerId </td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide de la compañia a la que pertenecen las solicitudes</td>
    </tr>
    <tr>
      <td> userId </td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>usuario asociado a la solicitud, se utiliza para mostrar solo las solicitudes asociadas a ese usuario</td>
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
      <td>Ids del registro de la solicitud de retiro</td>
    </tr>
	<tr>
      <td> requestFullDate </td>
      <td>STRING | NULL</td>
      <td> fecha en que se genera el registro de la solicitud de retiro</td>
    </tr>
	<tr>
      <td> requestDate </td>
      <td> STRING | NULL</td>
      <td> fecha para la cual esta planificado el retiro </td>
    </tr>
    <tr>
      <td> approvalRequestDate </td>
      <td> STRING </td>
      <td>fecha de aprobación de la solicitud</td>
    </tr>
	<tr>
      <td> validatedRequestDate </td>
      <td> STRING | NULL</td>
      <td> fecha de validación de la solicitud </td>
    </tr>
    <tr>
      <td> hora_real_salida </td>
      <td> STRING | NULL </td>
      <td> Hora de egreso ingresada por la entidad al momento de registrar el fin de faena diaria</td>
    </tr>
    <tr>
      <td> planta </td>
      <td>STRING | NULL</td>
      <td>nombre de la planta donde se llevará a cabo la faena</td>
    </tr>
    <tr>
      <td> lugar_exacto </td>
      <td>STRING | NULL</td>
      <td> -- </td>
    </tr>
    <tr>
      <td> coordenadas </td>
      <td> STRING | NULL</td>
      <td> coordenadas del lugar de faena</td>
    </tr>
    <tr>
      <td> descripcion_actividad </td>
      <td>STRING | NULL</td>
      <td>descripción de actividad a realizar en la faena</td>
    </tr>
    <tr>
      <td> tiempo_mediciones_minuto </td>
      <td>INTEGER | NULL</td>
      <td> tiempo en minutos que se ejecutará cada medición  </td>
    </tr>
    <tr>
      <td> cantidad_mediciones </td>
      <td>INTEGER | NULL</td>
      <td> cantidad de mediciones a realizar</td>
    </tr>
    <tr>
      <td> eaorg_id </td>
      <td>STRING | NULL </td>
      <td>árbol organizacional Id</td>
    </tr>
    <tr>
      <td> eaorg_nombre </td>
      <td>STRING | NULL</td>
      <td>árbol organizacional nombre</td>
    </tr>
	<tr>
      <td> est_id </td>
      <td>INTEGER | NULL</td>
      <td>id de estado del dia </td>
    </tr>
	<tr>
      <td> est_nombre </td>
      <td>String | NULL</td>
      <td>nombre del estado del dia</td>
    </tr>
	<tr>
      <td> est_label </td>
      <td>INTEGER</td>
      <td>clase (css) del estado actual</td>
    </tr>
	<tr>
      <td> rechazo_descarte </td>
      <td>INTEGER | NULL</td>
      <td>estado del rechazo (1) o descarte (2)</td>
    </tr>
	<tr>
      <td> motivo_rechazo_descarte </td>
      <td>INTEGER | NULL</td>
      <td>motivo del rechazo o descarte</td>
    </tr>
	<tr>
      <td> comentario_rechazo_descarte </td>
      <td> STRING | NULL</td>
      <td>comentario del rechazo o descarte</td>
    </tr>
	<tr>
      <td> comentario_cierre_dia </td>
      <td>STRING | NULL</td>
      <td>comentario del cierre de dia</td>
    </tr>
	<tr>
      <td> fae_id </td>
      <td>INTEGER | NULL</td>
      <td>id de faena</td>
    </tr>
	<tr>
      <td> fae_entidad </td>
      <td>INTEGER | NULL</td>
      <td>entidad a cargo de la faena</td>
    </tr>
	<tr>
      <td> fae_contratante </td>
      <td>INTEGER | NULL</td>
      <td>contratante de la faena</td>
    </tr>
	<tr>
      <td> fae_est_id </td>
      <td>INTEGER | NULL</td>
      <td>id del estado de la faena</td>
    </tr>
	<tr>
      <td> fae_est_nombre </td>
      <td> STRING | NULL</td>
      <td>nombre del estado de la faena</td>
    </tr>
	<tr>
      <td> fae_est_label </td>
      <td>STRING | NULL</td>
      <td>clase (css) del estado de la faena</td>
    </tr>
	<tr>
      <td> fae_entidad_contratista_id </td>
      <td>INTEGER | NULL</td>
      <td>Ide del contratista de la faena</td>
    </tr>
	<tr>
      <td> fae_entidad_contratista_rut </td>
      <td> STRING | NULL</td>
      <td>rut del contratatista a cargo de la faena</td>
    </tr>
	<tr>
      <td> fae_entidad_contratista_nombre </td>
      <td>STRING | NULL</td>
      <td>nombre del contratista a cargo de la faena</td>
    </tr>
	<tr>
      <td> entidad_laboratorio_id </td>
      <td>INTEGER | NULL</td>
      <td>laboratorio a cargo de la faena</td>
    </tr>
    <tr>
      <td> estado_ingreso_diario </td>
      <td>INTEGER | NULL</td>
      <td>estado actual del dia solicitado 

- 0 = "por ingresar"

- 1 = "ingresado"

- 2 = "se retiró"

- 3 = "rechazado"

- 4 = "descartado"
</td>
<tr>
      <td> estado_ingreso_diario_texto </td>
      <td>STRING | NULL</td>
      <td>estado actual del dia solicitado  en texto

- 0 = "por ingresar"

- 1 = "ingresado"

- 2 = "se retiró"

- 3 = "rechazado"

- 4 = "descartado"
</td>
    </tr>
    <tr>
      <td> dia_accesible </td>
      <td>INTEGER | NULL</td>
      <td>variable indicadora si se puede realizar alguna acción
- 0 = no accesible
- 1 = accesible</td>
    </tr>
    <tr>
      <td> fecha_dia_incompleto </td>
      <td>STRING | NULL</td>
      <td>fecha del dia mas lejano incompleto con respecto al dia actual</td>
    </tr>
    <tr>
      <td> responsables </td>
      <td>STRING | NULL</td>
      <td>responsable(s) del vehiculo de la faena</td>
    </tr>
    <tr>
      <td> patente_vehiculo </td>
      <td>STRING | NULL</td>
      <td>patente del vehiculo asociado a la faena</td>
    </tr>
    <tr>
      <td> equipo_fuente_nombre </td>
      <td>STRING | NULL</td>
      <td>nombre del equipo fuente asociado a la faena</td>
    </tr>
    <tr>
      <td> equipo_fuente_serie </td>
      <td>STRING | NULL</td>
      <td>serie del equipo fuente asociado a la faena</td>
    </tr>
    <tr>
      <td> poes_faena </td>
      <td>Array </td>
      <td>lista con los poes asociados a la faena</td>
    </tr>
      </tbody>
</table>

###### JSON

```javascript
{
    "status": 200,
    "results": [
        {
            "id": 2524,
            "requestFullDate": "21/02/2019 14:48:22",
            "requestDate": "21/02/2019",
            "approvalRequestDate": "21/02/2019",
            "validatedRequestDate": "21/02/2019",
            "priorityId": 1,
            "priorityText": "NORMAL",
            "reasonId": 33,
            "reasonText": "Motivo de retiro 1",
            "commentary": "comentario",
            "fileUrl": "https://static.ecosistemavalora.com/minimiza/1/solicitud-retiros/20190221144932_crayonesgif.gif",
            "buildingId": 3,
            "buildingName": "CENTRO DE GENERACIÓN 1",
            "userId": 7746,
            "ownerId": 1,
            "statusId": 2,
            "dismissedReasonId": null,
            "dismissedReasonText": null,
            "dismissedReason": null,
            "dismissedFileUrl": null,
            "costCenterId": 6,
            "numberTurns": 1,
            "enclosureId": null,
            "enclosureName": null,
            "expired": true,
            "costCenterName": "centro costo 1",
            "buildingAreaId": 273,
            "buildingAreaName": "GERENCIA"
        }
    ]
}
```

## PUT

### URL DE SOLICITUD
**URL**: http://159.89.47.120/minimiza/plan-request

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
<li>requestId = ID de la solicitud a procesar</li>
<li>companyId = compañia a la que pertenece el usuario que realiza la acción, equivale a la misma a la cual pertenece la solicitud</li>

<li>entity = ID del la entidad que realiza la acción, se utiliza el mismo valor que en 'U'</li>
<li> motivo = ID del motivo de la solicitud de retiro</li>
<li> centroGeneracion = ID del centro de generación de la solicitud de retiro</li>
<li> prioridad = ID de la prioridad de la solicitud</li>
<li> fechaSolicitud = fecha en la cual se esta validando la solicitud, equivale al campo preseteado en la solicitud</li>
<li>makeAction = define la acción a realizar desde la pantalla de solicitud, los valores de ingreso son
	<ul>
		<li>
		apruebayplanifica = se utiliza para aprobar y validar la propuesta de retiro presentada en la solicitud
		</li>
		<li>
		planifica = se utiliza para validar la planificación presentada en la solicitud
		</li>
		<li>
		rechazo = se utiliza cuando se rechaza la propuesta de solicitud
		</li>
	</ul>
</li>
</ul>
</p>

     
<p>Los campos condicionales cuando se utiliza el proceso de rechazo son:
<ul>
<li>motivoRechazoId = Ide del motivo seleccionado para rechazo/descarte</li>
<li>motivoRechazo = texto del motivo seleccionado para rechazo/descarte</li>
</ul>

</p>
      </td>
    </tr>
  </tbody>
</table>

### RESPONSE 201

#### application/json
```javascript
ejemplo de respuesta para apruebayplanifica, se usa el mismo formato para todas las acciones
{
    "status": 201,
    "results": {
        "message": "Solicitud aprobada y planificada con éxito."
    }
}
```
