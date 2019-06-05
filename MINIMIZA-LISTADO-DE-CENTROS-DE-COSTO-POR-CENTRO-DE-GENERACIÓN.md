# SERVICIO: MINIMIZA - LISTADO DE CENTROS DE COSTO POR CENTRO DE GENERACIÓN

**URL**: http://159.89.47.120/minimiza/cost-center-by-generation-center

El servicio **cost-center-by-generation-center** permite obtener los centros de costo asociados a un centro de generación.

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
      <td> generationCenterId </td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>centro de generación del cual se quieren filtrar los centro de costo</td>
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
      <td>Lista con las solicitudes de dosímetros</td>
    </tr>
      </tbody>
</table>

###### RESULTS

<table width="100%">
  <thead>
    <tr>
      <th>CAMPO</th>
      <th>TIPO</th>
      <th>COMENTARIO</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> costCenterId </td>
      <td>INTEGER</td>
      <td>Ids del centro de costo</td>
    </tr>
    <tr>
      <td> costCenterName </td>
      <td> STRING | NULL</td>
      <td>nombre del centro de costo </td>
    </tr>
    <tr>
      <td> generationCenterId </td>
      <td>INTEGER | NULL</td>
      <td> Id del centro de generación </td>
    </tr>
    <tr>
      <td> costCenterStatusId </td>
      <td>INTEGER | NULL</td>
      <td>estado del centro de costo 1.- activo 0.- inactivo</td>
    </tr>
    
      </tbody>
</table>

###### JSON

```javascript
{
    "status": 200,
    "results": [
        {
            "generationCenterId": 333,
            "costCenterId": 16,
            "costCenterName": "CA463",
            "costCenterStatusId": 1
        }
    ]
}