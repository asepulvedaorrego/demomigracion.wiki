# SERVICIO: CEROFALTAS - RCA CRITERIOS

**URL**:  https://apiv1.ecosistemavalora.com/cerofaltasrca/criterion

## SOLICITUDES
<table>
  <tbody>
    <tr>
      <td>
        <code><a href="#get">GET</a></code>
      </td>
      <td>
        Obtiene los criterios de un considerando a evaluar
      </td>
    </tr>
    <tr>
      <td>
        <code><a href="#post">POST</a></code>
      </td>
      <td>
        Permite adjuntar la evidencia por criterio en cada evaluación.
      </td>
    </tr>
  </tbody>
</table>

## GET

El servicio **CRITERIOS** permite obtener los criterios disponibles por cada considerando de un RCA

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
      <td>consideringId</td>
      <td>INTEGER</td>
      <td>SÍ</td>
      <td>Ide CONSIDERANDO al cual pertenece el criterio</td>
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
      <td>Lista con los criterios en base al articulo legal indicado</td>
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
      <td>Ide del criterio</td>
    </tr>
    <tr>
      <td>text</td>
      <td>STRING</td>
      <td>SI</td>
      <td>texto del criterio </td>
    </tr>
    <tr>
      <td>note</td>
      <td>STRING</td>
      <td>SI</td>
      <td>nota del criteio</td>
    </tr>
    <tr>
      <td>requiredId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ids que define la necesidad de este criterio</td>
    </tr>
    <tr>
      <td>requiredText</td>
      <td>STRING</td>
      <td>SI</td>
      <td>descripción de la necesidad</td>
    </tr>
    <tr>
      <td>result | typeName</td>
      <td>STRING</td>
      <td>SI</td>
      <td>tipo de criterio</td>
    </tr>
    <tr>
      <td>relevanceId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ids que define la relevancia de este criterio</td>
    </tr>
    <tr>
      <td>relevanceText</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>descripcion de la relevancia de este criterio</td>
    </tr>
    <tr>
      <td>consideringId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Id de considerando al cual pertenece este criterio</td>
    </tr>
    <tr>
      <td>rcaId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Id del rca al cual pertenece el criterio</td>
    </tr>
   </tbody>
</table>

###### JSON

```javascript
{
    "status": 200,
    "results": [
        {
            "id": 7180,
            "text": "aaa",
            "note": "aaa",
            "requiredId": 1,
            "requiredText": "REQUERIDO",
            "relevanceId": 1,
            "relevanceText": "OBLIGATORIO",
            "consideringId": 9726,
            "rcaId": 200
        }
    ]
}
```

## POST

### URL DE SOLICITUD
  aun en etapa de desarrollo local

### PARÁMETROS DE SOLICITUD
<table>
  <tbody>
  <tr>
      <td>k</td>
      <td>STRING</td>
      <td>API KEY entregada por el equipo TI de VALORA.</td>
    </tr>
    <tr>
      <td>t</td>
      <td>STRING</td>
      <td>TOKEN generado por medio del servicio LOGIN</td>
    </tr>
    <tr>
      <td>u</td>
      <td>INTEGER</td>
      <td>Ide USUARIO</td>
    </tr>
    <tr>
      <td>e</td>
      <td>INTEGER</td>
      <td>Ide EMPRESA</td>
    </tr>
    <tr>
      <td>
        <code>data</code>
      </td>
      <td>
        <p>String</p>
      </td>
      <td>
        <p>Campo que contiene un json encode o serialize con los <a href="#fields">fields</a> que se desean guardar en el sistema. Si el guardado fue satisfactorio, el sistema retorna un status code 201 Created.</p>
<p>Existen campos obligatorios para realizar la petición:
<ul>
<li>criterionId (Id del criterion evidenciado)</li>
<li>fileRoute (URL de la evidencia)</li>
<li>commentText (comentario realizado para la evidencia)</li>
<li>evaluationId (Id de la evaluation a la cual pertenece esta evidencia)</li>
</ul>
</p>
      </td>
    </tr>
  </tbody>
</table>

### RESPONSE 201

#### application/json
```javascript
{
  "status": 201
}
```
