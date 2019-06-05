# SERVICIO: CEROFALTAS - RCA FLOW

**URL**:  https://apiv1.ecosistemavalora.com/cerofaltasrca/flow

El servicio **FLOW** permite insertar un registro sobre el flujo de evaluación de un considerando, esto una vez realizada correctamente la evaluación y obteniendo el IdEvaluation de esta misma

## SOLICITUDES
<table>
  <tbody>
    <tr>
      <td>
        <code><a href="#post">POST</a></code>
      </td>
      <td>
        permite inserta un registro de flujo de evaluación realizada a un considerando
      </td>
    </tr>
  </tbody>
</table>

## POST

### URL DE SOLICITUD
  https://apiv1.ecosistemavalora.com/cerofaltasrca/flow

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
        <p>Campo que contiene un json encode o serialize con los <a href="#fields">fields</a> que se desean                 guardar en el sistema. Si el guardado fue satisfactorio, el sistema retorna un status code 201 Created.</p>
        <p>Existen campos obligatorios para realizar la petición:
           <ul>
               <li>commentText (Comentario)</li>
               <li>stageEvaluationId (Valor de la Etapa de la Evaluación, por ejemplo 1 = POR VERIFICAR, 2=VERIFICADO, etc.)</li>
               <li>authorId (Ide del Autor)</li>
               <li>optionId (Ide de la opción seleccionada)</li>
               <li>evaluationId (Ide de la evaluación que nace del parámetro OUT del SP insertEvaluation)</li>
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
  "status": 201
}
```
