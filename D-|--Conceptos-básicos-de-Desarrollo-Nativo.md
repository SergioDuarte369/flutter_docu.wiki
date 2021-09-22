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


-Creando un Platform Channel para iOS
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21811944#overview)


-Enviando datos desde dart a el código nativo - Para iOS
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21811986#overview)

--Para pasar sdatos en la función que hemos creado, podemos usar el segundo parámetro para enviar el tipo de dato que deseemos.


-Enviando datos desde dart a el código nativo - Android
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21811990#overview)

--Vamos a pasar datos en el segundo parámetro de nuestro método en nuestro cliente.

--Despues vamos nuestro Host, y hacemos. Log.i("Flutter", call.arguments.toString()).

Flutter es el tag que le hemos asignado, call.arguments son los argumentos de call.Estamos haciendo un log de todo esto para mostrarlo. Esto nos va a mostrar en Android Studio, lo que hemos enviado desde flutter para mostrar. En este caso sería meedu.app.

-En el caso de que queramos mostrar un número, primero tenemos que crear una variable int number = (int) call.arguments. Aquí vamos a tener nuestros call.arguments pero como un int. Después ya podemos mostrar en el Log.i, nuestro number. Esto lo hemos hecho ya que desde nuestro cliente hemos enviado un número entero.

Tambíen podemos mostrar una lista de int. PAra esto hemos creado un ArrayList numbers = call.arguments. Después para mostrarlo hemos tenido que usar un foreach, dentro de este forarch hemos usado Log.i para mostrar cada uno de los items que hay dentro del nuestro ArrayList numbers.

--También podemos enviar desde nuestro cliente, un map para pasarlo desde nuestro cliente al host. Desde Java este va a ser interpretado como un Hashmap

--En Java usar Object, es casi como usar un dato genérico. Ya que todo en Java hereda de la clase Object.

--En JAva vamos a tener que crear nuestro HashMap en una variable y después hacer un casting para que call.arguments pueda trabajar con este.

--EN Java crearmos get para acceder a cada una de los key:values del hashmap y después los vamos a mostrar en el Log.i para ver el valor que contiene cada uno de estos.

--Para acceder a estos datos cuando estamos enviando información desde nuestro cliente, podemos realizar lo siguiente lo cual simplifica un poco la forma de acceder al contenido del hashmap que estamos enviando. En lugar de hacer esto:
`String name = (String)data.get("name");`

Podemos realizar lo siguiente:
`String name = call.argument("name");`

--DEbemos tener cuidado, ya que esto sólo se puede realizar cuando estamos enviando un MAp desde el cliente.


-Definiendo los permisos para nuestra librería de geolocalización
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21812010#overview)

--Aquí vamos a crear una librería nativa para escuchar los cambios en la ubicación del dispositivo.

--Después de crear nuestro MethodChannel en nuestro archivo, tenemos que crear un método para solicitar permiso al dispositivo en caso de no tenerlo.

--Creamos varios método que vamos a usar para cuando queremos comprobar los permisos o cuando queremos pedirlos, así como para empezar o para pararde trackear  la localización.

--También hemos creado en un enum, varios estados de permisos que podemos tener en nuestra aplicación, en función de si el usuario nos concede los permisos necesarios, los tenemos que pedir,etc... En función del permiso que tengamos, vamos a tener la navegación en nuestra apliación de una forma u otra.

--Vamos a manejar la lógica en nuestra aplicación usando GetX.Para esto hemos creado varios controllers para manejar la lógica de nuestra aplicación.


-Comprobar el permiso de ubicación - Android
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21812034#overview)


