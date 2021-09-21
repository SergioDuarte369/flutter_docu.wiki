# Flutter Web
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=606880ddd7b0e7025d171109&lesson=606880fed7b0e7025d17110a)

### Modos de renderizado
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=606880ddd7b0e7025d171109&lesson=6068811cd7b0e7025d17110c)

--TEnemos varios modos de renderizado (HTML & CanvasKit).

-Por defecto usa CanvasKit.

--Cuando usamos HTML, vamos a visualizar etiquetas HTML, CSS y elementos SVG. Esto nos proporciona un menor tamaño de la app. 

--Cuando usamos CanvasKit, todo el renderizado de nuestra aplicación será un canvas, mejora el performance de la app, aunque aumenta como mínimo 2 MB más de tamaño. 

--Podemos cambiar el modo de renderizado de nuestra aplicación de forma fácil corriendo un simple comando. 

-Este comando es para correr nuestra aplicación con renderizado de html
`flutter run -d chrome --web-renderer html`

**IMPORTANTE**
-Debemos tener en cuenta si estamos usando html o canvasKit para saber si tenemos que usar SVG.picture o Image.network.


### Detectando si estamos usando CanvasKit o Html renderer
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=606880ddd7b0e7025d171109&lesson=60688139d7b0e7025d17110e)

### SVGs con html render
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=606880ddd7b0e7025d171109&lesson=606881e5d7b0e7025d171110)

### Widgets para páginas que requiren autenticación
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=606880ddd7b0e7025d171109&lesson=606881f1d7b0e7025d171112)


## Flutter Web : Aplicaciones y páginas web profesionales.

