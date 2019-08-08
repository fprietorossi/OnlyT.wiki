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

**Principal => Formato del reloj digital** - Especifique el formato del reloj digital en la ventana del temporizador. OnlyT detecta automáticamente su configuración regional al inicio, pero puede anularla aquí. Tenga en cuenta que si elige mostrar las designaciones "am/pm", los segundos no se muestran (para mejorar la legibilidad).

**Principal => Mostrar segundos** - Muestra los segundos en el reloj digital (cuando se muestra la hora del día). Tenga en cuenta que si elige mostrar las designaciones "am/pm", esta opción está desactivada (consulte más arriba en Formato del reloj digital).

**Modo automático => Reunión** - cuando está en modo automático, OnlyT selecciona automáticamente la reunión de mitad de semana o de fin de semana en función de la fecha actual. Sin embargo, puede elegir manualmente la reunión de esta lista desplegable. Si cambia manualmente la configuración, la reunión elegida ("entre semana" o "fin de semana") permanece seleccionada hasta que OnlyT se cierre.

**Modo automático => Modos adaptativos entre semana y fin de semana** - el modo adaptativo es una forma de ajustar automáticamente los tiempos de las conversaciones a medida que avanza la reunión. Esto funciona analizando los tiempos de inicio planificados y reales de las conversaciones para determinar si los elementos posteriores deben reducirse en longitud (modos unidireccionales y bidireccionales) o prolongarse (solo modo bidireccional). Como parte de la heurística, Only-T deduce la hora de inicio de la reunión en función del inicio del primer temporizador ("ajuste" al cuarto de hora más cercano). Tenga en cuenta que algunas duraciones de los elementos nunca se adaptan, depende del formato de la reunión. La adaptación de los temporizadores (ya sean deducciones o adiciones involucradas) es proporcional a la duración planificada de cada elemento.

**Modo automático => Visita de superintendente** - marque esta casilla si es la semana de la visita del superintendente de circuito. OnlyT ajusta automáticamente el horario de los discursos en consecuencia. Tenga en cuenta que esta configuración no se guarda automáticamente entre sesiones.

**Modo automático => Alternar visita de superintendente** - marque esta casilla para mostrar un botón de alternancia "Visita superintendente" en la página del operador.

**Modo automático => Hacer persistente el horario del estudiante** - marque esta casilla si desea mostrar la duración del discurso de un estudiante después de la conclusión del discurso. Esto puede ser útil para el presidente.

**Modo automático => Modo de compatibilidad de JW Library** - si está marcado, OnlyT intentará cooperar con la aplicación JW Library (y la aplicación JW Library Sign Language) sobre el uso de las pantallas. Esto se usa generalmente si desea mostrar el temporizador de cuenta regresiva de la reunión en las pantallas principales de medios. Si usa este modo, se recomienda que tenga un escritorio de Windows negro en los monitores de medios. Ver también [Compatibilidad con JW Library](https://github.com/fprietorossi/OnlyT/wiki/Compatibilidad-con-JW-Library).

Consulte también [JwlMediaWin](https://github.com/AntonyCorbett/JwlMediaWin), que ofrece una mejor solución para la interoperación entre JW Library y otras aplicaciones de medios como OnlyT.

**Modo automático => Generar informes** - marque esta opción para generar informes de tiempo en formato PDF. Los informes se almacenan en la carpeta Documentos\OnlyT\TimingReports. Haga clic en el icono de la carpeta para abrir la carpeta en el Explorador de archivos de Windows. Tenga en cuenta que los informes solo se producen cuando está en modo "Automático" (que cubre las reuniones estándar entre semana y fin de semana). OnlyT utiliza una heurística para determinar si los valores de tiempo corresponden a los de un programa de reunión real, ¡así que no se sorprenda si no genera un informe de prueba!

Consulte Informes de tiempo para obtener información adicional.
