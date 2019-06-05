# SERVICIO: CEROFALTAS - RCA QUERY EVALUATION ARTICLE

**URL**: https://apiv1.ecosistemavalora.com/cerofaltasrca/query-evaluation-article

El servicio **QUERY EVALUATION ARTICLE** permite obtener los considerandos de un RCA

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
      <td>rcaId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide del RCA al cual pertenecen los considerandos a obtener</td>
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
      <td>Lista con los considerandos obtenidos en base a los filtros aplicados</td>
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
      <td>Id del CONSIDERANDO</td>
    </tr>
    <tr>
      <td>number</td>
      <td>INTEGER | STRING</td>
      <td>SI</td>
      <td>Número del considerando puede ser por ejemplo 3(int) o "3 inciso 4º" (string)</td>
    </tr>
    <tr>
      <td>description</td>
      <td>STRING</td>
      <td>SI</td>
      <td>Descripción completa del considerando</td>
    </tr>
    <tr>
      <td>descriptionShort</td>
      <td>STRING</td>
      <td>SI</td>
      <td>Extracto de la descripción del considerando</td>
    </tr>
    <tr>
      <td>text</td>
      <td>STRING | NULL</td>
      <td>SI</td>
      <td>texto referente al considerando, puede venir nulo en caso de que el considerando no este configurado</td>
    </tr>
    <tr>
      <td>criticalityId</td>
      <td>INTEGER | NULL</td>
      <td>SI</td>
      <td>Id de la criticidad del considerando, puede venir nulo en caso de que el considerando no este configurado</td>
    </tr>
    <tr>
      <td>criticalityName</td>
      <td>STRING | NULL</td>
      <td>SI</td>
      <td>criticidad en tipo texto del considerando, puede venir nulo en caso de que el considerando no este configurado</td>
    </tr>
    <tr>
      <td>generalTopicId</td>
      <td>INTEGER | NULL</td>
      <td>SI</td>
      <td>tema general al cual pertenece el considerando, puede venir nulo en caso de que el considerando no este configurado</td>
    </tr>
    <tr>
      <td>specificTopicId</td>
      <td>INTEGER | NULL</td>
      <td>SI</td>
      <td>tema específico al cual pertenece el considerando, puede venir nulo en caso de que el considerando no este configurado</td>
    </tr>
    <tr>
      <td>areaTopicId</td>
      <td>INTEGER | NULL</td>
      <td>SI</td>
      <td>Ide de area a la cual pertenece el considerando, puede venir nulo en caso de que el considerando no este configurado</td>
    </tr>
    <tr>
      <td>stageIdCurrent</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Id del estado del considerando</td>
    </tr>
    <tr>
      <td>stageNameCurrent</td>
      <td>STRING</td>
      <td>SI</td>
      <td>estado en tipo texto del considerando</td>
    </tr>
    <tr>
      <td>stageIdOthersId</td>
      <td>INTEGER | NULL</td>
      <td>SI</td>
      <td>Id de las fases en la cual aplica este considerando, puede venir nulo en caso de que el considerando no este configurado</td>
    </tr>
    <tr>
      <td>stageIdOthersName</td>
      <td>STRING | NULL</td>
      <td>SI</td>
      <td>Fases en tipo texto a las cuales pertenece el considerando, puede venir nulo en caso de que el considerando no este configurado</td>
    </tr>
    <tr>
      <td>rcaId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>ID del rca al cual pertenece el considerando</td>
    </tr>
    <tr>
      <td>isEvaluable</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>estado que define si el considerando es evaluable (0.- false / 1.- true)</td>
    </tr>
    <tr>
      <td>fulfillmentId</td>
      <td>INTEGER | NULL</td>
      <td>SI</td>
      <td>Id del cumplimiento del considerando, puede venir nulo en caso de que el considerando no este configurado</td>
    </tr>
    <tr>
      <td>fulfillmentText</td>
      <td>STRING</td>
      <td>SI</td>
      <td>cumplimiento del considerando en tipo texto</td>
    </tr>
    <tr>
      <td>phaseId</td>
      <td>INTEGER | NULL</td>
      <td>SI</td>
      <td>Id del estado de la evaluación del considerando, puede venir nulo en caso de que el considerando no este configurado</td>
    </tr>
    <tr>
      <td>phaseText</td>
      <td>STRING</td>
      <td>SI</td>
      <td>estado de la evaluacion del considerando en tipo texto</td>
    </tr>
    <tr>
      <td>evaluationFlowId</td>
      <td>STRING | NULL</td>
      <td>SI</td>
      <td>Id del flujo de evaluacion del considerando, puede venir nulo en caso de que el considerando no este configurado</td>
    </tr>
    <tr>
      <td>evaluationVerifyId</td>
      <td>INTEGER | NULL</td>
      <td>SI</td>
      <td>ID de verificacion de la evaluacion del considerando, puede venir nulo en caso de que el considerando no este configurado</td>
    </tr>
      </tbody>
</table>

###### JSON

```javascript
{
    "status": 200,
    "results": [
         {
            "id": 9726,
            "number": 1,
            "description": "001. Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo.",
            "descriptionShort": "001. Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo.[...]",
            "text": null,
            "criticalityId": 3,
            "criticalityName": "ALTA",
            "generalTopicId": 8,
            "specificTopicId": 20,
            "areaTopicId": 97,
            "stageIdCurrent": 1,
            "stageNameCurrent": "VIGENTE",
            "stageIdOthersId": "2,3,4",
            "stageIdOthersName": "EN CONSTRUCCIÓN,EN OPERACIÓN,EN FASE DE CIERRE",
            "rcaId": 200,
            "isEvaluable": 1,
            "fulfillmentId": 2,
            "fulfillmentText": "NO CUMPLE",
            "phaseId": 2,
            "phaseText": "EVALUADO",
            "evaluationFlowId": null,
            "evaluationVerifyId": 117
        },
        {
            "id": 1268,
            "number": 1,
            "description": "blanco blanco",
            "descriptionShort": "blanco blanco[...]",
            "text": null,
            "criticalityId": null,
            "criticalityName": null,
            "generalTopicId": null,
            "specificTopicId": null,
            "areaTopicId": null,
            "stageIdCurrent": 1,
            "stageNameCurrent": "VIGENTE",
            "stageIdOthersId": null,
            "stageIdOthersName": null,
            "rcaId": 40,
            "isEvaluable": 1,
            "fulfillmentId": null,
            "fulfillmentText": "NO EVALUADO AUN",
            "phaseId": null,
            "phaseText": "NO EVALUADO AUN",
            "evaluationFlowId": null,
            "evaluationVerifyId": null
        }
    ]
}