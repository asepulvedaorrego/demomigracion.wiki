# SERVICIO: CEROFALTAS - RL OPCIONES

**URL**: https://apiv1.ecosistemavalora.com/cerofaltas/options/

El servicio **OPCIONES** permite obtener las opciones disponibles por empresa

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
      <td>Ide EMPRESA a solicitar</td>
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
      <td>Ids de la criticidad</td>
    </tr>
    <tr>
      <td>result | name</td>
      <td>STRING</td>
      <td>SI</td>
      <td>nombre de la criticidad</td>
    </tr>
    <tr>
      <td>result | companyId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>empresa de la cual se esta solicitando las opciones disponibles</td>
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
            "name": "CUMPLE",
            "companyId": 1
        },
        {
            "id": 3,
            "name": "NO CUMPLE",
            "companyId": 1
        },
        {
            "id": 4,
            "name": "CUMPLE CON EVIDENCIA PENDIENTE",
            "companyId": 1
        },
        {
            "id": 5,
            "name": "NO SE HA MANIFESTADO A LA FECHA",
            "companyId": 1
        }
    ]
}