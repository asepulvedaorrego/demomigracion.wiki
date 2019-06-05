# SERVICIO: SISQUIM SUSTANCIAS QUÍMICAS

**URL**: https://apiv1.ecosistemavalora.com/sisquim/index/

El servicio **SISQUIM SQ** generar una lista de todos los **SUSTANCIAS QUÍMICAS**, los cuales están asociados a un cliente de **SISQUIM**

#### DATOS ENTRADA

###### TABLA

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
			<td>SI</td>
			<td>Ide EMPRESA de USUARIO</td>
		</tr>
		<tr>
			<td>name</td>
			<td>STRING</td>
			<td>NO</td>
			<td>Filtro NOMBRE de SUSTANCIA QUÍMICA</td>
		</tr>
		<tr>
			<td>code</td>
			<td>STRING</td>
			<td>NO</td>
			<td>Filtro CÓDIGO de SUSTANCIA QUÍMICA</td>
		</tr>
		<tr>
			<td>icode</td>
			<td>INTEGER</td>
			<td>NO</td>
			<td>Filtro CÓDIGO INTERNO de SUSTANCIA QUÍMICA</td>
		</tr>
		<tr>
			<td>manufacturer</td>
			<td>INTEGER</td>
			<td>NO</td>
			<td>Filtro FABRICANTE de SUSTANCIA QUÍMICA</td>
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
			<td>ARRAY</td>
			<td>SI</td>
			<td>Lista COLUMNS y SUSTANCIAS QUÍMICAS</td>
		</tr>
       </tbody>
</table>

###### COLUMNAS (columns)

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
			<td>columns</td>
			<td>ARRAY</td>
			<td>SI</td>
			<td>Ide COLUMNAS que tiene los permisos de USUARIO</td>
		</tr>
       </tbody>
</table>

###### SUSTANCIA QUÍMICAS (sqs)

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
			<td>column</td>
			<td>INTEGER</td>
			<td>SI</td>
			<td>Ide COLUMNA de la SUSTANCIA QUÍMICA</td>
		</tr>
		<tr>
			<td>field</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Nombre del CAMPO de la SUSTANCIA QUÍMICA</td>
		</tr>
		<tr>
			<td>value</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Valor del CAMPO de la SUSTANCIA QUÍMICA</td>
		</tr>
       </tbody>
</table>

###### JSON

```javascript
{
	"status": 200,
	"results": {
		"columns": [
			1,
			2,
			3,
			4,
			5,
			6,
			7,
			8,
			9,
			10,
			11,
			12,
			13,
			14,
			15,
			16,
			17,
			18,
			19,
			21,
			22
		],
		"sqs": [
			[{
				"field": "ID",
				"column": 1,
				"value": 288
			}, {
				"field": "NOMBRE COMERCIAL (O QUÍMICO)",
				"column": 2,
				"value": "SULFATO DE COBALTO 21%"
			}, {
				"field": "FABRICANTE",
				"column": 3,
				"value": "BRENNTAG CHILE COMERCIAL E INDUSTRIAL LIMITADA"
			}, {
				"field": "PALABRAS CLAVES",
				"column": 4,
				"value": "SULFATO DE COBALTO HEPTAHIDRATADO"
			}, {
				"field": "SP?",
				"column": 5,
				"value": "SI"
			}, {
				"field": "SAL",
				"column": 9,
				"value": "1"
			}, {
				"field": "INF",
				"column": 10,
				"value": "1"
			}, {
				"field": "REA",
				"column": 11,
				"value": "1"
			}, {
				"field": "OTR",
				"column": 12,
				"value": null
			}, {
				"field": "HDS",
				"column": 14,
				"value": "https://www.ecosistemavalora.com/archivos_locales/sq/documentos/hds/h_288.pdf"
			}, {
				"field": "FST",
				"column": 16,
				"value": "https://www.ecosistemavalora.com/archivos_locales/sq/documentos/hds/f_288.pdf"
			}, {
                                "field": "FTP",
                                "column": 13,
                                "value": "https://www.ecosistemavalora.com/archivos_locales/sq/documentos/hds/ft_288.pdf"
                        }, {
				"field": "UN",
				"column": 6,
				"value": "3277"
			}, {
				"field": "GRE",
				"column": 18,
				"value": null
			}, {
				"field": "CLASE",
				"column": 7,
				"value": {
					"code": "6.1",
					"name": "Sustancias Tóxicas",
					"description": "Son aquellas que pueden causar la muerte o lesiones graves o pueden producir efectos perjudiciales para la salud del ser humano y los animales si se ingieren, se inhalan o se absorben por vía cutánea.",
					"image": "https://static.ecosistemavalora.com/armadillo/entidad/logo-empresa/201504200012036-sustancias--txicas.png",
					"color": "FF00FF"
				}
			}, {
				"field": "R.SEC.",
				"column": 8,
				"value": {
					"code": "8",
					"name": "Sustancias corrosivas",
					"description": "Las sustancias corrosivas, son sustancias que por su acción química, causa lesiones graves a los tejidos vivos con que entra en contacto o que, si se produce un escape, puede causar daños de  consideración a otras sustancias o a los medios de transporte, o incluso destruirlos.",
					"image": "https://static.ecosistemavalora.com/armadillo/entidad/logo-empresa/201504200021008-sustancias-corrosivas.png",
					"color": "8d4653"
				}
			}, {
				"field": "EPP",
				"column": 19,
				"value": [{
					"id": "115",
					"name": "Guantes Caucho Nitrilo",
					"image": "https://static.ecosistemavalora.com/armadillo/epp/imagenes/115.png",
					"category": "Botas",
					"protection": "Cuerpo",
					"type": "Normal"
				}, {
					"id": "400",
					"name": "Overol",
					"image": "https://static.ecosistemavalora.com/armadillo/epp/imagenes/400.png",
					"category": "Botas",
					"protection": "Cuerpo",
					"type": "Normal"
				}, {
					"id": "205",
					"name": "Filtro Partículas P95, P99, R95, R99,R100",
					"image": "https://static.ecosistemavalora.com/armadillo/epp/imagenes/205.png",
					"category": "Botas",
					"protection": "Cuerpo",
					"type": "Especial"
				}]
			}]
		]
	}
}
```