[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26169418?start=0#overview)


--Instalaciones necesarias 
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26169436#overview)

### Flutter web - Introducción

-Aquí vamos a ver las consideraciones, los puntos fuertes y las debilidades que tenemos en Flutter Web.

--Uno de los puntos que no funciona bien, es que Hot Reload cuando trabajamos en Flutter Web, esto no funciona bien y la aplicación realiza un full refresh.

--Consideraciones importantes de Flutter Web
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26727974#overview)  

-Flutter nos brinda casi la misma experiencia en Web de la que nos ofrece en móvil. Alguans veces cuando guardamos la app realiza un full refresh en algunas ocasiones cuando estamos trabajando en web y esto nos puede provocar ciertos errores o pérdida de datos. 

-Las transiciones y animaciones en este momento tampoco llegan al nivel de las que tenemos en móvil.

**-PROS:**
--Control de cada pixel de la pantalla, lo que nos ayuda a crear grandes interfaces en nuestra web.
--Mismo código para poder realizar app para Ios, Android, Web y Desktop (con ciertas diferencias, debemos tener en cuenta que a veces tenemos que realizar ciertas refactorizaciones).
--Aumento de paquetes en pub.dev
--PWA por defecto al correr la app, al abrirlo de la caja con Network with caché fallback. Cuando la app web es abierta por primera vez, se descarga el service workerk por defecto. La estrategia realizada es Network with Caché Fallback,esto lo que hace es que instala en nuestro caché por lo que cuando volvemos a abrirla aunque no tengamos conexión va a funcionar ya que la tenemos instalada en nuestro caché.
--SPAs (Single Page Application). (Esto es un punto fuerte pero tiene debilidades a la vez).
--Rendimiento óptimo para móviles y escritorio. Esto varía en función de si estamos viendo la web en un móvil o si estamos en un ordenador. 

**-CONTRAS:**
--Contenido estático (Blogs, e-commerce). No es bueno para este tipo de páginas, ya que no es SEO friendly.
--NO SEO friendly, solo SPAs por el momento.
--Bundle Size bastante pesado para la web. Cuando hacemos el build para producción depende de diferentes factores para determinar el peso, pero puede pesar desde medio mega, 2,3,4 mgbs. Esto son los archivos que se van a cargar, sólo los archivos de js, no teniendo en cuenta el peso de las imágenes, fonts,etc...
--Eventualmente puede ser algo frustante realizar tareas simples en Flutter web. Por ejemplo realizar una tabla html, va a ser algo que nos resulte un poco pesado.
--Manejo de rutas por URL es complicado. Esto va a poder ser solucionado con paquetes de terceros con FluroRouter, AutoRoute y más. Esta es la forma de poder paliar este problema ahora mismo.

-**Por qué usar Flutter Web a pesar de todas las cosas negativas?**
--Flutter web puede haces cosas que en otras tecnologías toma mucho tiempo o no hay forma de hacerlo de forma fácil. Como por ejemplo HeroAnimation, esto es algo complicado de realizar con otras tecnologías o lleva bastante tiempo realizarlo.
--Cuando ya tenemos una app en Flutter, podemos migrar a la web de forma fácil aunque tendremos que comprobar la compatibilidad de los paquetes, así como refactorizar el código para que se adapta el tamaño de nuestro nuevo dispotivo.


**--Recursos adicionales de Flutter Web**
[link](https://flutter.dev/web)
[link](https://www.youtube.com/watch?v=HAstl_NkXl0&t=1s)

### Primeros Pasos en Flutter Web.
-Debemos tener en cuenta que al trabajar con Flutter web, tenemos que manejar detalles o puntos que no es necesario realizar cuando trabajamos en Apps. 
--Debemos tener en cuentra que en Web trabajamos con rutas y la necesidad de estas. No es sólo acceder a la ruta, si no poder realizar modificaciones de segmentos de la url, usando segmentos dinámicos, asi como los queries opcionales de la url. 

--Bases de Flutter Web.
-Aquí al estar en web, tenemos la ayuda para poder usar las herramientas de desarrollar de la web. También tenemos las herramientas de DartDevTools. Así como FlutterDevTools para poder realizar ciertas operaciones para poder depurar y trabajar con nuestras aplicaciones de forma más fácil.

-Página de contador con StatefulWidget.

-Cuando estamos trabajando con rutas para evitar tener un # delante del nombre de cada una de nuestras rutas, tenemos que usar /delante del nombre de la ruta para evitar esto. Aún así vamos a tener el # aunque ahora está entre /#/. Más adelante vamos a ver cómo eliminar este # de nuestra URL.

--Reutilización de Widgets
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26173866#announcements)

-Cuando estamos reutilizando Widgets, tenemos que crear en un archivo aparte para poder reutilizarlo, cuando estamos trabajando con un StatelessWidget, creamos las propiedades de esta clase de forma final ya que normalmento no vamos a realizar ninguna modificación en estos a lo largo de la aplicación. Estas propiedades las creamos y después creamos un constructor de nuestra clase que las incluya para poder crear distintas instancias a lo largo de nuestra aplicación en donde podamos reutilizarlas pasando diferentes parámetros en función del uso que queramos hacer de estas. 


-Creando un menú de navegación 
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26174084#announcements)

--Cuando estamos creando un menú de navegación debemos tener en cuenta que la url tiene que cambiar cuando estamos navegando entre las distintas pantallas.

--Debemos tener en cuenta en dónde tenemos que colocar nuestro menú de navegación para mejorar el rendimiento y evitar re-renderizaciones innecesarias en nuestra aplicación.

--**Tips**, podemos usar un Spacer(), este widgets nos ayuda a poder dar espacio entre nuestros Widgets, este nos ayuda a dar todo el espacio posible entre nuestros widgets. Después vamos a realizar esto de una mejor forma para evitar ciertos espacios que no deseamos en nuestra aplicación. Tambien podemos usar un FittedBox() para poder dar cierta forma a nuestro texto.

-**Navegación tradicional en Flutter**
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26174086#announcements)

--Para trabajar en Páginas Web podemos usar la navegación tradicional como hemos visto aquí, sin embargo Flutter recomienda trabajar con Router Generator pero este supone realizar mayor cantidad de trabajo para poder realizar esta navegación.

-Router Generator
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26174224#overview)

--Cuando no queremos poder crera nuevas instancias de una clase usamos el keyword static para evitar crear una nueva instancia y tener la misma instancia a lo largo de toda la aplicación. 

-Transición entre páginas
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26174588#overview)


--Cuando queremos que la transición de nuestra página sea como se realiza de forma normal en las webs, aquí tenemos el código.

`  static PageRoute _fadeRoute(`
    `Widget child,`
    `String routeName,`
  `) {`
    `return PageRouteBuilder(`
        `settings: RouteSettings(name: routeName),`
        `pageBuilder: (_, __, ___) => child,`
        `transitionsBuilder: (_, animation, __, ___) => child);`
  `}`

--Por el contrario si queremos realizar una transición al navegar entre nuestras páginas, aunque no se sienta de forma natural para una web, realizamos lo siguiente:

`  static PageRoute _fadeRoute(`
    `Widget child,`
    `String routeName,`
  `) {`
    `return PageRouteBuilder(`
        `settings: RouteSettings(name: routeName),`
        `pageBuilder: (_, __, ___) => child,`
        `transitionsBuilder: (_, animation, __, ___) =>`
            `FadeTransition(opacity: animation));`
  `}`


--Para añadir tiempo a nuestra transición, realizamos lo siguiente:

`  static PageRoute _fadeRoute(`
    `Widget child,`
    `String routeName,`
  `) {`
    `return PageRouteBuilder(`
        `settings: RouteSettings(name: routeName),`
        `pageBuilder: (_, __, ___) => child,`
        `transitionDuration: Duration(milliseconds: 200),`
        `transitionsBuilder: (_, animation, __, ___) =>`
            `FadeTransition(opacity: animation));`
  `}`

--Es recomendable realizar esto para que después cuando estemos trabajando con un heroAnimation podamos realizar esta transición y usar un HeroAnimation.


-Código específico para la web
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26174800#overview)

--Tenemos que tener en cuenta en función de si estamos trabajando en móvil o en la web para usar un tipo de transición u otra.

--Vamos a importar el paquete foundation, especificamente show KIsWeb. Esto nos va a ayudar a saber si estamos trabajando en la web o si estamos en un dispositivo móvil.

--Debemos definir cuidadosamente donde definimos nuestro appbar para que este no esté renderizandose cada vez que navegamos a una nueva página.


-CounterProvider page
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26174954#overview)

--Aquí vamos a realizar algunos cambios para que nuestra aplicación funcione usando Provider como gestor de estado y así no tener que trabajar con StatefulWidget en nuestra aplicación y usanso setState para volver a renderizar nuestra aplicación.


-Layout Pages y Views
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26804832#overview)

-Vamos a crear un layout que va a ser encargado de renderizar la vista que será necesaria.

**Qué diferencia hay entre un layout o un view?**
-Un layout es un widget con un Scafold por lo que puede renderizarse por sí sólo.
-Una view es un elemento que no tiene un Scaffold por lo que para renderizarse necesita de otro Widget para poder renderizarse, NO puede renderizarse por sí solo.

--Aquí hemos realizado la refactorización para cambiar y tener nuestros layout y views definidos de forma muy concreta. 

-Layout Pages
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26175132#overview)

--Cuando usamos onGenerateRoute, podemos usar un builder para poder construir lo que se va a enviar a nuestras rutas.

--Es recomendable realizar comprobaciones, por ejemplo cuando estamos enviando algo para ser renderizado, podemos usar ??, el cual en caso de que lo que queremos pasar sea null, se pasa algo distinto para mostrar. Aquí tenemos un ejemplo.

`child: child ?? Container();`

**--TIP--**Después para mostrar nuestro widget aquí vamos a envolverlo con un Expanded como padre, ya que de no hacerlo vamos a tener problemas ya que no va a saber el espacio que tiene que tomar. Usando Expanded y como child el widget que queremos pasar vamos a evitar esto, además de controlar mejor el manejo del espacio en nuestra aplicación.

--Tras crear esto nos vamos a ver obligados a usar keys para poder realizar la navegación en nuestra página.


-GlobalKey - NavigatorState
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26175564#overview)

--El navigatorKey es como un objeto de la ruta que va a ser encargado de las rutas o de nuestro navigation.

--Cuando estamos en nuestro navigator, este va a buscar la referencia a navigatorKey para poder realizar la navegación con las rutas. Cuando no tenemos acceso a este, nosotros tenemos que resolver esto para proporcionar el navigatorKey para poder realizar esto y que podamos realizar la navegación sin errores.

--Después dentro de NavigationService vamos a crear los métodos para nuestra navegación usando el GlobalKey que hemos creado.

--Aquí ya hemos nuestra navegación para esta web, así como lo hemos creado de una forma URL friendly, estamos manejando nuestro estado, así como tenemos nuestras vistas. 

--Todavía tenemos que resolver los problemas con los segmentos, asi como los query parameters, etc... ESto vamos a ver cómo solucionarlo más adelante.

--Más adelante vamos a ver cómo evitar tener que craer nuestro navigation_service de tipo singleton, esto vamos a ver cómo hacerlo más adelante. También podemos realizar esto con Provider. Ahora después vamos a ver cómo hacerlo con get_it (inyección de dependencias).

-Get_it
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26175582#overview)

--Aquí podemos manejar nuestra inyección con providers. Pero en este caso vamos a crearlo usando get_it como inyección de dependencias.


--Este es el paquete que vamos a usar para realizar nuestra inyección de dependencias. Este es el paquete get_it
[get_it](https://pub.dev/packages/get_it)

-Después de haber creado la clase donde vamos a realizar la lógica de la inyección de dependencias, aquí mostramos el código.

`import 'package:bases_web_1/services/navigation_service.dart';`
`import 'package:get_it/get_it.dart';`

`GetIt locator = GetIt.instance;`

`void setupLocator() {`
  `///Aquí estamos realizando el registro de nuestro singleton usando get_it para realizarlo`
  `///Después donde quiera usarlo vamos a usar locator para poder acceder a esto`
  `///También tenemos que realizar la configuración para después poder usarlo`
  `locator.registerLazySingleton(() => NavigationService());`
`}`


--Después de esto vamos a tener que ir a nuestro main y antes de runApp, tenemos que llamar al método setupLocator para que se inicialice antes de iniciar nuestra aplicación. Aquí tenemos el código.
`void main() {`
  `setupLocator();`
  `runApp(MyApp());`
`}`


--Tras esto ya tenemos acceso al setupLocator, después necesitamos establecer el key.

**--Resumen** En nuestro locator estamos realizando la inyección de dependencias. Aquí registramos el Singleton y retornamos una instancia de NavigatorService. Después de haber creado esto, podemos acceder a nuestra clase NavigatorService, así como a sus propiedades y métodos usando locator. Inicializamos en main antes de llamar a runApp. Tras esto en nuestro navigatorKey, vamos a usar locator<>().navigatorKey, usando el tipo de nuestro archivo que queremos usar, y después accedemos al navigatorKay para tenerlo en navigatorKey y así poder realizar la navegación en nuestra aplicación con inyección de dependencias. Tras esto en la clase que mostramos el custom_app_menu vamos a realizar unas modificaciones para usar inyección de dependencias en nuestros onPressed.

--Después tenemos que realizar un cambio y usar locator para realizar la navegación en los onPresses de nuestras páginas. Este sería el nuevo código para navegar en nuestras páginas.
`locator<NavigationService>().navigateTo("/ruta");`

--Aquí hemos realizado la inyección de dependencias para la navegacion en nuestra web. Cuando usamos Provider, lo normal sería realizar la navegación también con Provider, pero usar el paquete Get_it es realmente útil en nuestras aplicaciones.

-Menú Responsivo
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26175786#overview)

--Aquí vamos a crear el menú de forma responsiva para que se adapte a los distintos tamaños de pantalla para evitar que no se vea bien con ciertos tamaños de página o en determinados dispositivos.

--Vamos a crear nuestro custom_app_menu de forma que detecte el tamaño y se adapte a este para evitar errores.


--Ahora vamos a crearlo de una forma sencilla, pero tenemos paquetes y más recursos que nos van a ayudar a poder realizar esto. 

--Vamos a usar LayoutBuilder, con esto podemos acceder a constraints y con los constraints puede realizar diversos cálculos como el máximo ancho, etc. Esto nos va a ayudar a poder crear un layout de manera más profesional.

--La navegación en Flutter web es uno de sus puntos débiles para lo que podemos usar paquetes para poder trabajar de forma más sencilla, así como trabajar con segmentos y recibir parámetros mediante el query.


-Artículo sobre Flutter Navigation 2.0
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26184414#overview)

[Flutter documentaton | Navigation and Routing](https://flutter.dev/docs/development/ui/navigation)

--Navigator class
[link](https://api.flutter.dev/flutter/widgets/Navigator-class.html)

[Navigator 1.0 & Navigator 2.0](https://medium.com/flutter/learning-flutters-new-navigation-and-routing-system-7c9068155ade)


### 4-Segmentos de Url y Query Parameters
-Aquí vamos a manejar las rutas y a trabajar con ellos. Así como a trabajar con los segmentos y los argumentos por query. _Los segmentos de URL son obligatorios, los argumentos por query son opcionales_.

--También vamos a crear código que podamos reutilizar en nuestras aplicaciones y así no tener que crear esto de nuevo. Crearemos esto para después copiar y pegar para poder reutilizarlo en cualquier aplicación.

--En navegación web tenemos que trabajar con layoutBuilder más que en aplicaciones móviles para tener partes de nuestro dashboard que sea fijas y otras partes que sean móviles para mejorar nuestro código y evitar las re-renderizaciones innecesarias.

-Demostración del objetivo al finalizar la sección
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26186328#overview)

--Aquí vamos a trabajar tanto con segmentos de URL como con query parameters.

--Vamos a realizar varias refactorizaciones para que nuestra navegación quede más sencilla. 

-Continuación de proyecto y explicación sobre Navigator2.0
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26185828#overview)

--El proceso de creación de la navegación 2.0 en flutter web es bastante tedioso y podemos tener errores, para evitar esto más adelante vamos a usar el paquete Fluro que nos va a simplificar esto.

-Fluro - Router
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26186326#overview).

--Vamos a crear un Flurorouter class para manejar dentro todo nuestro router para la navegación. Tras esto tenemos que iniciar antes de runApp la configuración del router para que a nuestra aplicación se le aplique esta configuración de las rutas de navegación.

--Tras esto en nuestro onGenerateRoute: tenemos que usar el Flurorouter.router.generator para la generación de nuestras rutas.


-Rutas de mi aplicación y animaciones
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26186484#overview)

--Generalmente cuando trabajemos siguiendo los principios de Clean Architecture, vamos a crear las páginas en nuestros Layouts, cuando queramos crear cualquier otra cosa que no vaya a ser una página, lo vamos a crear como una vista.

--También vamos a ver cómo implementar transiciones con Fluro. Así como vamos a definir la duración de la transición.

-404 page
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26186542#overview)

--Cuando vamos a un url que no existe, tenemos que manejar esto para mostrar una página 404 para mejorar la experiencia en nuestra página web.

--También vamos a definir router.notFoundHandler para cuando naveguemos a una ruta que no existe,que nuestra app sepa que tiene que hacer.

-Obtener segmentos del URL 
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26186640#overview)

--Debemos tener en cuentra que los argumentos que pasamos son String, una List<Strings>, por lo que en caso de querer trabajar con números tendremos que realizar un parseo.

--Cuando queremos crear segmentos para nuestras aplicaciones, en nuestro router.define definimos la ruta de la siguiente forma. Aquí tenemos un ejemplo del código.

`    router.define("/statefull/:base",`
        `handler: _counterProviderHandler,`
        `// transitionDuration: Duration(seconds: 3),`
        `transitionType: TransitionType.fadeIn);`

--Usamos /:base ---> hemos usado el nombre base pero podemos usar el nombre que queramos asignar a nuestro segmento. Después cuando estemos realizando la navegacion, usaremos `locator<NavigationService>().navigateTo("/statefull/100");`


-Leer la base por URL y aplicarlo al contador
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26186798#overview)

--Ahora vamos a leer la baso por URL y vamos a aplicar lo que tengamos en la URL a nuestra página donde tenemos el contador

--Debemos tener cuidado cuando trabajamos con params, ya que tenemos que pasar String, en caso de querer usar otro tipo de dato vamos a tener que realizar un parseo previo para evitar errores.

--En este punto seguimos teniendo el problema de cuando algún usuario vaya a escribir en nuestra URL, esto va a provocar un error. Para evitar esto vamos a realizar una comprobación para evitar estos errores. Esto podemos realizarlo de diferentes formas. En nuestro caso hemos creado una comprobación simple en nuestro initState en nuestro counterView.dart:

`  void initState() {`
    `super.initState();`
    `if (int.tryParse(widget.base) != null) {`
      `counter = int.parse(widget.base);`
    `}`
  `}`


-Leer la base por un query parameter
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26186944#overview)

--Debemos tener en cuenta cuando realizamos la lectura de nuestro query parameters, es que estos son opcionales. Cuando estábamos creando nuestro segmentos SI los creábamos en nuestro router.define porque estos son obligatorios crearlos ahí. Esto es diferente cuando estamos trabajando con parámetros opcionales.

--Tras haber creado nuestro y estar enviando cuando tocamos en nuestro custom_menu, estamos enviando unos queries en nuestra URL, tras esto, vamos a realizar una refactorización de nuestro CounterProviderView para que podamos pasarle el query cuando estemos creándolo y así poder modificar y hacer a los queries de nuestra url.


-Múltiples segmentos por URL
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26187054#overview)

--Aquí vamos a ver cómo nosotros crearíamos múltiples segmentos en nuestras URLs


-Separar los handlers de las rutas
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26187150#overview)

--Aquí vamos a separar la lógica de los handlers de un archivo independiente.

--TIP-- Para tener una aplicación de ejempla para ver cómo se implementa todo de una forma correcta usando Fluro, podemos ir a Github y desde allí entrar en la sección example para tener acceso al código de ejemplo de cómo los creadores del paquete han realizado la implementación del mismo.

--Aquí hemos realizado un par de refactorizaciones, en lugar de estar usando [0] para acceder al primer elemento del array de params o de cualquier otro, vamos a usar .first para que el código quede más legible y sea de mayor calidad. Aquí vamos a mostrar el cambio que hemos realizado:

**--ANTES--**
`base: params["q"]? [0] ?? "10",`

**--DESPUES--**
`base: params["q"]?.first ?? "10",`

--También vamos a separar la lógica como hacen los creadores del paquete Fluro. Vamos a separar estilo a cuando trabajamos con node o express, para tener los handler, rutas y controladores de las rutas.

--Para implementar estos cambios lo primero que vamos a realizar es llevar nuestro handlers que teníamos en router.dart a un nuevo archivo routes_handler.dart, aquí vamos a tener todos nuestros handlers. Tenemos que quitar todos los static y cambiarlos por final o var. También tenemos que eliminar la declaración privada de nuestras variables para que pueda ser accedido desde fuera de nuestra clase

**--IMPORTANTE--** Aquí tenemos el enlace para la aplicación de example que han creado los creadores de Fluro
[link](https://github.com/lukepighetti/fluro/tree/main/example)

**--IMPORTANTE** --> Nosotros hemos realizado la implementación del paquete Fluro para realizar la navegación en nuestra aplicación. Esto lo podemos realizar con el Navigation2.0 que es la forma propuesta por el equipo de Flutter, aunque esta es más tediosa y larga de implementar en nuestras aplicaciones.


### Scrollable Landing Page
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26204462#overview)

--Vamos a crear una Landing page usando Flutter Web.

-Demostración del objetivo final de la aplicación.

[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26204536#overview)

--ES un ejercicio que se ve bastante sencillo pero que nos va a servir para aprender a manejar bien la construcción de las rutas, así como a crear cómo dividir las diferentes partes de nuestra aplicación.

-Créditos al canal de la inspiración
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26204546#overview)

-Inicio del proyecto - Scrollable landing page
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26204644#overview)

--_Los pages o layout van a contener un Scaffold. _
--_Por el contrario los views,_ nos estamos refiriendo a un segmento de la pantalla. Por el ejemplo una barra lateral o un menú pero no va a ser una pantalla completa como los pages o layout. Esta es una de las diferencias principales que estamos manejando en nuestros proyectos.


-Configurando las rutas
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26204764#overview)


--Aquí vamos a manjear las rutas cómo creamos anteriormente. Aunque hay más formas para poder realizar las rutas en nuestra aplicación y de forma más sencilla para proyectos pequeños, vamos a realizarlo como las creamos anteriormente.

--Para esto vamos a crear los archivos router.dart y router_hanlder.dart

--Creamos en router, como static, ya que no queremos crear más instancias de estas, así tendremos también la misma instancia a lo largo de toda nuestra aplicación.

--Podemos usar varios sistemas de rutas, aunque nosotros estamos usando Fluro, incluso podemos usar el navigation 2.0, pero esto require de mayor cantidad de código y es más pesado para realizar ciertas tareas.

-HomePage
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26205082#overview)

--Aquí vamos a trabajar en el diseño de nuestro homepage

--En nuestro homepage vamos a tener una pantalla base y otros elementos superpuestos encima de la pantalla base. Para esto vamos a hacer uso del widget Stack, para poder posicionar widgets unos encima de otros.

--Un recurso importante para evitar tener problemas de responsividad, vamos a usar el Widget FittedBox. Por ejemplo nosotros lo hemos usado para envolver el Text y así evitar que al hacer la pantalla más pequeña, este no se vea bien. 

--También vamos a hacer uso del PageView para crear diferentes páginas entre las que desplazarnos cuando hacemos scroll. Para esto tenemos que configurar en dentro de nuestro PageView, tenemos que usar nuestro scrollDirection: Axis.vertical. Aquí tenemos un ejemplo de cómo crear el PageView para poder navegar entre diferentes páginas, así como para establecer la navegación de forma vertical

`    return PageView(`
      `scrollDirection: Axis.vertical,`
      `children: [`
        `HomeView(),`
        `AboutView(),`
        `PricingView(),`
        `ContactView(),`
        `LocationView(),`
      `],`
    `);`


-Crear un gradiente de fondo
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26205268#overview)


-Menu Superior - Botón y Texto
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26205526#overview)

--Aquí estamos construyendo la base del menú y el icono.

--También vamos a usar nuestro GestureDetector, junto a este vamos a usasr un MouseRegion, este Widget lo vamos a utilizar un gran número de veces cuando estemos creando webs, debido a que con este podemos crear eventos para cuando tenemos el curso haciendo hover, onexit, onenter, etc...

--Cuando usamos el MouseRegion, en cursor, podemos usar SystemMouseCursos en lugar de usar MouseCursor. MouseRegion, nos da más opciones.


-Animaciones del menú
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26205528#overview)

--Para trabajar con la animación y poder trabajar con su estado, necesitamos un statefull o tenemos que implementar algún gestor de estado para poder trabajar con este.

--Para realizar animaciones tenemos diferentes Widget que nos ayudan a poder realizar animaciones de forma más sencilla. Por ejemplo tenemos un animatedContainer, este es igual que un Container pero con la diferencia de que tiene un duration y un curve que nos ayuda a poder realizar las animaciones. También tenemos el Widget AnimatedIcon, en este tenemos que definir el progress.

--Cuando estamos creando la animación vamos a necesitar usar vsync. Para poder usar vsync en nuestras apliciones tenemos que realizar en la clase donde vayamos a usarlo usar el mixin with SingleTickerProviderStateMixin. Una vez que usamos esto, ya podemos usar vsync en nuestro AnimationController

--Cuando estamos trabajando con el controller de una animación podemos abrirlo y cerrarlo. Para abrir el controller usamos: `controller.forward()`;. Cuando el controller está abierto y queremos cerrarlo usamos:
`controller.reverse();`


-Opciones del menú
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26205788#overview)

--Aquí estamos renderizando de manera condicional nuestros CustomMenuItem para tenerlos dentro de un array dentro de un children. El poder crear un condicional dentro de un array, es algo que pocos lenguajes de programación ofrecen y es algo que Dart nos permite realizar.

`          child: Column(`
            `children: [`
              `_MenuTitle(isOpen: isOpen, controller: controller),`
              `if (isOpen) ...[`
                `CustomMenuItem(text: "Home", onPressed: () {}),`
                `CustomMenuItem(text: "About", onPressed: () {}),`
                `CustomMenuItem(text: "Pricing", onPressed: () {}),`
                `CustomMenuItem(text: "Contact", onPressed: () {}),`
                `CustomMenuItem(text: "Location", onPressed: () {}),`
                `SizedBox(`
                  `height: 9,`
                `),`
              `]`
            `],`
          `),`


-Detalles estéticos del menú
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26205924#overview)

--Aquí vamos a realizar la implementación de un paquete de animaciones creadas por Fernando Herrera. El paquete se llama animate_do, nos va a ayudar a poder realizar animaciones de forma mucho más sencillas.

--También vamos a ver cómo crear un delay a la hora de mostrar nuestro menú para configurar cual vamos a mostrar primero y cuál se va a mostrar después, así como la velocidad con la que se van a mostrar.

-Scroll hacia una página en específico.
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26206066#overview)

--Vamos a movernos a nuestra página cuando toquemos, para esto vamos a implentar Provider para gestionar nuestro estado.

--Aquí para realizar la implementación de Provider, vamos a crear un stateless Widget en nuestro main, con el nombre de AppState, en este vamos a retornar un MultiProvider, con providers usamos ChangeNotifierProvider, y como child vamos a usarMyApp que es el statefulWidget que usamos en el main de nuestra aplicación.

Después tenemos que usar en nuestro runApp, AppState en lugar de MyApp (Statefull de nuestro main), así y usando como hijo MyApp estaremos pasando el estado de nuestros Providers a toda nuestra aplicación de una forma sencilla y elegante.

--Después vamos a crear una instancia de nuestro PageController en la clase homepage en donde queremos implementarlo. De esta forma vamos a tener acceso a pageProvider.scrollController para usar esto en nuestro controller del PageView.

--Después vamos a crear en nuestro page_provider donde estamos manejando nuestro scrollcontroller vamos a crear los métodos para manejar el movimiento de nuestro scroll.

--Después vamos a crear otra instancia de nuestro pageProderi en custom_app_menu.

--Puede que tengamos un error que nos diga que nuestro scrollcontroller está anexado en varios sitios. Debemos tener cuidado con esto, también vamos a ver cómo solucionar esto.

--El error que estamos teniendo es que cuando estamos llamando a una ruta, Flutter web está llamando 2 veces a la ruta. Esto podemos comprobarlo si imprimimos nuestros params cuando estamos yendo a home. Esto es debido a que interpreta el / como una ruta y después cuando va a home como una segunda ruta, esto está provocando un error en nuestra aplicación. Para esto hasta el momento no hemos encontrado una forma elegante de solucionarlo por lo que vamos a realizar la siguiente comprobación en nuestras rutas para evitar este error. Este es el código que hemos creado para poder resolver el error que estamos teniendo:

`final homeHandler = Handler(handlerFunc: (context, params) {`
  `final page = params["page"]!.first;`
  `if(page != "/")`
  `return HomePage();`
`});`

--Esta comprobación no es la solución más elegante pero hasta el momento es algo que nos ayuda a solucionar el problema para poder evitar los errores.

-Cambiar la URL al hacer click en un enlace
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26215878#overview)

--Ahora queremos que cuando nosotros estemos escribiendo la URL en nuestra aplicación nos lleve a la página a la que estamos haciendo referencia.

--Ahora queremos que dado una List de pages en nuestro PageProvider, usemos el index de esa list para después usarlo en nuestro index para poder navegar a la pantalla que corresponda a este index.

--Podemos hacer uso de window.history.pushState para poder usar la navegación en nuestra aplicación usando este paquete, el problema es que este se encuentra dentro de html y esto sólo va a funcionar en ordenadores, no funciona ni en Desktop ni en móviles. Para solucionar esto vamos a usar un paquete que se llama **universal_html**. Esto nos a ayudar a poder realizar la implementación de html tanto para móviles, desktop como para web, esto nos ayuda a poder realizarlo de forma tranquila, así como tener acceso a todos los métodos que tenemos en html


-Utilizar el segmento para definir la pantalla inicial
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26215990#overview)

--Vamos a definir la pantalla inicial usando el segmento. Podemos definir esto de diferentes formas, vamos a trabajar con una de estas.

--Para poder definir nuestra ruta por defecto hemos creado dos métodos en page_provider, hemos creado el createScrollController, en donde le hamoe pasado como initialPage, nuestro método getPageIndex, este método es el encargado de retornar nuestra ruta inicial e ignorar en caso de que esta sea -1.

--Después en nuestro router_handlers, vamos a usar esto para poder usar nuestro pageProvider y poder acceder a la ruta.


-Añadir un listener de movimiento del PageController
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26216200#overview)

--Ahora queremos que el url cambie en función de la página en la que estemos. Para esto vamos a tener que añadir un listener a nuestro scrollController. Este listener lo tenemos que añadir en donde estamos creando nuestro scrollController. Aquí tenemos nuestro listener y dentro de este, tenemos nuestro addListener para añadir un listener a nuestro scrollController.

`  createScrollController(String routeName) {`
    `this.scrollController =`
        `PageController(initialPage: getPageIndex(routeName));`

    `this.scrollController.addListener(() {`
      `final pageIndex = this.scrollController.page ?? 0;`
    `});`
  `}`


--En nuestro listener hemos creado la variable y después hemos añadido ?? 0. Para que en caso de esta variable sea null, vamos a usar el 0 para evitar que nuestra aplicación tenga un crash.

--También hemos realizado una comprobación para evitar que nuestra html.window esté lanzando constantemente la instrucción para navegar a otra página. Aquí tenemos el código que hemos usado para evitar que esto se esté enviando constantemente y que está perjudicando nuestra aplicación.

  `if (index != _currentIndex) {`
        `html.window.history.pushState(null, "none", "/#${_pages[index]}");`
        `_currentIndex = index;`
      `}`



-Vamos a cambiar el títullo de la página web.
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26216510#overview)

--Para hacer esto vamos a usar `html.document.title;`
De esta forma estamos accediendo al título de  nuestra aplicación. Después tenemos que usar nuestra List con pages para que cuando nosotros vayamos a la página concreta nos muestre su nombre como el título de nuestra aplicación.

--Cuando estamos dentro de una función o algo donde ya tenemos nuestro index, leemos el título de la siguiente forma.

`html.document.title = _pages[index];`


### Desplegando una aplicación de Flutter Web
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26217380#overview)

--Aquí vamos a realizar el despliegue de nuestra aplicación, por lo que vamos a tener que realizar ciertos pasos para que nuestra aplicación quede optimizada para el despliegue. 

--Flutter Web despliega la aplicación de una determinada forma en los dispositivos móviles que en ordenadores. Cuando estamos en nuestra web desde un móvil, vamos a ver que nuestra web esta siendo cargada con css,html y js. Cuando Flutter determinada que estamos en un ordenador, Flutter determinado que podemos usar un CanvasKit, esto es todo vectorizado.

--Esto tiene sus pros y sus contras. Las animaciones se van a ver con gran calidad, pero tiene algunos contras como no podremos realizar algunas acciones que estamos acostumbrados a realizar como seleccionar objetos,etc...

--Cuando hacemos el build de production, Flutter realiza algo interesante, va a crear por nosotros ciertas configuraciones en manifest.json y en el service.worker. Estos son los fundamentos para una PWA. La estrategia que va a realizar Flutter es la de network first with caché fallback. Esta estrategia nos permite que a pesar de no tener conexión a internet, vamos a tener la información ya que esta estará en nuestro caché. Podemos realizar ciertas modificaciones para poder tener otro tipo de configuración aunque para esto necesitamos tener cierto conocimiento de js.


-Temas puntuales de la sección.
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26217398#overview)

En esta sección vamos a instalar nuestra aplicación en  un dispositivo físico como una PWA(Progressive Web App).

-Generar el build web
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26217436#overview)


--Para realizar el build de nuestra página web. Vamos a usar el siguiente comando:
`flutter build web`

--Después de haber usado este comando, va a generar una carpeta build con el resultado de nuestro build para la nuestra aplicación. Tenemos que navegar a nuestra carpeta build y entrar en web. Ahí vamos a tener el build de nuestra página web.

--Dentro de esto en nuestro build/web el archivo main.dart es donde va a estar casi todo el código de nuestro sitio web.


-Configuración básica de una PWA
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26217590#overview)

--Las PWA son el siguiente paso de una web o de un aplicación web,  esta son el siguiente paso ya que permiten trabajar sin conexión a intenet, recibir notificaciones locales, bases de datos internas. También estas se instalan, todo esto ayuda a mejorar nuestras webs normales y llevarlas al siguiente nivel.

--La estrategia usada en nuestra PWA es network first with caché fallback, esto significa que la aplicación primera va a intentar traer la web desde internet y si no puede realizarse esta operación va a intentar cargarla desde nuestro caché.

--Esto lo podemos modificar pero tenemos que tener conocimiento de PWA, así de cómo configurar nuestro service_worker.

--El service_worker funciona como un proxy.

--El manifest.json, este archivo va a ser el archivo que nos muestra el nombre de la aplicación, start url, la orientación y otra información de nuestra aplicación web.

--Nosotros no tenemos que modificar en nuestro build, cuando queramos cambiar nuestros assets u otras cosas tenemos que realizar las modificaciones en nuestra carpeta web (la que tenemos fuera de nuestro build).

--Para mejorar el SEO, podemos realizar ciertos cambios en nuestro index.html, aunque ahora Flutter web no es bueno para realizar posicionamiento SEO en aplicaciones con Flutter web.

--TIPS-- Aquí tenemos un enlace para tener más conocimiento sobre PWAs.
[link](https://developers.google.com/web/ilt/pwa)

--Aquí tenemos un curso de PWAs aunque también podemos encontrar numerosos recursos en internet
[link](https://fernando-herrera.com/#/curso/pwa)


-Desplegar la aplicación de Flutter Web
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26217878#overview)

--Aquí vamos a realizar el despliegue de nuestra aplicación en un sitio web. Vamos a ir a nuestro build y usar la carpeta web. Podemos alojarlo en cualquier sitio que soporte sitios web con html, css y js (casi todos)
--En netlify podemos usarlo de forma gratis para poder tener nuestro sitio web online para realizar pruebas sin tener que pagar.
[link](https://www.netlify.com/)

--La últimas versiones de Google Chrome reconocen las PWAs, por lo que cuando entremos en nuestra página, vamos a tener un icono que Google nos ofrece para descargarlo e instalar esta, así parecerá una aplicación descargada en lugar de una web.

-Flutter Web App - Android
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26217998#overview)

--Aquí vamos a explorar cómo se ve nuestra web desde nuestro dispositivo móvil. Cuando entramos a una pwa, podmeos instalarla, así después vamos a poder acceder a esta incluso sin tener internet gracias a la versión instalada de nuestra aplicación.

### Admin Dashboard - UI - Login
--Aquí vamos a crear la UI de la pantalla para nuestro registro y login.
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26235314#overview)

-Objetivo final de la sección
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26235320#overview)


-Inicio del proyecto Admin dashboard
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26235324#overview)

--Aquí también vamos a manejar layouts y views. Los layouts van a tener un scaffold y van a ser como la página maestra en donde se monten los views que creemos. Los views no van a tener un scaffold y van a servir para que nosotros creemos las partes que después vamos a usar en nuestros layouts

-Definir las rutas y AuthLayout
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26235562#overview)

-No Page Found - route
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26235788#overview)

--Para manejar esta página por ahora hemos creado un archivo en router para manejar esto, despés desde router hemos llamado a esta archivo para tener nuestra  página desde allí.

-Diseño del AuthLayout
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26235888#overview)

--Ahora vamos a centrarnos en crear el modo desktop y después vamos a realizar las refactorizaciones necesarias par que se vea bien en nuestro dispositivo móvil.

Hemos usado MediaQuery para calcular tanto la altura como el ancho, esto hemos tenido que hacerlo debido a que estamos dentro de un widget Expanded por lo que necesitamos darla la altura y anchura porque de otro forma tendríamos un error por no dar la altura a nuestro Widget Expanded.


-BackgroundTwitter
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26236114#overview)

--Hemos creado un BoxDecoration y lo hemos extraído en un método para poder pasar toda nuestro BoxDecoration de una forma más ordenada

-CustomTitle y espacio para la vista
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26237196#overview)

--Estamos usando custom cuando existe un Widget igual con el mismo nombre, en estos casos vamos a usar custom delante del nombre cuando estamos creando uno igual a otro existente pero con nuestra implementación


-Barra de enlaces inferior y enlaces
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26237252#overview)

-Ahora vamos a crear unos enlaces, así como prevenir un comportamiento por defecto que permite que la página se mueva cuando llega al final de la web.

--Para cambiar el comportamiento que tenemos debido a que nuestros Widgets están dentro de un ListView, tenemos que modificar physics. Aquí tenemos el código que he usado para modificar el comportamiento en nuestro ListView, dentro de physics.

`class AuthLayout extends StatelessWidget {`
  `final Widget child;`
  `const AuthLayout({Key? key, required this.child}) : super(key: key);`

  `@override`
  `Widget build(BuildContext context) {`
    `return Scaffold(`
      `body: ListView(`
        `physics: ClampingScrollPhysics(),`
        `children: [`
          `_DesktopBody(`
            `child: child,`
          `),`

          `///Mobile`
        `],`
      `),`
    `);`
  `}`
`}`

--El comportamiento de la página va a ser que en la parte inferior vamos a tener gran cantidad de enlaces, estos, se van a adaptar al ancho de nuestra página. Esto se puede realizar de diferentes formas, pero en Flutter contamos con un Widget que se encarga de tener esta funcionalidad implementada por defecto. Este es el Widget Wrap.

-Anchor Tag
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26237252#overview)

--Ahora queremos que nuestros enlaces funcionen con un link de forma natural

--Cuando estamos usando cursos, dentro de nuestro mouseRegion, podemos usar SystemMouseCursors.clik, asi cuando estemos encimar del widget que estemos usando vamos a tener el icono de la mano como si fuera un enlace.

--Tenemos que jugar también con el Wrap para poder tener un alignment


-Diseño para Teléfonos
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26237810#overview)

--Aquí vamos a realizar ciertas comprobaciones para que en función del tamaño de nuestro dispositivo se muestre de un tamaño o de otro.

-ScrollBar
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26238008#overview)

--Aquí vamos a mostrar un scrollBar para mostrar a usuario que puede realizar scroll en nuestra aplicación

--Tenemos un Widget llamado scrollBar, dentro de esta podemos realizar diversas moficaciones.

--Para poder realizar ciertas modificaciones en nuestro scrollBar, vamos a tener que ir a nuestro MateerialApp y aquí realizar modificaciones en nuestro theme, y dentro de esto realizar modificaciones en nuestro scrollBarThemeData para poder cambiar el color del scrollabar. El problema que tenemos con Flutter es que debido a la forma en que se aplica, nos obliga a tener que aplicar la misma decoración para todas nuestras scrollbar y esto es positivo y negativo, ya que no podemos crear una diferente en una página determinada de nuestra aplicación.

-Formulario de Login
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26238094#overview)

--Cuando necesitamos que un formalario tenga un ancho fijo pero que cuando haya menos tamaño se adapte a este, vamos a usar ConstrainedBox, para poder pasar nuesto constraints para fijar el tamaño que queremos.

-Botón personalizado de ingreso
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26238254#overview)


-Formulario de Registro
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26238450#overview)

-Centralizar estilos de los inputs
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26238662#overview)

### Formulario de Ingreso, Registro y navegación.
 
-Admin Dashboard
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26239008#overview)

-Formulario de ingreso
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26239052#overview)

--En nuestro TextFormField, en validator, si nosotros regresamos algo, este será lo que estemos mostrando como error, si retornamos null, significa que no hay errores.

--Tras haber creado los validators para nuestro formulario, necesitamos una forma de dispararlos, una de ellas es usando un key como disparador. Esto nos va a ayudar a resetear el formulario y realizar operaciones con él. Para esto tenemos que crear una key y después asociar este key con el Form correspondiente. Esto tendrá que ser un GlobalKey. Esto vamos a realizarlo en nuestro LoginFormProvider.dart.

Tras haber creado el kee, tenemos que asociar nuestro key para que pueda ser accedido desde nuestro login_view.dart

--Para esto vamos a crear nuestro gestor de estados con Provider

-Obtener Email y Contraseña
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26239206#overview)

--TIP-- Vamos a importar un pequeño paquete que llamado email_validator que nos va a ayudar a poder realizar la validación de nuestro email, para tener un mayor número de comprobaciones y poder implementarlo de forma más sencilla.

-Formulario de Registro
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26239238#overview)

--Podemos usar el autoValidateMode.always, para saber cúales son obligatorios o no.

-Autenticación Global
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26239386#overview)

--Vamos a crear un provider que esté presente de forma global.

-Correción de un Expanded
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26239826#overview)

-Remover inyección de dependencias
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26239974#overview)

--Aquí hemos eliminado la instacia que estábamos creando de nuestro AuthProvider en login_form_provider.dart, de esta forma, dicha clase ya no depende de realizar esa inyección. También vamos a eliminarla de login_view.dart

--Esa inyección no está mal hecho y en muchos lugares la vamos a encontrar así pero es mejor que nuestro archivo no tenga que depender de esto en todo momento.

--Después desde nuestro archivo login_view.dart, eliminanos de LoginFormProvider en el create de nuestro ChangeNotifierProvider pero mantenemos la variable con la instancia de nuestro authProvider que hemos creado. Después tenemos que usar en nuestro CustomOutlinedButton en el onPressed, en caso de ser válido, tenemos que hacer authProvider.login(loginFormProvider.email y loginFormProvider.password);

--Realizándolo de esta forma nos vamos a ahorrar la inyección de dependencias y nuestra funcionalidad va a seguir siendo igual. Pero hemos conseguido eliminar dependencias entre archivos.

-LocalStorage
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26239980#overview)

--Aqui vamos a guardar datos en shared_preferences.
--Esta información va a ser guardada en el dispositivo de forma local.

--Hemos creado un archivo local_storage.dart para crear nuestra instancia de shared_preferences, después tenemos que llamarla en el main de nuestra aplicaicón en el runApp. Tenemos que usar async/await en nuestra función main para poder trabajar con SharedPreferences. Tenemos que llamar LocalStorage.configurePrefs antes de nuestro runApp.

--Tras realizar esta configuración voy a tener acceso desde cualquier parte de nuestra aplicación para poder acceder a estas preferencias.

--Después vamos a guardar nuestro token en el auth_provider

--Para guardar información en nuestro dispositivo, tenemos que realizar `LocalStorage.prefs.setString("token", this._token);`
--Esta es la forma de guardar nuestro token como un string en nuestro Local Storage

-NavigationService
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26252260#overview)

--Aquí vamos a crear cómo navegar a diferentes lugares usando nuestro un NavigationService. Vamos a necesitar tener un navigatorKey.

-Dashboard Layout
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26252414#overview)

--Aquí hemos creado una enumeración para después usarla, en función del estado que tenemos d emi AuthStatus, esto nos va a dirigit al DashBoard o a nuestra Formulario de registro.

-Splash Layout
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26253748#overview)

--VAmos a crear un layout para mostrar mientras que determinamos si el usuario está autenticado o no.

--Hemos creado nuestro enum de tal forma en nuestro main, que tan sólo con retornar el estado en el que se encuentra nuestra aplicación, nos va a llevar a la página que deseamos.

-Dashboard Routes
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26253858#overview)

--Ahora queremos que se cambie el URL cuando estemos autenticados


-Condicionalmente mostrar el DashboardView o el LoginView.
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26254070#overview)

--En adminHandlers hemos creando un if para comprobar que en caso de no estar autentiados tenemos que mostrar el LoginView.

Hemos creado condiciones para que en función de si estamos autenticados nos lleve a una página u a otra.

### Continuación del proyecto - Admin Dashboard
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26365976#overview)


-Sidebar
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26366148#overview)

--Aquí tenemos que decidir si vamos a realizar primero el diseño para pantallas grandes o para pantallas pequeños. Después de esto tendremos que realizar las adaptaciones para el resto de dispositivos.

-Items de menú y separadores.
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26366442#overview)

--Queremos que cuando el usuario pase el ratón sobre las opciones cambien de color y realice otros cambios.

--Aquí también estamos trabajando creando con un operador ternario anidado dentro de otro operador ternario.

--Vamos a usar InkWell para manejar eventos onTap, así como para poder darle una mayor decoración, debemos tener en cuentra que aquí podemos aplicar la configuración que nosotros deseémos cuando hacemos onTap en los Widgets del menu_item.dart.

--Cuando estamos estamos trabajando con un StatefullWidget  y estamos creando algo dentro del State, por ejemplo estamos creando cómo se verá nuestro widgets. En este punto cuando queremos hacer referencia a las propiedades de nuestro contructor que tenemos en nuestros StatefullWidget y NO dentro de nuestro State, para poder acceder a estas tenemos que usar widget.text o el nombre de la propiedad que hemos creado, pero importante, debemos usar widget. para acceder a las propiedades creadas fuera del State.

--Tras haber creado los item de nuestro menú, tan sólo tenemos que replicar cambiando los parámetros que le pasamos para poder tener gran cantidad de opciones para nuestro menú. Este menu item va a servir de plantilla para después poder usarlo donde queramos. 

-Navbar
--Vamos a crear al navbar de nuestro Dashboard. Este va a formar parte del Layout ya que va a estar persistente aunque nosotros naveguemos a otras pantallas.

[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26366998#overview)

-Notificaciones y Avatar
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26367750#overview)

-Navbar y Sidebar Responsive
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26367890#overview)

--Vamos a realizar ajustes para que nuestro navbar y sidebar sean responsive,  esto nos va a ayudar a manejar en dispositivos más pequeños, así como el comportamiento en pantallas pequeñas.

--Vamos a usar MediaQuery, aunque también podemos usar LayotBuilder y otras opciones que nos van a ayudar a trabajar con las dimensiones de nuestras pantallas.


-Navbar y Sidebar Responsive
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26367890#overview)

--En este caso estamos jugando con if y con el tamaño gracias a MediaQuery para poder decidir los elementos que se van a renderizar en función del tamaño de la pantalla.

-Controlador del sidebar
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26368334#overview)

--Aquí vamos a crear lo necesario para animar el sidebar, esta clase es importante ya que asienta las bases o pautas para otras animaciones que tengamos que realizar en el futuro.

--Después de crear el SideMenuProvider, tenemos que inicializar nuestro sideMenuProvider en el lugar donde queramos usarlo.


-Animar Menú Lateral
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26368472#overview)

--Donde vamos a usar la animacion que hemos creado tenemos que transformar el statelessWidget en un statefullWidget.

En ese archivo en el initState, tenemos que inicializar el menuController de la siguiente forma:

SidemMenuProvider.menuController = AnimationController(vsync: this, duration: Duration(milliseconds: 300))

--Debemos tener en cuenta que para poder usar vsync, nuestro statefulWidget debe usar el mixin, SingleTickerProviderStateMixin, para poder usar el vsync en nuestro archivo.

--Después en nuestro AnimatedBuilder tenogo que usar en los children, 
`Transform.translate(`
`offset: OffSet(SideMenuProvider.movement.value,0)`
`child:Sidebar()`
`)`

-Cerrar el menú lateral
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26368590#overview)

--Aquí estamos usando condiciones para poder mostrar lo que queremos cuando el menú esté abierto o cuando el menú esté cerrado.

-Dashboard view y blank view
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26368702#overview)

--Vamos a crear un blank page, esto nos va a servir para poder crear una nueva pantalla. Cuando queramos crear una nueva pantalla, vamos a copiar y pegar el código, y ya vamos a tener creada nuestra nueva pantalla.

-Icons View y Ruta
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26368922#overview)

--Aquí estamos usando Blank View para poder crear nuestro IconView, usando esto de plantilla nos ayuda a poder crear de forma rápida nuevas vistas para nuestras web/aplicación

-Navegación utilizando el sidebar
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26369082#overview)

--Aquí vamos a crear la navegación cuando tocamos en el sidebar, así como cerrando el menú lateral cuando estamos yendo a alguna ruta.

-Activando opciones del menú
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26370942#overview)

--Aquí estamos viendo cómo solucionar el problema para que cuando recarguemos la página, se mantenga la opción seleccionada.

--Ahora vamos a tener que crear en nuestro main, un nuevo ChangeNotifierProvider para poder manejar de forma global varios estados para nuestra aplicación.

-Tarea Blank View, ruta y menú
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26371460#overview)

-Detalles finales del panel
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26371466#overview)

--Aquí vamos a eliminar una barra que tenemos en nuestra aplicación, esto está pasando debido a que estábamos usando un Padding y este provocaba que se nos mostrase un padding en nuestra aplicación.

### Conectando el backend para el panel administrativo
--Configurando el proyecto para usar MongoDb en como base de datos en nuestro proyecto.

--También vamos a añadir el archivo para tener todas las rutas que vamos a consumir en nuestro backend a Postman, así tenemos acceso a todos los endpoints de nuestra aplicación

--Después vamos a configurar en el backen para trabajar con nuestras variables


-Conectar Backend con MongoAtlas
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26533970#overview)

--Aquí vamos a crear el usuario para manejar nuestra BBDD

--Después vamos a navegar en la terminar a la carpeta de nuestro backend, abrimos un CMD y vamos a lanzar el comando node app, para lanzar nuestro backend, debemos ver los mensajes. Servidor corriendo en puerto 8080. Base de datos lista.

--También cuando navegamos a la dirección localhost/8080, vamos a ver nuestra aplicación corriendo ya que se nos va a mostrar un mensaje en la pantalla

-Probar inserciones y queries
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26535078#overview)

--Aquí vamos a probar nuestro backend desde Postman para probar nuestro endpoints.

--Vamos a crear variables para configurar nuestro backend en nuestra aplicación.


### Autenticación y protección de rutas
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26534088#overview)

--Aquí vamos a usar el paquete DIO para realizar las peticiones.

DIO nos incluye la forma de los inteceptores, vamos a poder incrustar el json_wen_token en las peticiones, para que todas las peticiones lleven este en las mismas, y asi no tener que estar incluyendolo de forma constante en las peticiones. Gracias a esta configuración que vamos a usar, nos vamos a ahorrar tiempo en la realización de las peticiones.

Vamos a crear una clase que nos va a ayudar a realizar las peticiones, esta vamos a poder reutilizarla en futuros proyectos para ahorrar tiempo de trabajo.

--En esta sección vamos a conectar backend y la aplicación, y validar el estado del usuario con su respectivo token.

-DIO, centralizar las llamadas a nuestro backend.

--Vamos a tener que añadir en nuestro main, CageApi.configureDio(); par inicializar la configuración de dio en nuestra aplicación.

--path vamos a usar en nuestra petición para poder enviar el path que necesitamos pasar para nuestra petición.

--Hemos creado un archivo CafeApi.dart para poder centralizar nuestras peticiones para que podamos realizar estas desde nuestra clase. Incluso este archivo podemos reusarlo y reciclarlo para aplicaciones que realicemos en el futuro.


-Crear usuario - Http post
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26535570#overview)


-Autenticando usuario en el registro
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26535846#overview)

-Mostrar snackbars- NotificationsService
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26536036#overview)


**--TIP-- **La diferencia entre los servicios y los providers, es que los providers pueden redibujar widgets, los servicios pueden redibujar Widgets pero estos no son de un changeNotiferProvider, ya que podemos redibujar sin changeNotifierProvider o notifyListeners.

--Cuando queremos mostrar un snackbar tenemos que tener alguna referencia con la navegación. En este caso hemos estado usando un Navigationservice.navigatorKey. Vamos a usar este para mostar nuestro snackbar en nuestra aplicación. Pero en este caso vamos a usar en nuestro main, scaffoldMessengerKey. Vamos a crearlo para mostrar nuestro snackbar en la aplicación

--Debemos tener en cuenta, la forma en la que queremos mostrar el showDialog, si queremos que cuando se muestro abarque o la barra superior y lateral queden detrás de este tenemos que usar el context del widget superior para que esto ocurra.


-Modal para editar y agregar categorías.
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26548100#overview)

--Este le vamos a usar para actualizar o crear una categoría. 

--Para que Flutter sepa que sea un modal, tenemos que nuestro state en nuestro StatefulWidget extends de State<CategoryModal>

--Después en donde queremos mostrarlo, vamos a usar un  showModalBottomSheet. Este modal lo vamos a usar para crear datos en nuestra aplicación


-Contenido del modal de categoría
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26548324#overview)

-Crear categorias
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26552396#overview)

--Aquí vamos a crear una petición post que nos ayude a crear una categoría con los datos que le enviemos. 

--En nuestro category_modal ya no necesitamos tener que escuchar los cambios en el provider, ya que no queremos escuchar cuando haya cambios.

-Actualizar categoría
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26552502#overview)

-Resolver tarea de actualiazción de categorías
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26552544#overview)

--Aquí vamos a crear un método put en nuestro CageApi para manejar las peticiones que realizamos.

-Eliminar categoría
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26552628#overview)

-Snackbars de creación y actualizacion
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26552658#overview)

--Aquí vamos a estar mostrando un snackbar cuando estemos creando y actualizando en nuestra aplicación.

### Optimizaciones
--Aquí tenemos un problema, el cual está redibujando constantemente nuestro dashboard, esto podemos apreciarlo en nuestas herramientas de desarrollo. Aquí  podemos ver lo que está pasando y a observarlo vamos a ver que se está redibujando de forma constante nuestra aplicación y esto supone una pérdida de rendimiento en nuestra aplicación.

-Optimizaciones en el manejo de rutas
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26653482#overview)

-Crear múltiples usuario en nuestra base de datos
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26661270#overview)


### Manteniemiento de usuarios


-Ruta y vista de usuarios
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26661426#overview)

--Aquí vamos a crear una ruta para nuestros usuarios. Así como vamos a crear users_view.dart para manejar la vista de nuestros usuarios.

-UsersView temporal
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26661604#overview)

--vamos a crear users_datasource.dart para mostrar una tabla con nuestros usuarios.

-UsersProvider
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26661856#overview)

--Vamos a cargar nuestros registros y hacer filtros con nuestras columnas.

--Vamos a crear un nuevo provider, llamado UsersProvider.

--Aquí vamos a tener nuestros usuarios, y vamos a realizar varias operaciones para trabajar con nuestros usuarios.

-Llenar la tabla con los usuarios
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26662360#overview)

--Aquí estamos llenando nuestra tabla con los usuario que tenemos en nuestra base de datos.

-Ordenar lista de usuarios
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26662528#overview)

--Aquí vamos a crear un onSort en nuestro PaginatedDataTable para poder ordenar los resultados que tenemos  en nuestra base de datos para que podamos ordenarlos.
--Para esto voy a craer en users_provider.dart funciones que van a ser genéricas para ordenar nuestros datos en las columnas.


-Indicadores visuales de la columna ordenada
--Vamos a crear una nueva propiedad para UsersProvider que nos va a ayudar con el sort de nuestra columnas, llamada sortColumnIndex.


-UserView y ruta para un usuario independiente
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26663476#overview)

--Para esto vamos a copiar nuestro blankView y vamos a cambiarle el nombre por users_view.dart y vamos a usarlo como base para crear nuestro users_view. Vamos a crear las propiedades necesarios para poder trabajar con usuarios, como uid;

--También vamos a crear la nueva ruta en nuestro router, para userRoute, así como vamos a hacer el router.define. También tenemos que crear nuestros handlers para user.

-Validar UID contra el backend
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26663494#overview)

-Diseño de la pantalla de User View
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26663722#overview)

--Aquí vamos a crear el UserViewBody esto lo hemos creado al extraer un widget de nuestro UserView para crear esto sin alargar tanto el código que tenemos en nuestro statafulWidget.

--Aquí vamos a trabajar con Table, así como con TableRow y con columnWidgets. ColumnWidth, lo hemos usado para poder determinar el ancho que queremos asignar a una de las columnas que vamos a tener en nuestro Table.


-Espacio para el avatar del usuario
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26664538#overview)


-Espacio para el formulario de actualización
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26664544#overview)


-Formuario de actualizacion de usuario
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26664704#overview)

--Vamos a crear user_form_provider.dart para tener el formulario de actualización de nuestro usuario.

--Aquí vamos a crear nuestro propio formKey para este formulario en específico.

--Tambien vamos a crear nuestro provider en nuestro main en el MultiProvider, así que tenemos este de manera global en toda nuestra aplicación.

-Validaciones y valores actualizados del usuario
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26665548#overview)

-Notificar Listeners cuando se cambia el usuario
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26665566#overview)

--Tenemos que notificar cuando se cambia de usuario, para esto tenemos que crear un método que se encargue de realizar notifyListeners.

--Para esto vamos a crear dentro de usuario un método copyWith para actualizar nuestro usuario con diferentes valores cuando sea necesario.

-Actualizar usuario en el backend.
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26665676#overview)

-Actualizar el listado de usuarios
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26667222#overview)

--Vamos a crear en users_provider.dart un nuevo método refreshUser para refrescar nuestro usuario y notificar a las partes involucradas

-Manejo de errores 
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26667436#overview)

--Vamos a ir a user_view.dart y vamos a tener que realizar alguna comprobación de errores en getUserById para que en caso de tener errores nuestra aplicación no se rompa.

### Carga de archivos y versión de producción

--Vamos a realizar el despliegue de nuestro front y backend en cloudinary
[link](https://cloudinary.com/)

-Seleccionar una imagen
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26706902#overview)

--Aquí tenemos el paquete para trabajar con selección de archivos
[link](https://pub.dev/packages/file_picker)

--Aquí vamos restringuir el tipo de archivos que vamos a permitir que se puedan subir.

-Subir imagen al backend
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26707102#overview)


-Mensaje de carga de imagen
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26707462#overview)

--Aquí vamos a crear un indicador de carga para cuando estamos subiendo nuestra imagen


-Mostrar imagen actualizada
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26707464#overview)

-Mostrar imagen del usuario en la lista de usuarios
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26707512#overview)

-Reduciendo la cantidad de importaciones
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26707586#overview)


-General el build de producción
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26707654#overview)


--IMPORTANTE-- Documentación para el build de las aplicaciones web
[link](https://flutter.dev/docs/deployment/web)


-Desplegar aplicación Flutter en la web
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26707766#overview)

--Aquí vamos a realizar el despligue usando Heroku, debido a que el plan gratuíto que ofrende es bastante bueno

-Variables de entorno y logs de Heroku.
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26707888#overview)


-Actualizar versión de producción
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26708086#overview)




