# SERVICIO: CEROFALTAS - RL PERIODICIDAD

**URL**: https://apiv1.ecosistemavalora.com/cerofaltas/periodicity/

El servicio **PERIODICIDAD** permite obtener las periodicidades disponibles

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
      <td>ARRAY|BOOLEAN</td>
      <td>SI</td>
      <td>Lista con las periodicidades disponibles</td>
    </tr>
    <tr>
      <td>result | id</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ids de la periodicidad</td>
    </tr>
    <tr>
      <td>result | name</td>
      <td>STRING</td>
      <td>SI</td>
      <td>nombre de la periodicidad</td>
    </tr>
      </tbody>
</table>

###### JSON

```javascript
{
    "status": 200,
    "results": [
        {
            "id": 1,
            "name": "DIARIO"
        },
        {
            "id": 2,
            "name": "SEMANAL"
        },
        {
            "id": 3,
            "name": "MENSUAL"
        },
        {
            "id": 4,
            "name": "TRIMESTRAL"
        },
        {
            "id": 5,
            "name": "SEMESTRAL"
        },
        {
            "id": 6,
            "name": "ANUAL"
        },
        {
            "id": 11,
            "name": "BIANUAL"
        },
        {
            "id": 12,
            "name": "TRIANUAL"
        },
        {
            "id": 13,
            "name": "ÚNICA VEZ"
        },
        {
            "id": 14,
            "name": "CADA VEZ QUE OCURRA"
        }
    ]
}