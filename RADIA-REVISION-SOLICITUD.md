# SERVICIO: RADIA - REVISION SOLICITUD

**URL**: http://159.89.47.120/radia/request-revision

El servicio **REQUEST-REVISION** permite obtener las solicitudes de dosímetro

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
      <td>mandante_id</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide de la empresa de la cual se quieren obtener las solicitudes (id company principal del usuario)</td>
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
      <td>fae_ent_id</td>
      <td>INTEGER</td>
      <td>faena asociada a la entidad</td>
    </tr>
    <tr>
      <td> est_id </td>
      <td>INTEGER</td>
      <td>Ide del estado actual de la solicitud</td>
    </tr>
    <tr>
      <td> est_nombre </td>
      <td> STRING </td>
      <td> estado de la solicitud</td>
    </tr>
    <tr>
      <td> num_contrato </td>
      <td>STRING | NULL</td>
      <td>contrato asociado a la solicitud</td>
    </tr>
    <tr>
      <td> elaborador </td>
      <td>INTEGER | NULL</td>
      <td>entidad que generó la solicitud</td>
    </tr>
    <tr>
      <td> fecha_elaboracion </td>
      <td> STRING | NULL</td>
      <td> fecha en que se generó la solicitud </td>
    </tr>
    <tr>
      <td> fecha_faena </td>
      <td>STRING | NULL</td>
      <td>fecha en la cual se realizará el trabajo acordado</td>
    </tr>
    <tr>
      <td> guardado_revision </td>
      <td>INTEGER | NULL</td>
      <td> variable que se actualiza cuando se ha realizado la revisión de la solicitud  </td>
    </tr>
    <tr>
      <td> guardado_aprobacion </td>
      <td>INTEGER | NULL</td>
      <td> variable que se actualiza cuando se ha realizado la aprobación de la solicitud </td>
    </tr>
    <tr>
      <td> fecha_revision </td>
      <td>STRING | NULL </td>
      <td>fecha en que se realizó la revisión</td>
    </tr>
    <tr>
      <td> fecha_aprobacion </td>
      <td>STRING | NULL</td>
      <td>fecha en que se realizó la aprobación</td>
    </tr>
	<tr>
      <td> contratista_id </td>
      <td>INTEGER | NULL</td>
      <td>id contratista relacionado a la solicitud</td>
    </tr>
	<tr>
      <td> contratista_nombre </td>
      <td>String | NULL</td>
      <td>nombre del contratista a cargo de la solicitud</td>
    </tr>
	<tr>
      <td> supervisor_contratista </td>
      <td>String | NULL</td>
      <td>nombre del supervisor del contratista a cargo de la solicitud</td>
    </tr>
	<tr>
      <td> laboratorio_id </td>
      <td>INTEGER</td>
      <td>Ide de laboratorio asociado a la solicitud</td>
    </tr>
	<tr>
      <td> laboratorio_nombre </td>
      <td>INTEGER | NULL</td>
      <td>nombre del supervisor de laboratorio </td>
    </tr>
	<tr>
      <td> supervisor_laboratorio </td>
      <td>INTEGER | NULL</td>
      <td>nombre del supervisor de laboratorio </td>
    </tr>
	<tr>
      <td> mandante_id </td>
      <td>INTEGER | NULL</td>
      <td>Ide del mandante de la solicitud</td>
    </tr>
	<tr>
      <td> mandante_nombre </td>
      <td>INTEGER | NULL</td>
      <td>nombre del mandante de la solicitud</td>
    </tr>
	<tr>
      <td> supervisor_mandante </td>
      <td>INTEGER | NULL</td>
      <td>nombre del supervisor del mandante de la solicitud</td>
    </tr>
	<tr>
      <td> fecha_inicio_contrato </td>
      <td>INTEGER | NULL</td>
      <td>fecha de inicio del contrato de la solicitud</td>
    </tr>
	<tr>
      <td> fecha_termino_contrato </td>
      <td>INTEGER | NULL</td>
      <td>fecha de termino del contrato de la solicitud</td>
    </tr>
	<tr>
      <td> entidad </td>
      <td>INTEGER | NULL</td>
      <td> nombre de la entidad que realizó la solicitud</td>
    </tr>
	<tr>
      <td> ent_id </td>
      <td>INTEGER | NULL</td>
      <td> Ide de la entidad que realizó la solicitud</td>
    </tr>
	<tr>
      <td> est_label </td>
      <td>STRING | NULL</td>
      <td>Representación textual de la clase (css) a utilizar en el label de la solicitud</td>
    </tr>
      </tbody>
</table>

###### JSON

```javascript
{
    "status": 200,
    "results": [
        {
            "id": 69,
            "ent_id": 2407,
            "entidad": "Laboratorio de Control Técnico Llay-Llay Ltda.",
            "est_id": 5,
            "est_label": "label-warning",
            "est_nombre": "EN REVISIÓN",
            "num_contrato": "123123",
            "elaborador": 2408,
            "fecha_elaboracion": "01/01/2019",
            "fecha_faena": "29/01/2019",
            "guardado_revision": 0,
            "guardado_aprobacion": 0,
            "fecha_revision": null,
            "fecha_aprobacion": null,
            "contratista_id": 4966,
            "contratista_nombre": "Ingenieria Ava Montajes",
            "supervisor_contratista": "MILLARAY  OLIVARES",
            "laboratorio_id": 2407,
            "laboratorio_nombre": "Laboratorio de Control Técnico Llay-Llay Ltda.",
            "supervisor_laboratorio": "SEBASTIÁN FELIPE FERNÁNDEZ GÓMEZ",
            "mandante_id": 21,
            "mandante_nombre": "CODELCO - ANDINA",
            "supervisor_mandante": "CAROLINA ARAYA",
            "fecha_inicio_contrato": "01/01/2019",
            "fecha_termino_contrato": "31/01/2019"
        }
    ]
}

```


## PUT

### URL DE SOLICITUD
**URL**: http://159.89.47.120/radia/request-revision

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
		revisar (utilizado cuando el documento se marca como revisado y se envia a la lista de aprobación)
		</li>
		<li>
		rechazar (marca como rechazado el documento y se quita del listado de revisión)
		</li>
		<li>
		devolver (marca el document con estado de "solicitud de mejoras")
		</li>
	</ul>
	</li>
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
{
    "status": 201,
    "results": {
        "respuesta": 1,
        "message": "revisado con éxito"
    }
}
```
