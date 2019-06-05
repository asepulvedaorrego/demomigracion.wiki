# SERVICIO: RADIA - DOSÍMETRO

**URL**: https://api.alexis/radia/dosimeter

El servicio **DOSIMETER** permite obtener los dosímetros de la plataforma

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
      <td>id</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide de un dosímetro para obtención de sus datos</td>
    </tr>
    <tr>
      <td>id_poe</td>
      <td>INTEGER</td>
      <td>NO</td>
      <td>Ide de usuario con perfil POE para obtención de sus dosímetros</td>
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
      <td>Ids del dosímetro</td>
    </tr>
    <tr>
      <td> marca </td>
      <td> STRING | NULL</td>
      <td>marca del dosímetro </td>
    </tr>
    <tr>
      <td> modelo </td>
      <td>STRING | NULL</td>
      <td>modelo del dosímetro </td>
    </tr>
    <tr>
      <td> n_serie </td>
      <td>STRING | NULL</td>
      <td>numero de serie del dosímetro </td>
    </tr>
    <tr>
      <td> trimestre </td>
      <td>INTEGER</td>
      <td>trimestre al cual pertenece el dosímetro </td>
    </tr>
    <tr>
      <td> fecha </td>
      <td> STRING</td>
      <td>fecha en la que se creó la asignación de dosímetro </td>
    </tr>
    <tr>
      <td> estado </td>
      <td> INTEGER </td>
      <td>estado actual del dosimetro</td>
    </tr>
    <tr>
      <td> autor </td>
      <td> INTEGER </td>
      <td>Ide de quien realizó la asiganción del dosimetro</td>
    </tr>
    <tr>
      <td> idPoe </td>
      <td> INTEGER </td>
      <td> Ide del poe a quien se le asignó el dosímetro</td>
    </tr>
    <tr>
      <td> idTipo </td>
      <td>INTEGER</td>
      <td> Ide del tipo del dosimetro</td>
    </tr>
    <tr>
      <td> nombreTipo </td>
      <td>STRING</td>
      <td> nombre del tipo de dosímetro</td>
    </tr>
    <tr>
      <td> casillero </td>
      <td>INTEGER | NULL</td>
      <td> número del casillero donde se almacena el dosímetro, se obtiene en base al ide del POE</td>
    </tr>
      </tbody>
</table>

###### JSON

```javascript
{
    "status": 200,
    "results": [
        {
           "id": 729,
	        "marca": null,
	        "modelo": null,
	        "n_serie": 123213,
	        "trimestre": 3,
	        "fecha": "2018-10-29",
	        "estado": 2,
	        "autor": 918,
	        "idPoe": 406,
	        "idTipo": 1,
                "nombreTIpo": "TLD (Termoluminiscencia)"
	        "casillero": 43,
        }
    ]
}