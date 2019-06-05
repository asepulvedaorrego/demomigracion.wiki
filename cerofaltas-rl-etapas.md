# SERVICIO: CEROFALTAS - RL ETAPAS

**URL**: https://api.alexis/cerofaltas/flow/

El servicio **ETAPAS** permite obtener las opciones disponibles por empresa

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
      <td>Lista con las opciones de etapas disponibles</td>
    </tr>
    <tr>
      <td>result | flowText</td>
      <td>STRING</td>
      <td>SI</td>
      <td>texto de la etapa</td>
    </tr>
      </tbody>
</table>

###### JSON

```javascript
{
    "status": 200,
    "results": [
        {
            "flowText": "POR EVALUAR"
        },
        {
            "flowText": "POR EVALUAR NUEVAMENTE"
        },
        {
            "flowText": "POR VERIFICAR"
        },
        {
            "flowText": "POR VERIFICAR TERRENO"
        },
        {
            "flowText": "EVALUADO"
        },
        {
            "flowText": "INFORMATIVO"
        }
    ]
}