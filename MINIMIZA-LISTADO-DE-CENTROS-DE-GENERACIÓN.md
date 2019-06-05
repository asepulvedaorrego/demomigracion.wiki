# SERVICIO: MINIMIZA - LISTADO DE CENTROS DE GENERACIÓN

**URL**: http://159.89.47.120/minimiza/generation-center

El servicio **generation-center** permite obtener los centros de generación asociados a una empresa en la plataforma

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
      <td>companyId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide de la empresa de la cual se quieren obtener los centros de generación</td>
    </tr>
    <tr>
      <td>statusId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide del estado en el que se encuentran los centros, se deja seteado en 1 para la aplicación para obtener los centros activos</td>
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
      <td>id</td>
      <td>INTEGER</td>
      <td>Ids del centro de generación</td>
    </tr>
    <tr>
      <td> name </td>
      <td> STRING | NULL</td>
      <td>nombre del centro de generación </td>
    </tr>
    <tr>
      <td> companyId </td>
      <td>INTEGER | NULL</td>
      <td>compañia a la que pertenece el centro de generación </td>
    </tr>
    <tr>
      <td> statusId </td>
      <td>INTEGER | NULL</td>
      <td>estado del centro de generación</td>
    </tr>
    <tr>
      <td> code </td>
      <td> STRING | NULL</td>
      <td>código asignado al centro de generación</td>
    </tr>
    <tr>
      <td> latitude </td>
      <td> DOUBLE | NULL</td>
      <td> latitud donde se encuentra el centro de generación</td>
    </tr>
    <tr>
      <td> lenght </td>
      <td> DOUBLE | NULL</td>
      <td> longitud donde se encuentra el centro de generación</td>
    </tr>
    <tr>
      <td> buildAreaId </td>
      <td> INTEGER | NULL</td>
      <td> Area a la que pertenece el centro de generación</td>
    </tr>
    <tr>
      <td> buildingAreaName </td>
      <td> STRING | NULL</td>
      <td> Nombre del área a la que pertenece el centro de generación</td>
    </tr>
    <tr>
      <td> waste_contained </td>
      <td> INTEGER </td>
      <td> Cantidad de residuos asociados a un centro de generación</td>
    </tr>
      </tbody>
</table>

###### JSON

```javascript
{
    "status": 200,
    "results": [
        {
            "id": 21,
            "name": "CENTRO DE IMPRESIÓN",
            "companyId": 1,
            "statusId": 1,
            "code":  "codigo1",
            "latitude": -36.844222480981,
            "length": -73.11430066824,
            "buildingAreaId": 707,
            "buildingAreaName": "GENERICO",
            "waste_contained": 0
        }
    ]
}