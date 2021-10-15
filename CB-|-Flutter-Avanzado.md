# Flutter Avanzado
## Flutter APIs y Contenido Adaptable

### Creando contenido Adaptable
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666b4a678a5385f431026&lesson=5ef6b295a678a5385f43102d)

-Hemos creado en el archivo un Circle, pero este no es responsive, por lo que en función del dispositivo que usemos se verán con diferentes dimensiones, para evitar esto, tenemos que crearlo de forma responsive para que se adapte y tenga un tamaño igual independientemente del tamaño de la pantalla del dispositivo.

--Aquí vamos a crear un IconContainer responsive
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666b4a678a5385f431026&lesson=5ef6b2b7a678a5385f431031)

--Creando la clase Responsive
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666b4a678a5385f431026&lesson=5ef7e5bfa678a5385f431077)

--Aquí tenemos un ejemplo del código usado para crear la clase Responsive

`import 'package:flutter/cupertino.dart';`
`import 'dart:math' as math;`

`class Responsive {`
  `double? _width, _height, _diagonal;`

  `double? get width => _width;`
  `double? get height => _height;`
  `double? get diagonal => _diagonal;`

  `static Responsive of(BuildContext context) => Responsive(context);`

  `Responsive(BuildContext context) {`
    `final Size size = MediaQuery.of(context).size;`
    `this._width = size.width;`
    `this._height = size.height;`

    `///Usamos el teorema de Pitágoras para calcular la diagonal`
    `///c2 +a2 + b2 => c = sqrt(a2 + b2);`
    `this._diagonal = math.sqrt(`
      `math.pow(_width as double, 2) + math.pow(_height as double, 2),`
    `);`
  `}`

  `double wp(double percent) => _width! * percent / 100;`
  `double hp(double percent) => _height! * percent / 100;`
  `double dp(double percent) => _diagonal! * percent / 100;`
`}`


--Aquí estamos creando nuestros campos de texto, así como el tipo de teclado en función del tipo de input con el que vamos a trabajar en cada campo.

--Tipo de teclado minuto 9 
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666b4a678a5385f431026&lesson=5ef7e623a678a5385f431079)

--Usando SingleChildScrollView en formularios 
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666b4a678a5385f431026&lesson=5ef6b2aca678a5385f43102f)

--_**TIP**_ - Cómo tener la altura de nuestro dispositivo

-Minuto 2
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666b4a678a5385f431026&lesson=5ef6b2aca678a5385f43102f)

--Creando el botón Sign in 
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666b4a678a5385f431026&lesson=5ef91394a678a5385f4310a5)

--Definiendo constraints para un Container
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666b4a678a5385f431026&lesson=5ef913e8a678a5385f4310a7)

--Obteniendo los valores del input text
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666b4a678a5385f431026&lesson=5ef91648a678a5385f4310a9)

-- Widget Form para obtener el valor de los campos de texto, así como realizar validaciones
[link - minuto 6:00](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666b4a678a5385f431026&lesson=5ef91648a678a5385f4310a9)

**--IMPORTANTE**
-Tenemos que asociar el key que hemos creado con un Form, si no lo hacemos, vamos a tener un error cuando hagamos submit usando dicho key, ya que nos aparecerá que no lo hemos asociado.

--Creando la página de registro
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666b4a678a5385f431026&lesson=5f1740cfbff7a12a2030a9f9)

### Consumiendo una API Rest

--Eligiendo el cliente http para Flutter
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666bfa678a5385f431028&lesson=5fa1de2d0cab4f041ccdc022)

-Podemos trabajar con http paquete oficial de Flutter o con Dio. Es más recomendable trabajar con Dio.

-Cuando trabajamos con tipos de datos aplication/json, si queremos usar http, tendremos que realizar un parseo previo para poder hacerlo, en caso de trabajar con el paquete Dio, este tipo de datos viene por defecto lo que nos ahorra tener que realizar dicho paso previo.

--Para tener mejores log, usamos el paquete logger

--Tenemos que instalar los permisos para poder llevar a cabo operaciones de internet en nuestro AndroidManifest.xml

[link](https://developer.android.com/training/basics/network-ops/connecting?hl=es-419)

--Consumiedo rutas desde Postman
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666bfa678a5385f431028&lesson=5fa1e110fa67ac0439ad0abd)

--Consumiendo una ruta de registro desde nuestra app
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666bfa678a5385f431028&lesson=5fa1e351fa67ac0439ad0abf)

--IMPORTANTE-- Cuando trabajamos con Dio, NO es necesario crear en los headers "content-type/application json" ya que por defecto tiene definida esta configuración

--Ejemplo de una llamada

`import 'package:dio/dio.dart';`
`import 'package:logger/logger.dart';`

`class AuthenticationAPI {`
  `///Creamos una instancia de la clase dio`
  `final Dio _dio = Dio();`

  `///Creamos instancia para logger`
  `final Logger _logger = Logger();`

  `Future<void> register({`
    `required String username,`
    `required String email,`
    `required String password,`
  `}) async {`
    `///Aquí podemos omitir el tipo de dato porque ya sabemos que va a ser de tipo response`
    `///Si aquí le decimos que va a ser de tipo String y quitamos Response como el tipo de dato, response.data va a ser de tipo String`
    `final response = await _dio.post<String>(`
      `"https://curso-api-flutter.herokuapp.com/api/v1/register",`
      `options: Options(headers: {`
        `"Content-Type": "application/json",`
      `}),`
    `);`

    `response.data;`
  `}`
