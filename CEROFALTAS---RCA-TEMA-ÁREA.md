# SERVICIO: CEROFALTAS - RCA TEMA ÁREA

**URL**: https://apiv1.ecosistemavalora.com/cerofaltasrca/area-topic

El servicio **TEMA ÁREA** permite obtener los temas área asociados a una empresa y bajo un tema general y uno especifico en particular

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
      <td>SI</td>
      <td>Ide del tema específico del cual se quieren obtener los temas área</td>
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
      <td>id</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Id del tema area</td>
    </tr>
    <tr>
      <td>companyId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Id de la empresa a la cual pertenece el tema específico</td>
    </tr>
    <tr>
      <td>generalTopicId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Id del tema general</td>
    </tr>
    <tr>
      <td>specificTopicId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Id del tema específico</td>
    </tr>
    <tr>
      <td>areaTopicName</td>
      <td>STRING</td>
      <td>SI</td>
      <td>nombre del tema área</td>
    </tr>
   </tbody>
</table>


###### JSON

```javascript
{
    "status": 200,
    "results": [
        {
            "id": 97,
            "companyId": 1,
            "generalTopicId": 8,
            "specificTopicId": 20,
            "areaTopicName": "CALIDAD DEL AIRE"
        }
    ]
}