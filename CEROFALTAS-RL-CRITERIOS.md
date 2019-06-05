# SERVICIO: CEROFALTAS - RL CRITERIOS

**URL**: https://apiv1.ecosistemavalora.com/cerofaltas/criterion/

## SOLICITUDES
<table>
  <tbody>
    <tr>
      <td>
        <code><a href="#get">GET</a></code>
      </td>
      <td>
        Obtiene los criterios de un articulo a evaluar
      </td>
    </tr>
    <tr>
      <td>
        <code><a href="#post">POST</a></code>
      </td>
      <td>
        Permite adjuntar la evidencia por criterio en cada evaluación.
      </td>
    </tr>
  </tbody>
</table>

## GET

El servicio **CRITERIOS** permite obtener los criterios disponibles por articulo legal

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
      <td>SÍ</td>
      <td>Ide EMPRESA de la cual se esta evaluando</td>
    </tr>
    <tr>
      <td>legalBodyConfigId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>configId perteneciente al cuerpo legal al que pertenece el/los criterio solicitado</td>
    </tr>
    <tr>
      <td>percentageText</td>
      <td>STRING</td>
      <td>NO</td>
      <td>texto de cumplimiento al que corresponde el/los criterio solicitado</td>
    </tr>
    <tr>
      <td>flowText</td>
      <td>STRING</td>
      <td>NO</td>
      <td>Texto de etapa a la cual esta asociado el/los criterio solicitado</td>
    </tr>
    <tr>
      <td>criticalityId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>criticidad a la que pertenece el/los criterios solicitado</td>
    </tr>
    <tr>
      <td>areaTopicId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide. de area a la que pertenece el/los criterios solicitado</td>
    </tr>
    <tr>
      <td>specificTopicId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide. de tema específico al que pertenece el/los criterios solicitado</td>
    </tr>
    <tr>
      <td>generalTopicId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide de tema general al que pertenece el/los criterios solicitado</td>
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
      <td>ARRAY</td>
      <td>SI</td>
      <td>Lista con los criterios en base al articulo legal indicado</td>
    </tr>
    <tr>
      <td>result | idCriterionTrunk </td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide del criterio</td>
    </tr>
    <tr>
      <td>result | description</td>
      <td> STRING </td>
      <td>SI</td>
      <td>descripción del criterio listado </td>
    </tr>
    <tr>
      <td>result | note </td>
      <td>STRING</td>
      <td>SI</td>
      <td> **falta información para documentación**</td>
    </tr>
    <tr>
      <td>result | typeId </td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide del tipo de criterio</td>
    </tr>
    <tr>
      <td>result | needDocumentId </td>
      <td>STRING</td>
      <td>SI</td>
      <td>descripción del criterio</td>
    </tr>
    <tr>
      <td>result | typeName</td>
      <td>STRING</td>
      <td>SI</td>
      <td>tipo de criterio</td>
    </tr>
    <tr>
      <td>result | needDocumentId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Indicador para saber si el criterio necesita evidencia para ser evaluado</td>
    </tr>
    <tr>
      <td>result | needDocumentName </td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Descripción de la necesidad de documento</td>
    </tr>
    <tr>
      <td>result | companyId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ids de la empresa a la cual corresponde el criterio</td>
    </tr>
   <tr>
      <td>result | criticalityId </td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ids de la criticidad del criterio</td>
    </tr>
    <tr>
      <td>result | criticalityName </td>
      <td>STRING</td>
      <td>SI</td>
      <td>Descripción asociada al id de criticidad del criterio</td>
    </tr>
    <tr>
      <td>result | flowId </td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ids de la etapa del criterio</td>
    </tr>
    <tr>
      <td>result | flowText </td>
      <td>STRING</td>
      <td>SI</td>
      <td>descripción de la etapa en la que se encuetra el criterio</td>
    </tr>
    <tr>
      <td>result | percentageId </td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide de cumplimiento del criterio</td>
    </tr>
    <tr>
      <td>result | percentageText </td>
      <td>STRING</td>
      <td>SI</td>
      <td>descripcion de cumplimiento asociado al criterio</td>
    </tr>
    <tr>
      <td>result | legalBodyConfigId </td>
      <td> INTEGER </td>
      <td>SI</td>
      <td>configId asociado del cuerpo legal del criterio</td>
    </tr>
    <tr>
      <td>result | legalBodyNumber </td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Numero del cuerpo legal asociado al criterio (no corresponde al id del cuerpo lega, sino al campo de nombre number)</td>
    </tr>
    <tr>
      <td>result | legalBodyNumber </td>
      <td>STRING</td>
      <td>SI</td>
      <td>Descripción del cuerpo legal al cual pertenece el criterio</td>
    </tr>
    <tr>
      <td>result | generalTopicId </td>
      <td>STRING</td>
      <td>SI</td>
      <td>Id del tema general al cual pertenece el criterio</td>
    </tr>
    <tr>
      <td>result | specificTopicId </td>
      <td>STRING</td>
      <td>SI</td>
      <td>Id del tema específico al cual pertenece el criterio</td>
    </tr>
    <tr>
      <td>result | areaTopicId </td>
      <td>STRING</td>
      <td>SI</td>
      <td>Id del area al cual pertenece el criterio</td>
    </tr>
      </tbody>
</table>

###### JSON

```javascript
{
    "status": 200,
    "results": [
        {
            "idCriterionTrunk": 3,
            "description": "Contar con resolución de Informe Favorable para la construcción del MINVU y/o del SAG (ex- CUS)",
            "note": "--",
            "typeId": 1,
            "typeName": "OBLIGATORIO",
            "needDocumentId": 1,
            "needDocumentName": "SI",
            "companyId": 1,
            "criticalityId": 4,
            "criticalityName": "CRITICA",
            "flowId": 12130,
            "flowText": "POR VERIFICAR",
            "percentageId": 12110,
            "percentageText": "CUMPLE",
            "legalBodyConfigId": 8895,
            "legalBodyNumber": 458,
            "legalBodyName": "(*) APRUEBA NUEVA LEY GENERAL DE URBANISMO Y CONSTRUCCIONES",
            "generalTopicId": 8,
            "specificTopicId": 31,
            "areaTopicId": null
        }
    ]
}
```

## POST

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/cerofaltas/criterion/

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
<li>criterionId (Id del criterion evidenciado)</li>
<li>fileRoute (URL de la evidencia)</li>
<li>commentText (comentario realizado para la evidencia)</li>
<li>evaluationId (Id de la evaluation a la cual pertenece esta evidencia)</li>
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
