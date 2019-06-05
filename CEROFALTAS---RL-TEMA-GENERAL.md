# SERVICIO: CEROFALTAS - RL TEMA GENERAL

**URL**: https://apiv1.ecosistemavalora.com/cerofaltas/generaltopic/

El servicio **TEMA GENERAL** permite obtener los temas generales asociados a una empresa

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
      <td>Ide EMPRESA</td>
    </tr>
    <tr>
      <td>companyId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide de la empresa de la cual se quieren obtener los datos</td>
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
      <td>Lista con los temas generales por empresa con su id y nombre respectivo</td>
    </tr>
    <tr>
      <td>result | companyId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Id de la empresa a la cual pertenece el tema general</td>
    </tr>
    <tr>
      <td>result | generalTopicId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>id del tema general</td>
    </tr>
    <tr>
      <td>result | generalTopicName</td>
      <td>STRING</td>
      <td>SI</td>
      <td>nombre del tema general</td>
    </tr>
       </tbody>
</table>

###### JSON

```javascript
{
  "status": 200,
  "results": [
      {
          "companyId": 1,
          "generalTopicId": 1,
          "generalTopicName": "SEGURIDAD Y SALUD OCUPACIONAL"
      },
      {
          "companyId": 1,
          "generalTopicId": 8,
          "generalTopicName": "MEDIO AMBIENTE"
      },
      {
          "companyId": 1,
          "generalTopicId": 9,
          "generalTopicName": "ENERGÍA"
      }
  ]
}