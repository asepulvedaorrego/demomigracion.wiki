# SERVICIO: CEROFALTAS - RCA FASES

**URL**: https://apiv1.ecosistemavalora.com/cerofaltasrca/stage

El servicio **STAGES** permite obtener las fases disponibles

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
      <td>Lista con las fases existentes</td>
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
      <td>Ids de la fase</td>
    </tr>
    <tr>
      <td>name</td>
      <td>STRING</td>
      <td>SI</td>
      <td>nombre de la fase</td>
    </tr>
    <tr>
      <td>statusId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>estado de la fase 1.- activo / 0 .- inactivo</td>
    </tr>
<tr>
      <td>originId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>id del origen de la fase</td>
    </tr>
      </tbody>
</table>

###### JSON

```javascript
{
    "status": 200,
    "results": [
        {
            "id": 5,
            "name": "CERRADO",
            "statusId": 1,
            "originId": 1
        },
        {
            "id": 2,
            "name": "EN CONSTRUCCIÓN",
            "statusId": 1,
            "originId": 1
        },
        {
            "id": 4,
            "name": "EN FASE DE CIERRE",
            "statusId": 1,
            "originId": 1
        },
        {
            "id": 3,
            "name": "EN OPERACIÓN",
            "statusId": 1,
            "originId": 1
        },
        {
            "id": 1,
            "name": "NO INICIADA",
            "statusId": 1,
            "originId": 1
        }
    ]
}