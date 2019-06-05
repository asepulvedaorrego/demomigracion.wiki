# SERVICIO: CEROFALTAS - RL CUERPOS LEGALES

**URL**: https://apiv1.ecosistemavalora.com/cerofaltas/legalbody/

El servicio **CUERPOS LEGALES** permite obtener los cuerpos legales asociados a una empresa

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
    <tr>
      <td>configId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>configId perteneciente al cuerpo legal</td>
    </tr>
    <tr>
      <td>generalTopicId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide del tema general al cual pertenece el cuerpo legal</td>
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
      <td>criticalId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide de criticidad con el cual se verifica que el cuerpo legal contenga articulos legales de esta criticidad</td>
    </tr>
    <tr>
      <td>answerId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide de la respuesta con el cual se verifica que el cuerpo legal contenga articulos legales del estado solicitado</td>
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
    <tr>
      <td>result | id</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ids del cuerpo legal</td>
    </tr>
    <tr>
      <td>result | companyId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide de la empresa asociada al cuerpo legal</td>
    </tr>
    <tr>
      <td>result | configId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Lista con los temas específicos en base al tema general indicado</td>
    </tr>
    <tr>
      <td>result | number</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>numero del cuerpo legal</td>
    </tr>
    <tr>
      <td>result | name</td>
      <td>STRING</td>
      <td>SI</td>
      <td>Nombre del cuerpo legal</td>
    </tr>
    <tr>
      <td>result | normativeName</td>
      <td>STRING</td>
      <td>SI</td>
      <td>Tipo de normativa del cuerpo legal</td>
    </tr>
    <tr>
      <td>result | generalTopicId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide del tema general al cual pertenece el cuerpo legal</td>
    </tr>
    <tr>
      <td>result | specificTopicId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide del tema especifica a la cual pertenece el cuerpo legal </td>
    </tr>
    <tr>
      <td>result | areaTopicId</td>
      <td>INTEGER|NULL</td>
      <td>SI</td>
      <td>Ide de area a la cual pertenece el cuerpo legal</td>
    </tr>
    <tr>
      <td>result | haveItems</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Variable que muestra si el cuerpo legal contiene articulos legales en base a la criticidad (criticalId) y estado de respuesta (awnserId)</td>
    </tr>
      </tbody>
</table>

###### JSON

```javascript
{
    "status": 200,
    "results": [
        {
            "id": 16,
            "companyId": 1,
            "configId": 2463,
            "number": 594,
            "name": "APRUEBA REGLAMENTO SOBRE CONDICIONES SANITARIAS Y AMBIENTALES BASICAS EN LOS LUGARES DE TRABAJO",
            "normativeName": "DECRETO SUPREMO",
            "generalTopicId": 1,
            "specificTopicId": 36,
            "areaTopicId": null,
            "haveItems": 1
        },
        {
            "id": 17,
            "companyId": 1,
            "configId": 2465,
            "number": 40,
            "name": "APRUEBA REGLAMENTO SOBRE PREVENCION DE RIESGOS PROFESIONALES.",
            "normativeName": "DECRETO SUPREMO",
            "generalTopicId": 1,
            "specificTopicId": 44,
            "areaTopicId": null,
            "haveItems": 13
        }
    ]
}