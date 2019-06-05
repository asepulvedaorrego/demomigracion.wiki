# SERVICIO: APRUEBA - CHARLAS TEMA ESPECÍFICO

**URL**: https://apiv1.ecosistemavalora.com/aprueba/charlas-specific-topic

El servicio **CHARLAS TEMA ESPECÍFICO** permite obtener los temas específicos asociados a una empresa y/o a un tema general indicado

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
      <td>companyId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide de la empresa de la cual se quieren obtener los datos</td>
    </tr>
    <tr>
      <td>generalTopicId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide del tema general al cual debe estar asociado el tema específico</td>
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
      <td>Lista con los temas específicos en base a la compañia y al tema general especificado</td>
    </tr>
       </tbody>
</table>

###### RESULTS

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
      <td>generalTopicId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Id del tema general</td>
    </tr>
    <tr>
      <td>id</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Id del tema específico</td>
    </tr>
    <tr>
      <td>name</td>
      <td>STRING</td>
      <td>SI</td>
      <td>nombre del tema específico</td>
    </tr>
  </tbody>
</table>
###### JSON

```javascript
{
    "status": 200,
    "results": [
        {
            "id": 41,
            "name": "INTRODUCCIÓN A LOS EPP",
            "generalTopicId": 7
        }
    ]
}