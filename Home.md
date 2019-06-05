# API VALORA

URL: https://apiv1.ecosistemavalora.com/

Para consumir la **API VALORA** es necesario tener un **KEY**, la cual será entregada por el equipo **TI** al desarrollador para realizar las peticiones que se requieran.

## Helpers globales
<table>
  <tbody>
    <tr>
      <td colspan="1">
        <code><span><a href="#globalhp">GlobalHp</a><br></span></code>
      </td>
      <td colspan="1">
        Contiene métodos, tipo static, de uso común en la estructura de la API.
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <code><span><a href="#authorize">Authorize</a><br></span></code>
      </td>
      <td colspan="1">
        Métodos para autorizar y/o validar datos de usuario como por ejemplo encriptar Password, validar RUT, etc.
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <code><span><a href="#systemkeys">SystemKeys</a><br></span></code>
      </td>
      <td colspan="1">
        Helper de sistema que permite validar keys de acceso.
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <code><span><a href="#systemtokens">SystemTokens</a><br></span></code>
      </td>
      <td colspan="1">
        Helper de sistema que permite obtener, validar, eliminar tokens de acceso.
      </td>
    </tr>
  </tbody>
</table>

## GlobalHp
Contiene métodos de uso común en la estructura de la API. Es una clase con métodos de tipo **static**, por tanto, se puede realizar una llamada directa al método solicitado a través de la sentencia nombreClase::nombreMétodo.

### Métodos
<table>
  <tbody>
    <tr>
      <td colspan="1">
        <code><span><a href="#debug">debug</a><br></span></code>
      </td>
      <td colspan="1">
        Realiza un var dump personalizado.
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <code><span><a href="#setcolumns2fetch">setColumns2Fetch</a><br></span></code>
      </td>
      <td colspan="1">
        Realiza un match de las columnas entregadas para así devolver un array con que poder realizar el fetch de una consulta.
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <code><span><a href="#setcolumns2filter">setColumns2Filter</a><br></span></code>
      </td>
      <td colspan="1">
        Filtra las columnas entregadas por el usuario para ordenar y realizar un having según sea necesario.
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <code><span><a href="#customcast">customCast</a><br></span></code>
      </td>
      <td colspan="1">
        Recorre el array u objeto entregado y convierte todo valor que sea númerico en (int), string en (string). Se puede especificar que los strings los devuelva entrecomillas.
      </td>
    </tr>
  </tbody>
</table>

### Debug
Permite al desarrollador, realizar un print_r de la variable entregada. Si es necesario, además puede matar el proceso en cuestión.

#### Ejemplos

<strong>GlobalHp::debug( $var, $die = false)</strong>
```php
  $operators = array('plus' => '+', 'minus' => '-');
  ...
  // Realizar un dump personalizado
  GlobalHp::debug($operators, true);
```

#### Parámetros
<table>
  <tbody>
    <tr>
      <td>
        <p>
          <span style="color: rgb(0,0,0);"><code>$var</code></span>
        </p>
      </td>
      <td colspan="1">
        <p>Objeto</p>
      </td>
      <td>
        <p>
          Objeto que se desea imprimir en pantalla.
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="1">
          <span style="color: rgb(0,0,0);"><code>$die</code></span>
      </td>
      <td colspan="1">
        Boolean (opcional)
      </td>
      <td>
          Si es true, especifica que se desea matar el proceso en cuestión. El predeterminado es false.
      </td>
    </tr>
  </tbody>
</table>

### setColumns2Fetch
Realiza un match de las columnas requeridas con las columnas predeterminadas de una consulta. En caso de encontrar un match, se va populando un nuevo Array y lo retorna para realizar un fetch en el modelo de sólo las columnas solicitadas.

#### Ejemplos

<strong>GlobalHp::setColumns2Fetch( $requestedColumns, $defaultColumns )</strong>
```php
  // DEFAULT COLUMNS
  $columns = array(
	'id' 		=> 'TABLE.ID',
	'ownerId' 	=> 'TABLE.OWNER_ID',
	'ownerName'	=> 'TRIM(TABLE.OWNER_NAME)'
  );

  // COLUMNS REQUESTED BY THE USER IN THE REQUEST PARAMS FOR EXAMPLE
  $fields = array( 'ownerId', 'ownerName' );

  ...

  // WE TRY TO FETCH ONLY THE REQUESTED COLUMNS
  if ( $finalFetch = GlobalHp::setColumns2Fetch( $fields, $columns) )
       $columns = $finalFetch;

  ...

  // ORM's SELECT WITH THE FINAL COLUMNS
  $select = $this->select()
     ->setIntegrityCheck(false)
     ->from( array('TABLE'=>'TABLE_NAME'), $columns );
```