--TIP--Cómo solicitar permisos de la app
[link](https://developer.android.com/training/permissions/requesting)

--Hemos convertido nuestra clase Geolocation en un Singleton. Esto se realiza de la siguiente forma.

`  Geolocation._internal();`
  `static Geolocation _instance = Geolocation._internal();`
  `static Geolocation get instance => _instance;`

--Vamos a tener que solicitar permisos para que el usuario decida si quiere concedernos permiso o no. A partir de Android 6, tenemos que mostrar un diálogo obligatorio, para que pueda darnos acceso o no a nuestra aplicación

--Los permisos en las aplicaciones Android se encuentran en android/app/main/java/AndroidManifest.xml

--Dentro de este archivo en la parte superior, debajo del tag manifest, vamos a crear tags users-permission, en android:name"Tenemos que añadir el nombre del permiso que necesitamos". Esto quedaría de la siguiente forma:

`    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>`
    `<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>`


--Esto es un ejemplo de los permisos que hemos creado para nuestra aplicación para poder acceder a la localización del dispositivo.

--Ahora vamos a realizar una refactorización, en lugar de crear nuestro methodChannel en nuestro main, vamos a crear una archivo, en donde vamos a crear esto de forma separada. Así el código va a estar más limpio y organizado.

--Vamos a crear toda la lógica necesario dentro del archivo que hemos creado en nuestro host Android. 

--Vamos a crear el método MethodChannel, dentro de esta clase. Dentro de esta clase en lugar de realizar la implementación como habíamos realizado antes, vamos a realizar la implementación en la creación de nuestra clase Geolocation, esto nos va a ayudar a poder implementar setMethodCallHandler de una forma mas elegante y sencilla en nuestra aplicación.

--Despues en nuestro MainActivity, vamos a tener que crear una instacia de Geolocation y pasarle nuestro messenger que hemos creado en nuestro mainActivity.

--Así hemos creado una archivo y tenemos el código más organizado y legible en nuestra aplicación.

--Después en nuestro cliente hemos creado un switch para mostrar los diferentes estados que podemos tener en función de Estado de los permisos.

--Después tenemos que ir a nuestro host Android. Vamos a crear un switch, dentro de esto vamos a tener que crear los diferentes estados que podemos tener en función del tipo de permiso que tengamos para trabajar en nuestra aplicación en función de esto, vamos a crear los diferentes estados que podemos tener.


-Comprobar el permiso de ubicación - iOS
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21812040#overview)

--Aqui tenemos la documentación para poder habilitar los permisos en iOS
[link](https://developer.apple.com/documentation/corelocation)


-Pantalla para solicitar el acceso de la ubicación - Android.
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21812116#overview)


--En nuestro request_controller.dart,ahí vamos a tener que llamar al código necesario para acceder a la ubicación de nuestro dispositivo.

-Solicitar permisos de ubicación en iOS
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21812260#overview)


--TIP-- Código para abrir ajustes app en ios.
// open the app permission in Settings app
UIApplication.shared.open(URL(string: UIApplication.openSettingsURLString)!, options: [:], completionHandler: nil)


-Solicitar permisos de ubicación en Android
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21812262#overview)

--Hemos creado un método para hacer request de los permisos necesarios, hemos manejado esto con un if, en caso de que la version del SDK no sea la que tenemos en uestro dispositivo.

--Después en nuestro mainActivity, vamos a crear el método onRequestPermissionResult para manejar los permisos cuando hemos recibido el resultado de los permisos.

--Ahora en nuestro mainActivity tenemos en onRequestPermission, requestCode que debe ser como el que pasamos, después tenemos permissions (aquí vamos a tener el número de elementos por el número de permisos que hemos solicitado, después tenemos grantResults, esto va a ser un valor 0 cuando nos den acceso y -1 cuando nos han denegado el acceso al permiso).

Pero este método no lo vamos a realizar en el mainActivity, esto vamos a realizarlo en nuestra clase Geolocation. Para esto vamos a usar en nuestra clase Geolocation dentro del contructor de Golocation, vamos a crear un ShimPluginRegistry. Creamos una nueva instancia de este, como parámetro tenemos que pasarlo una instancia de FlutterEngine.

**--IMPORTANTE--** Debo tener en cuenta que la forma de implementar PlatformChannels puede variar un poco de una versión a otra.

--También debemos tener en cuenta que cuando tenemos conflictos con las librerías, esto nos va a provocar errores en nuestra aplicación que llevarán a provocar fallos en esta.

**--TIP--** Cuando una librería o paquete de pub.dev, visitamos el repositorio en Github y este implementa, Android e iOS, esto significa que esta implementando Platform Channels. 

--Debemos tener especial cuidado con las versiones y la compatibilidad con nuestros dispositivos.

--Cuando tenemos que usar Sí o Sí una dependencia obsoleta. Tenemos que realizar lo siguiente. Primero tenemos que saber cuales son las versiones que no soportan Platform channel para Android. Para esto tengo que realizar lo siguiente. En el mainActivity tengo que realizar lo siguiente. GeneratedPluginRegistrant.registerWith(flutterEngine); Esto tendría que ir dentro de nuestra funcion configureFlutterEngine.

--Después de esto vamos a la definicion de GeneratedPluginRegistrar y vemos que como último parámetro en esta función estamos pasando un String que va a ser un String, es probable que estamos teniendo un error en nuestra aplicación.

--Si tenemos dependencias obsoletas esto provocará un error en la ejecución de nuestra aplicación en tiempo de ejecución.


-Escuchando los cambios en la ubicación - Android
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21813012#overview)

--TIP--Cómo solicitar los permisos de ubicación
[link](https://developer.android.com/training/location/permissions)

--Aqui vamos a crear los métodos start y stop que tenemos en nuestro cliente para que empezar a trackear la ubicación y dejar de hacerlo cuando usamos nuestro método stop.

--Para escuchar la ubicación primero tenemos que encender el GPS en nuestro host Android. Esto lo podemos hacer en el dispositivo o podemos realizarlo de forma programático.

--Ahora para escuchar los cambios tenemos que crear en nuestro archivo geolocation.dart. Dentro de nuestro método start, tenemos que crear fusedLocationClient.requestLocationUpdate. Para poder tener esto, vamos a tener que crear fuera de esta función en la parte superior de Geolocation.dart lo siguiente:

private FusedLocationProviderClient fusedLocationClient;

--Esto va a realizar unas importaciones en nuestro build.gradle. 

--Cuando estamos creando el fusedLocationClient, tengo que realizar la comprobación para saber si el usuario tiene los permisos necesarios, esto nos va a arrojar un error en nuestra aplicación. Para esto podemos realizar la comprobación o usar el comando @SuppressLint("MissingPermission");

--Hemos cambiado el método stop para que sea público y vamos a llamarlo en destroy para que este se destruya en caso que se me olvide pararlo. Para esto vamos al mainActivity y llamamos a ondestroy para llamar a stop de la clase Geolocation. Vamos a tener que crear una instancia de geolocation en nuestro mainActivity, después voy a usar esta variable para pasarla al geolocation que ya estaba usando. Finalmente paso en onDestroy, this.geolocation.stop(); -- Esto va a destuir mi geolocation en caso de que se me olvide pararlo.

--Después en nuestro cliente, en el home_controller.dart vamos a crear startTracking para que empiece a trackear la localización. Después pasamos esta función a nuestro home_page para empezar a trackear.   

--Ahora vamos a definir que en caso de estar escuchando la ubicacion en nuestro dispositivo, el texto cambia a stop tracking.


-Escuchando los cambio en la ubicación - iOS.


-Event Channel - iOS
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21813018#overview)

--Aquí también vamos a crear el código necesario en nuestro cliente para el host Android.

--Ahora en lugar de usar MethodChannel, vamos a usar algo parecido llamado Event Channel.



-Event Channel Android
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21813022#overview)

--Ahora vamos a definir nuestro Event Channel. Para esto vamos a Geolocation y debajo de la definición de MethodChannel, voy a definir EventChannel

--Para esto vamos a crear un EventChannel("Aquí tenemos un nombre, al igual que hemos usado en los platform Channels"). Siguiendo los mismas buenas prácticas. Nombre relacionado con nuestro paquete o bundle. En este caso hemos usado "app.meedu/geolocalitation-listener".

--Tras esto vamos a crear un método init(), para incializar nuestro event.

--A diferencia de un MethodChannel, un EventChannel lo que hacer es que escucha todo el tiempo los datos enviados desde el host. Por esto vamos a definir nuestro event de la siguiente forma.

`event.receiveBroadcastStrem().listen((event){`
`print(event);});`

--Después tenemos que definir una propiedad StreamSubscription, ya que la necesitamos para poder pasarselo como tipo de dato en nuesto receiveBroadcastStream.

--Después tenemos que crear un método dispose(), que voy a usar para detener la escucha de datos desde Geolocation. Esto lo hago haciendo _subscription.cancel(); --> Así vamos a cancelar nuestra StreamSubscription.

--Después en nuestro main, tenemos que usar nuestro oninit(){
Geolocation.instance.init() 
}

--Esto lo hemos hecho para escuchar nuestro cambios en Geolocation desde nuestro main. Igualmente vamos a hacer dispose desde nuestro main.

--Tras esto vamos a realizar la implementación necesaria en nuestra parte de iOS.


--Desde nuestro cliente tenemos que definir los datos que queremos pasarle al cliente desde nuestro host. 

**--IMPORTANTE--** los datos que estoy enviando desde nuestro host, los vamos a recibir en nuestro cliente en la función init, para verlos tenemos que hacer un print("$event");

--Tras esto corremos nuestra app, tras tocar en nuestro Start Tracking, vamos a estar recibiendo en nuestra consola, gracias al print que hicimos, los datos que se están enviando desde nuesto host.

--Tras haberlos mostrado en consola, queremos mostrar estos datos en la pantalla de nuestro dispositivo.

--Después desde nuestro Geolocation, vamos a acceder al event para poder tener la latitud y la longitud que se no está enviando desde el host para poder mostrarlo en nuestra aplicación


-Event Channel en Android 
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21813022#overview)

--Ahora vamos a mandar nuestros datos desde el host Andoid para poder escucharlos en nuestro código dart.

--Para esto tenemos que crear un EventChannel. Esto va a tener dos parámetros. Tenemos que pasarle el BinaryMessenger y el nombre que hemos usado en nuestro eventChannel.

--Tras esto tenemos que hacer eventChannel.setStreamHandler. Esto va a necesitar un EventChannel.StreamHandler.

--Para esto lo vamos a implementar en nuestra en nuestra clase y después vamos a crear los métodos necesarios. Esto nos hace implementar los métodos, onListen y onCancel. 

--Después tenemos que ir a onListen y tenemos que crear una propiedad privada para onListen para poder trabajar con EventChannel.EventSink.

--Tras crear todo lo necesario, tenemos el código guardado para poder reusarlo más tarde. Vamos a correr la aplicación para recibir y poder ver los datos que se nos están enviando desde nuestro host en Android a nuestra aplicación.

--Aquí hemos creado Platform Channels y Event Channels para poder enviar y estar recibiendo datos de forma repetitiva.
















