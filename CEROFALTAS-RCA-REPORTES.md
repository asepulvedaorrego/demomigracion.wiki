# SERVICIO: CEROFALTAS - RCA REPORTES

**URL**: https://159.89.47.120/cerofaltasrca/report-rca/

El servicio **REPORTES RCA** permite obtener los datos para la generación de reportes por empresa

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
      <td>Ide EMPRESA a consultar</td>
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
      <td> tAR </td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>ARTÍCULOS TOTALES</td>
    </tr>
    <tr>
      <td> tAREvaluatedInNumber </td>
      <td>STRING</td>
      <td>SI</td>
      <td>ARTÍCULOS EVALUADOS</td>
    </tr>
    <tr>
      <td> tAREvaluatedInPercentage </td>
      <td>STRING</td>
      <td>SI</td>
      <td>ARTÍCULOS EVALUADOS en %</td>
    </tr>
    <tr>
      <td> tARNotEvaluatedInNumber </td>
      <td>STRING</td>
      <td>SI</td>
      <td>ARTÍCULOS NO EVALUADOS</td>
    </tr>
    <tr>
      <td> tARNotEvaluatedInPercentage </td>
      <td>STRING</td>
      <td>SI</td>
      <td>ARTÍCULOS NO EVALUADOS en %</td>
    </tr>
    <tr>
      <td> tARMeetEvaluatedInNumber </td>
      <td>STRING</td>
      <td>SI</td>
      <td>ARTÍCULOS CUMPLE</td>
    </tr>
    <tr>
      <td> tARMeetEvaluatedInPercentage </td>
      <td>STRING</td>
      <td>SI</td>
      <td>ARTÍCULOS CUMPLE en %</td>
    </tr>
    <tr>
      <td> tARDoesNotMeetEvaluatedInNumber </td>
      <td>STRING</td>
      <td>SI</td>
      <td>ARTÍCULOS NO CUMPLE</td>
    </tr>
    <tr>
      <td> tARDoesNotMeetEvaluatedInPercentage </td>
      <td>STRING</td>
      <td>SI</td>
      <td>ARTÍCULOS NO CUMPLE %</td>
    </tr>
    <tr>
      <td>tARAssessedWithoutExpressingEvaluatedInNumber</td>
      <td>STRING</td>
      <td>SI</td>
      <td>ARTÍCULOS SIN MANIFESTAR</td>
    </tr>
    <tr>
      <td>tARAssessedWithoutExpressingEvaluatedInPercentage</td>
      <td>STRING</td>
      <td>SI</td>
      <td>ARTÍCULOS SIN MANIFESTAR en %</td>
    </tr>
    <tr>
      <td>tARNotEvaluatedPendingEvidenceInNumber</td>
      <td>STRING</td>
      <td>SI</td>
      <td>ARTÍCULOS PENDIENTE DE EVIDENCIA</td>
    </tr>
    <tr>
      <td>tARNotEvaluatedPendingEvidenceInPercentage</td>
      <td>STRING</td>
      <td>SI</td>
      <td>ARTÍCULOS PENDIENTE DE EVIDENCIA en %</td>
    </tr>
    <tr>
      <td>tARNotEvaluatedInTheFieldInNumber</td>
      <td>STRING</td>
      <td>SI</td>
      <td>--</td>
    </tr>
    <tr>
      <td>tARNotEvaluatedInTheFieldInPercentage</td>
      <td>STRING</td>
      <td>SI</td>
      <td>--</td>
    </tr>
    <tr>
      <td>tARNotEvaluatedWithoutCheckingInNumber</td>
      <td>STRING</td>
      <td>SI</td>
      <td>--</td>
    </tr>
    <tr>
      <td>tARNotEvaluatedWithoutCheckingInPercentage</td>
      <td>STRING</td>
      <td>SI</td>
      <td> -- </td>
    </tr>
      </tbody>
</table>
###### JSON

```javascript
{
    "status": 200,
    "results": {
        "tAR": 1632,
        "tAREvaluatedInNumber": 3,
        "tAREvaluatedInPercentage": "0%",
        "tARNotEvaluatedInNumber": 1629,
        "tARNotEvaluatedInPercentage": "100%",
        "tARMeetEvaluatedInNumber": 3,
        "tARMeetEvaluatedInPercentage": "100%",
        "tARDoesNotMeetEvaluatedInNumber": 0,
        "tARDoesNotMeetEvaluatedInPercentage": "0%",
        "tARAssessedWithoutExpressingEvaluatedInNumber": 0,
        "tARAssessedWithoutExpressingEvaluatedInPercentage": "0%",
        "tARNotEvaluatedPendingEvidenceInNumber": 2,
        "tARNotEvaluatedPendingEvidenceInPercentage": "0%",
        "tARNotEvaluatedInTheFieldInNumber": 0,
        "tARNotEvaluatedInTheFieldInPercentage": "0%",
        "tARNotEvaluatedWithoutCheckingInNumber": 1627,
        "tARNotEvaluatedWithoutCheckingInPercentage": "100%"
    }
}