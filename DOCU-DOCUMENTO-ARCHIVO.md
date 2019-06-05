# SERVICIO: DOCU ARCHIVO

**URL**: https://apiv1.ecosistemavalora.com/docu/documentfile

## SOLICITUDES
<table>
  <tbody>
    <tr>
      <td>
        <code><a href="#post">GET</a></code>
      </td>
      <td>
        Permite obtener los documentos de una empresa
      </td>
    </tr>
    <tr>
      <td>
        <code><a href="#post">POST</a></code>
      </td>
      <td>
        Permite modificar el estado de un documento archivo a aprobodación o aprobado
      </td>
    </tr>
  </tbody>
</table>
## GET

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/docu/documentfile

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
      <td>companyId</td>
      <td>INTEGER</td>
      <td>Ide de Empresa de la cual se solicitan documentos</td>
    </tr>
    <tr>
      <td>state</td>
      <td>INTEGER</td>
      <td>Estado del documento solicitado</td>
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
      <td>Ids del documento</td>
    </tr>
    <tr>
      <td>result | code</td>
      <td>STRING</td>
      <td>SI</td>
      <td>codigo del documento</td>
    </tr>
    <tr>
      <td>result | name</td>
      <td>STRING</td>
      <td>SI</td>
      <td>nombre del documento</td>
    </tr>
    <tr>
      <td>result | state</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>estado del documento</td>
    </tr>
    <tr>
      <td>result | companyId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>id de la empresa asociada al documento</td>
    </tr>
    <tr>
      <td>result | typeId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>tipo de documento</td>
    </tr>
    <tr>
      <td>result | threeId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>conjunto de documentos al cual pertenece</td>
    </tr>
    <tr>
      <td>result | formatId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>formato del documento</td>
    </tr>
    <tr>
      <td>result | contentFile</td>
      <td>STRING | BOOLEAN</td>
      <td>SI</td>
      <td>ruta del contenido del documento, en caso de no existir ruta se devuelve un false</td>
    </tr>
    <tr>
      <td>result | documentVersionId</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>id del documento archivo</td>
    </tr>
    <tr>
      <td>result | documentVersionState</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>estado del documento archivo</td>
    </tr>
    <tr>
      <td>result | documentVersionCreatedBy</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>usuario que creó el documento archivo</td>
    </tr>
    <tr>
      <td>result | documentVersionRevisionBy</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>usuario que revisó el documento archivo</td>
    </tr>
    <tr>
      <td>result | documentVersionApprovedBy</td>
      <td>INTEGER</td>
      <td>SI</td>
      <td>usuario que aprobó el documento archivo</td>
    </tr>
<tr>
      <td>result | createdByName</td>
      <td>STRING</td>
      <td>SI</td>
      <td>nombre de quien creó el documento archivo</td>
    </tr>
<tr>
      <td>result | revisionByName</td>
      <td>STRING</td>
      <td>SI</td>
      <td>nombre de quien revisó el documento archivo</td>
    </tr>
<tr>
      <td>result | approvedByName</td>
      <td>STRING</td>
      <td>SI</td>
      <td>nombre de quien aprobó el documento archivo</td>
    </tr>
<tr>
      <td>result | contentHtml</td>
      <td>JSON</td>
      <td>SI</td>
      <td>archivo en formato de json para poder deglosarlo y haci mostrar el documento en formato HTML en la plataforma que se necesite</td>
    </tr>
      </tbody>
</table>

### RESPONSE 200

