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

-My First platform channel - 2
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21811940#overview)

--Aquí vamos a crear el código necesario en Android para poder recibir el mensaje que estamos emitiendo desde nuestro cliente.

--Para esto tenemos que abrir la carpeta Android en Android Studio.

--Tras esto tenemos que ir a app/src/main/java/MainActivity. Esta va a ser la actividad principal de nuestra aplicación en Android

**--TIP--** --Debemos tener cuidado que al crear nuestro proyecto hayamos habilitado la opción de Java para Android, así como de Swift en caso de desearlo para iOS, de lo contrario cuando vayamos a abrir esta carpeta, en lugar de tener nuestro mainActivity en Java, lo vamos a tener en Kotlin. Esto va a provocar que tengamos que realizar ciertos ajustes para poder trabajar con Java en este punto del proyecto.

--En nuestra clase MainActivity, tenemos que hacer override a configureFlutterEngine. Después de super, vamos a definir una instacia de methodchannel. Aqui vamos a tener que definir una nueva instancia de methodchannel. Nuestro MethodChannel va a necesitar como parámetros un binaryMessenger y un String.

--Para esto vamos a tener que crear una instancia de BinaryMessenger para poder tener este parámetro. Después vamos a usar este como primer parámetro de nuestro methodChannel, como segundo parámetro tenemos que usar el nombre que hemos definido en nuestro cliente para este methodChannel

--Ahora necesitamos escuchar el mensaje de tipo version en nuestra instancia, para esto vamos a usar methodChannel.setMethodCallHandler(new MethodChannel.MethodCallHandler).

Cuando hemos escrito esto, Android Studio va a completar el resto del código por nosotros. En caso de tener errores por las anotaciones NotNull, tenemos que tocar encima del error y tocar en añadir "Add anotations to classpath". Esto va a añadir lo necesario para que estas anotaciones no provoquen errores en nuestro código.

--En el código autocompletado podemos ver que tendremos un nuevo método public void onMethodCall, que será el encargado de manejar cuando realizamos llamadas a nuestro método.

--onMethodCall tiene 2 parámetros. Un MethodCall y un Result.  

--Podemos crear una función lambda en lugar de tener tanto código, para esto tocamos encima de new MethodChannel-MethodCallHandler, usamos alt + intro y esto nos va a dar la opción de convertir nuestro código en una función lambda, esto nos va a ahorrar espacio.

--Tras esto usamos un if(), dentro de este vamos a usar call.method.equals("version"). Aquí vamos a pasar el nombre que hemos usasdo en nuestro método. En caso de ser el método llamada como nosotros le nombramos va a realizar una operación para devolvernos la versión. En caso contrario vamos a usar el parámetro result para lanzar un error, esto lo hacemos con result.notImplemented.

--Debemos usar en nuestro cliente un try/catch para que en caso de errores podamos mostrarlo en nuestro cliente.

--Para obtener la version vamos a crear una función en nuestro mainActivity, que nos retorne la versión de Android.

**--TIP--**Debemos recordar que en Java todas las clases extiende de Object, por lo que cuando nos pide como tipo de retorno Object, esto nos da una gran posibilidad como tipo de retorno

**--IMPORTANTE--** --también debemos tener en cuenta la equivalencia entre los diferentes tipos de datos que estamos usando y la plataforma que usamos para trabajar en cada sistema operativo.


--Aquí hemos creado un método para tener nuestra versión. El mensaje que ha sido emitido desde nuestro cliente Dart ha sido capturado en Java. Hemos trabajado con condicionales para saber si en caso de tener la version de GetAndroid, la devolvemos como result.success(version); en caso de no ser este el caso, hemos usado result.notImplemented en el else para devolver como error esto.







