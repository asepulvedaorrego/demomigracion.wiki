# SERVICIO: CEROFALTAS - RL ARTICULOS LEGALES

**URL**: https://apiv1.ecosistemavalora.com/cerofaltas/legalarticle/

El servicio **ARTICULOS LEGALES** permite obtener los artículos legales en base a un cuerpo legal 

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
      <td>Ide de la compania a la cual estan asociados los articulos legales</td>
    </tr>
    <tr>
      <td>idCriterionTrunk</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide del baúl de criterios al cual estan estan asociados los criterios de los articulos legales</td>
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
      <td>Lista con los articulos legales en base al cuerpo legal indicado</td>
    </tr>
    <tr>
      <td>result | idCriterionTrunk </td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ids del baúl asociado al artículo</td>
    </tr>
    <tr>
      <td>result | flowId</td>
      <td>STRING</td>
      <td>SI</td>
      <td>Ide estado de la evaluación</td>
    </tr>
    <tr>
      <td>result | flowText</td>
      <td>STRING</td>
      <td>SI</td>
      <td>estado de la evaluación descríto como string</td>
    </tr>
    <tr>
      <td>result | percentageId</td>
      <td>STRING</td>
      <td>SI</td>
      <td>Ide estado del artículo</td>
    </tr>
    <tr>
      <td>result | percentageText</td>
      <td>STRING</td>
      <td>SI</td>
      <td>estado del artículo descrito como string</td>
    </tr>
    <tr>
      <td>result | obligatoryArticleId </td>
      <td>STRING</td>
      <td>SI</td>
      <td> *** falta información para completar la descripción *** </td>
    </tr>
    <tr>
      <td>result | configIdLegalArticle</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>configId del artículo legal</td>
    </tr>
    <tr>
      <td>result | id </td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ids del artículo legal</td>
    </tr>
    <tr>
      <td>result | number</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>numero del artículo legal</td>
    </tr>
    <tr>
      <td>result | text</td>
      <td>STRING</td>
      <td>SI</td>
      <td>Descripcion completa del artículo legal</td>
    </tr>
    <tr>
      <td>result | textShort</td>
      <td>STRING</td>
      <td>SI</td>
      <td>Extracto de la descripción del artículo legal</td>
    </tr>
    <tr>
      <td>result | criticalityId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide de la criticidad del artículo legal</td>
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
            "flowId": 12108,
            "flowText": "EVALUADO",
            "percentageId": 12112,
            "percentageText": "CUMPLE",
            "obligatoryArticleId": 1,
            "configIdLegalArticle": 114751,
            "id": 4789,
            "number": 155,
            "text": "Artículo 155°.- Las reclamaciones se deducirán ante el Juzgado de Letras de turno de Mayor         Cuantía en Lo Civil del departamento en que estuviere situado el inmueble y la substanciación de ellas se someterá a los trámites del juicio sumario.",
            "textShort": "Artículo 155°.- Las reclamaciones se deducirán ante el Juzgado de Letras de turno de Mayor Cuantía en Lo Civil del departamento en que estuviere situado el inmueble y la substanciación de ellas se someterá a los trámites del juicio sumario.[...]",
            "criticalityId": 1
        }
    ]
}