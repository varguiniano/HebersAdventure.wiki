# Port a otras plataformas

_Para los haters de Windows y fanboys de Android_

A pesar de que se ha estudiado en innumerables ocasiones portar juegos de RPG Maker a otras plataformas, los resultados nunca llegan a ser prometedores ya que RPG Maker depende de manera completamente irremplazable de la Win32API.dll, biblioteca exclusiva de Windows. Este es el principal motivo por el que RPG Maker no soporta de manera nativa el deployment en plataformas que no sean Windows.

Evitar las dependencias de la Win32API es posible utilizando infinidad de bibliotecas de terceros. De hecho este método se ha utilizado para portar algunos juegos de RPG Maker a Android mediante una app llamada [Neko RPGXP Player](https://play.google.com/store/apps/details?id=net.kernys.rgss&hl=en) o juegos tan famosos como [To the Moon](http://freebirdgames.com/to_the_moon/) a Linux. 

Sin embargo, dejar de lado la Win32API implicar dejar de lado los RTP, bibliotecas de recursos que son prácticamente el corazón de RPG Maker. El framework utilizado para crear Héber's Adventure, Pokemon Essentials, está basado en los RTP, por lo que la técnica anterior sería imposible de aplicar.

El único port que se ha conseguido hacer de Pokemon Essentials a otras plataformas ha sido a Linux mediante el uso de [Wine](https://www.winehq.org/) y se cree que se la misma manera sería posible portarlo a MacOS. Debido a la inexistencia de una herramienta similar en plataformas móviles o consolas, portar Héber's Adventure a Android, iOS o PS4 es a día de hoy virtualmente IMPOSIBLE. EL único port posible sería a una Xbox One si esta se ha actualizado a Windows 10, y aún así requeriría horas de esfuerzo que no merecen la pena.

Si alguno está interesado en investigar más este asunto o realizar algún port del juego, puede ponerse en contacto con el equipo de desarrollo.

## Actualización

Se ha comprobado que ni el instalador ni los archivos fuente directamente deployeados funcionan en Linux con Wine. Probado con Wine 1.9.20 en Ubuntu 16.40.