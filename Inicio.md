Esta página proporciona instrucciones breves sobre el uso del software de temporizador de reuniones OnlyT. Se ejecuta en Windows 10 y requiere .NET Framework 5

También vea esta página traducida al [Inglés](https://github.com/AntonyCorbett/OnlyT/wiki) o al [Polaco](https://github.com/bergerchemical/OnlyT/wiki).

Descargue y ejecute el archivo [OnlyTSetup.exe](https://github.com/AntonyCorbett/OnlyT/releases/latest). OnlyT no instala archivos DLL del sistema, no registra archivos ni altera su sistema de ninguna otra manera. Cuando finalice la instalación, ejecute OnlyT desde el acceso directo del escritorio o el menú Inicio de Windows.

Consulte también esta nota sobre [Malware](https://github.com/fprietorossi/OnlyT/wiki/Malware).

# Configuración
## En breve
Opcionalmente, seleccione una ventana de Temporizador en la página Configuración; esto se utiliza para proyectar el temporizador en una pantalla que está frente al discursante.

## En detalle
Esta sección describe cada una de las configuraciones en detalle. Tenga en cuenta que se trata de mantener la documentación actualizada y que a veces puede referirse a funciones o configuraciones que solo están disponibles en una versión preliminar del software.

### Principal

**Principal => Monitor** : OnlyT muestra todos los dispositivos de visualización conectados a su PC. Seleccione uno para que la ventana del temporizador sea visible para el discursante. Establezca en "Ninguno" si no es necesario.

**Principal => Mostrar en una ventana** : Marque esta casilla si desea mostrar el temporizador en una ventana móvil/ajustable en lugar de en un monitor específico. Esto puede resultar útil cuando desee incluir el temporizador en una escena compuesta para su transmisión. Tenga en cuenta que algunas de las opciones de estilo del temporizador no están disponibles cuando se utiliza este modo.

**Principal => Modo** : Elija un modo de funcionamiento (manual, basado en archivos o automático). El modo de funcionamiento determina cómo se obtienen cada parte de la reunión. En el modo Manual, no hay partes de reunión y debe especificar la hora de cada parte manualmente (utilizando los botones "incrementar" y "disminuir" en la ventana principal). En el modo automático (predeterminado), OnlyT elige las partes de la reunión en función de la fecha actual. Tenga en cuenta que el modo automático _requiere una conexión a Internet sin filtrar_ para que OnlyT pueda descargar periódicamente los horarios de las reuniones. En el modo basado en archivos, puede especificar un archivo xml llamado "talk_schedule.xml" que contiene las partes de la reunión, almacenado en su carpeta "Documentos\OnlyT". Un archivo xml de muestra está contenido en la raíz de la carpeta de instalación de OnlyT; debe modificarlo para adaptarlo a sus necesidades y copiarlo a su carpeta "Documentos\OnlyT". El modo basado en archivos es para usuarios avanzados.

**Principal => Formato de reloj digital** : Especifique el formato del reloj digital en la ventana del temporizador. OnlyT detecta automáticamente su configuración regional al inicio, pero puede anularla aquí. Tenga en cuenta que si elige mostrar las designaciones "am/pm", los segundos no se muestran (para mejorar la legibilidad).

**Principal => Mostrar segundos** : Muestra los segundos en el reloj digital (cuando se muestra la hora del día). Tenga en cuenta que si elige mostrar las designaciones "am/pm", esta opción está desactivada (consulte más arriba en Formato del reloj digital).

### Modo automático

**Modo automático => Reunión** : cuando está en modo automático, OnlyT selecciona automáticamente la reunión entre semana o de fin de semana en función de la fecha actual. Sin embargo, puede elegir manualmente la reunión de esta lista desplegable. Si cambia manualmente la configuración, la reunión elegida ("entre semana" o "fin de semana") permanece seleccionada hasta que OnlyT se cierre.

**Modo automático => Modos adaptativo entre semana y fin de semana** : el modo adaptativo es una forma de ajustar automáticamente los tiempos de las asignaciones a medida que avanza la reunión. Esto funciona analizando los tiempos de inicio _planificados y reales_ de las asignaciones para determinar si los elementos posteriores deben reducirse en duración (modos _unidireccionales y bidireccionales_) o prolongarse (solo modo _bidireccional_ ). Como parte de la heurística, Only-T deduce la hora de inicio de la reunión en función del inicio del primer temporizador ("ajustando" al cuarto de hora más cercano). Tenga en cuenta que la duración de algunos elementos nunca se adaptan: depende del formato de la reunión. La adaptación de los temporizadores (ya sean reduciendo o prolongando) es proporcional a la duración planificada de cada elemento.

**Modo automático => El fin de semana incluye el viernes** : marque esta casilla si su reunión de fin de semana está programada para un viernes; simplemente extiende el fin de semana de viernes a domingo.

**Modo automático => Visita de Superintendente** : marque esta casilla si es la semana de la visita del superintendente de circuito. OnlyT ajusta automáticamente el horario de las asignaciones en consecuencia. Tenga en cuenta que esta configuración no se guarda automáticamente entre reuniones. Consulte también el argumento de la línea de comandos "--covisit" para conocer otra forma de configurar esta opción.

**Modo automático => Alternar visita Superintendente Circuito** : marque esta casilla para mostrar un botón de alternancia "Visita superintendente" en la página del operador.

**Modo automático => Hacer persistente el horario del estudiante** : marque esta casilla si desea mostrar la duración de la asignación de un estudiante después de la conclusión de este. Esta visualización estática permanece en pantalla durante poco más de 1 minuto para que el presidente pueda consultarla si es necesario. Cuando finaliza el minuto, la pantalla del cronómetro vuelve al reloj estándar, avisando al presidente de que se acabó el tiempo asignado. (El presidente necesita comprender estas señales).

**Modo automático => Modo de compatibilidad con JW Library** : si está marcado, OnlyT intentará cooperar con la aplicación JW Library (y la aplicación JW Library Sign Language) durante el uso de las pantallas. Esto generalmente se usa si desea mostrar el temporizador de cuenta regresiva de la reunión en las pantallas principales. Si usa este modo, se recomienda que tenga un escritorio de Windows negro en los monitores. Consulte también [Compatibilidad con JW Library](https://github.com/fprietorossi/OnlyT/wiki/Compatibilidad-con-JW-Library).

Consulte también [JwMediaWin](https://github.com/AntonyCorbett/JwlMediaWin), que ofrece una mejor solución para la interoperación entre JW Library y otras aplicaciones de medios como OnlyT.

**Modo automático => Generar informes** : marque esta opción para generar informes de tiempo en formato PDF. Los informes se almacenan en la carpeta Documentos\OnlyT\TimingReports. Haga clic en el icono de la carpeta para abrir la carpeta en el Explorador de archivos de Windows. Tenga en cuenta que los informes sólo se producen cuando está en modo "Automático" (que cubre las reuniones estándar entre semana y fin de semana). OnlyT utiliza una heurística para determinar si los valores de tiempo corresponden a los de un programa de reunión _real_ , así que no se sorprenda si no genera un informe de prueba

Consulte [Informes de tiempo](https://github.com/fprietorossi/OnlyT/wiki/Informes-de-tiempo) para obtener información adicional.

### Timbre

**Timbre => Activado** : marque esta casilla para activar la campana del temporizador. Cuando corresponda, se muestra un icono de campana en la parte superior izquierda de la ventana principal. Si un discurso dura más de lo programado, suena la campana (si la opción "Sonido automático" está habilitada). Alternativamente, puede hacer clic en el icono para hacer sonar la campana manualmente.

**Timbre => Sonar automáticamente** : marque esta casilla para que la campana suene automáticamente.

**Timbre => Volumen** : Ajusta el volumen de la campana del temporizador. Tenga en cuenta que la fuente del audio de la campana es un archivo llamado "bell.mp3"; puede proporcionar un archivo bell.mp3 alternativo si lo desea. El audio se envía al dispositivo de reproducción de audio predeterminado de Windows.

### Ventana del temporizador

**Ventana del temporizador => Modo de reloj a pantalla completa** : seleccione los elementos que desea mostrar en la ventana del temporizador cuando muestre la hora del día en modo de pantalla completa.

**Ventana del temporizador => Ancho de pantalla dividida** : use el control deslizante para ajustar el ancho del panel del reloj en el modo de temporizador. Tenga en cuenta que si configura el panel del reloj al 100% de ancho, el temporizador nunca se mostrará en la ventana Temporizador (puede usar esta función para mostrar un reloj de pared estándar).

**Ventana del temporizador => Marco del reloj** : marque esta casilla para mostrar un marco de borde las 24 horas del día.

**Ventana del temporizador => Marco del Temporizador** : marque esta casilla para mostrar un marco de borde alrededor del temporizador.

**Ventana del temporizador => Gradiente del fondo del reloj** : marque esta casilla para mostrar un degradado de fondo detrás del reloj.

**Ventana del temporizador => Gradiente del fondo del temporizador** : marque esta casilla para mostrar un degradado de fondo detrás del temporizador.

**Ventana del temporizador => Hora del día debajo del temporizador** : marque esta casilla para mostrar la hora del día en el temporizador (esto generalmente solo se usa cuando elige ocultar el panel del reloj izquierdo usando el control deslizante de pantalla dividida).

**Ventana del temporizador => Temporizador cuenta hacia arriba** : marque esta opción para que el temporizador cuente hacia arriba en lugar de hacia abajo. En general, se piensa que esto es más difícil porque no hay indicación del tiempo objetivo (lo cual no es realmente viable si se utiliza el tiempo adaptativo).

**Ventana del temporizador => Mostrar sector en el reloj analógico** : marque para mostrar el sector verde de duración del temporizador en el reloj analógico.

**Ventana del temporizador => Mostrar el puntero del ratón** : marque esta opción para mostrar el puntero del mouse cuando el mouse esté sobre la ventana del temporizador. El valor predeterminado está desactivado.

**Ventana del temporizador => Reloj plano** : marque esta opción para mostrar el reloj analógico sin los efectos 3D (¡una diferencia sutil!)

**Ventana del temporizador => Persistir la duración del discurso por** : especifique cuánto tiempo debe mostrarse la duración final del discurso después de la conclusión del discurso (esto puede ser útil para el presidente). Esto solo se aplica a discursos con el atributo "persistir", como los discursos estudiantiles en modo Automático.

### Acceso remoto

OnlyT tiene un servidor web incorporado para proporcionar un reloj en un navegador web (generalmente en un dispositivo remoto) y también para permitir que [las aplicaciones móviles](https://github.com/fprietorossi/OnlyT/wiki/Interfaz-de-programaci%C3%B3n-(API)) controlen las funciones del temporizador. La información sobre las aplicaciones de control remoto de Android e iOS está disponible aquí: [https://www.facebook.com/RemoteForOnlyT/](https://www.facebook.com/RemoteForOnlyT/)

**Acceso remoto => Puerto** : seleccione el puerto en el que escucha el servidor web OnlyT.

**Acceso remoto => Abrir puerto** : haga clic en este botón para abrir el puerto después de haberlo seleccionado. Se necesita una función administrativa y se le pedirá el permiso correspondiente.

### Reloj Web

**Reloj Web => Activado** : Marque para habilitar el reloj web. Puede ver el temporizador (por ejemplo, en un teléfono o tableta que esté conectado a la misma red que su PC) navegando a http://[direccion_ip]/index (donde "direccion_ip" es la dirección IP de su PC). Debe asegurarse de que su PC tenga una dirección IP estática para usar esta función.

La URL del reloj web se muestra junto con el correspondiente código QR.

### Aplicaciones remotas

**Aplicaciones remotas => Activado** : marque para habilitar el uso de la API para controlar las funciones OnlyT (por ejemplo, iniciar y detener el temporizador). La información sobre las aplicaciones de control remoto de Android e iOS está disponible aquí: [https://www.facebook.com/RemoteForOnlyT/](https://www.facebook.com/RemoteForOnlyT/)

**Aplicaciones remotas => Limitar** : marque para regular las solicitudes de API cuando sean demasiadas. El valor predeterminado es activado.

**Aplicaciones remotas => Dirección IP** : solo lectura (solo para referencia).

**Aplicaciones remotas => Puerto** : solo lectura (solo para referencia). Consulte la sección Acceso remoto si desea cambiar el puerto.

**Aplicaciones remotas => Código de acceso** : ingrese un código que deben proporcionar los clientes API (opcional).

### Cuenta atrás para reunión

**Cuenta atrás para reunión => Monitor** : seleccione un monitor en el que mostrar una cuenta regresiva de 5 minutos al comienzo de su reunión. Si está utilizando JW Library para la reproducción multimedia, se recomienda que no _muestre_ la cuenta regresiva en los monitores principales. Sin embargo, si elige hacerlo, active el "Modo de compatibilidad con JW Library" y lea la sección [Compatibilidad con JW Library](https://github.com/fprietorossi/OnlyT/wiki/Compatibilidad-con-JW-Library) .

**Cuenta regresiva de la reunión => Mostrar en una ventana** : marque esta casilla si desea mostrar la cuenta regresiva de la reunión en una ventana móvil o ajustable en lugar de en un monitor específico. Esto puede resultar útil cuando desee incluirlo en una escena compuesta para su transmisión. Tenga en cuenta que el modo de ventana y el modo transparente (ver más abajo) son incompatibles.

**Cuenta atrás para reunión => Posición** : especifique la ubicación en pantalla del panel de cuenta regresiva (solo aplicable cuando el nivel de Zoom es inferior al máximo).

**Cuenta atrás para reunión => Zoom** : especifique el tamaño del panel de cuenta regresiva.

**Cuenta atrás para reunión => Mostrar marco** : marque esta casilla para enmarcar el temporizador de cuenta regresiva (con un borde y fondo graduado).

**Cuenta regresiva de la reunión => Fondo transparente** : marque esta casilla para que el fondo sea transparente. Si no está marcado, el fondo es negro. Tenga en cuenta que si desea utilizar la opción de transparencia para mostrar la cuenta atrás encima del texto del año de la Biblioteca JW, debe utilizar la herramienta JwlMediaWin ( https://github.com/AntonyCorbett/JwlMediaWin ). Tenga en cuenta que el modo transparente y el modo de ventana son incompatibles.

**Cuenta atrás para reunión => Elementos** : elija si desea mostrar el reloj análogo, digital o ambos.

**Cuenta atrás para reunión => Duración (mins)** : especifique la duración del temporizador de cuenta regresiva en minutos. Seleccione de la lista desplegable.

**Cuenta atrás para reunión => Horas de inicio de reuniones** : especifique las horas de inicio de sus reuniones (1 por línea). El temporizador de cuenta regresiva comienza automáticamente.

### Varios

**Varios => Permitir el cambio a cuenta ascendente** : marque esta casilla para permitir al usuario alternar entre cuenta hacia atrás y cuenta hacia adelante en la ventana principal (haciendo clic en la flecha pequeña en la parte inferior derecha del panel del temporizador).

**Varios => Siempre en la parte superior** : marque esta casilla para permitir que OnlyT permanezca en la parte superior de otras ventanas de la aplicación. Tenga en cuenta que si se muestra la ventana multimedia, Only-T adoptará automáticamente un modo 'siempre en la parte superior' para evitar que la ventana de la aplicación se atasque detrás de la ventana multimedia.

**Varios => Reducir al minimizar** :

**Varios => Nivel de registro** - seleccione un nivel de registro adecuado (el valor predeterminado es "Información"). OnlyT registra cierta información de diagnóstico en un archivo en la carpeta Documentos\OnlyT\Logs. Esto puede ser útil si tiene problemas. Utilice las opciones "Detallado" y "Depuración" solo cuando diagnostique problemas.

**Varios => Idioma** - elija un idioma de interfaz de usuario. Tenga en cuenta que debe cerrar y volver a abrir OnlyT después de realizar un cambio de idioma.

# Operación
Inicie y detenga el cronómetro usando el botón en la ventana principal. Cuando el temporizador está funcionando, no puede modificar la duración de los elementos, navegar a la página de configuración, etc. El tiempo cuenta regresivamente en segundos desde la duración inicial. Si la campana está habilitada para un discurso, se muestra un ícono de campana en la parte superior izquierda del temporizador y suena una campana automáticamente al final de la duración del discurso. Puede hacer clic en el icono de la campana para activarlo o desactivarlo.

Haga clic en el botón Configuración en la página principal para mostrar la página Configuración. En la página Configuración, haga clic en el botón Atrás para regresar a la página principal. La configuración se guarda automáticamente.

Si la duración de un discurso es editable, use los botones Incrementar y Disminuir para modificar la duración en incrementos de 1 minuto. Utilice Ctrl y haga clic para ajustar el temporizador en incrementos de 15 segundos, o Mayús y haga clic en incrementos de 5 minutos.

Cuando detienes un temporizador, OnlyT avanza automáticamente al siguiente discurso de la lista para que comiences a temporizar nuevamente.

Tenga en cuenta que no puede cerrar la aplicación cuando hay un temporizador activo; primero debes detener el temporizador.

Tenga en cuenta que el sector verde que se muestra en el reloj analógico durante la temporización representa la duración del discurso actual. Para mayor claridad, cuando un discurso dura más de 60 minutos, el reloj solo muestra el sector durante los últimos 60 minutos del discurso.

## Opciones de línea de comando
Puede especificar la opción de línea de comando "/id=" para incluir un identificador único al almacenar la configuración. Por ejemplo, si agrega "/id=Warwick" (sin las comillas) al destino de un acceso directo de escritorio de OnlyT y luego inicia el programa, cualquier configuración que cree será específica del acceso directo "Warwick".

El modificador "--nogpu" se puede especificar si desea deshabilitar toda la aceleración de gráficos de hardware para la aplicación OnlyT. Esto sólo debe usarse si la ventana principal no se muestra correctamente (muy ocasionalmente, un controlador de dispositivo gráfico pudiera ser incompatible con las aplicaciones Microsoft WPF).

El modificador "--nosettings" se puede especificar si desea desactivar el botón "Configuración".

El modificador "--nomutex" le permite ejecutar múltiples instancias de la aplicación, por ejemplo, si desea usarla como una simple pantalla de reloj en un monitor y como un temporizador en otro. Normalmente debe asegurarse de que las instancias tengan diferentes valores "/id" (ver arriba) para que las configuraciones se puedan configurar de forma independiente para cada instancia.

Utilice las opciones de línea de comandos "/monitor=" y "/cmonitor=" para especificar el temporizador y los monitores de cuenta regresiva. Estas configuraciones anularán las almacenadas en las opciones de su programa. Tenga en cuenta que el valor especificado debe ser un número y debe corresponder a la ubicación del monitor tal como aparece en la lista de monitores (consulte la página Configuración). Por ejemplo, si desea especificar que el monitor del temporizador sea el que aparece primero en la lista de pantallas, especifique "/monitor=1".

La opción "/datetime=" generalmente solo se usa con fines de prueba. Le permite anular la fecha y hora reales y hacer que OnlyT funcione con una fecha y hora ficticias . Por ejemplo, si usa /datetime="2020-12-01:10:00" OnlyT asumirá que la fecha y hora del inicio del programa es el 1 de diciembre de 2020, a las 10:00 a. m. Utilice el reloj de 24 horas y el formato exacto que se muestra arriba.

El argumento de línea de comando "--covisit" se puede utilizar para configurar la opción Visita del Superintendente de Circuito. Esto se configura más comúnmente en la página Opciones, pero el argumento de la línea de comandos abre más posibilidades.

# Registro
OnlyT mantiene un registro (un archivo de texto simple) de actividad que puede ser útil si tiene problemas. El registro se almacena en la carpeta Documentos\OnlyT\Logs.

# Apoyo técnico
Si necesita ayuda, tiene una pregunta o sugerencia, o desea informar un error, hágalo en la página [Problemas](https://github.com/AntonyCorbett/OnlyT/issues) (use el botón **Nuevo problema** y siga las instrucciones). Tenga en cuenta que todos los problemas son de dominio público y la correspondencia es permanente y se puede buscar.

**Importante**

* Busque antes de abrir un problema. Siéntase libre de agregar comentarios a los problemas existentes, incluso si están cerrados.
* Restrinja su nuevo problema a un solo tema.
* Envíe tanta información como pueda. Al hacer clic en el botón **Nuevo problema**, se obtiene una buena plantilla.