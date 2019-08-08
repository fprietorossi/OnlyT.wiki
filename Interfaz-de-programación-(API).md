# Introducción
OnlyT contiene un servidor web incorporado y ofrece una API web simple que permite a los clientes consultar y controlar el temporizador mientras se está ejecutando. La información sobre las aplicaciones de control remoto de Android e iOS está disponible aquí: https://www.facebook.com/RemoteForOnlyT/

# Descripción
## URI base
El URI base es el siguiente:

<pre>http://[dirección IP]:8096/api/v2</pre>

Reemplace "dirección IP" con el nombre o la dirección IP de la PC en la que se ejecuta OnlyT. Debe poder conectarse a la máquina desde su dispositivo cliente, por ejemplo, a través de una red WiFi. Si utiliza una dirección IP, debe asegurarse de que sea una dirección estática en la red (es decir, que no esté sujeta a cambios con el tiempo).

Tenga en cuenta que el puerto, que por defecto es 8096, es configurable en la página de configuración de OnlyT. La designación de la versión API permite que la interfaz se modifique en futuras revisiones mientras se mantiene la compatibilidad con versiones anteriores. La idea es que si escribe código de cliente en una versión particular de la API, seguirá funcionando cuando se lancen versiones posteriores.

**Obtener las versiones de API admitidas**

Puede recuperar las versiones API más bajas y más altas compatibles con una instalación OnlyT emitiendo una solicitud GET en la siguiente dirección:

<pre>api/</pre>

OnlyT responde con estructura JSON en el siguiente formato:

<pre>{
  "lowVersion":[versión más baja],
  "highVersion":[versión más alta]
}</pre>

Los elementos se describen a continuación.
* lowVersion: esta es la versión de API admitida más baja. Por supuesto, intentaremos mantener la compatibilidad con todas las versiones de API.
* highVersion: esta es la versión de API más alta admitida.
Debe habilitar la API web OnlyT (en la página Configuración, sección API de programación).

La sección "Reloj web" en la página de Configuración se usa para controlar una página web servida por OnlyT. Esto puede ser útil para probar la conectividad entre su dispositivo móvil y la aplicación OnlyT. Habilite la configuración, abra un navegador web en su dispositivo cliente y navegue al siguiente URI de reloj:

<pre>http://[direccion IP]:8096/index</pre>

El navegador web debe mostrar la hora del día. Si luego inicia un temporizador en OnlyT, el navegador debe mostrar el valor de la cuenta regresiva del temporizador.

## Seguridad
OnlyT implementa un esquema de seguridad opcional que, cuando está habilitado, requiere que se pase un código como encabezado de solicitud o como campo de cadena de consulta. Para habilitar esta función, debe especificar un código en la página Configuración, API de programación, campo Código.

El valor puede ser cualquier cosa que desee y no está restringido a dígitos. Sin embargo, si necesita ser ingresado en un dispositivo móvil, entonces es posible que desee mantenerlo corto y usar dígitos.

Recuerde que, a menos que la comunicación entre sus clientes y OnlyT esté protegida mediante SSL (https), el tráfico estará en texto plano y el código de acceso remoto estará disponible para un fisgón.

Si decide utilizar un código de seguridad, al construir solicitudes del lado del cliente, debe agregar un encabezado con la clave "ApiCode" o pasar un campo de cadena de consulta llamado "ApiCode". El valor debe ser el especificado anteriormente en la página de configuración de OnlyT. Vea a continuación un ejemplo del encabezado:

<pre>GET /api HTTP/1.1
Host: localhost:8096
ApiCode: 8273
Content-Type: application/json</pre>

Pasar el código de acceso remoto por la cadena de consulta se ilustra a continuación:

<pre>api/v2/timers?ApiCode=8273</pre>

Las siguientes llamadas a la API no requieren el código:

<pre>api/
api/v2/system</pre>

## Sistema
La API del sistema proporciona acceso a información básica de OnlyT y tiene el siguiente URI:

<pre>api/v2/system</pre>

No es necesario proporcionar un código de seguridad en su solicitud. Una solicitud GET enviada a la dirección anterior devuelve un único objeto en el siguiente formato JSON:

