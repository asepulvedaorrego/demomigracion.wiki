# SERVICIO: ENTIDADES

**URL**: https://apiv1.ecosistemavalora.com/entidad/index/

El servicio **ENTIDADES** generar una lista de todas las ENTIDADES, pueden ser PERSONA o EMPRESA, filtrando por subtipos y participaciones dentro de otras entidades.

## LISTAR TODOS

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
			<td>INTEGER</td>
			<td>SI</td>
			<td>tipo ENTIDAD</td>
		</tr>
		<tr>
			<td>s</td>
			<td>INTEGER</td>
			<td>NO</td>
			<td>subtipo ENTIDAD</td>
		</tr>
		<tr>
			<td>p</td>
			<td>INTEGER</td>
			<td>NO</td>
			<td>participación ENTIDAD en otra ENTIDAD tipo EMPRESA</td>
		</tr>
		<tr>
			<td>sl</td>
			<td>STRING</td>
			<td>NO</td>
			<td>búsqueda por slug ENTIDADES</td>
		</tr>
		<tr>
			<td>sv</td>
			<td>INTEGER</td>
			<td>NO</td>
			<td>servicio asignado ENTIDADES</td>
		</tr>
		<tr>
			<td>ni</td>
			<td>STRING</td>
			<td>NO</td>
			<td>NOT IN ide ENTIDADES</td>
		</tr>
		<tr>
			<td>in</td>
			<td>STRING</td>
			<td>NO</td>
			<td>IN ide ENTIDADES</td>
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
			<td>Lista FABRICANTE</td>
		</tr>
       </tbody>
</table>

###### ENTIDADES (results)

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
			<td>Ide ENTIDAD</td>
		</tr>
		<tr>
			<td>rut</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Rut ENTIDAD</td>
		</tr>
		<tr>
			<td>name</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Nombre ENTIDAD</td>
		</tr>
		<tr>
			<td>mail</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Email ENTIDAD</td>
		</tr>
		<tr>
			<td>type</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Tipo ENTIDAD</td>
		</tr>
		<tr>
			<td>subtype</td>
			<td>STRING|BOOLEAN</td>
			<td>SI</td>
			<td>Subtipo ENTIDAD</td>
		</tr>
		<tr>
			<td>slug</td>
			<td>STRING|BOOLEAN</td>
			<td>NO</td>
			<td>slug ENTIDAD para las ENTIDADES tipo EMPRESA</td>
		</tr>
		<tr>
			<td>logo</td>
			<td>STRING|BOOLEAN</td>
			<td>NO</td>
			<td>logotipo ENTIDAD para las ENTIDADES tipo EMPRESA</td>
		</tr>
		<tr>
			<td>redirect</td>
			<td>STRING|BOOLEAN</td>
			<td>NO</td>
			<td>redirección de la ENTIDAD en los Landing Page</td>
		</tr>
       </tbody>
</table>

###### JSON

```javascript
{
{
   "status":200,
   "results":[
      {
         "id":1,
         "rut":"76.158.327-1",
         "name":"DERECHO A SABER",
         "type":"EMPRESA",
         "subtype":"EMPRESAS/INSTITUCIONES GENÉRICAS",
         "slug":"das",
         "logo":"https://static.ecosistemavalora.com/armadillo/entidad/logo-empresa/20160502082519derecho-a-saber.png",
         "redirect":"https://www.google.cl"
      }
   ]
}
```

## GET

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
			<td>id</td>
			<td>INTEGER</td>
			<td>SI</td>
			<td>ID de la entidad que necesitamos consultar</td>
		</tr>
		<tr>
			<td>t</td>
			<td>INTEGER</td>
			<td>SI</td>
			<td>tipo ENTIDAD</td>
		</tr>
		<tr>
			<td>s</td>
			<td>INTEGER</td>
			<td>NO</td>
			<td>subtipo ENTIDAD</td>
		</tr>
		<tr>
			<td>p</td>
			<td>INTEGER</td>
			<td>NO</td>
			<td>participación ENTIDAD en otra ENTIDAD tipo EMPRESA</td>
		</tr>
		<tr>
			<td>f</td>
			<td>INTEGER</td>
			<td>NO</td>
			<td>ID del perfil para comprobar si si existe o no en la empresa que participa. Retorna un array con los perfiles asociados, en caso de no existir, retorna un false.</td>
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
			<td>Lista con datos de la ENTIDAD</td>
		</tr>
       </tbody>
</table>

###### ENTIDADES (results)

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
			<td>Ide ENTIDAD</td>
		</tr>
		<tr>
			<td>rut</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Rut ENTIDAD</td>
		</tr>
		<tr>
			<td>name</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Nombre ENTIDAD</td>
		</tr>
		<tr>
			<td>type</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Tipo ENTIDAD</td>
		</tr>
		<tr>
			<td>subtype</td>
			<td>STRING|BOOLEAN</td>
			<td>SI</td>
			<td>Subtipo ENTIDAD</td>
		</tr>
		<tr>
			<td>mail</td>
			<td>STRING</td>
			<td>NO</td>
			<td>Email ENTIDAD, sólo en caso de ser tipo 1 persona</td>
		</tr>
		<tr>
			<td>participation</td>
			<td>array</td>
			<td>SI</td>
			<td>Devuelve un array con la participación de la entidad al interior de otra.</td>
		</tr>
		<tr>
			<td>profiles</td>
			<td>array</td>
			<td>NO</td>
			<td>Devuelve un array con los perfiles asociados a la participación de la entidad en la empresa.</td>
		</tr>
		<tr>
			<td>slug</td>
			<td>STRING|BOOLEAN</td>
			<td>NO</td>
			<td>slug ENTIDAD para las ENTIDADES tipo EMPRESA</td>
		</tr>
		<tr>
			<td>logo</td>
			<td>STRING|BOOLEAN</td>
			<td>NO</td>
			<td>logotipo ENTIDA para las ENTIDADES tipo EMPRESA</td>
		</tr>
       </tbody>
</table>

###### JSON

```javascript
{
   "status":200,
   "results":[
      {
         "id":1,
         "rut":"76.158.327-1",
         "name":"DERECHO A SABER",
         "type":"EMPRESA",
         "subtype":"EMPRESAS/INSTITUCIONES GENÉRICAS",
         "slug":"das",
         "logo":"https://static.ecosistemavalora.com/armadillo/entidad/logo-empresa/20160502082519derecho-a-saber.png",
         "participation":false,
         "redirect":"https://www.google.cl"
      }
   ]
}
```