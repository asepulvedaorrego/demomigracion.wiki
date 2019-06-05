# SERVICIO: RADIA - INGRESO DIARIO

**URL**: http://159.89.47.120/radia/sentry-days-job/

El servicio **SENTRY-DAYS-JOB** permite obtener las solicitudes de dosímetro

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
      <td> fae_id </td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide de la solicitud de faena de la cual se quieren obtener datos</td>
    </tr>
    <tr>
      <td> fecha </td>
      <td>STRING</td>
      <td>NO</td>
      <td>día del cuál se quieren obtener los dias, se debe utilizar en forma dd/mm/yyyy de no ingresarse, todos los días de la faena</td>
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
      <td>Ids del registro de ingreso diario</td>
    </tr>
	<tr>
      <td> fecha </td>
      <td>STRING | NULL</td>
      <td> fecha en que se genera el registro de ingreso diario</td>
    </tr>
	<tr>
      <td> hora_ingreso_estimado </td>
      <td> STRING | NULL</td>
      <td> hora de ingreso estimada para la entidad responsable</td>
    </tr>
    <tr>
      <td> hora_salida_estimado </td>
      <td> STRING </td>
      <td>hora de egreso(salida) estimada para la entidad responsable</td>
    </tr>
	<tr>
      <td> hora_real_ingreso </td>
      <td> STRING | NULL</td>
      <td>Hora de ingreso ingresada por la entidad al momento de registrar el inicio de faena diaria</td>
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
            "id": 58,
            "fecha": "27/08/2018",
            "hora_ingreso_estimado": "12:00",
            "hora_salida_estimado": "13:00",
            "hora_real_ingreso": "13:48",
            "hora_real_salida": "13:58",
            "planta": null,
            "lugar_exacto": null,
            "coordenadas": null,
            "descripcion_actividad": "<p>a<br></p>",
            "tiempo_mediciones_minuto": 5,
            "cantidad_mediciones": 1,
            "eaorg_id": null,
            "eaorg_nombre": null,
            "est_id": 12,
            "est_nombre": "POR INGRESAR",
            "est_label": "label-success",
            "rechazo_descarte": null,
            "motivo_rechazo_descarte": null,
            "comentario_rechazo_descarte": null,
            "comentario_cierre_dia": null,
            "fae_id": 18,
            "fae_entidad": "DERECHO A SABER",
            "fae_contratante": null,
            "fae_est_id": 11,
            "fae_est_nombre": "APROBADO",
            "fae_est_label": "label-success",
            "fae_entidad_contratista_id": 2511,
            "fae_entidad_contratista_rut": "19.388.264-1",
            "fae_entidad_contratista_nombre": "EMPRESA DE PRUEBA",
            "entidad_laboratorio_id": 1",
            "estado_ingreso_diario": 4,
            "dia_accesible": 0,
            "fecha_dia_incompleto": "22/01/2019",
            "responsables": "",
            "patente_vehiculo": "a",
            "equipo_fuente_nombre": "Fuente 1",
            "equipo_fuente_serie": "98172389",
            "poes_faena": [
                {
                    "FAEP_ID": 87,
                    "id": 410,
                    "name": "POE categorías",
                    "lastName": 2,
                    "fullName": "POE categorías 2",
                    "rut": "17.638.257-0",
                    "driver": null,
                    "validated": 0,
                    "workId": 70,
                    "positionId": null,
                    "positionName": null
                }
            ]
        }
    ]
}
```

## PUT

### URL DE SOLICITUD
**URL**: http://159.89.47.120/radia/sentry-days-job/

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
		validarIngreso = se utiliza para validar el ingresa a la faena por parte de garita, el boton que llama a esta acción solo se muestra el primer dia de la faena
		</li>
		<li>
		validarSalida = se utiliza para validar la salida de la faena por parte de garita, el boton que llama a esta acción solo se muestra el último dia de la faena
		</li>
		<li>
		rechazar = se utiliza cuando se marca el dia de la faena como rechazada, si es último día de la faena el sistema se encarga de marcar la faena como finalizada
		</li>
		<li>
		descartar = se utiliza cuando se marca el dia de faena como descartado, si es último día de la faena el sistema se encarga de marcar la faena como finalizada
		</li>
	</ul>
</li>
</ul>
</p>

     
<p>Los campos condicionales utilizados segun la acción a realizar son los siguientes:
<ul>
<li>motivo_recha_descarte = Ide del motivo seleccionado para rechazo/descarte</li>
</ul>

</p>
<p>Los campos opcionales para ésta acción son:
<ul>
<li>comment (comentario realizado en los casos de rechazar o devolver)</li>
</ul>

</p>
      </td>
    </tr>
  </tbody>
</table>

### RESPONSE 201

#### application/json
```javascript
ejemplo de respuesta para salida, se usa el mismo formato para todas las acciones
{
    "status": 201,
    "results": {
        "respuesta": 1,
        "message": "Salida registrada con éxito."
    }
}
```