#### Parámetros
<table>
  <tbody>
    <tr>
      <td>
        <p>
          <span style="color: rgb(0,0,0);"><code>$requestedColumns</code></span>
        </p>
      </td>
      <td colspan="1">
        <p>Array</p>
        <p>o</p>
        <p>String</p>
      </td>
      <td>
        <p>
          Array con las columnas que se desean mostrar.
        </p>
        <p>
          o
        </p>
        <p>
          String de las columnas que se desean mostrar separadas por coma.
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="1">
          <span style="color: rgb(0,0,0);"><code>$defaultColumns</code></span>
      </td>
      <td colspan="1">
        Array
      </td>
      <td>
        Array de las columnas predeterminadas de la consulta.
      </td>
    </tr>
  </tbody>
</table>

#### Return

<table>
  <tbody>
    <tr>
      <td>
        <span style="color: rgb(0,0,0);">
          <code>Array</code>
        </span>
      </td>
      <td colspan="1">Array</td>
      <td>Array con fetch para utilizar en la consulta.</td>
    </tr>
  </tbody>
</table>

### setColumns2Filter

Realiza un match, para filtrar, de las columnas requeridas con las columnas predeterminadas de una consulta. En caso de encontrar un match, se va populando un nuevo Array y lo retorna para realizar el filtro having en el modelo con sólo las columnas solicitadas.

#### Ejemplos

<strong>GlobalHp::setColumns2Filter( $requestedColumns, $defaultColumns )</strong>
```php
  // DEFAULT COLUMNS
  $columns = array(
	'id' 		=> 'TABLE.ID',
	'ownerId' 	=> 'TABLE.OWNER_ID',
	'ownerName'	=> 'TRIM(TABLE.OWNER_NAME)',
	'dateOfBirth'	=> 'TABLE.DATE_BIRTH'
  );

  // COLUMNS REQUESTED BY THE USER TO FILTER IN THE REQUEST PARAMS FOR EXAMPLE
  $having = array( 
      'ownerId[in]' => '1,2,3,4,5', 
      'ownerName' => 'THE NAME OF THE OWNER'
  );

  ...

  // FILTER ONLY DEFAULTS COLUMNS
  if (is_array($having) && !empty($having))
  {
      if ( $finalFilter = GlobalHp::setColumns2Filter( $having, $columns) )
           $having = $finalFilter;
      else
           $having = false;
  }

  ...

  // FILTER THE QUERY
  if ( is_array($having) && !empty($having) )
  {
       foreach($having as $aux)
       {
            $select->having($aux);
       }
  }
```

#### Parámetros

<table>
  <tbody>
    <tr>
      <td>
        <p>
          <span style="color: rgb(0,0,0);"><code>$requestedColumns</code></span>
        </p>
      </td>
      <td colspan="1">
        <p>Array</p>
      </td>
      <td>
        <p>
          Array con las columnas que se desean filtrar.
        </p>
        <p>
          El array entregado puede incluir las operaciones deseadas en el key del mismo. Por ejemplo, si se necesita buscar un valor superior a X, el array entregado debería ser <code>$having = array('ownerId[gt]' => 10)</code>. <strong>En caso de ser String, el método automáticamente realiza un cast para dejar en comillas el valor.</strong> Los operadores soportados hasta ahora son:
        </p>
        <table>
          <tbody>
            <tr>
              <td>
               <strong>gt</strong>
              </td>
              <td>
               <strong>></strong>
              </td>
            </tr>
            <tr>
              <td>
               <strong>gte</strong>
              </td>
              <td>
               <strong>>=</strong>
              </td>
            </tr>
            <tr>
              <td>
               <strong>lt</strong>
              </td>
              <td>
               <strong><</strong>
              </td>
            </tr>
            <tr>
              <td>
               <strong>lte</strong>
              </td>
              <td>
               <strong><=</strong>
              </td>
            </tr>
            <tr>
              <td>
               <strong>eq</strong>
              </td>
              <td>
               <strong>=</strong>
              </td>
            </tr>
            <tr>
              <td>
               <strong>neq</strong>
              </td>
              <td>
               <strong>!=</strong>
              </td>
            </tr>
            <tr>
              <td>
               <strong>like</strong>
              </td>
              <td>
               <strong>LIKE %texto%</strong>
              </td>
            </tr>
            <tr>
              <td>
               <strong>likel</strong>
              </td>
              <td>
               <strong>LIKE %texto</strong>
              </td>
            </tr>
            <tr>
              <td>
               <strong>liker</strong>
              </td>
              <td>
               <strong>LIKE texto%</strong>
              </td>
            </tr>
            <tr>
              <td>
               <strong>notlike</strong>
              </td>
              <td>
               <strong>NOT LIKE %texto%</strong>
              </td>
            </tr>
            <tr>
              <td>
               <strong>notlikel</strong>
              </td>
              <td>
               <strong>NOT LIKE %texto</strong>
              </td>
            </tr>
            <tr>
              <td>
               <strong>notliker</strong>
              </td>
              <td>
               <strong>NOT LIKE texto%</strong>
              </td>
            </tr>
            <tr>
              <td>
               <strong>in</strong>
              </td>
              <td>
               <strong>IN</strong>
              </td>
            </tr>
            <tr>
              <td>
               <strong>notin</strong>
              </td>
              <td>
               <strong>NOT IN</strong>
              </td>
            </tr>
          </tbody>
        </table>
        <p>
          * En caso de no especificar un key, el operador por defecto es <code>eq</code>.
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="1">
          <span style="color: rgb(0,0,0);"><code>$defaultColumns</code></span>
      </td>
      <td colspan="1">
        Array
      </td>
      <td>
        Array de las columnas predeterminadas de la consulta.
      </td>
    </tr>
  </tbody>