`}`

--Si no especificamos el tipo de dato de dio.post, este será de tipo dynamic, en caso de haberlo especificado, será del tipo que hayamos establecido.

--También para especificar el dato podemos hacerlo de la siguiente forma:
`final Response<String >response = await _dio.post<String>`

--Después hemos creado en data, los datos que vamos a enviar en la petición que estamos realizando.


`import 'package:dio/dio.dart';`
`import 'package:logger/logger.dart';`

`class AuthenticationAPI {`
  `///Creamos una instancia de la clase dio`
  `final Dio _dio = Dio();`

  `///Creamos instancia para logger`
  `final Logger _logger = Logger();`

  `Future<void> register({`
    `required String username,`
    `required String email,`
    `required String password,`
  `}) async {`
    `///Aquí podemos omitir el tipo de dato porque ya sabemos que va a ser de tipo response`
    `///Si aquí le decimos que va a ser de tipo String y quitamos Response como el tipo de dato, response.data va a ser de tipo String`
    `final response = await _dio`
        `.post("https://curso-api-flutter.herokuapp.com/api/v1/register",`
            `options: Options(headers: {`
              `"Content-Type": "application/json",`
            `}),`
            `data: {`
          `"username": username,`
          `"email": email,`
          `"password": password,`
        `});`

    `_logger.i(response.data);`
  `}`
`}`

-Después vamos a consumir este método desde otra clase en la que estamos realizando submit.

-Aquí tenemos el código que estamos usando dentro del submit en esta app. Así como la variables que hemos creado para usar en el método submit

`  GlobalKey<FormState> _formKey = GlobalKey();`
  `String _email = "";`
  `String _password = "";`
  `String _username = "";`

  `final AuthenticationAPI _authenticationAPI = AuthenticationAPI();`

  `_submit() {`
    `//Esto devuelve un bool, que será true, en caso de haber pasado todas las validaciones`
    `//dentro del Form. Será false en caso de que alguna validación no pase.`
    `final isOk = _formKey.currentState!.validate();`
    `print("Form is ok $isOk");`
    `if (isOk) {`
      `_authenticationAPI.register(username: _username, email: _email, password: _password)`
    `}`
  `}`

--Debemos implementar try/catch en nuestra peticiones para poder capturar los errores así como evitar fallos que provoquen errores críticos en nuestra aplicaciones. Usando try/catch cuando tenemos errores podemos mostrarlos con logger o realizar prints, así capturamos y podemos arreglar los errores.

--ES RECOMENDABLE usar logger, este paquete nos ayuda a encontrar de forma más fácil los erroes, así como poder mostrar los errores de una forma que nos ayuda a capturarlos de forma más sencilla.

--Creando un Progress Dialog mientras que cargan nuestros datos

[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666bfa678a5385f431028&lesson=5fa1ee6afa67ac0439ad0ac1)

-Vamos a mostrar este progressDialog mientras que se realizar nuestra petición, para así dejar saber a los usuarios que se está realizando una tarea que va a tomar un poco de tiempo. De no hacer esto podría dar la impresión de que la app se ha quedado colgada.


--Creando la clase HttpResponse
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666bfa678a5385f431028&lesson=5fa1ee80fa67ac0439ad0ac3)

