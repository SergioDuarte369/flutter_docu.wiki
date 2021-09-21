# Conceptos Básicos de Desarrollo Nativo
## Conocimientos básicos de Android e iOS para Flutter

### Archivo build.gradle - Android

-El archivo .gradle y el archivo .idea, los genera Android Studio automaticamente. Un error frecuente es que no funcione la app debido a una mala construcción de este archivo. En estos caso tenemos que eliminar el folder .idea, cerrar Android Studio, volvemos a abrir y corremos la app, esto soluciona el problema la mayoría de las veces.

--El archivo build.gradle se encuentra dentro de app/build.gradle

-Normalmente agregamos soporte a partir de las versión 21 del SDK de Android. 


[build-gradle - Android](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604f6b80e8f136025ed90a01&lesson=604fb96ce8f136025ed90a56)


### Cambiar el package name - Android

[Cambiar el Package name](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604f6b80e8f136025ed90a01&lesson=604fb986e8f136025ed90a58)

### Cómo generar un apk 

Generar un apk usando Android Studio y VScode.
[apk con Android Studio](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604f6b80e8f136025ed90a01&lesson=604fb99ce8f136025ed90a5a)

-Firmando una aplicación para poder subirla a GooglePlay.
[Firmando aplicación](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604f6b80e8f136025ed90a01&lesson=604fb9a2e8f136025ed90a5c)

-Cambiando el icono en Android.
[Cambiar icono en Android](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604f6b80e8f136025ed90a01&lesson=604fb9c4e8f136025ed90a5e)

--Programas online para generar iconos.
[Icon launcher](https://romannurik.github.io/AndroidAssetStudio/icons-launcher.html#foreground.type=clipart&foreground.clipart=android&foreground.space.trim=1&foreground.space.pad=0.25&foreColor=rgba(96%2C%20125%2C%20139%2C%200)&backColor=rgb(68%2C%20138%2C%20255)&crop=0&backgroundShape=square&effects=none&name=ic_launcher)

--AndroidManifest.xml
[Android Manifest](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604f6b80e8f136025ed90a01&lesson=604fb9d9e8f136025ed90a60)

--Datos básicos sobre Xcode
[Datos básicos sobre Xcode](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604f6b80e8f136025ed90a01&lesson=604fb9f2e8f136025ed90a62)



### Código nativo - Platform Channels con  Swift y Java.

--Vamos a trabajar con Código nativo, vamos a usar Swift para iOS y Java para Android. 

--Vamos a enviar código nativo para mostrarlo en nuestra aplicación de Flutter.

--Para este proyecto vamos a usar getx para la navegación y otros.

-Teoría
--Escribiendo custom platform-specific code

[Documentación](https://flutter.dev/docs/development/platform-integration/platform-channels)

--Estas integraciones con código nativo por ejemplo para cámara, bluetooth o pasarelas de pagos entre otros que no tienen una librería para realizar la integración con Flutter. En estas ocasiones nos vemos obligados a realizar la integración de manera nativa.

--En flutter nosotros podemos elegir nuestro lenguaje preferido para crear las integraciones. Para Ios, tenemos objetive C y Swift, para Android tenemos Java o Kotlin.

--Para Ios se recomienda recomendar Swift, en Android se recomienda utilizar Kotlin, pero no hay planes para dejar el mantenimiento de JAva para realizar integraciones nativas para Android.


--La arquitectura de un platform channel en flutter está estructurada de la siguiente forma:

-**cliente**: Básicamente es nuestra aplicación el Flutter

-**Host**: Es la plataforma específica, puede Android o iOS.

--Nuestra aplicación Flutter envía un mensaje a la plataforma (iOs o Android), estás reciben el mensaje, obtienen los datos enviados por el cliente, realizan las acciones específicas, consumir una API o cualquier tarea que tienen que ver con el código nativo y después envían una respuesta de vuelta al cliente.

Esté proceso es asíncrono para no bloquear la interfaz de nuestra aplicación móvil. 

Lost tipos de datos puedo enviar desde el cliente, para esto tenemos una tabla de equivalencia para poder trabajar con estos.

-Mi primer platform channel
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21811938#overview)

-Vamos a empezar escribiendo el código necesario para trabajar con Plarform channels, en nuestro cliente.

-Tras crear la clase, el cliente tiene que enviar un mensaje a los host (iOs, Android), para esto necesitamos una instancia de MethodChannel

--Cuando creamos la instancia de nuestro MEthodChannel, tenemos que asignarle un nombre para poder trabajar con nuestro plarform channel, este nombre va a ser usado tanto desde nuestro cliente, como desde nuestro host. El nombre que se suele crear es paracedio a un package o a un bundle. Esto es una buena práctica a la hora de trabajar en la creacón de MethodChannel.

--Para enviar un mensaje a las respectivas plataformas ,tenemos que usar invokeMEthod, que debe ser de tipo asíncrono. En esta función hemos usado el nombre version, generalmente debemos usar el mismo nombre que le damos a al método, este nombre lo pasamos como primer parámetro de dicho método.

--Después queremos ejecutar esta función cuando toquemos en el botón que hemos creado en nuestro home_page.dart. Para esto tenemos que crear una instancia de MyFirstPlatformChannel. Y después acceder al nombre de la variable que he creado para mi instancia y realizar variable.version(); --> Esto sería para ejecutar mi función en el onPressed del botón.