#### application/json
```javascript
{
    "status": 200,
    "results": [
        {
            "id": 5765,
            "code": "INST-TI-01-01",
            "name": "INSTRUCCIÓN PARA NORMALIZACIÓN DE BASE DE DATOS",
            "state": 2,
            "companyId": 1,
            "typeId": 14,
            "threeId": 75,
            "formatId": 1,
            "contentFile": false,
            "idVersion": 6047,
            "documentVersionState": 2,
            "documentVersionCreatedBy": 22,
            "createdByName": "JONATHAN RAMIREZ",
            "documentVersionRevisionBy": 958,
            "revisionByName": "MACARENA GONZÁLEZ",
            "documentVersionApprovedBy": 22,
            "approvedByName": "JONATHAN RAMIREZ",
            "contentHtml": {
                "section": [
                    {
                        "id": 186821,
                        "title": "OBJETIVO",
                        "attributes": [
                            {
                                "content": "<p>Establecer una metodología para el modelamiento de base de datos de los servicios de <strong>VALORA</strong>®.</p>",
                                "fileRoute": null
                            }
                        ],
                        "subSection": null
                    },
                    {
                        "id": 186822,
                        "title": "ALCANCE",
                        "attributes": [
                            {
                                "content": "<p>Es aplicable al área de <strong>TECNOLOGÍAS DE LA INFORMACIÓN</strong>.</p>",
                                "fileRoute": null
                            }
                        ],
                        "subSection": null
                    },
                    {
                        "id": 186823,
                        "title": "DEFINICIONES",
                        "attributes": [
                            {
                                "content": "<p><strong>MySQL</strong>: Es un sistema de gestión de bases de datos relacional desarrollado bajo licencia dual GPL/Licencia comercial por Oracle Corporation y está considerada como la base datos open source más popular del mundo, y una de las más populares en general junto a Oracle y Microsoft SQL Server, sobre todo para entornos de desarrollo web.</p>\r\n<p><strong>Base de Datos</strong>: Se le llama base de datos a los bancos de información que contienen datos relativos a diversas temáticas y categorizados de distinta manera, pero que comparten entre sí algún tipo de vínculo o relación que busca ordenarlos y clasificarlos en conjunto.</p>\r\n<p><strong>Cardinalidad</strong>: Dado un conjunto de relaciones en el que participan dos o más conjuntos de entidades, la correspondencia de cardinalidad indica el número de entidades con las que puede estar relacionada una entidad dada.</p>",
                                "fileRoute": null
                            }
                        ],
                        "subSection": null
                    },
                    {
                        "id": 186824,
                        "title": "RESPONSABILIDAD",
                        "attributes": [
                            {
                                "content": "<p><strong>Coordinador TI</strong>: Implementa y verifica el cumplimiento de esta instrucción. </p>\r\n<p><strong>Desarrollador</strong>: Aplica esta instrucción.</p>",
                                "fileRoute": null
                            }
                        ],
                        "subSection": null
                    },
                    {
                        "id": 186825,
                        "title": "DESCRIPCIÓN",
                        "attributes": [
                            {
                                "content": "<p>A continuación se define la normalización de la estructuras de nombres de las base de datos de <strong>VALORA<strong>®</strong></strong>. Para esto se propone el siguiente estándar que detallaremos a continuación:</p>\r\n<p>\r\n  <br />\r\n</p>",
                                "fileRoute": null
                            }
                        ],
                        "subSection": [
                            {
                                "content": "BASES DE DATOS",
                                "fileRoute": null
                            },
                            {
                                "content": "<p></p>\r\n<p dir=\"ltr\">Las base de datos de producción que son de servicios, tendrán el prefijo <strong>SER_</strong> por ejemplo <strong>SER_ALMACENAMIENTO</strong> o <strong>SER_HALLAZGO </strong>y tendrán concatenado el nombre en singular del servicio por ejemplo <strong>ALMACENAMIENTO</strong>. En el caso de la base de datos <strong>VALORA</strong><strong>®</strong> tendrá un nombre particular y no tendrá ningún prefijo asociado, esto se debe a que se trata de una base de datos maestra, actualmente se denomina <strong>ARMADILLO_BASE</strong>.</p>\r\n<br />\r\n<p></p>",
                                "fileRoute": null
                            },
                            {
                                "content": "TABLAS",
                                "fileRoute": null
                            },
                            {
                                "content": "<p></p>\r\n<p dir=\"ltr\">Los nombres de las tablas tienen que ser también en singular, por ejemplo <strong>REMUNERACION</strong>.<strong> </strong></p>\r\n<p dir=\"ltr\"><strong></strong>Para aquellas tablas que tengan alguna referencia compuesta, se debe denominar de la siguiente forma por ejemplo <strong>REMUNERACION_DETALLE</strong>. </p>\r\n<p dir=\"ltr\">Para las tablas que sean compuestas por alguna cardinalidad de MySQL se debe incorporar en medio la palabras \"<b>has</b>\", por ejemplo <strong>REMUNERACION_has_TRABAJADOR,</strong> esto quiere decir que estamos realizando el cruce o relación de las tablas <strong>REMUNERACION</strong> y <strong>TRABAJADOR</strong>.</p>\r\n<br />\r\n<p></p>",
                                "fileRoute": null
                            },
                            {
                                "content": "CAMPOS",
                                "fileRoute": null
                            },
                            {
                                "content": "<p>Para las tablas que tengan un nombre singular solamente se tomarán las tres primeras letras de la tabla y luego el nombre del campo, por ejemplo <strong>REM_ID</strong>, <strong>REM_NOMBRE</strong>, <strong>REM_RUT</strong>. Con esta normalización podremos determinar rápidamente de forma visible y en programación cual es la tabla que estamos haciendo referencia, en este caso estamos hablando de <strong>REMUNERACION</strong>.\r\n  <br />\r\n</p>\r\n<p dir=\"ltr\">Para las tablas que tengan una referencia compuesta por ejemplo <strong>REMUNERACION_DETALLE</strong>, se tomará en consideración la primera letra de <strong>REMUNERACION</strong> y las tres primeras letras de <strong>DET</strong>, es decir, para la creación de cambios tendremos como ejemplo <strong>RDET_ID</strong>, <strong>RDET_NOMBRE.</strong></p>\r\n<p>Finalmente para la creación de campos con tablas compuestas por una cardinalidad N,N por ejemplo <strong>REMUNERACION_has_TRABAJADOR</strong> se deberá tomar la primera letra de <strong>REMUNERACION</strong>, la primera letra de <strong>has</strong> y tres primeras letras de la última tabla <strong>TRABAJADOR</strong>, es decir, para la creación de campos tendremos como ejemplo <strong>RHTRA_ID</strong>, <strong>RHTRA_NOMBRE</strong>, <strong>RHTRA_ESTADO.</strong></p>",
                                "fileRoute": null
                            }
                        ]
                    },
                    {
                        "id": 186826,
                        "title": "REGISTROS",
                        "attributes": [
                            {
                                "content": "<p>N/A</p>",
                                "fileRoute": null
                            }
                        ],
                        "subSection": null
                    },
                    {
                        "id": 186827,
                        "title": "REFERENCIAS",
                        "attributes": [
                            {
                                "content": "<p>N/A</p>",
                                "fileRoute": null
                            }
                        ],
                        "subSection": null
                    },
                    {
                        "id": 186828,
                        "title": "ANEXOS",
                        "attributes": [
                            {
                                "content": "<p>Referencias documentales respecto a Base de Datos, MySQL y Cardinalidad.</p>",
                                "fileRoute": null
                            },
                            {
                                "content": "https://es.wikipedia.org/wiki/Base_de_datos",
                                "fileRoute": null
                            },
                            {
                                "content": "https://es.wikipedia.org/wiki/MySQL",
                                "fileRoute": null
                            },
                            {
                                "content": "https://es.wikipedia.org/wiki/Modelo_entidad-relaci%C3%B3n#Correspondencia_de_cardinalidades",
                                "fileRoute": null
                            }
                        ],
                        "subSection": null
                    }
                ],
                "binnacle": [
                    {
                        "content": "                                      \r\n                                      "
                    },
                    {
                        "content": "asdasdas xD"
                    },
                    {
                        "content": "asdasd"
                    }
                ]
            }
        }
    ]
}
```

## POST

### URL DE SOLICITUD
https://apiv1.ecosistemavalora.com/docu/documentfile/post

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
<li>id (Id del documento archivo)</li>
<li>state (estado al cual se modificará el documento archivo)</li>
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
    "status": 201,
    "respuesta": 1
}
```