--Mostrando errores al consumir la ruta de la API[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666bfa678a5385f431028&lesson=5fa1eed9fa67ac0439ad0ac5)`

--Consumiendo la ruta de login
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666bfa678a5385f431028&lesson=5fa1ef630cab4f041ccdc02a)

--Cuando consumimos la ruta correctamente, tenemos de vuelta un token para el inicio de sesión que tiene un tiempo de vida predeterminado

--**IMPORTANTE**--
-Creando una clase para procesar todas las peticiones a nuestra API

[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666bfa678a5385f431028&lesson=5fa1f1660cab4f041ccdc02c)

-Dentro de Dio(), pasamos BaseOptions para poder definir la ruta que vamos a consumir, vamos a usar una ruta base, después en cada llamada, pasaremos el pedazo de la ruta que es dinámico para que se le agregue a la ruta base, para así realizar nuestras llamadas al endpoint deseado de nuestra API

-Vamos a usar inyección de dependencias para no tener que estar creando constantemente nuevas instancias en cada clase o archivo en donde quremos usarlo. Para evitar esto, vamos a usar inyección de dependencias para evitar esto. 
-Podemos realizar inyección de dependencias sin la necesidad de usar una libreria, pero normalmente necesitamos usar el BuildContext, en este caso NO queremos usar el BuildContext, por esto estamos usando la librería get_it.

--Cuando usamos inyección de dependencias y estamos inyectando la depedencia que tenemos en dependency_injection.dart debemos tener en cuenta que la instancia es la misma aunque la tengamos en varios archivos. Es importante tener esto en cuenta.

--Clase con datos genéricos
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666bfa678a5385f431028&lesson=5fa1f6080cab4f041ccdc02e)

-Estamos usando datos genéricos para tener mayor flexibilidad en nuestra clase cuando realicemos las llamadas

-Guardando la sesión en el dispositivo
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666bfa678a5385f431028&lesson=5fa1f6150cab4f041ccdc030)

-Para guardar los datos de inicio de sesión en el dispositivo vamos a usar, **flutter_secure_storage**. Esto nos ayuda a guardar de forma segura cierta información como la de inicio de sesión. 

-IMPORTANTE- debemos tener cuidado y no usar **shared_preferences** para esto, debido a que este paquete lo almacena en forma de texto plano y esta información es facilemente accesible. Por lo que NO debemos usarlo para guardar información sensible. Así como la puede llegar a compartir con otras aplicaciones, esto es un fallo de seguridad, por lo que no debemos usarlo para datos sensibles.

--También vamos a realizar inyección de dependencias para AuthenticationClient, al igual que hemos hecho con AuthenticationAPI.

--Obteniendo la información del usuario
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666bfa678a5385f431028&lesson=5fa1f6200cab4f041ccdc032)

--Singleton para Logger
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666bfa678a5385f431028&lesson=5fa1f6300cab4f041ccdc034)

-Vamos a crear un Singleton para evitar tener que estar creando constantemente instancias de Logger en cada archivo en donde queremos usar Logger

-Un singlenton es una clase que sólo instanciamos dentro de la misma clase de forma privada, y despúes creamos un get para poder acceder a la instancia privada que hemos creado, de esta forma esta clase no puede ser instanciada desde fuera de nuestra clase y siempre que la llamemos vamos a estar trabajando con la misma instancia de dicha clase.

--Refresh Tokens 
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666bfa678a5385f431028&lesson=5fa1f63c0cab4f041ccdc036)

-Necesito hacer un petición al endpoint para refrescar el token que ha caducado, para poder renovar el token cuando el nuestro haya expirado el timepo de vida

--Refresh Tokens 2
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666bfa678a5385f431028&lesson=5fa1f63c0cab4f041ccdc036)

--Trabajando con llamadas para subir archivos y adjuntos de tipo imagen
[link - 16:00](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666bfa678a5385f431028&lesson=5fa1f64f0cab4f041ccdc03a)

--Para acceder facilmente al path del archivo de la imagen, vamos a usar el paquete path de pub.dev

--Aquí vamos a trabajar con el paquete path para trabajar de forma más fácil con los path
[link --- 18:17](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666bfa678a5385f431028&lesson=5fa1f64f0cab4f041ccdc03a)


## Flutter Avanzado - El siguiente nivel del desarrollo móvil

[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21426438#overview)

### 1-Construcción de UIs adaptables
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21571276#overview)

-Creando el proyecto con terminal de comandos
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21571284#overview)

### 2-APIs y Refresh tokens
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21571876#overview)

--Aquí vamos a realizar peticiones de forma profesional a una API, así como vamos a trabajar con refresh tokens para poder refrescar el tiempo de vida de nuestros tokens

### 3-Socket.io con Flutter

--Aquí vamos a crear un chat para trabajar con socket.io

--Nosotros vamos a conectarnos al chat de prueba de socket.io desde nuestra aplicación para recibir y enviar mensajes a este desde la aplicación que estmamos creando

-Conectando con el websocket desde Flutter
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21610794#overview)

--Aquí vamos a crear la clase de nuestro SocketClient como un singleton. Esto lo vamos a realizar de la siguiente forma. Así hemos creado el Singleton:

`class SocketClient {`
  `SocketClient._internal();`
  `static SocketClient _instance = SocketClient._internal();`
  `static SocketClient get instance => _instance;`
`}`


--El singleton nos permite acceder a la misma instancia de nuestra clase desde cualquier parte de nuestra aplicación.

--También vamos a crear el método connect y disconnect para conectar y desconectar del socket



-Comprobando el estado de la conexión al websocket
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21610848#overview)

--Hemos creado un enum para mostrar los diferentes estados que puede tener nuestro Socket

--También hemos creado un StramController.broadcast. También hemos creado un get para acceder a nuestro streamController.


-Unirse al chat
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21611148#overview)


-Mostrando una vista diferente cuando nos unimos al chat
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21611198#overview)

-Observables con GetX
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21611290#overview)

--Aquí vamos a usar observable para trabajar con nuestra variables de forma reactiva

--Hemos cambiado de usar Streams a usar getx para manejar la lógica de nuestra aplicación, esto nos ayuda ahorrar bastantes líneas de código en nuestra aplicación.

-Mostrando los usuarios activos
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21611308#overview)

--vamos a crear en nuestro archivo socket_client.dart el evento user joined para escuchar cuando un usuario se conecte a nuestra aplicación.

-Emitiendo el evento typing y stop typing
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21611368#overview)


-Escuchando los eventos typing y stop typing
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21611374#overview)

--Ahora vamos a escuchar los eventos typing y stop typing desde nuestra aplicación.


-Escuchando cuando un usuario abandona el chat
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21611378#overview)

--Estamos escuchando cuando un usuario abandona el chat, así como vamos a mostrar el nombre del usuario que ha abandonado el chat, con una notificación en la parte superior de nuestra aplicación.


-Mostrando los mensajes recibidos desde el chat web
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21611382#overview)

--Aquí vamos a mostrar cuando tenemos un nuevo mensaje

--Ahora vamos a guardar los mensajes que recibimos en una lista. Vamos a crear en models un model para chat_message.dart

--Después vamos a crear una variable de tipo ChatMessage en nuestro socket_client, los messages serán una lista de chatMessage, en un principio será una lista vacía que se irá llenando con los mensajes que vayamos recibiendo en nuestra aplicación.

--Después en nuestro socket_client, vamos a crear un método para dar forma a los mensajes y añadirlos a la lista de mensajes para después mostrarlos en nuestra aplicación.


-Aplicando diseño al chat.
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21611394#overview)


-Scroll después de enviar un mensaje
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21611408#overview)

--Vamos a hacer que después de enviar un mensaje nos lleve al final de la lista de los mensajes que tenemos.

--Para esto vamos a crear un scrollController para poder escuchar el scroll de nuestro listView. Tras haber creado esto cuando tenemos un mensaje nuevo en nuestro chat, esto va a hacer scroll automáticamente hasta el final cuando hemos enviado un mensaje.

-Scroll cuando recibimos un mensaje
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21611412#overview)

--Vamos a crear la funcionalidad para que cuando recibamos un mensaje nuevo en nuestra aplicación nos lleve hasta el final de la lista para ver el mensaje.
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21611412#overview)


-Fin de la sección
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21611416#overview)

--Aquí vamos a manejar un error cuando recibimos mensajes vacíos desde nuestro chat en la página web


### Código nativo - Platform Channels con  Swift y Java.

--Vamos a trabajar con Código nativo, vamos a usar Swift para iOS y Java para Android. 

--Vamos a enviar código nativo para mostrarlo en nuestra aplicación de Flutter.

--Para este proyecto vamos a usar getx para la navegación y otros.

**--IMPORTANTE--**
Todo el código y las anotaciones de esta parte, las tenemos que Código nativo.


### Google Maps
--Aqui vamos a trabajar con Google Maps en Flutter, crearemos marcadores, la ruta del dispositivo. Para manejar el estado vamos a usar el patrón BLoC.

--Vamos a usar los paquetes permission_handler, para solicitar el acceso a la ubicación del dispositivo. Debemos tener en cuenta que en función de la versión del paquete, este ha sufrido cambios en la forma de cómo se realizar la implementacion. 

--Tras esto vamos a importar el paquete de google_maps_flutter

--vamos a tener que añadir los permisos en nuestro manifest, así como realizar las implementaciones que sean necesarias para usar google_maps.

--Debemos tener un api-key de Google maps para poder usarlo.

--También tenemos que realizar la implementación en iOS, esto podemos realizarlo desde vscode o también desde vscode.

--Estamos realizando el proceso de configuracion para la aplicación Android e iOS. 

--Tenemos que generar un certificado Sha1. Esto lo realizamos de la siguiente forma

--Para crear el certificado tan sólo tenemos que lanzar un comando en terminal para que nos genere un nuevo certificado.


-Mostrando un GoogleMap en Flutter
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323134#overview)

--Cuando queremos mostrar un mapa de Google Maps es importante que el container o Widget que usemos para mostrar el map, tiene que tener las dimensiones definidas

-Aplicando estilos al mapa
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323142#overview)


--Vamos a dar estilo al mapa, también vamos a crear un onMapcreated que nos va a servir para dar estilo y otra configuración a nuestro mapa, para esto tenemos que usar como parámetro un GoogleMapController.

--Vamos usar este controller para modificar algunas propiedades en el mapa, para esto es recomendable almacenar este controller en una propiedad de nuestro State.

-Creando el Splash Screen

[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323146#overview)

--Ahora vamos a usar permission_handler para solicitar los permisos al usuario para acceder a la ubicación del dispositivo.

--TIP-- En ocasiones tenemos erroes a la hora de importar paquetes, si comprobamos que todo está correcto y no los reconoce, tenemos que cerrar y volver a abrir el editor de código. 

--Después el paquete permission_handler nos va a ayudar a manejar las peticiones para poder acceder a los permisos de la aplicación a los usuarios.

--Ahora vamos a tener un if  para en caso de tener accesso granted. En caso de tenerlo, tenemos que navegar hacia una pantalla y en caso de no tenerlo vamos a llevar al usuario a otra pantalla para que nos conceda los permisos necesarios.

--Hemos creado el condicional para en función de tener los permisos nos lleve a una página o nos lleve a otra.


-Permisos de ubicación - parte 1
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323150#overview)

--Debemos tener los permisos en nuestra aplicación o cuando estemos en modo de producción porque si no, no vamos a poder tener ciertas funciones en producción en la aplicación.

--En este caso vamos a tener el de interner y de acceso a la localización. Aquí tenemos los permisos que hemos usado en la aplicación.

`  <uses-permission android:name="android.permission.INTERNET" />`
  `<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />`
  `<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />`

**--TIP--** Aquí tenemos el enlace para acceder a los permisos que tenemos disponibles para usar en nuestra aplicación gracias al paquete permission_handler.

[link](https://github.com/Baseflow/flutter-permission-handler/blob/master/permission_handler/example/android/app/src/main/AndroidManifest.xml)

--TEnemos que tener cuidado con los permisos en iOS, y tenemos que eliminar los permisos que no estamos usando, ya que en caso de tener permisos que no estamos usando en nuestra aplicación en iOS, esto puede suponer un motivo para que nuestra aplicación no sea admitida en el apple store.

--También debemos tener en cuenta los ajustes que tenemos que realizar en el Podfile, tener todo en orden es importante para evitar que el app store no publica nuestra aplicación por ciertos errores en la creación de esta.

-Permisos de ubicación - parte 2
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323152#overview)


--Aquí hemos creado una función que va a tener los diferentes caso que tenemos en función del tipo de permisos que se nos ha concedido.

--Aquí también hemos implementado with WidgetsBindingObserver. Después de esto vamos a override el método didChangeAppLifecycleState.

--Esto lo estamos usando para que nos imprima el estado de nuestra aplicación en cada momento, así sabremos cómo está nuestra aplicación. Cuando tenemos acceso al estado de nuestra aplicación, vamos a realizar un if para comprobar y en función de cómo esté la aplicación vamos a realizar una acción u otra.

--También hemos creado métodos para que nos lleven a disintas pantallas de nuestra aplicación.


-Permisos de ubicación parte - 3
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323154#overview)

--Debemos tener cuidado, aquí vamos a tener que correguir un error por el cual se está renderizando dos veces nuestro mensaje, para evitar esto vamos a crear un bool


-Permisos de ubicación parte 4 - iOS
--Aquí vamos a comprobar si esto funciona también en un dispositivo iOS

--Aquí vamos a realizar una comprobación para saber si el sistema operativo es iOS. Para esto vamos a importar el paquete dart.io, pero solamente los Platform. Con esto podemos comprobar en que sistema operativo estamos trabajando para poder realizar comprobaciones en función de cada sistema operativo y realizar operaciones determinadas.


--Definiendo la estructura del BLoC para nuestro HomePage
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323162#overview)

--IMPORTANTE-- Las clases abstractas no pueden ser instancias, tan sólo heredadas, esto sería como las interfaces en Java.


-Mostrando la ubicacion actual en el mapa
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323166#overview)

--Vamos a tener que realizar algunos ajustes para que nuestra aplicación pueda funcionar en iOS sin tener problemas.

--La API de geolocator nos ayuda con la localización de nuestro dispositivo, así como para escuchar los cambios que se produzcan en esta. Aquí también podemos ajustar diferentes parámetros para que nos devuelva nuestra ubicación cada vez que esta cambie una cierta distancia.


-Solucionando el error del completer
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323172#overview)

-Marcadores - parte 1
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323174#overview)

--Para esto vamos a crear dentro de GoogleMap el parámetro onTap. Esto nos va a servir para que cuando estemos tocando podamos añadir eventos o realizar acciones.

--También en GoogleMaps tenemos el la proiedad markers. Para poder trabajar con esta propiedad vamos a ir a nuestro home_state.dart y vamos a crear una propiedad Map<MarkerId, Marker> markers = Map();

--Para después poder pasar y trabajar con estos markers en nuestro main, donde estamos creando nuestra instancia de GoogleMaps para poder mostrar el mapa.

--Aquí hemos creado todo el proceso para trabajar con markers y con bloc, tras esto tenemos que ir a tap y pasarle el tipo de event onMapTap, al que vamos a añadir el position de nuestro onTap para que este se añada a nuestro map.

-Marcadores parte 2
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323178#overview)

--También podemos detectar cuando una persona toque en uno de los marcadores que hemos creado, para esto tenemos que crear en el marker cuando lo creamos, añadir en onTap.

--En el tap de nuestro marker podemos crear parámetros para cuando hacemos drag en estos, así como podemos crear una imagen en lugar de usar marcadores. Si usamos draggable: true, podremos arrastrar nuestro marcador, para capturar la nueva position, tendremos que usar onDragEnd, para que cuando dejemos de mover el marcador se capture la posición en la que se ha dejado.

--Podemos usar infoWindow para mostrar una ventana con información cuando toquemos en el marcador, esto lo podemos usar para mostrar informacion sobre el marcador en concreto o la ubicación en la que se encuentra. En esta infoWindow podemos pasar un title, snippe, anchor. 


-Imágenes como marcadores - parte 1.
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323180#overview)

-Imágenes como marcadores parte 2
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323184#overview)

--Aquí vamos a estar trabajando con imágenes que tenemos en local en nuestra aplicación.

-Imágenes como marcadores - parte 3
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323186#overview)

--Aquí vamos a estar trabajando con imágenes de internet


-Detectar si el GPS está encendido - Android parte 1.


--Detectar si el GPS está encendido - Android parte 2
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323192#overview)

--Podemos usar un paquete llamado location_permissions para poder usarlo en nuestra aplicación para que nos ayude para tener los permisos de localización en nuestro dispositivo de una forma sencilla.


-App Lockito para simular la ubicación en Android
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323194#overview)

--En caso de estar usando iOS tienen esta característica por defecto pero en el caso de Android para poder tener esto, vamos a tener que usar una aplicación externa que simule que el dispositivo se está moviendo.


-Mover el mapa a la ubicación del dispositivo.
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323200#overview)


-Dibujar líneas en el mapa
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323202#overview)

--Aquí vamos a dibujar líneas en el mapa que nos van a ayudar a trazar nuestra ruta en futuras implementaciones. Ahora va a trazar la ruta según está realizando el movimiento.

--Para esto vamos a usar la propiedad polylines.


-Dibujar polígonos en el mapa.
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323202#overview)

--Aquí podemos realizar dibujos con polígonos en nuestros mapas, también podemos personalizar el ancho del trazo, asi como el color, etc...


-Mostrando un coche como la ubicación del dispositivo.
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323204#overview)


-Rotando un marcador. 
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21323208#overview)

--Vamos a crear la posibilidad para que cuando el coche que usamos como nuestra ubicación cuando esté rotando este rote en función de la ubicación del mapa.

--Para esto vamos a tener en cuenta la posición actual y la siguiente, en función de esto vamos a realizar unos cálculos que nos van a ayudar a poder realizar la rotación del coche.

-Creando un botón para mover el mapa a la ubicación del dispositivo.


### Here Maps Places API
--Vamos a usar esta API para crear un buscador para lugares.

-También vamos a realizar marcadores creados sobre un canvas para crear marcadores con info de mayor calidad.


-Creando una cuenta de developer.here.com.

--Alternativas a GoogleMaps. Tenemos mapbox, heremaps. Estas son alternativas a usar la API de google places. Esta es mejor y con disponibilidad en más países pero el precio también es superior al de la competencia.


-Mostrando los resultados de la búsqueda.
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21342872#overview)


-Mostrando la dirección de un lugar en los resultados de búsqueda.
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21342880#overview)

--Para poder realizar esto vamos a tener que usar Flutter-html para poder transforma la dirección que viene en HTML para poder mostrarla facilmente en Flutter. Para esto vamos a usar la librería Flutter HTML

-SearchDelegate buildSuggestions.
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21343426#overview)

-Dibujar el marcador del lugar seleccionado
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21343438#overview)

-CustomPainter
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21343446#overview)

--Para crear un CustomPainter tenemos que crear una clase que extienda de CustomaPainter. Fuerda de nuestra clase principal. Además debemos override 2 métodos, paint y shouldRepaint.

--ShouldRepaint, es para saber si tenemos que redibujar nuestro painter o no. Paint es para definir el lienzo y el tamaño que queremos usar para este.

--Después en nuestro statefull o statless widget que estemos usando, tenemos que pasar a nuestro Widget CustomPaint, en la propiedad painter, tenemos que pasar la clase que hemos creado extendiendo CustomPainter para que podamos mostrarla aquí.

--Tras esto en nuestra clase MyCustomMarker tenemos que crear una instancia de Paint, esto va a ser el pincel que vamos a usar para pintar. Creamos la instancia y tenemos que asignar el color de este paint.

--Tras esto tenemos que crear un Rect, vamos a definirlo usando Rect.fomLTWH, para pasar un valor que tome el máximo de ancho o alto posible, tenemos que usar size.width, o size.height.

--Cuando queremos centar algo, en un Widget en donde trabajamos con altura y anchura, tenemos que hacer size.width o size.height/2, asi estaremos centrando esto en la mitad de su tamaño

-CustomPatiner como un Marker
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21343452#overview)

-Vicinity null
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21364606#overview)

-Aquí tenemos que tener en cuenta que en algunas ocasiones vicinity va a ser null. Debemos manejar esto en nuestro código para evitar que tengamos errores en la ejecución de nuestra aplicación.


### Clon tipo Uber

-Aquí vamos a continuer con la creación del proyecto que habíamos empezado, vamos a continuar añadiendo funciones para poder crear un clon de uber.


-Creando un marcador flotante
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21411846#overview)

-Cambiando el texto del marcador flotante
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21412052#overview)

-Confirmando el destino del viaje
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21412056#overview)

-Probando API de Heremaps apra reverse geocode en Postman
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21412060#overview)

--Esto lo que hace es que nos convierte una latitud y una longitud en una localización en el mapa.

-Botón y pantalla a dónde vas
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21412450#overview)


-Campos de text para el origen y el destino
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21412462#overview)

-Ubicación del usuario como el punto de origen por defecto
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21412468#overview)

-Dio CancelToken
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21412512#overview)
--Aquí hemos creado cancelToken para que cuando termine nuestras solicitudes a la API vuelva a nulo, o cuando tengamos un internet lento o la API esté funcionando de forma lenta, vamos a usar este cancel() para cancelar la solicitud que estamos realizando a la API.

-La clase Debounce
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21412516#overview)

--Aquí vamos a usar esto para que cuando estemos realizando llamadas, estas nos ejecuten inmendiatamente hasta que el usuario ha escrito varios caracteres y cuando esté haya terminado de escribir realizar la llamada, esto nos va a ayudar a ahorrar llamadas innecesarios, que en caso de APIs en producción, nos va a conllevar a un incremento en nuestros costes.

--Aquí estamos creando una clase para ayudarnos a realizar las llamadas cada cierto tiempo para evitar realizar llamdas innecesarias a la API cuando el usuario todavía no ha terminado de escribir la búsqueda deseada.


-StramSubscripton para escuchar las búsquedas exitosas.
--Vamos a crear un StreamSubscription para escuchar las búsquedas exitosas que tengamso cuando realizamos nuestras llamadas.

-Mostrando resultados de búsqueda
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21412618#overview)

-Mostrando el historial
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21412624#overview)


-HereMaps routing API
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21412990#overview)

-Dibujando la ruta en el mapa
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21413018#overview)


-Limpiando los campos de texto del origen y el destino
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21425242#overview)

-Modificar origen y destino utilizando nuestros Markers
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21451350#overview)


### Ubicación en segundo plano.
--Aquí vamos amostrar la ubicación aunque la aplicación esté en segundo plano con la pantalla apagada o la aplicación minimizada.

--Aquí vamos a trabajar con Platform Channels para poder realizar esto en nuestra aplicación.

--Para esto vamos a crear un archivo socket_client.dart y vamos a crear un Singleton que nos va a ayudar a conectar con nuestro Socket que hemos creado en TypeScript.

--Tras esto tenemos que usar el método connect para conectar con nuestro Socket que hemos creado. Para la conexión vamos a usar nuestra Url.

--Despues dentro de este connect, tengo que escuchar los métodos que hemos creado en nuestro backend para poder escucharlos desde aquí

--También tenemos que crear un método para desconectar, asi como otro para enviar la localización.

--Aquí también tenemos en utils el método format para formatear el formato para mostrar la latitud y la longitud de nuestra ubicación.


-Creando el PlatformChannel en Dart (Cliente)
[link](https://developer.android.com/about/versions/oreo/background-location-limits)

**--DOCUMENTACION--**
[link](https://developer.android.com/about/versions/oreo/background-location-limits)


--Usando Foregroud service para mostrar que estamos ejecutando algo y seguir mostrándolo.

--Vamos a crear lo necesario en el cliente en native/background_location.dart

--Aquí también vamos a crear un Singleton para nuestro  BackgroundLocation.

--Tenemos que crear aquí un método start para poder empezar a rastrear la localización 

-Foreground Service Android
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21487270#overview)


[link](https://developer.android.com/training/notify-user/channels)

--Aqui vamos a crear la forma de poder ejecutar nuestra aplicación en segundo plano. La implementación en Android la vamos a realizar usando Java como lenguaje.

--En Android vamos a tener que crear todo lo necesario para poder trabajar con Platform Channels, así como tener todas las funcionalidades que deseamos en Android. Estas las hemos creado en el folder Android en app/src/main/hava/MainActivity y en BackgroundLocationService.

--Hemos creado el archivo BackgroundLocationService para manejar todo el servicio que se va a encargar de manejar nuestra localización en segundo plano.

--Cuando creamos un servicio, tenemos que ir a AndroidManifest y declarara el service allí. También debemos añadir todos los permisos que necesitamos para manejar nuestro service.

--Los service tienen un ciclo de vida. Para más información tenemos que ir a la documentación y explorarla.


-Background Location en iOS
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21487272#overview)

-Event Channel iOS
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/21487280#overview)



### Animaciones en Flutter
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/16984756#overview)


-Creando una animación básica.

--PAra poder trabajar con animaciones en Flutter tenemos que crear una instancia de AnimationController. Después en initState tenemos que definir los valores de nuestro animationController.

--Después para poder usar vsync, tenemos que extender en nuestra clase with TickerProviderStateMixin para poder usar la propiedad vsync en nuestra animación. En caso de no extender de este mixin no podemos trabajar con vsync en nuestra aplicación.

--Después como vamos a animar nuestro contador, vamos  a declarar la varible de tipo Animation<double>, para que pueda manejar números para el counter sobre el que estamos ralizando una animación. 

--Sobre este counter vamos a crear un Tween. Este tween tenemos que llamar a un animationController que tenemos que crear para poder llamarlo en este caso.

--Tenemos que añadir listener a este counter para estar escuchando los cambios cada vez que cambie el valor.

-Comprobando el estado de la animación
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/16984762#overview)


--También vamos a crear un Animation para el color, para que cambie el color cuando estamos realizando la animación.


-Tween sequences
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/16984768#overview)

--Aquí vamos a trabajar con un TweensequenceItem, este nos permite poder pasar más de un TweenSequenceItem para poder mostrar varios colores en nuestra secuencia de nuestra aplicación.

--En nuestros tweenSequences tenemos que definir el peso que va a tener cada uno de los tweens dentro de nuestra secuencia.

-Cambiando las propiedades de una animación
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/16984780#overview)

--La duración de la animación la tenemos dentro del AnimationController en Duration.

-Animaciones con AnimatedWidget
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/16984788#overview)

--Aquí vamos a crear un Texto animado para esto vamos a extender de la clase AnimatedWidget

-Animaciones con Transform.translate
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/16984794#overview)

--Aquí vamos a realizar una animación para mover un cuadrado que tenemos en nuestra aplicación. Esta animación se conoce como translate. Transform.translate

-Animaciones con Transform.scale.
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/16984808#overview)

--Aquí vamos a realizar una animación de escalado, para escalar el tamaño del cuadrado que tenemos en nuestra pantalla.

-Animaciones con Transform.rotate
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/16984822#overview)

-Menú semicircular
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/16984918#overview)

### WebRTC con Flutter parte1


### WebRTC con Flutter parte2
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/17250748#overview)


### Creando Paquetes y Plugins instalables
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/17512656#overview)

-Probando nuestro package en una app

-Instalando nuestro package con git
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/17512686#overview)

-Publicando en pub.dev
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/17512696#overview)


-Creando un plugin
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/17561120#overview)

--Cuando creamos un plugin, este va a contener código nativo.

-Migrando nuestro platform channel iOS a un plugin
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/17561296#overview)


-Migrando nuestro Platform channel Android a un plugin
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/17561470#overview)


### Flavors en Flutter
[link](https://www.udemy.com/course/flutter-avanzado/learn/lecture/17738864#overview)

--Aquí vamos a usar Flavors para poder tener una app gratuíta y otra de pago usando el mismo código para ambas pero usando flavors para crear la restricción, además de mostrar alguna característica distinta cuando hagamos esto.

--Aquí vamos a crear que la versión gratis va a tener unos colores y consumir una API diferente que la versión de pago.




## Flutter Avanzado - Continuación 
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/19111742?start=0#overview)


### Pantalla de Login y diseños responsive
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/19303386#overview)


### Facebook y Google login con Firebase
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/19303386#overview)


### Inicio de sesión vía email y contraseña con firebase
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/19316426#overview)


### Slivers
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/20061880#overview)


### Clippers
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/19484998#overview)


### Bases de datos NoSQL (Sembast)
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/20061924#overview)

### Deezer API
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/20062036#overview)


### Music Player
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/20062036#overview)

### Creando el backend para procesar pagos con stripe
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/20058192#overview)


-Creando un payment intent
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/20058192#overview)

-Middleware de autenticación
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/20058198#overview)


-Obteniendo un idToken para probar el middleware
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/20058204#overview)


-Deploy de la api
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/20058212#overview)

### Pagos con Stripe en Flutter

-Creando la pantalla para ingresar la tarjeta
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/20084396#overview)


-Validando la tarjeta
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/20084400#overview)

--Aquí vamos a validar el número de la tarjeta, fecha expiraciónn y el CVV
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/20084400#overview)

-Consumiendo la ruta /create-payment-intent
[documentación API](https://documenter.getpostman.com/view/3918508/SztA7UdX)

-Creando el platform channel en dart
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/20084718#overview)

--Podemos usar stripe-payment. Pero debemos comprobar el estado de este paquete ya que antes no podia realizar la doble comprobación o 3d secure. Además de no soportar las últimas características de Stripe.

--Para evitar estos errores vamos a crear Platform Channels para trabajar con Android e iOS nativo para poder realizar esto correctamente.

--Para poder usar estos SDKs nativos vamos a usar platform Channels.


-Inicializando el sdk de Stripe en iOS con Android Java
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/20085088#overview)

-Inicializando el sdk de stripe en iOS
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/20085092#overview)


-Aceptar pagos Android Java
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/20103372#overview)

-Probando pagos desde Flutter con Android
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/20103644#overview)

-Comprobando el estado de un pago
[link](https://www.udemy.com/course/draft/2991968/learn/lecture/20128180#overview)






## Inmutabilidad
Aquí vamos a ver cuales son las diferencias entre mutable e inmutables. Para esto vamos a mostrar las diferencias entre State Notifier para crear estados inmutables, y los vamos a comparar con Value Notifier, para crear estados mutables. Debemos tener en cuenta que un Objeto mutable puede ser cambiado tras este ser creado, mientras que un Objeto inmutable no puede serlo.

Para esto vamos a crear un ejemplo de Mutabilidad con ValueNotifier, tras crear este ejemplo vamos a crear otro de Inmutabilidad con StateNotifier.

--Aquí tenemos el código de mutabilidad con ValueNotifier, aquí podemos comporobar que vamos a poder cambiar el valor de nuestro age, así como el nombre todas las veces que queramos:

`import 'package:flutter/material.dart';`

`void main() {`
  `runApp(const MyApp());`
`}`

`class MyApp extends StatelessWidget {`
  `const MyApp({Key? key}) : super(key: key);`

  `@override`
  `Widget build(BuildContext context) {`
    `return MaterialApp(`
      `title: 'Flutter Demo',`
      `theme: ThemeData(`
        `primarySwatch: Colors.blue,`
      `),`
    `);`
  `}`
`}`

`class HomePage extends StatelessWidget {`
  `final dogValueNotifier = DogValueNotifier(Dog.initial());`

  `@override`
  `Widget build(BuildContext context) {`
    `return Scaffold(`
      `body: Center(`
        `child: ValueListenableBuilder<Dog>(`
          `valueListenable: dogValueNotifier,`
          `builder: (context, dog, child) {`
            `return Text("${dog.age}");`
          `},`
        `),`
      `),`
      `floatingActionButton: FloatingActionButton(`
        `onPressed: () => dogValueNotifier.value.age++,`
      `),`
    `);`
  `}`
`}`

`class DogValueNotifier extends ValueNotifier<Dog> {`
  `DogValueNotifier(Dog dog) : super(dog);`

  `void birthday() {`
    `this.value.age++;`
  `}`
`}`

`class Dog {`
  `String name;`
  `int age;`
  `Dog({`
    `required this.name,`
    `required this.age,`
  `});`

  `Dog.initial()`
      `: name = "Pepe",`
        `age = 12;`
`}`


--Como hemos visto esto es mutable, por lo que podemos cambiar el estado de esto, toda las veces que queramos. Debemos tener en cuenta cómo manejar tanto la mutabilidad como la inmutabilidad, para poder decidir cuando queremos o necesitamos aplicar una u otras


-->Aquí vamos a mostrar un ejemplo con StateNotifier e inmutables objetos. Aquí estamos mostrando cómo trabajar con objetos inmutables, así como debemos hacerlo. Esto tienen la ventaja de que no nos deja modificar su valor accediendo a sus propiedades. Para poder modificarlo vamos a tener que usar copyWith o tendremos que usar los constructores que hemos creado para la clase, en caso contrario no vamos a poder modicar el objeto.

`//!Inmutble way of handling state`
`class DogStateNotifier extends StateNotifier<Dog> {`
  `DogStateNotifier(ImmutableDog dog) : super();`

  `void birthday() {`
    `this.state = state.copyWith(age: state.age + 1);`
  `}`
`}`

`@immutable`
`class ImmutableDog {`
  `final String name;`
  `final int age;`
  `const ImmutableDog({`
    `required this.name,`
    `required this.age,`
  `});`

  `const ImmutableDog.initial()`
      `: name = "Pepe",`
        `age = 12;`

  `ImmutableDog copyWith({String? name, int? age}) {`
    `return ImmutableDog(`
      `name: name ?? this.name,`
      `age: age ?? this.age,`
    `);`
  `}`
`}`