Si está utilizando OnlyT además de JW Library®, y desea mostrar el temporizador de cuenta regresiva en los monitores principales, puede haber cierta disputa por la pantalla (televisores o proyectores). Aquí es donde el "modo de compatibilidad de biblioteca JW" de OnlyT puede ayudar. Se recomienda que no muestre el temporizador de cuenta regresiva en los monitores principales, pero si realmente desea, continúe leyendo:

Cuando el modo "Compatibilidad con la biblioteca JW" está habilitado, intenta asegurarse de que el fondo de la biblioteca JW (actualmente el texto del año) se restablezca después de que se complete la cuenta regresiva OnlyT. El mecanismo es frágil debido a cómo Windows administra los procesos que intentan controlar ventanas que pertenecen a otras aplicaciones. Siga estas pautas cuando use JW Library y OnlyT juntos:

Establezca el "Modo de compatibilidad de la biblioteca JW" en la configuración de OnlyT.
Asegúrese de que el fondo del escritorio de Windows sea negro. Esto minimiza la distracción causada cuando el control cambia de una aplicación a otra.
Asegúrese de que OnlyT esté activo cuando comience la cuenta regresiva. Si JW Library está activa en el momento en que comienza la cuenta regresiva, OnlyT no podrá anular el texto del año para mostrar la cuenta regresiva. Esta es una restricción impuesta por Windows que evita que una ventana perteneciente a la aplicación actual sea "activada" por otros procesos.
Si el texto del año de la Biblioteca JW no se vuelve a mostrar una vez que la cuenta atrás ha finalizado, haga clic en el icono de la Biblioteca JW en la barra de tareas de Windows y seleccione la ventana secundaria. Si aún no se muestra el texto del año, cambie la configuración de la Biblioteca JW "Reproducir video en la segunda pantalla".

### Nota técnica sobre la ventana multimedia JW Library JWL
Esta información era correcta en julio de 2018 (versión 10.4.24257 de JW Library para Windows).

En las aplicaciones para Windows 10 UWP hay un modo opcional de "pantalla completa" para las aplicaciones y sus ventanas. Puede ver esto abriendo JWL y presionando SHIFT-WIN-ENTER. Tenga en cuenta que esto hace que JW Library esté en pantalla completa sin barra de título. Cuando está en este modo, la aplicación se minimizará automáticamente cuando otra aplicación aparezca en primer plano en el mismo monitor (aparentemente es una función amigable para tabletas pero no se desactiva al desactivar el modo tableta). Use SHIFT-WIN-ENTER para alternar entre los modos.

Cuando se muestra la ventana de medios (por ej., Texto del año o un video), JW Library lo muestra en este modo especial de pantalla completa. Esto significa que si abre otra ventana (o incluso arrastra una ventana desde otro monitor), se minimizará (Windows cree que desea mostrar algo más y, por lo tanto, aparta la ventana de medios de la Biblioteca JW). Esto lo hace bastante frágil, ¡así que ten cuidado!

## JwlMediaWin
Consulte también [JwlMediaWin](https://github.com/AntonyCorbett/JwlMediaWin), que ofrece una mejor solución para la interoperación entre JW Library y otras aplicaciones de medios como OnlyT.

"JW Library" es una marca registrada de Watch Tower Bible and Tract Society of Pennsylvania.