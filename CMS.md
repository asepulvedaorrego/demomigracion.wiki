# CMS
## SERVICIO : CMS
URL: https://apiv1.ecosistemavalora.com/cms/index/

El servicio CMS devuelve una lista con los datos de un sitio web 

## Consultar información de un sitio web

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
			<td>STRING</td>
			<td>SI</td>
			<td>id del sitio a consultar</td>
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

###### SITIO (results)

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
			<td>siteId</td>
			<td>INTEGER</td>
			<td>SI</td>
			<td>Id de SITIO</td>
		</tr>
		<tr>
			<td>siteName</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Nombre del SITIO</td>
		</tr>
		<tr>
			<td>layoutName</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Nombre de la plantilla usada por el SITIO</td>
		</tr>
		<tr>
			<td>layoutId</td>
			<td>INTEGER</td>
			<td>SI</td>
			<td>Id de la plantilla usada por el SITIO</td>
		</tr>
		<tr>
			<td>siteUrl</td>
			<td>STRING|BOOLEAN</td>
			<td>SI</td>
			<td>Url del SITIO</td>
		</tr>

	        <tr>
			<td>siteCopyright</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Copyright del SITIO</td>
		</tr>
		<tr>
			<td>siteLogo</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Logo del SITIO</td>
		</tr>
		<tr>
			<td>siteTitle</td>
			<td>STRING|BOOLEAN</td>
			<td>SI</td>
			<td>Titulo del SITIO</td>
		</tr>
		<tr>
			<td>siteState</td>
			<td>STRING</td>
			<td>NO</td>
			<td>Estado del sitio</td>
		</tr>
		<tr>
			<td>siteState</td>
			<td></td>
			<td>NO</td>
			<td>Estado del sitio</td>
		</tr>
		<tr>
			<td>siteInformativeTop</td>
			<td>STRING</td>
			<td>NO</td>
			<td>Texto informativo en la parte superior del SITIO</td>
		</tr>
		<tr>
			<td>siteCarrusel</td>
			<td>STRING</td>
			<td>NO</td>
			<td>Carrusel del SITIO</td>
		</tr>
		<tr>
			<td>siteEnterName</td>
			<td>STRING</td>
			<td>NO</td>
			<td>Texto del boton entrar en el SITIO</td>
		</tr>
                <tr>
			<td>siteEnterLink</td>
			<td>STRING</td>
			<td>NO</td>
			<td>Link del boton entrar del SITIO</td>
		</tr>
		<tr>
			<td>siteDescription</td>
			<td>STRING</td>
			<td></td>
			<td>Descripcion del SITIO</td>
		</tr>
 		<tr>
			<td>siteAnalitics</td>
			<td>STRING</td>
			<td>NO</td>
			<td>Codigo de Analitics para el SITIO</td>
		</tr>
                <tr>
			<td>siteKeywords</td>
			<td>Array|BOOLEAN</td>
			<td>NO</td>
			<td>Keywords  del SITIO</td>
		</tr>		
                <tr>
			<td>siteCarrusel</td>
			<td>STRING</td>
			<td>NO</td>
			<td>Carrusel del SITIO</td>
		</tr>
		<tr>
			<td>js</td>
			<td>Array|BOOLEAN</td>
			<td>NO</td>
			<td>Rutas de archivos js usados en el SITIO</td>
		</tr>
		<tr>
			<td>css</td>
			<td>Array|BOOLEAN</td>
			<td>NO</td>
			<td>Rutas de archivos css usados en el SITIO</td>
		</tr>
		<tr>
			<td>footerJs</td>
			<td>Array|BOOLEAN</td>
			<td>NO</td>
			<td>Rutas de archivos usados en el footer del SITIO</td>
		</tr>
                <tr>
			<td>favicon</td>
			<td>STRING</td>
			<td>NO</td>
			<td>favicon usado en SITIO</td>
		</tr>



       </tbody>
</table>



## Consultar información de clientes SITIO
https://apiv1.ecosistemavalora.com/cms/clients/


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
			<td>STRING</td>
			<td>SI</td>
			<td>Id del sitio para consultar clientes</td>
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
			<td>Lista CLIENTES</td>
		</tr>
       </tbody>
</table>
###### CLIENTES (results)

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
			<td>clientId</td>
			<td>INTEGER</td>
			<td>SI</td>
			<td>Id  del cliente</td>
		</tr>
	        <tr>
			<td>siteId</td>
			<td>INTEGER</td>
			<td>SI</td>
			<td>Id  del sitio</td>
		</tr>
		<tr>
			<td>clientName</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Nombre del cliente</td>
		</tr>	
               <tr>
			<td>clientEmail</td>
			<td>STRING</td>
			<td>SI</td>
			<td>Email del cliente</td>
		</tr>
	        <tr>
			<td>clientLogoG</td>
			<td>INTEGER</td>
			<td>SI</td>
			<td>Logo  del cliente</td>
		</tr>
               	<tr>
			<td>clientLogoC</td>
			<td>INTEGER</td>
			<td>SI</td>
			<td></td>
		</tr>
               	<tr>
			<td>clientImportance</td>
			<td>INTEGER</td>
			<td>NO</td>
			<td>Importance del cliente</td>
		</tr>
	<tr>
			<td>clientOrder</td>
			<td>INTEGER</td>
			<td>SI</td>
			<td>Orden del cliente</td>
		</tr>
	<tr>
			<td>clientEntityCompany</td>
			<td>INTEGER</td>
			<td>NO</td>
			<td></td>
		</tr>

	
       </tbody>
</table>



