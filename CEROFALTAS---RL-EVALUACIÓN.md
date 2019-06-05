# SERVICIO: CEROFALTAS - RL EVALUACIÓN

**URL**: https://apiv1.ecosistemavalora.com/cerofaltas/evaluation/

## SOLICITUDES
<table>
  <tbody>
    <tr>
      <td>
        <code><a href="#post">POST</a></code>
      </td>
      <td>
        Permite realizar evaluacion de articulo legal
      </td>
    </tr>
  </tbody>
</table>

## POST

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/cerofaltas/evaluation/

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
        <p>Campo que contiene un json encode o serialize con los <a href="#fields">fields</a> que se desean guardar en el sistema. Si el guardado fue satisfactorio, el sistema retorna un status code 201 Created.</p>
<p>Existen campos obligatorios para realizar la petición:
<ul>
<li>companyId (Id de la empresa donde esta logeado el author de la evaluacion)</li>
<li>companyIdParent (Id de la empresa que se esta evaluando)</li>
<li>authorId (Id del usuario logeado)</li>
<li>legalBodyId (Id del cuerpo legal seleccionado para evaluar)</li>
<li>legalArticleId (Id del articulo legal seleccionado para evaluar)</li>
<li>answerId (Id de la respuesta dada para la evaluacion)</li>
<li>isAVerifier (campo que define si el usuario es verificador o si su evaluacion debe ser verificada posteriormente su valor es "true" o "false")</li>
<li>origin (el valor de este campo siempre debe ser 1)</li>
</ul>
</p>
<p>Existen campos opcionales para realizar la petición:
<ul>
<li>dateEvidencePending (fecha limite para presentar la evidencia pendiente)</li>
<li>commentText (comentario de la evaluación)</li>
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
