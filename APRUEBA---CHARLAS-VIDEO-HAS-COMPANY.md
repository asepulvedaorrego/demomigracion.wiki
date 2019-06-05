# SERVICIO: APRUEBA - CHARLAS VIDEO HAS COMPANY

**URL**: https://apiv1.ecosistemavalora.com/aprueba/charlas-video-has-company

El servicio **CHARLAS VIDEO HAS COMPANY** permite obtener los videos asociados a una empresa en base a los filtros aplicados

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
      <td>SI</td>
      <td>Ide de la empresa de la cual se quieren obtener los datos</td>
    </tr>
    <tr>
      <td>generalTopicId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>Ide del tema general al cual pertenece el video</td>
    </tr>
    <tr>
      <td>specificTopicId</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide del tema especifico al cual pertenece el video</td>
    </tr>
    <tr>
      <td>name</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>nombre de un video especifico a buscar</td>
    </tr>
    <tr>
      <td>newVideosBoolean</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>variable para definir si se buscan videos nuevos o antiguos</td>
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
      <td>Lista con los temas específicos en base a la compañia y al tema general especificado</td>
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
      <td>Id del video asociado</td>
    </tr>
    <tr>
      <td>name</td>
      <td>STRING</td>
      <td>SI</td>
      <td>nombre del video asociado</td>
    </tr>
    <tr>
      <td>vimeoURL</td>
      <td>STRING</td>
      <td>SI</td>
      <td>url de vimeo del video</td>
    </tr>
    <tr>
      <td>googleUrl</td>
      <td>STRING</td>
      <td>SI</td>
      <td>url de presentacion guardada en google docs</td>
    </tr>
    <tr>
      <td>description</td>
      <td>STRING</td>
      <td>SI</td>
      <td>breve descripcion del contenido del video</td>
    </tr>
    <tr>
      <td>generalTopicName</td>
      <td>STRING</td>
      <td>SI</td>
      <td>nombre del tema general</td>
    </tr>
    <tr>
      <td>specificTopicName</td>
      <td>STRING</td>
      <td>SI</td>
      <td>nombre del tema especifico</td>
    </tr>
    <tr>
      <td>technicalScript</td>
      <td>STRING</td>
      <td>SI</td>
      <td>libreto utilizado en el video, puede incluir texto HTML</td>
    </tr>
    <tr>
      <td>companyId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>id de la compañia a la cual pertenece el video</td>
    </tr>
    <tr>
      <td>newVideosBoolean</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>dato que muestra si el video cuenta como nuevo (< 30 dias agregado)</td>
    </tr>
  </tbody>
</table>
###### JSON

```javascript
{
    "status": 200,
    "results": [
        {
            "id": 621,
            "name": "RECOMENDACIONES GENERALES PARA LA SELECCIÓN DE LOS PROTECTORES FACIALES Y VISUALES",
            "vimeoUrlVideo": "https://vimeo.com/118480887",
            "googleUrl": "https://docs.google.com/presentation/d/e/2PACX-1vRrrrBpkSVxO30FwHS71hYsGaqDL6JwZ5vFPLsAFV-jE3cURE6q722UBNSlOsdvGSN1i_GfvFs1CS4d/embed",
            "description": "¿Sabe cómo seleccionar adecuadamente la protección visual o facial indicada para una determinada actividad?. Conozca los principales criterios para seleccionar protectores faciales y visuales.",
            "generalTopicName": "EPP",
            "specificTopicName": "PROTECCIÓN FACIAL Y VISUAL",
            "technicalScript": "texto que puede incluir HTML",
            "companyId": 1,
            "newVideosBoolean": 1
        }
    ]
}