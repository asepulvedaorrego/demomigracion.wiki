# SERVICIO: CEROFALTAS - RCA QUERY EVALUATION

**URL**: https://apiv1.ecosistemavalora.com/cerofaltasrca/query-evaluation

El servicio **QUERY EVALUATION** permite obtener los RCA asociados a una empresa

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
      <td>specificTopicId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide del tema específico  al cual pertenece el cuerpo legal</td>
    </tr>
    <tr>
      <td>areaTopicId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide del area al cual hace referencia el cuerpo legal</td>
    </tr>
    <tr>
      <td>criticalityId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide de criticidad con el cual se verifica que el RCA contenga considerandos</td>
    </tr>
    <tr>
      <td>fulfillmentId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide del cumplimiento del rca</td>
    </tr>
    <tr>
      <td>periodicityId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide de la periodicidad</td>
    </tr>
    <tr>
      <td>stageId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>fase en la cual se encuentra el RCA</td>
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
      <td>Lista con los temas específicos en base al tema general indicado</td>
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
      <td>companyId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide de la empresa asociada al cuerpo legal</td>
    </tr>
    <tr>
      <td>id</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>id del RCA</td>
    </tr>
    <tr>
      <td>number</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>numero del RCA</td>
    </tr>
    <tr>
      <td>name</td>
      <td>STRING</td>
      <td>SI</td>
      <td>Nombre del rca</td>
    </tr>
    <tr>
      <td>stageId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>id de la fase del rca</td>
    </tr>
    <tr>
      <td>stageName</td>
      <td>STRING</td>
      <td>SI</td>
      <td>Nombre del fase del rca</td>
    </tr>
    <tr>
      <td>generalTopicId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide del tema general al cual pertenece el cuerpo legal</td>
    </tr>
    <tr>
      <td>specificTopicId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide del tema especifica a la cual pertenece el cuerpo legal </td>
    </tr>
    <tr>
      <td>areaTopicId</td>
      <td>INTEGER|NULL</td>
      <td>SI</td>
      <td>Ide de area a la cual pertenece el cuerpo legal</td>
    </tr>
    <tr>
      <td>haveItems</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Variable que muestra si el rca contiene considerandos en base a la criticidad (criticalId), perdiodicidad (periodicity) e Ide del cumplimiento (fullfillId)</td>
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
            "id": 200,
            "number": "XEGM-001",
            "name": "COMPROMISO AMBIENTAL XEGM-001",
            "stageId": 2,
            "stageName": "EN CONSTRUCCIÓN",
            "generalTopicId": 8,
            "specificTopicId": 20,
            "areaTopicId": 97,
            "haveItems": 3
        },
        {
            "companyId": 1,
            "id": 141,
            "number": "PRUCAR-001",
            "name": "PRUEBA CARGA MASIVA 001",
            "stageId": 2,
            "stageName": "EN CONSTRUCCIÓN",
            "generalTopicId": 8,
            "specificTopicId": 20,
            "areaTopicId": 97,
            "haveItems": 24
        }
    ]
}