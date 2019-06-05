# SERVICIO: CEROFALTAS - RL CRITICIDADES

**URL**: https://apiv1.ecosistemavalora.com/cerofaltas/criticality/

El servicio **CRITICIDADES** permite obtener las criticidades disponibles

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
      <td>id</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ids de la criticidad</td>
    </tr>
    <tr>
      <td>name</td>
      <td>STRING</td>
      <td>SI</td>
      <td>nombre de la criticidad</td>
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
            "name": "BAJA"
        },
        {
            "id": 2,
            "name": "MEDIA"
        },
        {
            "id": 3,
            "name": "ALTA"
        },
        {
            "id": 4,
            "name": "CRITICA"
        }
    ]
}