# SERVICIO: CEROFALTAS - RCA EVALUACIÓN

**URL**: https://apiv1.ecosistemavalora.com/cerofaltasrca/evaluation

## SOLICITUDES
<table>
  <tbody>
    <tr>
      <td>
        <code><a href="#post">POST</a></code>
      </td>
      <td>
        Permite realizar evaluación de un considerando de un RCA
      </td>
    </tr>
  </tbody>
</table>

## POST

### URL DE SOLICITUD

https://apiv1.ecosistemavalora.com/cerofaltasrca/evaluation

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
      <td>Ide EMPRESA principal del usuario para validación de token</td>
    </tr>
    <tr>
      <td>
        <code>data</code>
      </td>
      <td>
        <p>String</p>
      </td>
      <td>
        <p>Campo que contiene un json encode o serialize con los <a href="#fields">fields</a> que se desean guardar en el sistema. Si el guardado fue satisfactorio, el sistema retorna un status code 201 Created.</p>
<p>Existen campos obligatorios para realizar la petición:
<ul>
<li>companyId (Id de la empresa donde esta logeado el author de la evaluacion)</li>
<li>percentageValue (valor del cumplimiento de la evaluación)</li>
<li>stageEvaluationId (ID de la fase en que se realiza la evaluación)</li>
<li>authorId (Id de quien realiza la evaluación)</li>
<li>optionId (Id del cumplimiento seleccionado en la evaluacion)</li>
<li>stageId (Id la fase del considerando)</li>
<li>datePending (fecha limite para presentar la evidencia pendiente)</li>
<li>consideringId (ID del CONSIDERANDO)</li>
<li>rcaId (ID del RCA al cual pertenece el CONSIDERANDO)</li>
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
  "evaluationId": 9999
}
```
