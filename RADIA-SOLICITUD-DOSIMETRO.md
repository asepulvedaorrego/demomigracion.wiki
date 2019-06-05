# SERVICIO: RADIA - SOLICITUD DOSIMETRO

**URL**: https://api.alexis/radia/dosimeter-request

El servicio **DOSIMETER-REQUEST** permite obtener las solicitudes de dosímetro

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
      <td>id_poe</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide de usuario con perfil POE para obtención de sus solicitudes</td>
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
      <td>ARRAY|BOOLEAN</td>
      <td>SI</td>
      <td>Lista con las solicitudes de dosímetros</td>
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
      <td>id_laboratorio</td>
      <td>INTEGER</td>
      <td>Ids del laboratorio al cual se le realiza la solicitud</td>
    </tr>
    <tr>
      <td> id_trabajador </td>
      <td>INTEGER</td>
      <td>Ide de usuario que genera la solicitud</td>
    </tr>
    <tr>
      <td>id_motivo</td>
      <td>INTEGER</td>
      <td>Ide de motivo por el cual se realiza la solicitud</td>
    </tr>
    <tr>
      <td>comentario</td>
      <td>STRING | NULL</td>
      <td>comentario asociado a la solicitud</td>
    </tr>
    <tr>
      <td> id_anomalia </td>
      <td>INTEGER | NULL</td>
      <td></td>
    </tr>
    <tr>
      <td> asignado_anomalia </td>
      <td>INTEGER | NULL</td>
      <td>usuario que asignó la anomalía a la solicitud</td>
    </tr>
    <tr>
      <td> fecha_anomalia </td>
      <td>STRING | NULL</td>
      <td>comentario asociado a la solicitud</td>
    </tr>
    <tr>
      <td> comentario_anomalia </td>
      <td>STRING | NULL</td>
      <td>comentario asociado de la anomalía</td>
    </tr>
    <tr>
      <td> asignado_solicitud </td>
      <td>INTEGER</td>
      <td>usuario que genera la solicitud</td>
    </tr>
    <tr>
      <td> fecha_solicitud </td>
      <td>INTEGER</td>
      <td>fecha en que se realizó la solicitud</td>
    </tr>
    <tr>
      <td> id_poe </td>
      <td>INTEGER</td>
      <td>Ide de poe al cual se le está asignando el dosimetro</td>
    </tr>
	<tr>
      <td> id_dos </td>
      <td>INTEGER</td>
      <td>id del dosímetro asociado a la solicitud</td>
    </tr>
	<tr>
      <td> id_dos_antiguo </td>
      <td>INTEGER | NULL</td>
      <td>id del dosímetro previamente asignado, null en caso de no tener un dosimetro previo</td>
    </tr>
	<tr>
      <td> estado </td>
      <td>INTEGER</td>
      <td>estado de la solicitud</td>
    </tr>
	<tr>
      <td> estado_antiguo </td>
      <td>INTEGER | NULL</td>
      <td></td>
    </tr>
      </tbody>
</table>

###### JSON

```javascript
{
    "status": 200,
    "results": [
        {
            "id": 472,
            "id_laboratorio": 1,
            "id_trabajador": 918,
            "id_motivo": 3,
            "comentario": null,
            "id_anomalia": null,
            "asignado_anomalia": null,
            "fecha_anomalia": null,
            "comentario_anomalia": null,
            "asignado_solicitud": 918,
            "fecha_solicitud": "2018-10-29 14:05:43",
            "id_poe": 406,
            "id_dos": 725,
            "id_dos_antiguo": null,
            "estado": 13,
            "estado_antiguo": null
        }
    ]
}