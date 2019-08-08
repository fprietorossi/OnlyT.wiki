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