</table>

#### Return

<table>
  <tbody>
    <tr>
      <td>
        <span style="color: rgb(0,0,0);">
          <code>Array</code>
        </span>
      </td>
      <td colspan="1">Array</td>
      <td>Array para utilizar en el having de la consulta.</td>
    </tr>
  </tbody>
</table>

### customCast
Recorre el array u objeto entregado y convierte todo valor que sea númerico en (int) y una cadena en (string).

#### Ejemplos
<strong>GlobalHp::customCast( $a, $quote = false )</strong>
```php
  ...

  if($arrayList && $select->query()->rowCount() > 0)
  {
     // CAST ELEMENTS IN THE FETCH
     $query = GlobalHp::customCast( $select->query()->fetchAll($fetchType) );

     return $query;
  }
  elseif($select->query()->rowCount() > 0)
  {
     // CAST ELEMENTS IN THE FETCH
     $query = GlobalHp::customCast( $select->query()->fetch($fetchType) );

     return $query;
  }
  else
  {
     return false;
  }
```

#### Parámetros
<table>
  <tbody>
    <tr>
      <td>
        <p>
          <span style="color: rgb(0,0,0);"><code>$a</code></span>
        </p>
      </td>
      <td colspan="1">
        <p>Array de objetos</p>
        <p>o</p>
        <p>Objeto</p>
        <p>o</p>
        <p>Integer</p>
        <p>o</p>
        <p>String</p>
      </td>
      <td>
        <p>Array de objetos que se desea aplicar un CAST</p>
        <p>o</p>
        <p>Objeto que se desea aplicar un CAST</p>
        <p>o</p>
        <p>Integer</p>
        <p>o</p>
        <p>String</p>
      </td>
    </tr>
    <tr>
      <td colspan="1">
          <span style="color: rgb(0,0,0);"><code>$quote</code></span>
      </td>
      <td colspan="1">
        Boolean (opcional)
      </td>
      <td>
        Si se especifica true, todos los valores string los devuelve con comillas. El predeterminado es false.
      </td>
    </tr>
  </tbody>
</table>

#### Return

<table>
  <tbody>
    <tr>
      <td>
        <span style="color: rgb(0,0,0);">
           <p><code>Array de objetos</code></p>
           <p>o</p>
           <p><code>Objeto</code></p>
           <p>o</p>
           <p><code>Integer</code></p>
           <p>o</p>
           <p><code>String</code></p>
        </span>
      </td>
      <td colspan="1">
        <p>Array de objetos</p>
        <p>o</p>
        <p>Objeto</p>
        <p>o</p>
        <p>Integer</p>
        <p>o</p>
        <p>String</p>
      </td>
      <td>Resultado con cast incluido que se retorna al desarrollador.</td>
    </tr>
  </tbody>
</table>

## Authorize
Readme en construcción

## SystemKeys
Readme en construcción

## SystemTokens
Readme en construcción