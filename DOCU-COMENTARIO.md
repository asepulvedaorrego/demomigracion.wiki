# SERVICIO: DOCU COMENTARIO

**URL**: https://apiv1.ecosistemavalora.com/docu/comment

## SOLICITUDES
<table>
  <tbody>
    <tr>
      <td>
        <code><a href="#post">POST</a></code>
      </td>
      <td>
        Permite agregar un comentario  a un documento, obteniendo como respuesta el id del ultimo comentario
      </td>
    </tr>
  </tbody>
</table>

## POST

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/docu/comment/post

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
<li>authorId (Id del usuario que realiza el comentario)</li>
<li>state (estado actual del documento cuando se hizo el comentario)</li>
<li>commentText (comentario para el documento)</li>
<li>docId (Id de documento)</li>
<li>documentVersionId (Id del documento archivo)</li>
<li>authorName (nombre de quien realizó el comentario, false en caso de no tener nombre asociado)</li>
<li>authorImage (imagen de quien realizó el comentario, false en caso de no tener imagen asociada)</li>
<li>date (fecha de cuando fue realizado el comentario)</li>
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
    "commentId": 99999
}
```
