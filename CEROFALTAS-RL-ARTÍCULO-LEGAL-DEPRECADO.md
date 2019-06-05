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
      <td>configIdLegalBody</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>configId perteneciente al cuerpo legal</td>
    </tr>
    <tr>
      <td>configIdLegalArticle</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>configId perteneciente al articulo legal</td>
    </tr>
    <tr>
      <td>criticalityId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide de la criticidad del articulo legal</td>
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
      <td>result | id</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ids del articulo legal</td>
    </tr>
    <tr>
      <td>result | configIdLegalBody</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>configId del cuerpo legal al cual pertenece el articulo legal</td>
    </tr>
    <tr>
      <td>result | configIdLegalArticle</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>configId del articulo legal</td>
    </tr>
    <tr>
      <td>result | number</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>numero del articulo legal</td>
    </tr>
    <tr>
      <td>result | text</td>
      <td>STRING</td>
      <td>SI</td>
      <td>Descripcion completa del articulo legal</td>
    </tr>
    <tr>
      <td>result | textShort</td>
      <td>STRING</td>
      <td>SI</td>
      <td>Extracto de la descripcion del articulo legal</td>
    </tr>
    <tr>
      <td>result | criticalityId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide de la criticidad del articulo legal</td>
    </tr>
    <tr>
      <td>result | percentageText</td>
      <td>STRING</td>
      <td>SI</td>
      <td>estado del articulo descrito como string</td>
    </tr>
    <tr>
      <td>result | flowText</td>
      <td>STRING</td>
      <td>SI</td>
      <td>estado de la evaluación descrito como string</td>
    </tr>
      </tbody>
</table>

###### JSON

```javascript
{
    "status": 200,
    "results": [
        {
            "configIdLegalBody": 2465,
            "configIdLegalArticle": 3626,
            "id": 28,
            "number": 22,
            "text": "ARTICULO 22º. Los empleadores deberán mantener los equipos y dispositivos técnicamente necesarios para reducir a niveles mlnimos los riesgos que puedan presentarse en los sitios de trabajo.",
            "textShort": "ARTICULO 22º. Los empleadores deberán mantener los equipos y dispositivos técnicamente necesarios para reducir a niveles mlnimos los riesgos que puedan presentarse en los sitios de trabajo.[...]",
            "criticalityId": 3,
            "percentageText": "NO EVALUADO AUN",
            "flowText": "POR VERIFICAR"
        }
    ]
}