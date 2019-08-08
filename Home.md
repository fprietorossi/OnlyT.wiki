Esta página proporciona instrucciones breves sobre el uso del software de temporizador de reuniones OnlyT. Se ejecuta en Windows 10 y requiere .NET Framework 4.7

También vea esta página traducida al [Inglés](https://github.com/AntonyCorbett/OnlyT/wiki) o al [Polaco](https://github.com/bergerchemical/OnlyT/wiki).

Descargue y ejecute el archivo [OnlyTSetup.exe](https://github.com/AntonyCorbett/OnlyT/releases/latest). OnlyT no instala archivos DLL del sistema, no registra archivos ni se mete con su sistema. Cuando finalice la instalación, ejecute OnlyT desde el acceso directo del escritorio o el menú Inicio de Windows.

Consulte también esta nota sobre [Malware](https://github.com/fprietorossi/OnlyT/wiki/Malware).

# Configuración
## En breve
Opcionalmente, seleccione una ventana de Temporizador en la página Configuración; esto se utiliza para proyectar el temporizador en una pantalla que está frente al discursante.

## En detalle
Esta sección describe cada una de las configuraciones en detalle. Tenga en cuenta que se trata de mantener la documentación actualizada y que a veces puede referirse a funciones o configuraciones que solo están disponibles en una versión preliminar del software.

**Principal => Monitor** - OnlyT enumera todos los dispositivos de visualización conectados a su PC. Seleccione uno para que la ventana del temporizador sea visible para el discursante. Establezca en "Ninguno" si no es necesario.

**Principal => Modo** - Elija un modo de funcionamiento (manual, basado en archivos o automático). El modo de funcionamiento determina cómo se obtienen cada parte de la reunión. En el modo Manual, no hay partes de reunión y debe especificar la hora de cada parte manualmente (utilizando los botones "incrementar" y "disminuir" en la ventana principal). En el modo automático (predeterminado), OnlyT elige las partes de la reunión en función de la fecha actual. Tenga en cuenta que el modo automático _requiere una conexión a Internet sin filtrar_ para que OnlyT pueda descargar periódicamente los horarios de las reuniones. En el modo basado en archivos, puede especificar un archivo xml llamado "talk_schedule.xml" que contiene las partes de la reunión, almacenado en su carpeta "Documentos\OnlyT". Un archivo xml de muestra está contenido en la raíz de la carpeta de instalación de OnlyT; debe modificarlo para adaptarlo a sus necesidades y copiarlo a su carpeta "Documentos\OnlyT". El modo basado en archivos es para usuarios avanzados.

**Principal => Formato de reloj digital** - Especifique el formato del reloj digital en la ventana del temporizador. OnlyT detecta automáticamente su configuración regional al inicio, pero puede anularla aquí. Tenga en cuenta que si elige mostrar las designaciones "am/pm", los segundos no se muestran (para mejorar la legibilidad).

**Principal => Mostrar segundos** - Muestra los segundos en el reloj digital (cuando se muestra la hora del día). Tenga en cuenta que si elige mostrar las designaciones "am/pm", esta opción está desactivada (consulte más arriba en Formato del reloj digital).

**Modo automático => Reunión** - cuando está en modo automático, OnlyT selecciona automáticamente la reunión de mitad de semana o de fin de semana en función de la fecha actual. Sin embargo, puede elegir manualmente la reunión de esta lista desplegable. Si cambia manualmente la configuración, la reunión elegida ("entre semana" o "fin de semana") permanece seleccionada hasta que OnlyT se cierre.

**Modo automático => Modos de adaptación entre semana y fin de semana** - el modo adaptativo es una forma de ajustar automáticamente los tiempos de las conversaciones a medida que avanza la reunión. Esto funciona analizando los tiempos de inicio planificados y reales de las conversaciones para determinar si los elementos posteriores deben reducirse en longitud (modos unidireccionales y bidireccionales) o prolongarse (solo modo bidireccional). Como parte de la heurística, Only-T deduce la hora de inicio de la reunión en función del inicio del primer temporizador ("ajuste" al cuarto de hora más cercano). Tenga en cuenta que algunas duraciones de los elementos nunca se adaptan, depende del formato de la reunión. La adaptación de los temporizadores (ya sean deducciones o adiciones involucradas) es proporcional a la duración planificada de cada elemento.

**Modo automático => Visita de Superintendente** - marque esta casilla si es la semana de la visita del superintendente de circuito. OnlyT ajusta automáticamente el horario de los discursos en consecuencia. Tenga en cuenta que esta configuración no se guarda automáticamente entre sesiones.

**Modo automático => Alternar visita Superintendente Circuito** - marque esta casilla para mostrar un botón de alternancia "Visita superintendente" en la página del operador.

**Modo automático => Hacer persistente el horario del estudiante** - marque esta casilla si desea mostrar la duración del discurso de un estudiante después de la conclusión del discurso. Esto puede ser útil para el presidente.

**Modo automático => Modo de compatibilidad con JW Library** - si está marcado, OnlyT intentará cooperar con la aplicación JW Library (y la aplicación JW Library Sign Language) sobre el uso de las pantallas. Esto se usa generalmente si desea mostrar el temporizador de cuenta regresiva de la reunión en las pantallas principales de medios. Si usa este modo, se recomienda que tenga un escritorio de Windows negro en los monitores de medios. Ver también [Compatibilidad con JW Library](https://github.com/fprietorossi/OnlyT/wiki/Compatibilidad-con-JW-Library).

Consulte también [JwlMediaWin](https://github.com/AntonyCorbett/JwlMediaWin), que ofrece una mejor solución para la interoperación entre JW Library y otras aplicaciones de medios como OnlyT.

**Modo automático => Generar informes** - marque esta opción para generar informes de tiempo en formato PDF. Los informes se almacenan en la carpeta Documentos\OnlyT\TimingReports. Haga clic en el icono de la carpeta para abrir la carpeta en el Explorador de archivos de Windows. Tenga en cuenta que los informes solo se producen cuando está en modo "Automático" (que cubre las reuniones estándar entre semana y fin de semana). OnlyT utiliza una heurística para determinar si los valores de tiempo corresponden a los de un programa de reunión real, ¡así que no se sorprenda si no genera un informe de prueba!

Consulte [Informes de tiempo](https://github.com/fprietorossi/OnlyT/wiki/Informes-de-tiempo) para obtener información adicional.

**Timbre => Activado** - marque esta casilla para activar la campana del temporizador. Cuando corresponda, se muestra un icono de campana en la parte superior izquierda de la ventana principal. Si un discurso dura más de lo programado, suena la campana (si la opción "Sonido automático" está habilitada). Alternativamente, puede hacer clic en el icono para hacer sonar la campana manualmente.

**Timbre => Sonar automáticamente** - marque esta casilla para que la campana suene automáticamente.

**Timbre => Volumen** - Ajusta el volumen de la campana del temporizador. Tenga en cuenta que la fuente del audio de la campana es un archivo llamado "bell.mp3"; puede proporcionar un archivo bell.mp3 alternativo si lo desea. El audio se envía al dispositivo de reproducción de audio predeterminado de Windows.

**Ventana del temporizador => Modo de reloj a pantalla completa** - seleccione los elementos que desea mostrar en la ventana del temporizador cuando muestre la hora del día en modo de pantalla completa.

**Ventana del temporizador => Ancho de pantalla dividida** - use el control deslizante para ajustar el ancho del panel del reloj en el modo de temporizador. Tenga en cuenta que si configura el panel del reloj al 100% de ancho, el temporizador nunca se mostrará en la ventana Temporizador (puede usar esta función para mostrar un reloj de pared estándar).

**Ventana del temporizador => Mostrar marco** - marque esta casilla para enmarcar el reloj del temporizador (con un borde y un fondo graduado, no del gusto de todos).

**Ventana del temporizador => Hora del día debajo del temporizador** - marque esta casilla para mostrar la hora del día debajo del temporizador (esto generalmente solo se usa cuando elige ocultar el panel del reloj izquierdo usando el control deslizante de pantalla dividida).

**Ventana del temporizador => El temporizador cuenta hacia arriba** - Marque para hacer que el temporizador cuente hacia arriba en lugar de hacia abajo. En general, se cree que esto es más difícil porque no hay indicación del tiempo objetivo (que no es realmente viable si se usa el tiempo adaptativo).

**Ventana del temporizador => Mostrar sector en el reloj analógico** - marque para mostrar el sector verde del temporizador en el reloj analógico.

**Ventana del temporizador => Mostrar puntero del ratón** - Marque para mostrar el puntero del ratón cuando el ratón esté sobre la ventana del temporizador. El valor predeterminado es desactivado.

**Ventana del temporizador => Persistir la duración del discurso por** - especifique cuánto tiempo se debe mostrar la duración final de la conversación después de la conclusión de una conversación (esto puede ser útil para el presidente). Esto solo se aplica a las conversaciones con el atributo "persistir", como las conversaciones de los estudiantes en modo automático.

**Acceso remoto**

OnlyT tiene un servidor web incorporado para proporcionar un reloj en un navegador web (generalmente en un dispositivo remoto) y también para permitir que [las aplicaciones móviles](https://github.com/fprietorossi/OnlyT/wiki/Interfaz-de-programaci%C3%B3n-(API)) controlen las funciones del temporizador. La información sobre las aplicaciones de control remoto de Android e iOS está disponible aquí: [https://www.facebook.com/RemoteForOnlyT/](https://www.facebook.com/RemoteForOnlyT/)

**Acceso remoto => Puerto** - seleccione el puerto en el que escucha el servidor web OnlyT.

**Acceso remoto => Abrir puerto** - haga clic en este botón para abrir el puerto después de haberlo seleccionado. Se necesita una función administrativa y se le pedirá que se eleve.

**Reloj Web => Activado** - Marque para habilitar el reloj web. Puede ver el temporizador (por ejemplo, en un teléfono o tableta que esté conectado a la misma red que su PC) navegando a http://[direccion_ip]/index (donde "direccion_ip" es la dirección IP de su PC). Debe asegurarse de que su PC tenga una dirección IP estática para usar esta función.

La URL del reloj web se muestra junto con el correspondiente código QR.

**Aplicaciones remotas => Activado** - marque para habilitar el uso de la API para controlar las funciones OnlyT (por ejemplo, iniciar y detener el temporizador). La información sobre las aplicaciones de control remoto de Android e iOS está disponible aquí: [https://www.facebook.com/RemoteForOnlyT/](https://www.facebook.com/RemoteForOnlyT/)

**Aplicaciones remotas => Limitar** - marque para regular las solicitudes de API cuando sean demasiadas. El valor predeterminado es activado.

**Aplicaciones remotas => Dirección IP** - solo lectura (solo para referencia).

**Aplicaciones remotas => Puerto** - solo lectura (solo para referencia). Consulte la sección Acceso remoto si desea cambiar el puerto.

**Aplicaciones remotas => Código de acceso** - ingrese un código que deben proporcionar los clientes API (opcional).

**Cuenta atrás para reunión => Monitor** - seleccione un monitor en el que mostrar una cuenta regresiva de 5 minutos al comienzo de su reunión. Si está utilizando JW Library para la reproducción de medios, se recomienda que no muestre la cuenta regresiva en los monitores principales. Sin embargo, si elige hacerlo, active el "Modo de compatibilidad con JW Library" y lea la sección Compatibilidad con la biblioteca JW .

Cuenta atrás para reunión => Location - especifique la ubicación en pantalla del panel de cuenta regresiva (solo aplicable cuando el nivel de Zoom es inferior al máximo).

Cuenta atrás para reunión => Zoom level - especifique el tamaño del panel de cuenta regresiva.

Cuenta atrás para reunión => Show frame - marque esta casilla para enmarcar el temporizador de cuenta regresiva (con un borde y fondo graduado).

Cuenta atrás para reunión => Elementos - elija si desea mostrar el marcado, la hora digital o ambos.

Cuenta atrás para reunión => Duration (mins) - especifique la duración del temporizador de cuenta regresiva en minutos. Seleccione de la lista desplegable.

Cuenta atrás para reunión => Horas de inicio de la reunión - especifique las horas de inicio de sus reuniones (1 por línea). El temporizador de cuenta regresiva comienza automáticamente.