<pre>{
    "machineName": "[nombre del PC]",
    "accountName": "[nombre de la cuenta windows]",
    "onlyTVersion": "[número de versión de OnlyT]",
    "apiVersion": {
        "lowVersion": [versión de API más baja compatible],
        "highVersion": [versión de API más alta compatible]
    },
    "culture": {
        "name": "[nombre de la cultura]",
        "isoCode2": "[Código de idioma ISO de 2 caracteres]",
        "isoCode3": "[Código de idioma ISO de 3 caracteres]"
    },
    "workingSet": [memoria de conjunto de trabajo en bytes],
    "sessionId": "[cadena de ID de sesión en OnlyT]",
    "apiEnabled": [true/false],
    "apiThrottled": [true/false],
    "apiCodeRequired": [true/false]
}</pre>

Los elementos se describen a continuación:

* machineName: nombre de NetBIOS de la máquina en la que OnlyT se está ejecutando.
* accountName: nombre de cuenta de usuario con sesión iniciada actual.
* onlyTVersion - Versión OnlyT, por ejemplo, "1.1.0.3"
* apiVersion.lowVersion: la versión API más baja admitida.
* apiVersion.highVersion: la versión API más alta admitida.
* culture.name: nombre de la cultura actual, por ejemplo, "en-GB".
* culture.isoCode2: código de idioma de caracteres ISO 2.
* culture.isoCode3: código de idioma de caracteres ISO 3.
* workingSet: la cantidad de memoria física asignada al contexto del proceso (en bytes).
* sessionId: un identificador único que corresponde a una instancia de OnlyT. Puede usar esto para determinar si OnlyT se ha cerrado y vuelto a abrir desde su última solicitud.
* apiEnabled: un valor booleano que indica si el temporizador se puede controlar a través de la API.
* apiThrottled: un valor booleano que indica si la API está regulada para proteger contra el correo no deseado (accidental o no).
* apiCodeRequired: un valor booleano que indica si el uso de la API requiere un código.

## Fecha y hora local
Puede obtener la fecha / hora actual de OnlyT usando este URI:

<pre>api/v2/datetime</pre>

A continuación se muestra una respuesta JSON de muestra:

<pre>{
  "year":2018,
  "month":4,
  "day":17,
  "hour":15,
  "min":11,
  "second":51
}</pre>

Los campos se explican por sí mismos. Si desea mostrar la "hora actual" en su aplicación cliente, puede ser mejor leer la hora local OnlyT al inicio de la aplicación y luego almacenar la diferencia entre esa y la hora local de su dispositivo, lo que le permite mostrar la hora OnlyT cuando sea necesario. Tenga en cuenta que la latencia de su red afectará la precisión del valor de respuesta.

## Temporizadores
La API de temporizadores tiene el siguiente URI base:

<pre>api/v2/timers</pre>

### Obteniendo la colección Timer
Una solicitud GET enviada al URI anterior devuelve el siguiente JSON. Contiene 2 secciones principales: "estado" contiene detalles de la conversación actual (la que está seleccionada en el cuadro desplegable OnlyT); "timerInfo" contiene una colección de objetos de temporizador, uno para cada una de las conversaciones en la programación actual:

<pre>{
    "status": {
        "talkId": [Id del discurso 'actual'],
        "targetSeconds": [duración nominal en segundos],
        "isRunning": [true/false],
        "timeElapsed": "[tiempo transcurrido en la forma 00: 00: 00.000]"
    },
    "timerInfo": [
        {
            "talkId": [ID del discurso],
            "talkTitle": "[título del discurso]",
            "meetingSectionNameInternal": "[nombre de la sección de la reunión]",
            "meetingSectionNameLocalised": "[nombre localizado de la sección de la reunión]",
            "originalDurationSecs": [duración nominal en segundos],
            "modifiedDurationSecs": [duración modificada manualmente en segundos],
            "adaptedDurationSecs": [duración adaptada en segundos],
            "actualDurationSecs": [duración real en segundos],
            "usesBell": [true/false],
            "completedTimeSecs": [tiempo tomado en segundos],
            "countUp": [true/false]
        },
        ...
    ]
}</pre>
Los elementos se describen a continuación:

**estado**

Los valores se refieren al temporizador de conversación seleccionado actualmente (como aparece en el cuadro desplegable OnlyT).

* talkId: el id del discurso.
* targetSeconds: la duración nominal del discurso en segundos.
* isRunning: un valor booleano que indica si el temporizador se está ejecutando actualmente.
* timeElapsed: la duración transcurrida actualmente en el formato 00:00:00.000 (horas:minutos:segundos.ms).

**timerInfo**

* talkId: el id del discurso.
* talkTitle: el título del discurso (como aparece en el menú desplegable OnlyT).
* meetingSectionNameInternal: el nombre de la sección de la reunión en la que se programa el discurso. Los valores no cambian con diferentes versiones de idioma de la aplicación. En modo automático, los valores para la reunión de mitad de semana son 'Tesoros', 'Ministerio' y 'Vivir'.
* meetingSectionNameLocalised - versión localizada del tema anterior.
* originalDurationSecs: la duración nominal del discurso en segundos.
* modifiedDurationSecs: la duración modificada manualmente del discurso en segundos.
* adaptDurationSecs: la duración adaptada del discurso en segundos (solo aplicable si se usa el tiempo adaptativo).
* actualDurationSecs: la duración real utilizada cuando se mide el tiempo (será la misma que originalDurationSecs, modifiedDurationSecs o adaptDurationSecs).
* usesBell: un valor booleano que indica si se usará una campana.
* completeTimeSecs: la duración real tomada (solo disponible después de que se detiene un temporizador).
* countUp: un valor booleano que indica si el temporizador usa cuenta hacia arriba (true) o cuenta hacia abajo (false).

### Obtener un temporizador individual
Una solicitud GET enviada a la siguiente URL recupera información sobre el temporizador de conversación especificado:

<pre>api/v2/timers/[talk id]</pre>

La respuesta json es similar a la descrita anteriormente, excepto que la colección timerInfo contiene un solo objeto.

### Iniciar un temporizador
Una solicitud POST a la siguiente URL inicia un temporizador:

<pre>api/v2/timers/[talk id]</pre>

OnlyT devuelve la siguiente respuesta JSON:

<pre>{
    "talkId": [la id del discurso],
    "command": [1 = iniciar, 2 = detener],
    "success": [true/false],
    "currentStatus": {
        "talkId": [ID del discurso actual],
        "targetSeconds": [duración nominal del discurso actual en segundos],
        "isRunning": [true/false],
        "timeElapsed": "[tiempo transcurrido en la forma 00:00:00.000]"
    }
}</pre>

Si `success` es `true`, el temporizador se inició correctamente y `currentStatus` se refiere al temporizador recién iniciado. Si `success` es `false` (por ejemplo, si intentó iniciar un temporizador mientras otro ya estaba funcionando), `currentStatus` proporciona detalles del estado actual del temporizador.

* talkId: el id del discurso.
* targetSeconds: la duración nominal del discurso en segundos.
* isRunning: un valor booleano que indica si el temporizador se está ejecutando actualmente.
* timeElapsed: la duración transcurrida actualmente en el formato 00:00:00.000 (horas:minutos:segundos.ms).

### Parar un temporizador
Una solicitud DELETE a la siguiente URL detiene un temporizador:

<pre>api/v2/timers/[id discurso]</pre>

Para obtener detalles sobre la respuesta de OnlyT, consulte más arriba en "Inicio de un temporizador".

## Timbre
La campana del temporizador puede sonar publicando en el siguiente URI:

<pre>api/v2/bell</pre>

Tenga en cuenta que la campana debe estar habilitada en las opciones OnlyT.

## Manejo de errores
Se utilizan códigos de error http estándar siempre que sea posible. Una solicitud exitosa se encuentra con una respuesta que tiene un código de estado "ok" (200), pero suponga que intenta OBTENER un temporizador de discurso que no existe, por ejemplo, utilizando la siguiente dirección: `http://[dirección IP]:8096/api/v2/timers/1234567890`

En este caso, la API OnlyT devuelve un código de error http 404 ("no encontrado").

La API OnlyT también devuelve un objeto de error JSON en el siguiente formato si hay más información disponible:

<pre>{
  "errorCode":[Un código de error interno],
  "errorMessage":"[Descripción del error.]",
}</pre>

**Lista de códigos de error**

Se utilizan los siguientes códigos de error (devueltos en el objeto de error JSON descrito anteriormente):

<table>
 <thead>
  <tr>
   <th>Código</th>
   <th>Mensaje y descripción</th>
   <th>Código de estado HTTP</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td>0</td>
   <td>"Éxito"</td>
   <td>200 (ok)</td>
  </tr>
  <tr>
   <td>1129</td>
   <td>"El temporizador no existe": ha especificado un índice de temporizador que no existe. Por ejemplo,
        <code>api/v2/timers/123456789</code>
   </td>
   <td>404 (no encontrado)</td>
  </tr>
  <tr>
   <td>1130</td>
   <td>"URI con formato incorrecto": ha especificado un URI con demasiados segmentos. Por ejemplo <code>api/v2/timers/1000/foo</code>
   </td>
   <td>400 (solicitud incorrecta)</td>
  </tr>
  <tr>
   <td>1131</td>
   <td>"URI con formato incorrecto": ha especificado un URI con muy pocos segmentos. Por ejemplo <code>api/v2/</code>
   </td>
   <td>400 (solicitud incorrecta)</td>
  </tr>
  <tr>
   <td>1134</td>
   <td>"URI con formato incorrecto": ha especificado un prefijo que OnlyT no puede manejar. Por ejemplo <code>api/v2/foobar/1</code>
   </td>
   <td>400 (solicitud incorrecta)</td>
  </tr>
  <tr>
   <td>1135</td>
   <td>"Método http incorrecto utilizado": ha utilizado un método http que no es compatible con el recurso de destino. Por ejemplo, no puede emitir una solicitud POST a la raíz del recurso de temporizadores</td>
   <td>405 (Método no permitido)</td>
  </tr>
  <tr>
   <td>1138</td>
   <td>"Versión de API no admitida": está intentando utilizar una versión de API que no es compatible con esta versión de OnlyT</td>
   <td>400 (solicitud incorrecta)</td>
  </tr>
  <tr>
   <td>1139</td>
   <td>"No disponible en la versión de API seleccionada": está intentando utilizar parte de la API que no está disponible en la versión de API que especificó en el URI</td>
   <td>400 (solicitud incorrecta)</td>
  </tr>
  <tr>
   <td>1140</td>
   <td>"Código API no válido": no ha especificado un código de seguridad válido en el encabezado (o cadena de consulta) de su solicitud</td>
   <td>401 (no autorizado)</td>
  </tr>
  <tr>
   <td>1151</td>
   <td>"API no está habilitada": la API relevante no está habilitada</td>
   <td>401 (no autorizado)</td>
  </tr>
  <tr>
   <td>1155</td>
   <td>"Dirección de suscripción no encontrada": se especificó una dirección incorrecta en una solicitud de suscripción de notificación de evento</td>
   <td>400 (solicitud incorrecta)</td>
  </tr>
  <tr>
   <td>1156</td>
   <td>"Puerto de suscripción no encontrado": se especificó un número de puerto incorrecto en una solicitud de suscripción de notificación de evento</td>
   <td>400 (solicitud incorrecta)</td>
  </tr>
  <tr>
   <td>5128</td>
   <td>"Error desconocido" - cualquier otro error</td>
   <td>500 (error de servidor interno)</td>
  </tr>
 </tbody>
</table>

Tenga en cuenta que todos los errores se registran en el registro de eventos de Windows.

## Consejos de uso
Intente mantener el número de llamadas de red al mínimo. En particular, si desea actualizar dinámicamente el valor de un temporizador, no intente sondear el servidor OnlyT cada 100 ms; sondee una vez para obtener el valor de un temporizador y luego mantenga la pantalla utilizando un temporizador basado en el cliente, tal vez vuelva a sondear cada 2 o 3 segundos solo para verificar que el temporizador no se haya detenido (por ejemplo, por el operador OnlyT).
