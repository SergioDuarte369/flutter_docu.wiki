# State Management | State Management
Antes de entrar a mostrar las diferentes opciones que tenemos para manejar el estado de nuestras aplicaciones, debemos tener en cuenta y saber qué es el estado/state en nuestras aplicaciones.

Para entender esto mejor vamos a presentar una serie de recursos para entender mejor qué es la gestión de estados, así como qué es el estado de nuestra aplicación

**¿Qué es el estado/state?**
La mejor definición para esto sería que el state es el comportamiento de una aplicación en un momento dado. Aunque debemos tener en cuenta que si preguntamos a diferentes programadores, cada uno de estos es probable que nos de una definición diferente del state.


--Para entender mejor que es un State Manager, debemos entender qué es Flutter. Flutter es una caja de herramientas portatil para la UI. 

-->Entendemos que el state management es cómo podemos meter/pasar/inyectar información al Widget Tree de Flutter. Esto se lleva a cabo realizando una comparación entre el Widget tree viejo y el nuevo. Viendo los datos que son diferentes sabemos que en caso de tener datos que difieren vamos a tener que realiar un rebuild para que los datos sean actualizados.




--Aquí tenemos un artículo que nos explica que es el state
[link](https://medium.com/super-declarative/understanding-state-management-and-why-you-never-will-dd84b624d0e)


--> Aquí tenemos un vído para mostrar una guía que nos ayuda a entender qué es el State Management.


**Flutter State management basic**
[link](https://codewithandrea.com/videos/flutter-state-management-basics/)
--En este articulo tenemos las basees del state management, así como las formas en que podemos manejarlos usando Widgets que tenemos incorporados con Flutter para manejarlo.




# Provider
### El Widget Provider
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=603d27d5d7b0e7025d170139&lesson=603d2981d7b0e7025d17013b)

-Provider es usado para gestionar el estado de nuestras aplicaciones móviles. 

-Provider usa InheritedWidget por debajo para el manejo del estado

-Para trabajar con Provider tenemos que envolver el Widget de mayor rango con Provider, si el de mayor rango es un Scaffold, tenemos que envolver ese Scaffold con Provider, y pasamos como child el Scaffold.

-Tenemos que crear un archivo para manejar nuestro estado, en este caso le hemos llamado login_controller, este archivo va a ser una clase. Después en donde estamos usando el Provider para envolver el Scaffold, tenemos que asignar el tipo de dato, LoginController a nuestro Provider <>.

-En el archivo en donde estamos usando nuestro Provider quedaría de la siguiente forma, ya que tenemos que crear una instancia de LoginController en create y y pasar como child el Widget al que estemos envolviendo:
`class LoginPage extends StatelessWidget {`
  `@override`
  `Widget build(BuildContext context) {`
    `return Provider<LoginController>(`
        `create: (_) => LoginController(), child: Scaffold());`
  `}`
`}`

-Provider funciona similar a InheritedWidget, ya que lo que hacemos return, dentro de create, podemos usarlo desde cualquier Widgets que se encuentre dentro del contexto de este, al igual que hacíamos con Provider.

-Para acceder a este desde otra parte donde queremos hacer uso:
`Provider.of<LoginController>(context, listen: false)`.
-Normamelte vamos a guardar esto en una variable:
`final controller = Provider.of<LoginController>(context, listen: false)`

-Entre <> Definimos en tipo de dato que quremos retornar

-En caso de tener un error por no tener el contexto todavía renderizado cuando estemos haciendo uso de nuestro Provider, podemos envolver el widget en un Builder widget, ya que este nos proveé un contexto que sí está dentro del contexto bajo el que se está construyendo el Provider y nos ayuda a evitar dicho error.

--En return Provider, la propiedad create, nunca puede ser null, esto nos provocará errores en nuestra aplicación.

--En este caso estamos haciendo comprobaciones con un validator en un TextFormFieldm para hacer estas validaciones vamos a necesitar un GlobalKey, quedaría así:
final _ formKey = GlobalKey<FormState>();

-Después de haber creado este GlobalKey, tenemos que pasárselos a nuestro Form en la propiedad key.

-Creamos una función para nuestro submit, al estar trabajando con statelesswidget, tenemos que crear la función submit con el parámetro BuildContext context para poder trabajar con un contexto, en caso de estar en un StateFulWidget, no sería necesario ya que tenemos un contexto en el Widget.

-Esta sería nuestra función subimt, después de haber agregado el GlobalKe y para realizar la validación:
`  void _submit(BuildContext context) {`
    `final bool isOk = _formKey.currentState!.validate();`
    `if (isOk) {`
      `final controller = Provider.of<LoginController>(context, listen: false);`
      `controller.submit();`
    `}`
  `}`

-Después sólo tenemos que pasar en onPressed la función _submit(context). Para que realice la validación.

-Tras esto hemos creado dos funciones en login_controller para trabajar con los cambios tanto en el email como en la contraseña.

--**IMPORTANTE**-- Cuando vayamos a pasar estas funciones a nuestro TextFormField, vamos a tener el mismo problema que tuvimos anteriormente cuando usamos la función en el FlatButton, No va a encontrar un context de un Widget por debajo de Provider y eso va a provocar un error. _**SOLUCION**_ -> Podemos envolver cada uno de nuestros TextFormField en un Widget Builder para crear el contexto necesario o podemos eliminar el Builder anterior y envolver algún Widget de mayor jerarquía en un Builder, al hacer esto tendremos contexto tanto para ambos TextFormField como para el FlatButton con la función de submit.

_-La solución usada en este caso ha sido envolver en Scaffold en un Builder, así tenemos un contexto para todos los Widgets debajo de este, así podemos usar con traquilidad Provider.Usando esto ya tenemos el contexto de un Widget que se encuentra dentro del Provider, por lo cual podemos usar el contexto del Builder para acceder al LoginController que retornarmos en create_

-Read es un método proveído por el paquete Provider. Este nos va a facilitar el acceso y el trabajo con Provider. Es una extensión ReadContext en BuildContext. Nosotros podemos usar read, esto nos ayuda a ahorrar código, ya que nos ayuda return un Provider del tipo T(this,listen:false)
`  T read<T>() {`
    `return Provider.of<T>(this, listen: false);`
  `}`

-Esto es lo mismo que usar Provider.of<>(context, listen:false), pero de manera abreviada. Debemos tener en cuenta que no podemos usar .read dentro de un build, ahí tenemos que usar .watch.

--Al ser una extensión de la clase BuildContext, si no importamos el paquete Provider, no podemos hacer uso de read, ya que la clase BuildContext no tiene por defecto este método.

--Cuando tenemos que reconstruir el widget o trabajamos con Widget que se reconstruyen cuando cambia el valor, tenemos que usar watch, en lugar de read. En el caso que estamos trabajando en los TextFormField, en los lugares donde tenemos que reconstruir como en TextFormField, tenemos que usar watch, de lo contrario vamos a tener un error al ejecutar la aplicación. 

-Podemos realizar una prueba, imprimiento el haschode cuando hacemos submit, para saber el hashCode. Este código es única para cada una de nuestras variables o instancias. Sin embargo cuando trabajamos con Provider, y llamamos a context.read o .watch. **ESTO NOS VA A DEVOLVER SIEMPRE LA MISMA INSTANCIA QUE NOSOTROS HEMOS RETORNADO EN CREATE**.

--Para acceder a nuestro datos desde otra clase, creamso un StatelessWidget, tras esto tenemos que crear una variable que contenga a nuestro Provider.
`final LoginController controller = context.watch<LoginController>();`

-De esa forma ya podemos acceder a los datos que tenemos en nuestro controller.

--Hemos creado un Widget llamado DateView, el cual es un simple container con un Column para mostrar lo que hay dentro de este. Para poder mostrar el valor actualizado y notificar a las vistas automaticamente, tenemos que usar ChangeNotifier

--ChangeNotifer tenemos que usanrlo como extends de la clase controller en donde queremos usarlo. Este va a notificar a gracias al método NotifyListener, a todos los widgets que usan context.watch para que se vuelvan a renderizar. Cuando extendemos de ChangeNotifier, tenemos que cambiar nuestros Provider por ChangeNotifierProvider. Si no hacemos esto, vamos a tener un error en nuestra aplicación.

-Tenemos que usar notifyListeners en los método que queremos que trabajen con Changenotifier para que se actualicen de forma automática.

--Para evitar que se rendericen mis pantallas de forma innecesaria, tengo que evitar los .watch cuando estoy trabajando con NotiferProvider. Para esto tendremos que volver a usar:
`Provider.of<LoginController>(context, listen:false);`

--El parámetro listen, nos permite decidir si queremos que se reconstruya cada vez que cambia nuestras pantallas, en case de ser listen: true, va a reconstruir con cualquier cambio en nuestra pantalla, si lo dejamos en false, no se va a reconstruir con cada cambio en la pantalla. Esto nos va a ayudar a optimizar nuestra aplicación, evitando renderizaciones innecesarias.

**-IMPORTANTE**
--Cuando usamos context.watch<LoginController>(); --> Estamos escuchando todos los cambios que se produzcan en nuestro controller. Para escuchar sólo ciertos cambios tenemos que usar context.select<LoginController, String>((c) => c.email);
-- todo esto es mejor asignarlo a una variable:
final String email = context.select<LoginController, String>((c) => c.email);
--> .select<>,en primer lugar tenemos que pasar el tipo de Controller queremos usar, el segundo el tipo de dato que queremos escuchar. Después c representa a nuestro LoginController. Después para mostrarlo en nuestra vista, al haberlo almacenado en una variable email, tan sólo tenemos que pasar email. 
--Es importante cuando creamos las variables para usar context.select, tenemos que usar `final String(aquí tendríamos el tipo de dato) password context.select<LoginController,String>((c) => c.password);`
-NO podemos usar LoginController como tipo de dato de la variablo, porque tendremos un fallo, al no ser este el tipo de dato en este caso.

_**--EN RESUMEN:**_
-Para escuchar todos los cambios en nuestro LoginController, usamos Provider.of<LoginController>(context); o context.watch<LoginController>();
-Para escuchar unicamente los cambios en ciertas propiedades de nuestro controller usamos:
context.select<LoginController, String>((c) => c.email);
LoginController: tipo del controller. -String: Ttipo del dato que queremos escuchar. c representa el controller. c.email, es el dato que queremos dentro del controller.
-Para solamente recuperar el LoginController y no escuchar sus cambios para no renderizar de forma innecesaria una vista:
Provider.of<LoginController>(context, listen:false);
-listen:flase nos ayuda a no volver a renderizar la vista cuando hay cambios en esta.


**--Consumer**
-Para evitar que se renderice nuestra pantalla cada vez que cambia, en lugar de usar context.watch, tengo que usar el Widget Consumer. Para acceder a los datos que anteriormente accedía con context.watch. Ahora hago:
`Consumer<LoginController>(builder: )(_, controller, child){`
`return Container(child: Text(controller.email))`
`}`

--Esto es similar a crear un Widget separado y pasarle context.watch. Usando Consumer evitamos que las partes que no necesitan hacer rebuild lo hagan, así mejoramos el rendimiento de nuestra aplicación

--El parámetro child, nos permite crear un widget que después podemos pasarlo usando su nombre. Esto nos facilita la creación de Widget para poder pasarlo de forma fácil en nuestro Consumer. 

-Usando Consumer estamos escuchando todos los cambios que se están produciendo en nuestro controller

**--Selector**
-Usando Selector, podemos seleccionar de forma más fácil, lo que quremos escuchar de nuestro controller, así no tenemos que escuchar todos los cambios que se producen en él.

-Para usar Selector, lo hacemos de la siguiente forma:
`       Selector<LoginController, String>(`
       `builder: (_, email, __) {`
       `return Text("Selector email:: $email");`
       `}, selector: (_, controller) {`
                        `return controller.email;`
      `})`

--El parámetro selector tenemos que usarlo para seleccionar lo que queremos mostrar en concreto de nuestro LoginController.
--El parámetro builder tenemos que usarlos para selecionar el dato que queremos mostrar que hemos selecciondo con selector y podemos retornarlo usando Widget,etc

##Estados Globales con Provider
-Importante no USAR BuildContext en archivos que manejar la lógica de la aplicación como los Controller. Esto no es una buena práctica pero también va a provocar que sea muy difícil realizar pruebas unitarias y test a nuestra aplicación.

--Para tener estados globales con Provider, tengo que envolver en nuestro main.dart MaterialApp con Provider. 

-El código sería de la siguiente forma:

`void main() {`
  `runApp(MyApp());`
`}`

`class MyApp extends StatelessWidget {`
  `// This widget is the root of your application.`
  `@override`
  `Widget build(BuildContext context) {`
    `return Provider<GlobalState>(`
      `create: (_) => GlobalState(),`
      `child: MaterialApp(`
        `title: 'Flutter Demo',`
        `theme: ThemeData(`
          `primarySwatch: Colors.blue,`
        `),`
        `home: LoginPage(),`
      `),`
    `);`
  `}`
`}`

`class GlobalState {`
  `late User user;`
`}`

--En el return del Provider, estoy estoy pasando el tipo del Provider<GlobalState>.
-En create, retornor una instancia de mi GlobalState.
-En este caso hemos creado la clase GlobalState que tiene una instancia de User dentro de ella.

--Después cuando queremos acceder al GlobalState, hacemos:
Provider.of<GlobalState>(context).user;
-Así hemos accedido a la clases Global,
usando este contexto no tenemos errores porque LoginPage, está dentro del Provider de mi GlobalState.

--Después en la clase home_page.dart vamos a usar .watch, aunque no hemos extendido en este caso the ChangeNotifier, aún al no haberlo usado podemos acceder, al trabajar con estados globales a .watch.

-También podemos acceder a los datos usando context.read<GlobalState>().user;
--De esta forma nos ahorramos usar `Provider.of<GlobalState>(context,listen:false).user;`


##Estados Globales 
[link - 2](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=603d27d5d7b0e7025d170139&lesson=603d5924e8f136025ed904ea)

-Ahora vamos a crear un Estado Global, de un controller que extiende con un ChangeNotifier. Después para pasarlo como Estado Global, tenemos que envolver el Provider el widget de mayor rango, en esta caso vamos a pasar como child el ChangeNotifierProvider, para poder trabajar con ChangeNotifier.

###MultiProvider
-Cuando trabajamos con varios estados globales, tenemos que usar el widget MultiProvider. En lugar de retornar Provider, tenemos que retornar MultiProvider(providers: [], child);

-Después tenemos que pasar neustro Provider dentro de MultiProvider. Así quedaría el MultiProvider una vez que tenemos varios estados globales dentro:

`class MyApp extends StatelessWidget {`
  `// This widget is the root of your application.`
  `@override`
  `Widget build(BuildContext context) {`
    `// return Provider<GlobalState>(`
    `//   create: (_) => GlobalState(),`
    `//   child: ChangeNotifierProvider<CounterController>(`
    `//     create: (_) => CounterController(),`
    `return MultiProvider(`
      `providers: [`
        `Provider<GlobalState>(`
          `create: (_) => GlobalState(),`
        `),`
        `ChangeNotifierProvider<CounterController>(`
            `create: (_) => CounterController()),`
      `],`
      `child: MaterialApp(`
        `title: 'Flutter Demo',`
        `theme: ThemeData(`
          `primarySwatch: Colors.blue,`
        `),`
        `home: LoginPage(),`
      `),`
    `);`
  `}`
`}`

### ciclo de vida de un ChangeNotifierProvider
-Cuando implementamos una clase que extiendes de ChangeNotifier, podemos usar dispose, para liberar los recursos que ya no necesitamos y para evitar errores en nuestra aplicación. 

**--IMPORTANTE**
-Para poder acceder al método dispose, tenemos que estar en una clase que se encuentre dentro del método create en una clase que retornar ChangeNotifierProvider. En caso de no cumplirse no podemos, acceder al método dispose.

-No podemos acceder a initState.

### Aquí vamos a tener varios proyectos hechos usando la Provider como gestor de estados.
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604fce44e8f136025ed90a73)
[Github Código aplicación](https://github.com/darwin-morocho/curso-flutter-desde-cero-2021/tree/master/11_flutter_intermediate)

--Apuntes creando la aplicación de comida con Provider

-Creando Launch Screen con Android [Launch Screen](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604946e6e8f136025ed90868)

--Cuando trabajamos con PageView, tenemos que tenerlo dentro de un Widget que tenga sus medidas definidas, en caso contrario vamos a tener un error. Debemos usar PageView dentro de un Expanded, también podemos usarlo dentro de un Container pero tenemos que definir sus parámetros de tamaño (ancho y alto) para que al estar definido la zona que va a ocupar no tengamos un error en la ejecución de la aplicación.

[pageView](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=60494747e8f136025ed90870)

--Estamos mostrando imágenes usando la librería de flutter_svg
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=60494747e8f136025ed90870)

**-- IMPORTANTE** : No es RECOMENDABLE tener un BuildContext en el archivo que maneja la lógica de nuestro estado. Esto complica mucho a la hora de realizar test en nuestra aplicaciones.

--Construyendo nuestra página de home 
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604e19f0e8f136025ed909c2)

--Creando un botón que simula ser un campo de texto
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604e19f0e8f136025ed909c2)

-Creando Horizontal Dishes
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604e1a23e8f136025ed909c8)

-Creando Favorites tab
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604f6c61e8f136025ed90a04)

-Creando Cart page
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604f7cc2e8f136025ed90a1c)

-Creando el Profile Tab
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604fb02ad7b0e7025d17065b)


# Streams
## Manejando el state de nuestra aplicación con Streams
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=5f16fcbbe8db8411acd147c2&lesson=6053d6aad7b0e7025d170861)

--Para tener nuestra función usando Streams, primero tenemos que usar Stream<tipo de dato que vamos a manejar> como el tipo de dato de retorno. Tenemos que usar async* (async generator) después del nombre de la función o método. En el cuerpo del método o función usamos la keyword yield para mostrar los eventos, los eventos tienen que ser del mismo tipo de dato que hemos declarado como el tipo de retorno, si no yield nos mostrará un error. NO podemos agregar eventos(yield) que no sean del tipo de dato que hemos marcado como retorno. Tampoco podemos usar yield delante de la declaración de una variable, debería declararla y después usar el nombre de la variable con yield delante de esta.

--Para escuchar los cambios, tenemos que llamar a nuestra función.listen((int){
 //Aquí vamos a realizar lo que deseemos con el valor que hay en nuestro Stream, eschucarlo, mostrarlo, etc..
}


--Aquí tenemos un ejemplo de cómo usar Streams, en este caso tenemos la clase Event, anterior a esto teníamos un contando.

`import 'dart:math';`

`import 'package:flutter/material.dart';`

`void main() {`
  `runApp(MyApp());`
`}`

`class MyApp extends StatelessWidget {`
  `@override`
  `Widget build(BuildContext context) {`
    `return MaterialApp(`
      `title: 'Flutter Demo',`
      `theme: ThemeData(`
        `primarySwatch: Colors.blue,`
      `),`
      `home: MyHomePage(title: 'Flutter Demo Home Page'),`
    `);`
  `}`
`}`

`class MyHomePage extends StatefulWidget {`
  `MyHomePage({Key? key, required this.title}) : super(key: key);`
  `final String title;`

  `@override`
  `_MyHomePageState createState() => _MyHomePageState();`
`}`

`class Event {`
  `final String name;`
  `final int value;`

  `Event(this.name, this.value);`
`}`

`class _MyHomePageState extends State<MyHomePage> {`
  `@override`
  `void initState() {`
    `super.initState();`
    `_incrementCounter().listen((Event v) {`
      `print("event ${v.name} value ${v.value}");`
    `});`
  `}`

  `Stream<Event> _incrementCounter() async* {`
    `int maxValue = 10;`
    `int counter = 0;`
    `while (counter > maxValue) {`
      `int seconds = 1 + Random().nextInt(6);`
      `yield Event("seconds", seconds);`
      `await Future.delayed(Duration(seconds: seconds));`
      `counter++;`
      `yield Event("seconds", seconds);`
    `}`
  `}`

  `@override`
  `Widget build(BuildContext context) {`
    `return Scaffold(`
      `appBar: AppBar(`
        `title: Text(widget.title),`
      `),`
      `body: Center(`
        `child: Column(`
          `mainAxisAlignment: MainAxisAlignment.center,`
          `children: <Widget>[`
            `Text(`
              `'You have pushed the button this many times:',`
            `),`
          `],`
        `),`
      `),`
`// This trailing comma makes auto-formatting nicer for build methods.`
    `);`
  `}`
`}`

--Vamos a crear un ejemplo usando Streams en una clase separada para gestionar el estado

-Usando StreamBuilder
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=5f16fcbbe8db8411acd147c2&lesson=6053edc3e8f136025ed90cf0)

--StreamController
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=5f16fcbbe8db8411acd147c2&lesson=605527ead7b0e7025d1708e6)

--Debemos recordar la importancia de cerrar el StreamController cuando ya no lo necesitamos (hacer dispose) para evitar errores.
--StreamController 2
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=5f16fcbbe8db8411acd147c2&lesson=60552b4ee8f136025ed90d7d)

--StreamController - 3
-Usamos onError para capturar lo errores, también podemos usar StackTrace para mostrar mayor informacion sobre el error
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=5f16fcbbe8db8411acd147c2&lesson=60552b57e8f136025ed90d7f)

--StreamSubscription
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=5f16fcbbe8db8411acd147c2&lesson=6055efd4e8f136025ed90dac)

--Connectivity
-Vamos a implementar la funcionalidad para que detecte si estamos conectados o no, a internet.
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=5f16fcbbe8db8411acd147c2&lesson=6055efeae8f136025ed90dae)


# GetX
### Gestión de Estados con GetX y GetX Pattern
[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f3060b314071a44dec5f02d)

--Para trabajar con GetX, primero tenemos que instalar el paquete get: en nuestro pubspec.yaml

--Cuando trabajamos con Getx, no necesitamos crear StatefulWidget, gracias a GetX podemos crear StatelessWidget para manejar nuestro estados. 

-Toda la lógica de nuestras aplicaciones se encontrará en los controllers, debe estar toda en estos. Por lo que si queremos copiar una funcionalidad de una app a otra, tan sólo necesitaremos copiar los controllers.

--En GetX tenemos dos formas de manejar nuestro estado:
`1-Gestor de estado simple (GetBuilder) 2-Gestor de estado reactivo(GetX/Obx)`

[Documentación State Management in GetX](https://github.com/jonataslaw/getx/blob/master/documentation/en_US/state_management.md#simple-state-manager)


### Gestor de Estados simple
-No necesitamos usar StatefulWidget.
-Sólo actualiza los widgets que se requieran, optimizacion del rendimiento
-Toda la lógica de la app se encontrará en controllers,no en la UI
-Podmeos renderizar eventos en el arranque de nuestra app, usando init en GetBuilder, esto es igual que initState en los StatefulWidget.

--Aquí tenemos un ejemplo de cómo sería nuestra clase aplicación de contador, la cual aparece al crear una aplicación de Flutter, creada con GetX(simple state manager).

--Esto sería nuestra home_page.dart

`import 'package:flutter/material.dart';`
`import 'package:gestion_estados_getx/controller/home_controller.dart';`
`import 'package:get/get.dart';`

`class HomePage extends StatelessWidget {`
  `//Aqui habíamos creado una instacia del controller que íbamos a usar, pero es innecesario`
  `//Podemos pasar directamente HomeController() en el initState y nos va a funcionar exactamente igual`
  `// final HomeController homeController = HomeController();`

  `@override`
  `Widget build(BuildContext context) {`
    `return GetBuilder<HomeController>(`
        `init: HomeController(),`
        `builder: (_) {`
          `return Scaffold(`
            `body: Center(`
              `child: Text(_.counter.toString()),`
            `),`
            `floatingActionButton: FloatingActionButton(`
              `onPressed: () {`
                `_.increment();`
              `},`
              `child: Icon(Icons.add),`
            `),`
          `);`
        `});`
  `}`
`}`

--Aquí tenemos el home_controller.dart

`import 'package:get/get.dart';`

`class HomeController extends GetxController {`
  `int _counter = 0;`

  `int get counter => _counter;`

  `void increment() {`
    `this._counter++;`
    `update();`
  `}`
`}`

--Ciclo de vida de un GetXController 
[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f306112da96d044fb9c2006)



-**IMPORTANTE**-
--Para poder navegar entre pantallas, mostrar diálogos o snackbar sin la necesidad de usar un contexto, tenemos que retornar en nuestro main, GetMaterialApp, en lugar de retornar MaterialApp.

[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f306118da96d044fb9c2008)


--Vamos a mostrar un ejemplo usando los distintos métodos del ciclo de vida de un GetXController. En el ejemplo tenemos los siguiente archivos. SplashPage, HomePage, SplashController y HomeController, mostramos el código.

**--HomeController**
`import 'package:get/get.dart';`

`class HomeController extends GetxController {`
  `int _counter = 0;`

  `int get counter => _counter;`

  `///Usando onInit, es igual a tener un initState en un StateFulWidget`
  `@override`
  `void onInit() {`
    `super.onInit();`
    `print("same as initState");`
  `}`

  `///Cuando queremos mostrar un dialogos snackbars, o navegar a cualquier otra página, cualquier cosa que necesitamos mostrar cuando el widget ya se ha renderizado completamente en pantalla`
  `///tenemos que usar onReady --- Esto se va a ejecutar después de onInit, cuando el widget ha sido renderizado completamente`
  `@override`
  `void onReady() {`
    `super.onReady();`
    `print("onReady");`
  `}`

  `void increment() {`
    `this._counter++;`
    `update();`
  `}`
`}`


**--SplashController**
`import 'package:gestion_estados_getx/pages/home_page.dart';`
`import 'package:get/get.dart';`

`class SplashController extends GetxController {`
  `@override`
  `void onReady() {`
    `super.onReady();`
    `Future.delayed(Duration(seconds: 2), () {`
      `///USamos off, en lugar de to, para eliminar las páginas del historial, así prevenimos que los usuarios puedan volver a la SplashPage`
      `Get.off(`
        `HomePage(),`
        `transition: Transition.zoom,`
      `);`
    `});`
  `}`

  `@override`
  `void onClose() {`
    `///Aquí liberaríamos los recursos que ya no necesitamso`
    `///También podemos crear el onClose en nuestra page, concretamente en dispose dentro de nuestro GetBuilder`
    `print("same as dispose");`
    `super.onClose();`
  `}`
`}`


**--HomePage**

`import 'package:flutter/material.dart';`
`import 'package:gestion_estados_getx/controller/home_controller.dart';`
`import 'package:get/get.dart';`

`class HomePage extends StatelessWidget {`
  `//Aqui habíamos creado una instacia del controller que íbamos a usar, pero es innecesario`
  `//Podemos pasar directamente HomeController() en el initState y nos va a funcionar exactamente igual`
  `// final HomeController homeController = HomeController();`

  `@override`
  `Widget build(BuildContext context) {`
    `return GetBuilder<HomeController>(`
        `init: HomeController(),`
        `builder: (_) {`
          `return Scaffold(`
            `body: Center(`
              `child: Text(_.counter.toString()),`
            `),`
            `floatingActionButton: FloatingActionButton(`
              `onPressed: () {`
                `_.increment();`
              `},`
              `child: Icon(Icons.add),`
            `),`
          `);`
        `});`
  `}`
`}`

**--SplashPage**

`import 'package:flutter/material.dart';`
`import 'package:gestion_estados_getx/controller/splash_controller.dart';`
`import 'package:get/get.dart';`

`class SplashPage extends StatelessWidget {`
  `const SplashPage({Key? key}) : super(key: key);`

  `@override`
  `Widget build(BuildContext context) {`
    `return GetBuilder<SplashController>(`
      `init: SplashController(),`
      `dispose: (_) {`
        `print("same as normal dispose");`
      `},`
      `initState: (_) {},`
      `builder: (_) {`
        `return Scaffold(`
          `body: Center(`
            `child: CircularProgressIndicator(),`
          `),`
        `);`
      `},`
    `);`
  `}`
`}`


--Actualizar vistas mediante ids
[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f30613ada96d044fb9c200b)

--Vamos a usar ids, para mejorar el rendimiento de nuestra pantalla y así evitar la renderización de partes de nuestra pantalla que no es necesario hacerlas.


[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f30614414071a44dec5f02f)

--Vamos a realizar algunas llamadas a la api de reqres, para ver cómo trabajamos con Get y llamadas a APIs

[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f3097cfda96d044fb9c2033)


--Cómo pasar datos a una página con GetX
[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f3097aeda96d044fb9c2031)


-Retornar datos de una página con GetX
[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f3097e414071a44dec5f052)

## Estados Globales con GetX
--PAra trabajar con estados globales, tenemos que pasar el estado de la siguiente forma:
`Get.put(GlobalController());`

-Esto lo hacemos desde el main.dart justo debajo de nuestro build.

`import 'package:flutter/material.dart';`
`import 'package:gestion_estados_getx/controller/global_controller.dart';`
`import 'package:gestion_estados_getx/pages/splash_page.dart';`
`import 'package:get/get.dart';`

`void main() {`
  `runApp(MyApp());`
`}`

`class MyApp extends StatelessWidget {`
  `@override`
  `Widget build(BuildContext context) {`
    `Get.put(GlobalController());`
    `return GetMaterialApp(`
      `title: "Flutter GetX",`
      `theme: ThemeData(`
        `primarySwatch: Colors.blue,`
        `visualDensity: VisualDensity.adaptivePlatformDensity,`
      `),`
      `home: SplashPage(),`
    `);`
  `}`
`}`


[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f316af9da96d044fb9c2072)

--Ahora vamos a renderizar en pantalla los productos que estamos cargando de nuestro json

--Como estamos trabajando con Global States, podemos acceder desde cualquier parte de nuestro código a nuestro estado global. Para esto vamos a usar.
final controller = Get.find<GlobalController>();

--También podemos usar un GetBuilder, diciendo que es de tipo <GlobalController>, no necesitamos hacer init, ya que este está dentro del estado global

[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f316b38da96d044fb9c2075)

## Estados Reactivos con GetX
[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f3198a3da96d044fb9c20a3)

-Cuando trabajamos con tipos de datos reactivos, tenemos que crear nuestras variables con tipos de datos reactivos, además tenemos que usar .obs.

-Para acceder al valor de los tipos de datos primitivos tenemos que hacer controller.propiedad.value.

-Para escuchar estos cambios en los lugares donde quiero mostrar estas propiedad reactivas, tengo que usar el Widget Obx, tiene una propiedad builder que retorna un Widget. En caso de no retornar un Widget tenemos que hacer uso de otro Widget para mostrar nuestro propiedades reactivas.

-Gracias a usar Obx, en nuestra vistas, esto nos ayuda a no renderizar partes innecesarias de nuestras aplicaciones, lo que nos ayuda a mejorar el rendimiento de estas al realizar menos renderizaciones de Widgets que no son necesarios renderizar cuando hay algún cambio en nuestra vista.

--**VENTAJAS**
-Trabajando con varios Obx dentro de un mismo Widget, hacemos que sólo se re-renderice el Obx y las partes de nuestro Widget que son necesarios el resto no se re-renderiza, esto es un gran ahorro de recursos en nuestros dispositivos.


-Vamos a trabajar con Listas y Maps con programación reactiva en Getx
[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f31bd60da96d044fb9c20ca)

--**IMPORTANTE**
-Cuando trabajamos con tipos de datos primitivos (String,bool,int,double). EStos no pueden ser heredados y la única forma de actualizar su valor es usando .value.
-Cuando trabajamos con List,Maps o instancias de una clase, en estos caso no vamos a usar value, haremos el uso normal que hacer siempre. NO tenemos que usar value.

[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f31bd66da96d044fb9c20cc)

--Vamos a escuchar cambios en una instancia de una clase usando observable con GetX


--Aquí vamos a convertir nuestra clase en observable para poder trabajar sin tener que usar .value para actualizar el estado de esta clase
[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f31df1b14071a44dec5f0f5)

## Programación Reactiva con Estados Globales
[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f31e99cda96d044fb9c20de)

--Cuando trabajamos con Estados Globales tenemos la ventaja de que podemos acceder a estos desde cualquier parte de nuestra aplicación. Para acceder a ellos hacemos lo siguiente.

1-En nuestro main, tenemos que crear nuestro estados como Global:

`Get.put(SocketClientController());`

2-Después de esto, en caso de que lo necesitemos vamos a crear nuestro controller para almacenar toda la lógica de dicho estado. En nuestro caso hemos usado esta lógica dentro de socket_client_controller.dart

`import 'dart:async';`

`import 'package:faker/faker.dart';`
`import 'package:get/get.dart';`

`class SocketClientController extends GetxController {`
  `RxString _message = "".obs;`
  `RxString get message => _message;`

  `Timer? _timer;`

  `final _faker = Faker();`

  `@override`
  `void onInit() {`
    `super.onInit();`
    `_init();`
  `}`

  `_init() {`
    `_timer = Timer.periodic(Duration(seconds: 5), (timer) {`
      `// print(timer);`
      `_message.value = _faker.lorem.sentence();`
    `});`
  `}`

  `@override`
  `void onClose() {`
    `if (_timer != null) {`
      `_timer!.cancel();`
    `}`
    `super.onClose();`
  `}`
`}`

3-Finalmente para mostrar dicha lógica en nuestra UI, tenemos que realizar lo siguiente en nuestra vista. Tenemos dos opciones. A- Usar en el GetBuilder el tipo de  Estado Global que queremos usar. B- Crear una instancia find del controller de nuestro Estado Global. La opción B, sería así:

`final controller = Get.find<SocketClientController>();`

--Después en nuestra en el archivo donde hemos creado esta instancia, accederíamos a los datos de la siguiente forma para mostrarlos

`controller.message.value`

--En la vista esto lo podemos tener dentro de un Obx para mejorar el rendimiento o en cualqueir Widget individual para mostrarlo en la vista.

--De esta forma podemos trabajar con Estados Globales y con estados reactivos.

## Trabajando con Workers y Estados Reactivos en GetX 
[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f31eb8014071a44dec5f0fb)

## GetX Pattern
[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f592e8e0cab4f041ccdb20a&lesson=5f592e9c0cab4f041ccdb20b)

--Cuando estamos usando bindings en nuestro proyecto no es necesario que usemos init en GetBuider para iniciar nuestros estados con los controllers, es suficiente con pasar el tipo de controller en `GetBuilder<SplashController>()`. Pero no tenemos que iniciarlos en init. Para hacer esto tenemos que pasar en el archivo app_pages.dart en donde estamos creando la lista de nuestra pages, dentro de GetPage, tenemos que usar bindings para hacer el bindings y evitarnos tener que usar init después en el momento de usarlo para iniciar nuestros estados con nuestros controller


**IMPORTANTE**
-Cuando usamos este patrón para la creación de nuestras aplicaciones y usamos los bindings. Después en main, tenemos que crear nuestro home: con el Widgets de la pantalla que vamos a renderizar la primera. Como usamos bindings, tenemos que crear en main initialBinding: y pasar el archivo de bindings que corresponde a esa pantalla. Por último debemos pasar getPages, en donde tenemos que pasar todas las páginas de nuestra aplicación. Como nosotros tenemos todo esto en el archivo app_pages.dart en formato de lista, tan sólo tenemos que acceder a esta desde la propiedad getPages de nuestro GetMaterialApp en main para tener todas nuestras páginas disponibles. `getPages: AppPages.pages`

--IMPORTANTE--
-Tenemos que iniciar nuestros estados con nuestro controller. Debemos hacerlo en init o con la inyección de dependencias. 


[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f592e8e0cab4f041ccdb20a&lesson=5f5944f1fa67ac0439acfd22)

--Vamos a realizar la comunicación de nuestra aplicación con la API themoviedb. Aquí vamos a crear models y todo lo necesario para realizar la comunicación con esta API desde nuestra aplicación

[link - 19:00](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f592e8e0cab4f041ccdb20a&lesson=5f5944f1fa67ac0439acfd22)

--Aquí vamos mostrar la forma para poder crear los bindings de forma que no tengamos que crear gran cantidad de código en cada clase bindings que después va a complicarnos la realización de las pruebas unitarias cuando estemos testeando nuestra aplicación.
--Para ello vamos a realizar inyección de dependencias para realizarlo de una forma más sencilla. Aquí vamos a mostrar el código que teníamos que crear en cada bindings y el cual vamos a remplazar y mejorar usando inyección de dependencias.

` Dio _dio = Dio(BaseOptions(baseUrl: Constant.THE_MOVIE_DB_BASE_URL));`
` final api = AuthenticationAPI(_dio);`
` final repository = AuthenticationRepository(api);`

--Para evitar esto, hemos creado en la carpeta utils, un archivo llamado dependency_injectin.dart para manejar nuestra inyección de dependencias alli y evitar tener que realiar el proceso mostrado anteriormente en todos los archivos en donde queramos usarlo.

Después de crear ese archivo podemos ir sustituyendo la forma de trabajar que estábamos realizando anteriormenente, por ejemplo en el archivo, authentication_api.dart, estaba usando lo siguiente:

`final Dio _dio;`
`AuthenticationAPI(this._dio);`

--Después en lugar de usar eso, tenemos que usar lo siguiente:

`final Dio _dio = Get.find<Dio>();`

--Pero para que esto funcione, tengo que haber creado en dependency_injection.dart, lo siguiente, creamos esto en nuestra clase DependencyInjection.dart. Después de esto, tenemos que inicializarlo desde nuestra clase main.

`class DependencyInjection {`
  `///Esta funcion va a ser la encargada de realizar la inyección de dependencias`
  `///Hemos agregado static para después poder hacerlo de forma más fácil`
  `static void init() {`
    `Get.lazyPut(`
      `() => Dio(`
        `BaseOptions(baseUrl: "https://api.themoviedb.org/3/"),`
      `),`
    `);`
  `}`
`}`

--La inicialización desde nuestra clase main, la hacemos de la siguiente forma, en nuestra función main.dart en el void main, hacemos lo siguiente:

`void main() {`
  `DependencyInjection.init();`
  `runApp(MyApp());`
`}`

--Después vamos a realizar el proceso de nuevo, pero en esta caso para nuestra clase authentication_repository, en donde tenemos el siguiente código:

`class AuthenticationRepository {`
  `final AuthenticationAPI _api;`
  `AuthenticationRepository(this._api);`

  `Future<RequestToken> newRequestToken() => _api.newRequestToken();`
`}`

--Vamosa realizar ciertas modificaciones y a prescindir de lo siguiente, y nuestra clase va a quedar de la siguiente forma:


`class AuthenticationRepository {`
  `final AuthenticationAPI _api = Get.find<AuthenticationAPI>();`
  `// AuthenticationRepository(this._api);` --Esto ya no lo necesitamos

  `Future<RequestToken> newRequestToken() => _api.newRequestToken();`
`}`

--Después tenemos que ir a nuestra clase dependency_injection.dart y añadir lo siguiente:

`import 'package:dio/dio.dart';`
`import 'package:get/get.dart';`
`import 'package:getx_pattern/app/data/providers/authentication_api.dart';`

`///`
`class DependencyInjection {`
  `///Esta funcion va a ser la encargada de realizar la inyección de dependencias`
  `///Hemos agregado static para después poder hacerlo de forma más fácil`
  `static void init() {`
    `Get.lazyPut(`
      `() => Dio(BaseOptions(baseUrl: "https://api.themoviedb.org/3/")),`
    `);`
    `Get.lazyPut(() => AuthenticationAPI());`
  `}`
`}`


--Tras añadir esto, ya tenemos la inyección de dependencias en nuestro dependency_injection.dart. Tras esto podemos realizar lo siguiente. Vamos a la clase SplashController, en donde estábamos usando el constructor de nuestro SplashController, y vamos a nuestro dependency_injection.dart para iniciar AuthenticationRepository.dart. Dicha clase quedaría de la siguiente forma:

`import 'package:get/get.dart';`
`import 'package:getx_pattern/app/data/models/request_token.dart';`
`import 'package:getx_pattern/app/data/repositories/authentication_repository.dart';`
`import 'package:getx_pattern/app/routes/app_routes.dart';`

`class SplashController extends GetxController {`
  `final AuthenticationRepository _repository =`
      `Get.find<AuthenticationRepository>();`

  `// SplashController(this._repository);`

  `@override`
  `void onReady() {`
    `// TODO: implement onReady`
    `super.onReady();`
    `_init();`
  `}`

  `_init() async {`
    `try {`
      `RequestToken requestToken = await _repository.newRequestToken();`
      `Get.offNamed(AppRoutes.HOME);`
    `} catch (e) {`
      `print(e);`
    `}`
  `}`
`}`


--Finalmente nuestra clase dependency_injection.dart --  quedaría de la siguiente forma:

`import 'package:dio/dio.dart';`
`import 'package:get/get.dart';`
`import 'package:getx_pattern/app/data/providers/authentication_api.dart';`
`import 'package:getx_pattern/app/data/repositories/authentication_repository.dart';`

`///`
`class DependencyInjection {`
  `///Esta funcion va a ser la encargada de realizar la inyección de dependencias`
  `///Hemos agregado static para después poder hacerlo de forma más fácil`
  `static void init() {`
    `Get.lazyPut(`
      `() => Dio(BaseOptions(baseUrl: "https://api.themoviedb.org/3/")),`
    `);`
    `Get.lazyPut(() => AuthenticationAPI());`
    `Get.lazyPut(() => AuthenticationRepository());`
  `}`
`}`


--Al haber refactorizado esto, nuestras clases que usamos en la inyección de dependencias, ya no necesitan parámetros al crear dichas clases al ser creadas, esto nos facilita tanto la creación como el testing de nuestra aplicación.


[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f592e8e0cab4f041ccdb20a&lesson=5f59450bfa67ac0439acfd24)

--Aquí vamos a realizar autenticación usando nuestro user y password en la aplicación aplicacion el GetX Pattern

--Tenemos que ir a dependency_injection.dart y tenemos que especificar el tipo de dato.

[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f592e8e0cab4f041ccdb20a&lesson=5f594512fa67ac0439acfd26)

--Vamos a guardar la sesión que acabamos de obtener en las preferencias del dispositivo.

--
[link - 9:00](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f592e8e0cab4f041ccdb20a&lesson=5f594512fa67ac0439acfd26)
--Aquí vamos a realizar la inyección para nuestro Flutter Secure Storage, para manejar nuestra sesión en el dispositivo de forma local. Realizando la inyección de dependencias para poder trabajar de forma más sencilla.

--Después hemos separado la lógica de la página de login y de la página home

[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f592e8e0cab4f041ccdb20a&lesson=5f594519fa67ac0439acfd28)

--Vamos a arreglar un error, en nuestra inyección de dependencias, cuando usamos **lazyPut**, dejamos que GetX sea quien decida cuando se necesitan las dependencias y cuando se deben eliminar, en caso de que esto provoque errores en nuestra aplicación debemos usar **Get.put** o usar **Get.lazyPut **con el parámetro **fenix:true **, para evitar este tipo de errores en nuestra aplicación en los cuales no encuentra las dependencias debido a que lazyPut las ha destruído por su cuenta. 

Cuando usamos lazyPut, si la dependencia ya ha sido destruído por alguna razón, usar fenix:true, va a reconstruirla para evitar que tengamos errores en nuestra aplicación.

Aquí vamos a mostrar cómo quedaría de ambas formas el código, en caso de usar lazyPut:

    `Get.lazyPut<FlutterSecureStorage>(() => FlutterSecureStorage(),`
        `fenix: true);`

-En caso de usar Get.put():
`Get.put<FlutterSecureStorage>(FlutterSecureStorage());`

--Cuando usamos Get.put, la instancias permanecen en memoria sin importar si están siendo usadas o no, en cambio cuando usamos lazyPut, estas se van a desechar y volver a crear cuando son necesarias.

**--CASOS**:
--Usar **Get.put()** --Es util cuando estamos creando **estados Globales** que van a permanecer toda la vida de nuestra aplicación vivos.

--Ahora vamos a mostrar una lista de la películas más populares en nuestra aplicación:

[link -- 8:30](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f592e8e0cab4f041ccdb20a&lesson=5f594519fa67ac0439acfd28)

--Estamos creando un model Movie para poder trabajar con llamadas a la APi Themoviedb para mostrar las películas top rated.

**_--Aquí estamos trabajando con llamadas a APIs, así ocmo trabajando con distintos tipos de repuesta, debemos examinar la API, así como la documentación de las llamadas a cada una de estos endpoints para tener mejor certeza e información para posibles llamadas a APIs con endpoints y tipos de datos similares._**

--También estamos creando el movies_repository.dart paara tener las llamadas a la API de forma más organizada.




## GetX concrete topics
-**Why we need GetX?**
[why we need getx?](https://www.youtube.com/watch?v=rI7bwmMOuXE&list=PL3wGb9_yWsvJ-QUBbkXvhjhQFRsb4wqbY&index=1)

-GetX hace trabajar con Flutter sea mucho más sencillo, lo podemos usar para:
--State MAnagement 
-Route MAnagement
--Dependency Management
--Internationzalition
--Validation, storage and backend


--Estos son los 3 pilares principales que nos ofrece GetX:

-**State Management **puede ser reactivo o simple. En las vistas para mostras esto tenemos que usar GetBuilder, Getx o Obs.

-**Route Management** nos facilita como realizalo, sin getx tenemos que usar mucho más boilerplate con getX ir a una página es tan sencillo como **Get.to(CartPage());**. Aquí tenemos más métodos para navegar en función de lo que queramos realizar ya que podemos eliminar el historial entre otras funciones.

-**Dependency Management** podemos realizar inyección de dependencias para ayudarnos a manejar las inyecciones y no tener que crear una instancia en cada archivo en donde tenemos que usarlo. En getX podemos hacer inyección de dependencias usando `final cartController = Get.put(CartController());` También podemos realizar la inyección de dependencias usando lazyPut.


PEro con GetX también tenemos acceso a otras funcionalidades como Internazionalition, Theme, Snackbar, Dialog,etc...

--Otra gran ventaja que nos proporciona es que podemos separar de forma sencilla la lógica de nuestra UI.


--_**GetX State Management**_ Tutorial
[link](https://www.youtube.com/watch?v=ZnevdXDH25Q&list=PL3wGb9_yWsvJ-QUBbkXvhjhQFRsb4wqbY&index=2)

--Cuando trabajamos con GetX no necesitamos trabajar con StatefulWidgets, tan sólo con StatelessWidgets.

--Si trabajamos con estados reactivos, estos se van a actualizar automaticamente, si trabajamos con estados simples tenemos que actualizarlos manualmente con update().

**--IMPORTANTE--** GetBuilder es mejor para la memoria, por lo que cuando trabajamos con dispositivos muy limitados de memoria, es  más conveniente usar GetBuilder, pero para esto tenemos que actualizar el estado de forma manual.

--**GetX State Management **with Flutter |** GetBuilder, GetX and Obx.**

-Aquí vamos a mostrar las diferencias entre estas 3 formas de trabajar para mostrar nuestra lógica en nuestra UI.

![Simple vs Reactive State](C:\Users\duart\Desktop\Archivos Temporales)

--Tenemos que hacer una distinción básica entre estados reactivos y estados simples:

-Reactivos: **GetX **y **Obx**. Este trabaja con tipos de datos reactivos, por lo que tenemos que convertirlos en .obs. Trabaja con approach similar a los Streams. Se auto actualizan. Su peso es normal, pero más pesados que usar GetBuilder. Cuando trabajamos con GetX y Obx en realidad estamos trabajando con Streams que funcionan debajo de Getx y Obx.


-Simples: **GetBuilder**. Trabajamos con tipos de datos normales, NO.obs. Es similar a usar setState. Tenemos que actualizarlos de forma manual usando update. Es más ligero que usar GetX o Obx.

--Debemos tener en cuenta en función de la situación que estamos trabajando para usar uno u otros.

--GetBuilder y GetX tienen una sintaxis bastante parecida y similar. La mayor diferencia es que unos tienen 

--Cuando usamos Obx, tenemos este método, que envuelve a  nuestro Widget y va a ayudarnos a actualizar de forma automática el estado gracias a los estados reactivos.

--Usando Obx debemos tener la instancia de nuestro controller definida en nuestro archivo o bien hacer Get.find para traer la el controller con el que podemos trabajar. Cuando tenemos definido el controller o hemos hecho get.find, entonces podemos acceder de forma fácil a este desde Obx. GetX por el contrario nos ayuda a encontrar el controller cuando definimos el controller con el que queremos trabajar `Getx<CartController>`

--Aquí estamos usando el cliente http para realizar llamadas a una API, así como manejando los errores cuando los haya en las llamadas a la API 
[link](https://www.youtube.com/watch?v=k9k9ZGvurtQ&list=PL3wGb9_yWsvJ-QUBbkXvhjhQFRsb4wqbY&index=6)

## Video-Tutoriales de elementos y Widgets de GetX de forma individual.

[link](https://www.youtube.com/watch?v=wtHBsvj2QKA&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t)

-Snackbar usando GetX
[link](https://www.youtube.com/watch?v=ou4iTI3YP_A&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=2)

-ShowDialog usando GetX
[link](https://www.youtube.com/watch?v=5Vi3SBlZoAk&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=3)

--> Get.defaultDialog() -- Este método nos sirve para crear en pocas líneas un diálogo

-GetX Bottom Sheet and dynamic Theme
[link](https://www.youtube.com/watch?v=HalUV10ppLs&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=4)

-Route Navigation for unnamed routes
[link](https://www.youtube.com/watch?v=7_Ze16_tMBE&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=5)

-Route Navigation for named Routes 
[link](https://www.youtube.com/watch?v=ykGNGm7zf2Y&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=6)

-State Management using Reactive State Manage (Obx)
[link](https://www.youtube.com/watch?v=UoJaHlw9JDY&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=7)

-State management usando GetX - con Obx y Custom Class
[link](https://www.youtube.com/watch?v=y6rQPaUFy-4&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=8)

--**IMPORTANTE ** Aquí se muestra la diferencia entre crear las variables como .obs y crear la clase entera como .obs. Así como la diferencia después a la hora de acceder a estas propiedades para mostrarlas en la UI.

-GetXController - Separando la lógica de la UI con GetX
[link](https://www.youtube.com/watch?v=jdTfll4a9nc&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=9)

--Aquí vamos a mostrar cómo trabajar separando la lógica en nuestros controller y cómo después mostrarla en nuestra UI.

-Reactive State Managet - GetX con Controller
[link](https://www.youtube.com/watch?v=qA2U4H48AjQ&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=10)

--Aqui se muestra cómo acceder y modificar nuestros valores en el controller en función de si son iniciados en la UI o de si usamos GetX o GetBuilder (simple state management) para modificar el valor de estos.

-Simple State Manager - GetBuilder
[link](https://www.youtube.com/watch?v=KNoy8U-8K2c&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=11)

--Aquí se muestra la diferencia del vídeo anterior de cómo trabajar con Simple State Management.

-GetXController métodos del ciclo de vida
[link](https://www.youtube.com/watch?v=7HE6O9tsrGs&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=12)

--No es necesario que realicemo dispose de nuestros controllers, esto va a ser realizado por GetX, pero en caso que queramos realizar alguna acción durante el dispose de nuestro controller, entonces podemos realizarlo en el GetBuilder en su propiedad dispose.

-En los controllers podemos usar oninit, onready y  onclose para realizar acciones cuando estos son creados y cuando estos son destruídos. Esto es similar a realizarlo en las propiedades de GetBuilder o de GetX pero de una forma separada.

-Flutter GetX Unique ID
[link](https://www.youtube.com/watch?v=Li915BnZy_c&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=13)

--Aquí se muestra cómo usar un id para usar de forma conjutna con GetBuilder para actualizar unicamente las partes que contengan dicho id. Así estamos mejorando el rendimiento de nuestra aplicación al evitar re-renderizaciones innecesarias.

--Para esto cuando hacemos uso de update(), en nuestras funciones para actualizar el valor, tenemos que especificar el id o los ids que queremos actualizar. Para pasar varios ids, hacemos los siguiente update(["id","otroid"])

-GetX workers
[link](https://www.youtube.com/watch?v=3iPUzlaFp2w&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=14)

-Los workers generan un callback que ejecuta diferentes funciones. Tenemos 4 tipos de workers en GetX:

--ever --> Este es llamado cada vez que el valor de la variable que contiene cambia.

--everAll --> Este es igual que el anterior pero aquí le podemos pasar una lista. Cada vez que el valor de algún valor cambie dentro de la lista va a ejecutar dico callback.

--once --> Este ejecuta la variable tan sólo una vez cuando el valor cambia.

--debounce --> Este se ejecuta cada cierto tiempo, nosotros podemos modificar cada cuanto tiempo se va a ejecutar. Este es bastante útil para ser usado por ejemplo en TextFiled, cuando queremos tener el valor de estos, pero no queremos estar llamando a un método para mostrarlo cada cez que se escribe un carácter. Nos ayuda a mejorar el rendimiento de nuestra aplicación.

--interval --> Nos sirve para especificar un intervalo de tiempo.

-Internationalization usando GetX
[link](https://www.youtube.com/watch?v=FMAH04VTerk&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=15)

--Aquí se muestra cómo hacer internacionalización usando GetX

-Inyección de dependencias usando GetX.
[link](https://www.youtube.com/watch?v=MVfy5LiK3rA&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=16)

--**IMPORTANTE**-- Aquí tenemos información importante sobre los diferentes tipos de inyección de dependencias que podemos realizar

--`Get.put(MyController(), permanent: true, tag: "tag");`
-Usando Get.put, la instancia será creada aunque no la usemos. Tag será usado para encontrar la instancia con el nombre del tag. El controller será eleminado cuando ya no lo usemos, en caso de usar permanent: true, en dicho caso este no será eliminado en toda nuestra aplicación aunque no lo estemos usando.

En caso que usamos tag en nuestro controller, después tenemos que usar:
`Get.find<MyController>(tag:"instance1);`

--`Get.lazyPut.(() => MyController());` 
-Aquí la instancia será crada cuando es usada. Es similar a usar permanent, pero con la diferencia que la instancia será descartada cuando no esté siendo usada. Cuando se necesite de nuevo esta instancia será recreada. Aquí también podemos usar el parámetro fenix:true. Para mantener viva nuestra instancia durante toda la ejecución de nuestra aplicación. En algunas ocasiones usar Get.lazyPut sin usar fenix:true podrá crearnos errores en nuestra aplicación. También podemos usar tag con lazyPut.

--`Get.create<MyController>(() => MyController());`
-Aquí permanent será true por default. En Get.create a diferencia de put y lazyPut, isSinglenton es false. En put y lazyPut esto es true por defecto, lo que significa que tan sólo tendremos una instancia de nuestro controller en toda la aplicación. Cuando isSinglenton es false como en Get.create, significa que podemos tener varias instancias de este en nuestra aplicación. **DEBEMOS tener cuidado con esto**. 

--`Get.putAsync<MyController>(() async => await MyController());`

-Este es usado cuando queramos ejecutar una operación asincrona.

--**ATAJO**-- Cuando en nuestra UI no hemos creado una instancia de nuestro controller, podemos usar lo siguiente, incluso para ejecutar o llamar a algún método que esté dentro de nuestro controller. 

-Aquí estaríamos llamando a nuestra instancia
`Get.find<MyController>();`
-Para ejecutar un método al mismo tiempo que llamamos a nuestra instancia:
`Get.find<MyController>().increment();`


-GetX Service 
[link](https://www.youtube.com/watch?v=KqqZzO_R6HE&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=17)

-Aquí vamos a ver GetX Service:
GetX service es similar a GetXController incluso tienen los mismo métodos de ciclo de vida con oninit, onready y onclose. La diferencia es que cuando usamos GetX Service notifica a GetX dependency injection para que no cierre estas instancias. La única forma para que estas se cierren es cerrando la aplicación, o bien cerrarlas de _forma manual al método get.reset_.

-Para crear una clase con GetxService, tenemos que extender el nombre de la clase de GetxService.

class TestingService extends GetxService{}


-GetX Binding 
[link](https://www.youtube.com/watch?v=5ARwxw6-GwQ&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=18)

--En nuestro main.dart tenemos que llamar a nuestro initialBinding para realizar un binding cuando arranca la aplicación de no hacerlo así y estar realizando Bidings, vamos a tener un error en nuestra aplicación.

-Tenemos que crear una clase para bindings que implementará Bindings. Esto nos obliga a tener que realizar override de dependencies.

`@override`
`void dependencies(){`
 `Get.lazyPut<MyController>(() => HomePage(();`
`}`

-Normalmente a esta clase la llamaremos para implementar los bindings, al crearlo en una clase separada esto nos ayuda a desacoplar la lógica de nuestra UI, así no estamos inicializando nuestro controller desde nuestra UI.

-En HomeController tendré toda la lógica.
-En  nuestra UI, podemos acceder a la lógica, aunque no hayamos creado una instacia de nuestro controller debido a que estamos usando bindings y esto nos ayuda a realizar esta tarea de una forma limpia y desacoplada.

-Para realizar cambias en la UI podemos usar Get.find<MyController>().increment();
--Así accedemos al controller y ejecutamos un método.

También podemos crear una variable usando Get.find, así nos ahorramos tener que usar Get.find<MyController>(); 
en más de una ocasión.

`MyController controller = Get.find<MyController>();`

--**IMPORTANTE**--
También podemos crear nuestro Bidings al nivel de nuestra rutas, para esto crearemos lo siguiente, el siguiente código también puede ser llevado a una clase aislada y después llamarla desde nuestro getPages en GetMaterialApp:

`getPages : [`
 `GetPage(`
  `name: "/home",`
  `page: () => Home(),`
  `binding: HomeControllerBinding(),`
`)`
`]`

--Cuando creamos nuestro bindings a la altura de nuestra rutas, **no **es necesario usar initialBindings.

--**Tenemos otro caso**, este es cuando no queremos crear una clase separada para nuestros bindings. Cuando estamos en esta situación tenemos que usar Binding Builder (Esto es para cuando no queremos crear una clase separada para los bindings). Aquí podemos inicializar todas los controllers que queramos.


`getPages : [`
 `getPage(`
  `name: "/home",`
  `page: () => Home(),`
  `binding : BindingBuilder(() => {`
   `Get.lazyPut<HomeControllerBinding>(`
      `() => HomeControllerBinding())`
`}`
`)`
`]`


--PODEMOS inicializar nuestros bindings también cuando estamos trabajando con rutas normales, para esto haremos lo siguiente, aquí estamos realizando el binding a la hora de navegar a la ruta que deseamos.

`Get.to(Home(), binding : HomeController());`

**Smart Management**

GetX nos proveé con Smart Management que nos deja configurar cómo las dependencias se comportan en términos de manejo de la memoria. Para esto en GetMaterialApp, tenemos la propiedad smartManagement:, en esta podemos usar SmartManagement.full or keepFactory o onlyBuilder.

--Cuando usamos .full (Este es el comportamiento por default):
Todo será desechado tan pronto como la ruta es eliminada de nuestro stack de navegación a menos que sea declarado permanente. Si no lo declaramos todo será eliminado de la memoria

--.keepFactory:
Esto va a eliminar las dependencias cuando no van a ser usadas más veces. Pero va a mantener su factory, lo que significa que recreará la dependencia en caso de que sea necesario de nuevo.

--.onlyBuilders:
Si usamos esta opción sólo los controller iniciados en init o los que son cargados en bindging con lazyPut será desechados. Si usamos put o putAsync o cualquier otro approach, smartManagement no tendrá permisos para exluir estas dependencias.


-Fetch & Display API Data en Flutter usando GetX
[link](https://www.youtube.com/watch?v=pp-49hhJO-o&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=19)

-Aquí vamos a crear models y todo lo necesario para realizar nuestras llamadas a la API.

-También estamos creando el cliente http para realizar las llamadas a la API.


-Get Storage y validación de email.
[link](https://www.youtube.com/watch?v=GWi2efJ-fS0&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=20)

-Para esto tenemos que agregar get_storage en neustro yaml. 


-GetView vs GetWidget en GetX
[link](https://www.youtube.com/watch?v=6s99tn7MNz8&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=21)

-Aquí hemos visto las diferencias entre GetView y GetWidget para saber cuándo debemos usar cada una de estas.

-Cuando nuestra vista depende de un único controller, en lugar de extender de StatelessWidget, podemos extender de GetView o de GetWidget. Estos dos son similares pero con pequeñas diferencias.

-**GetView**: Cuando tenemos una clase con un único controller como dependencia, entonces podemos usar GetView, en lugar de usar un Statelesswidget. De esta forma nos ahorramos tener que usar Get.find para traer nuestra instancia. Cuando usamos GetView<Controller>, tenemos que especificar la isntacia de este controller. Así quedaría nuestra clase creada con GetView:
`class Testing extends GetView<MyController>{}`
--Después para acceder a este controller, tenemos que usar controller para acceder a este controller que hemos especificado usando GetView. Aquí la instancia que estamos usando será siempre la misma, esto lo podmeos comprobar imprimiendo el hashcode
--En caso de que la instancia del controller no haya sido inicializada, puede que tengamos que realizar Get.put o lazyPut para inicializar dicha instancia del controller.


-**GetWidget**: Es similar a GetView pero con una diferencia, nos da la misma instancia de Get.find cada vez. Esto es muy útil cuando lo usamos en combinación con Get.create (Ya que cuando usamos Get.create, se crea una instancia distinta cada vez). GetWidget se crea igual, con la diferencia que este nos va a devolver siempre la misma instancia de nuestro controller.

-**Get CLI **
[link](https://www.youtube.com/watch?v=KBdVQB5z86E&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=22)

-Aquí se muestra cómo instalat Get CLI, así como los comandos para realizar las diferentes acciones. 

-GetConnect & StateMixin en GetX
[link](https://www.youtube.com/watch?v=3E_ASu9WgcA&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=23)

--Aquí también se muestra cómo se configura los getPages e initialRoute en nuestro GetMaterialApp de nuestro main.

--Cuando queremos usar StateMixin, en nuestro controller, usamos el mixin with StateMixin<List<Dynamic>>. Esto nos va a permitir acceder al status de nuestras llamadas para manejar mejor los procesos, así como poder realizar diferentes acciones cuando estamos realizando llamadas. Para cambiar el status tenemos que usar change para change para cambiar el status de nuestra llamada desde ahí.

-**IMPORTANTE** --Cuando usamos GetView, esto nos permite después realizar, por ejemplo dentro de un Scaffold, podemos realizar lo siguiente, Scaffold( body: controller.obx()). Aquí estamos accediendo a nuestro controller. Incluso dentro de controller.obx((data)); podemos pasar data como parámetro del obx. Esto lo podemos realizar gracias a que estamos implementando el mixin de StateMixin, si no lo estuviéramos haciendo, no tendríamos acceso a esta extensión.

Podemos ir a la clase StateMixin y así podemos tener más info de todo lo que contiene la clase, así como los métodos que podemos implementar gracias a estar usándola.

--Creating a TODO app con GetX Fetching data from table using LAravel API
[link](https://www.youtube.com/watch?v=Nfz2MBLMBWY&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=24)

--ScrollController and ScrollNotification usando GetX
[link](https://www.youtube.com/watch?v=3qLK6r1PnPo&list=PLCaS22Sjc8YR32XmudgmVqs49t-eKKr9t&index=39)



## Bloc 
**¿Por qué usar BLoC?**
-Debemos tener en cuenta que la mayoría de las aplicaciones cuando crashean, es debido a que el código no es limpio, bien estructurado y fácil de mantener, esto lleva a que tengamos crashes, en nuestra aplicación cuando estamos usándolo.

-Cuando estamos creando una aplicación tenemos que organizar y estructurar todo lo que estamos creando para que sea mantenible, limpio y escalable. 

-Es importante que tengamos una clara división entre el UI(lo que el usuario ve de la aplicacion) y la lógica que hay detrás(el backend). BLoC (las iniciales vienen de Business Logic Component).

BLoC es un patrón de diseño creado por Google para facilitar la división de la lógica de negocio de la capa de presentación. Así como también fue creado para ayudar a los desarrolladores a reusar el código de una forma fácil.

También tenemos, la librería para la gestión del estado - bloc, fue creada por Felix Angelov.

Como desarroladores necesitamos saber cómo es el estado de nuestra aplicación y qué está ocurriendo en cada momento de nuestra aplicación. Así como debemos controlar el estado para poder mostrar una acción en cada momento de nuestra aplicación. Por ejemplo cuando  el usuario toca un botón en una lista TODO, tenemos que mostrar que mostrar un loader mientras que la aplicación está cargando. En este momento el estado de nuestra aplicación es loading state. Tras esto cuando la aplicación ha recibido la información, vamos a tener un loaded state, esto es cuando la apliación ha cargado la información y en este momento es cuando nosotros vamos a tener que mostrar el conjunto de datos que ha cargado nuestra aplicación. En caso de no tener conexión a internet, vamos a tener un error state, por lo que tenemos que actuar en función a este estado y mostrar una pantalla con un error.

Debemos tener en cuenta cada caso posible y crear una actuación adecuada a cada uno de estos, esto es un buen diseño de nuestra aplicación.

bloc, nos ayuda a implementar el patrón BLoC, pero también nos ayuda a simplificar la estructura de nuestros proyectos y cómo manejarmos el estado de nuestras aplicaciones.


¿Cuáles son las ventajas de bloc?
-Entender de facilmente qué es lo que está pasando en nuestra aplicación.
-Vamos a tener el código más estructurado, más fácil de mantener y de testear.
-Saber y entender cada estado de nuestra apliación
-Trabajar en un sencilla, estable, popular y efectiva base de código


### Core Concepts of BLoc
[link | 16:00](https://www.youtube.com/watch?v=THCkkQ-V1-8&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=1)

Aquí vamos a mostrar todos los conceptos principales de BLoC.

Debemos estar familiarizados con el concepto de Stream
esta es la base de BLoC. 

Un Stream es un como un río o como una tubería por la que transita información. En donde tenemos un generador de datos al cominezo de dicho río y tenemos un receptor de estos datos al final de dicho río. El generador se llama StreamController, el receptor StreamListener.

--La funcíon encargada de generar datos, debe ser una async*, esto significa que va a ser un generardor de datos, de tipo Stream, que va a generar datos cada cierto tiempo. Para mostrar estos datos tenemos que usar el keyword yield, para poder mostrar los datos que estamos generando. También debemos usar await para esparar a que se genere cada cado, ya que al generarse de forma asíncrona, tenemos que usar esto. Aquí tenemos un ejemplo de la función que se encarga de generar datos y de cómo escuchamos estos en el main:

`Stream<int> boatStream() async* {`
 `for(int i = 1; i<=10; i++){`
  `print("Sent boat no " + i.toString());`
  `await Future.delayed(Duration(seconds:2));`
  `yield i ;`
`}`
`}`

`void main(){`
 `Stream<int> stream = boatStream();`

 `stream.listen((receivedData){`
  `print("Received boat no " + receivedData.toString());`
`}`
`}`


-->Tenemos que escuchar los datos, ya que aunque los enviemos, si no estamos escuchando los cambios, no vamos a poder ver los cambios, así como mostrarlos o trabajar con estos.


-En este punto debemos preguntarnos, por qué cuando trabajamos con BLoC, estamos hablando sobre streams. La respuesta es que cuando trabajamos con BLoC vamos a tener un flujo de eventos, corriendo en una dirección, a la vez que vamos a tener un flujo de estados corriendo en la otra dirección. El flujo de los eventos lo vamos a realizar usando Streams.

Debemos tener en cuenta que tanto bloc como cubit, van a estar encargados de gestionar el flujo de eventos que le vienen desde la UI, estos van a realizar sus operaciones. Aquí pueden comunicarse con el backend/data. Tras tener la respuesta al flujo de eventos que se está produciendo, vamos a responder a nuestra UI.

-Debemos tener en cuent que Cubit, es una versión minima de BLoC. Por lo que bloc extiende cubit.

[link | 20:00](https://www.youtube.com/watch?v=THCkkQ-V1-8&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=2)
-Cubit es un tipo especial de Stream component, basado en unas funciones de la UI, que se encargan de reconstruir la UI debido a la emisión de ciertos estados. Partimos de la UI, aquí ciertas funciones son ejecutadas, esta información va a cubit, que va a ser el encargado de realizar ciertos procesos (comunicarse con el backend/data), tras esto cubit va a devolver ciertos estados que van a ser los encargados de reconstruir la UI.


--Debemos tener en cuenta cuando comparados cubit con bloc. Que las funciones que van desde la UI hasta nuestro cubit, estas no son parte de un Stream. Estas funciones son simplemente un list precocinada de lo que un cubit puede hacer. Por el contrario los eventos que se emiten desde la UI hasta nuestro bloc, estos sí son un stream de events. Dentro de un cubit, el state que parte de nuestro cubit hasta la UI, esto sí va a ser un Stream.

--Cuáles son las ventajas que podemos tener cuando usamos bloc en lugar de cubit?.
-En bloc el bloc va a recibir un stream de eventos que han sido emitidos desde la UI hasta nuestro bloc, al ser un Stream de eventos esto es más avanzado y nos va a permitir llevar a cabo acciones más avanzadas. Por el contrario cuando estamos trabajando con cubit, en lugar de un Stream de eventos, vamos a tener uun conjunto de funciones que están precreadas, pero no es un Stream, esto nos limita a la hora de crear funcionalidad. Por lo que usaremos bloc, para situaciones más avanzadas en donde necesitamos más control sobre lo que estamos creando en nuestras aplicaciones.


-Debemos tener en cuenta que cuando trabajamos con bloc, bloc va a ser un componente avanzado de Stream. Nuestro bloc va a ser como un centro de operaciones o un cerebro que va a recibir ciertos inputs(event stream) y que va a enviar unos outputs(state stream) como resultados de sus operaciones. En nuestro bloc, vamos a tener una función que va a ser mapEventToState, esta va a ser la encargada de manejar los event que entrar en el bloc y en función de estos, va a realizar ciertas operaciones y en respuesta a esta va a enviar un state para que nuestra UI se reconstruya.


--Cuándo debemos usar un bloc o un cubit?
-Deberíamos tener un cubit o bloc para cada feature de nuestra aplicación, un bloc o cubit para cada funcionalidad que estamos creando en nuestra aplicación. Por ejemplo si tenemos una lista de nuestros clientes, en donde podemos crear, eliminar,etc. En función de los eventos que se produzcan en la UI, vamos a realizar ciertas acciones y esto va a modificar de vuelta la UI que vamos a tener. Esto sería un bloc o cubit que se va a encargan de manejar estas funcionalidades. O en el caso de tener una funcionalidad encargada de descargar películas, vamos a tener ciertos eventos, como cuando tengamos wi-fi, los datos móviles o de no tener internet y en función de estos eventos, vamos a tener que emitir el estado de vuelta. Este estado va a ser que la película se está descargando, mostrar la cuota de datos que se está consumiendo o mostrar un diálogo como que no tenemos internet. Esto va a ser states que vamos a enviar de vuelta a la UI, y que van a tener cambios en la UI de nuestra aplicación. ESto funcionalidad de descargar películas, sería otro bloc o cubit en nuestra aplicación.


-Cúal es la gran diferencia entre los dos?. Cuándo debemos usar cubit en lugar de usar bloc?
--> Esto va a depender de lo que queremos hacer con nuestra aplicación. En realidad no necesitamos usar cubit, y podemos usar siempre bloc . La principal diferencia es que con cubit, tenemos ciertas funcioes que son emitidas desde la UI hacia nuestro cubit, mientras que con bloc, vamos a tener un stream de evento emitidos desde la UI hacia nuestro bloc. Por hacer una comparativa con un ejemplo práctico, supongamos que queremos cavar un hoyo de 20 centímetros. Podríamos usar una excavadora(bloc), pero sería suficiente con una pala (cubit). Este ejemplo es similar en nuestras aplicaciones, no necesitamos usar cubit, con bloc podemos realizar todo lo que queramos en nuestras aplicaciones, pero en ciertas ocasiones no va a tener sentido usar bloc, cuando podemos usar cubit y tener una implementación más sencilla. 

Podemos enter a bloc como un cerebro completo y cubit como una parte de este, por lo que en situaciones donde no necestiamos usar el cerebro completo, podemos usar cubit. Esto nos va a ayudar a tener una implementación más sencilla en nuestras aplicaciones. 

!!! Todo lo realizado en esta parte, vamos a tener el código de ejemplo en el repo 2 - Bloc Concept - Streams,Blocs, Cubits

### Flutter Bloc Concepts
Debemos tener claros ciertos conceptos de Flutter para poder entender mejor la implementación de bloc en nuestras aplicaciones. Tras esto vamos a explorar conceptos de Flutter bloc que van a ser necesarios como:
-BlocProvider, BlocBuilder, BlocListener, BlocConsumer, MultiBlocListner,MultiBlocProvider, MultiRepositoryProvider.

--Debemos tener claro que todo en Flutter es un Widget. Nosotros vamos a centrarnos en el concepto de Flutter BLoC, que también va a ser un widget. 

--Un Widget es una clase que tiene sus propios atributos o propiedades y  sus propios métodos. Estas clases pueden ser instanciadas como objetos definiendo los parámetros necesarios en su constructor. 

--Partiendo de que todo es un Widget en Flutter que como hemos visto esto es una clase. Para poder tener nuestros widgets de forma organizada, estos widgets van a estar en un Widget tree, que es el encargado de organizar los diferentes widgets que tenemos en nuestra aplicación. En nuestro widgets tree, vamos a tener el nodo root, que va a ser de donde parta nuestra aplicacion, tras esto vamos a tener hijos de este parent widget, tras esto cada widget va a tener hijos y siempre un widget padre o ancestro. Esto se aplica a lo largo de nuestra aplicación hasta que no tenemos más widgets en nuestro widget tree.



**--Flutter Bloc Concepts**
Los conceptos que vamos a desarrollar se aplican tanto para cubit como para bloc, aquí no vamos a tener distinción, ni conceptos distintos que sí aplican en uno pero no en el otro.

**BlocProvider**: Anteriormeente hemos creado una instaica de la clase en donde se creaba el bloc en el lugar en donde lo necesitamos, pero esto es una forma muy mala de llevar esto a cabo. Para evitar esto vamos a realizar uso de BlocProvider. Esto es un widget de Flutter que crea y proveé un bloc para todos sus hijos. Esto es también conocido como una inyeccion de dependencias. Un blocprovider va a proveer un única instancia de un bloc para todo el subtree debajo de este. Por lo que todo el subtree va a depender de la instancia que estamos proveiendo con BlocProvider.

Es importante que tengamos en cuenta que cuando usamos BlocProvider, la instaia que se crea de este bloc va a estar disponible sólo por debajo del nivel del Widget tree en donde fue creado, no por encima de este.

-Si prestamos atención a la creación de un BlocProvider, este va a tener un BuildContext context como argumento y va a retornar una instancia de Bloc().
El contexto sirve para decir en qué lugar específico del widget tree ha sido creado el widget. Cuando estamos dentro de los subtree en donde fue creado dicho BlocProvider, para poder acceder a la instancia de nuestro BlocProvider, tenemos que realizar lo siguiente. BlocProvider.of<BlocA>(context); o context.bloc<BlocA>();

-Esa es la forma para acceder al BlocProvider en los subtree de donde ha sido creado el blocprovider.

-Por defecto, BlocProvider viene con una optimización, esta es que se crea por defecto lazily, esto es que la función creadorá, será ejecutada cuando nosotros vayamos a hacer uso de esta. Es decir, hasta que no vayamos a usar el BlocProvider, la instancia de este que hemos creado en BlocProvider, no va a ser creada. Cuando nosotros vamos a acceder a este blocprovider, usando BlocProvider.of<BlocA>(context). En ese momento es cuando el BlocProvider va a ser creado, esto es debido a su creación lazily.

-En caso de que no queramos que esto se cree de forma lazy, podemos cambiar esto, pasando false como propiedad en nuestro BlocProvider.

--Debemos tener en cuenta que BlocProvider también se encarga de cerrar el bloc cuando ya no lo necesitamos. 

Qué pasa cuando tenemos varias pantallas en nuestras aplicación?
-Cuando nevagamos a otras pantallas de nuestra aplicación, en esta nueva/s pantallas no vamos a tener disponibles nuestro bloc. Esto se debe a que en este caso tenemos un nuevo context que se ha creado en la nueva ruta, un context que nuestro bloc no conoce todavía. Para poder pasar la instancia de nuestro bloc a esta nueva pantalla, vamos a tener que usar BlocProvider.value(). Dentro de esto BocProvider.value vamos a tener la propiedad value, en donde tenemos que pasar el BlocProvider adecuado y vamos a tener otra propiedad para pasar un child. Como child vamos a pasar la pantalla en la que queremos que también esté disponible nuestro bloc.

--Ahora vamos a realizar una implementación de bloc para crear la aplicación counter con blocprovider.

--Para esta aplicación como es simple, vamos a usar cubit en lugar de bloc.

-En la clase CounterState, va a ser las base para los diferentes estados que van a ser emitidos por el cubit. Aquí vamos a crear lo que vamos a emitir cada vez que estemos emitiendo un estado, debemos tener en cuenta en este momento lo que quremos hacer required y qué partes no, cuando estemos emitiendo un state.

-Tras esto en nuestro counter_cubit, vamos a extends/heredar de Cubit<CounterState>. Aquí en super, tenemos que pasar los argumentos que hemos creado como requiridos, en nuestro caso tenemos que dar el valor inicial que queremos tener un nuestro counter.

--Tras esto vamos a crear las funciones que vamos a tener en nuestro counter, estas van a ser increment y decrement. Podemos acceder al state actual de nuestro cubit o de nuestro bloc, usando el keyword **state**. Tras esto vamos a usar state.counterValue, para tener el valor de nuestro contador en un momento dado o para modificar el valor de este.

--Tras haber creado counter_cubit, para tener las funciones de nuestro bloc, y haber creado counter_state, para crear la clase que vamos a usar cuando estamos enviando un state a nuestra UI. Ahora vamos a tener que implementar dicho bloc en nuestra UI.

-En este caso tenemos que ir a nuestro main, en donde vamos a crear nuestra aplicación. Debemos tener en cuenta que en la mayoría de las aplicaciones, el top del Widget Tree es MaterialApp.  Por lo que si queremos que nuestro bloc esté disponible en toda nuestra aplicación vamos a tener que envolver/wrap nuestro MaterialApp con un BlocProvider, esto no va a ser así siempre. Ya que vamos a necesitamos hacer otras implementanciones para tener más flexibilidad para trabajar con bloc.

--Tras envolver, vamos a tener nuestro bloc disponible en nuestro programa, por lo que vamos a poder usarlo. Tras esto tenemos que realizar por cadad evento de la UI, tenemos que enviar de vuelta un state. Para ello en los botones que queremos usar para aumnetar y disminuir el valor de nuestro contador, vamos a enviar lo siguiente:

`BlocProvider.of<CounterCubit>(context).decrement();`
`BlocProvider.of<CounterCubit>(context).increment();`

-También podemos usar
`context.bloc<CounterCubit>().increment();`
`context.bloc<CounterCubit>().decrement();`

--De esta forma cuando se toque en en botón, realizando un onPressed vamos a emitir ejecutar la función para aumentar o disminuir el valor del contador. Esta va a ser enviada a nuestra UI como un state que va a servir para modificar el contador que tenemos en nuestra UI.

-Ahora vamos tener que tener en cuenta como tenemos en cuenta el nuevo valor y en función de este vamos a reconstruir la UI. Ahora vamos a mostrar el BlocBuilder, este widget va a ser el encargado de reconstruir la UI basandose en el state que ha cambiado en el bloc.

**-BlocBuilder**
-Este va a ser el encargado de reconstruir nuestra UI, teniendo en cuenta el nuevo state que tenemos en nuestra UI. Debemos tener en cuenta que reconstruir una gran parte de nuestra UI, puede requerir gran cantidad de tiempo, por lo que debemos implementar buenas prácticas y tan sólo envolver la parte necesaria de nuestra UI, para que no perdamos tiempo ni recuros reconstruyendo partes que no son necesarias de nuestra UI.

--En caso de que tengamos diferentes widget dentro de un archivo, y tan sólo tenemos que reconstruir el texto basado en el nuevo state que estamos emitiendo al bloc, en este caso vamos envolver/wrap unicamente el widget Text que necesitamos reconstruir. Reconstruir algo más aparte de este Text, sería una pérdida de tiempo y rendimiento en nuestra aplicación.

-Cuando estamos creando un BlocBuilder, este va a recibir como argumentos, un bloc o cubit y un state, tras esto en su propiedad builder, este nos tiene que retornar un Widget, debemos tener en cuenta que builder debe ser una función pura, esto quiere decir que sea una función que depende unicamente de los parámetros de la función, no depende de algo externo. Por lo que el Widget que retorna nuestra función tiene que depender del contexto y del state que tenemos en nuestro builder, pero no debe depender de nada más

--Debemos tener en cuenta que la función builder puede ser llamadas múltiples veces

--En caso de que el cubit o bloc no es proveído, este va a realizar una búsqueda para encntrar cual podría ser. También podemos crear en el blocBuilder, el buildwhen, aquí vamos a poder definir ciertas conficiones para que se reconstruya o no nuestro widget

--Dentro del blocBuilder podemos crear diferentes condicionales basados en el valor que tiene nuestro state. En caso de tener cierto vamos vamos a realizar diferentos operaciones y vamos a mostrar diferentes Text.

**-BlocListener**
Este es similar a BlocBuilder en muchas cosas, pero también es diferente en muchas otras. En blocbuilder podemos llamar varias veces a blocBuilder.

BlocListener, es un Widget que se encarga de escuchar los cambios en el state. Esto es similiar a BlocBuilder, pero en cambio, BlocListener, tienen un listener que va a ser el encargado de escuchar los cambios y actuar en función de estos. Este tan sólo es llamado una vez por estado, sin contar el estado inicial. En cambio en BlocBuilder, la propiedad builder puede ser llamada múltiples veces por cada state.

--En este punto estamos mostrando el snackbar usando BlockListener pero estamos reconstruyendo la UI usando BlocBuilder, en este punto debemos estar preguntándonos, si tenemos una forma más sencilla de poder realizar esto. Para poder realizar estas tareas, vamos a tener un Widget BlocConsumer. 

**-BlocConsumer**
Este widget puede realizar la funcionalidad de BlocBuilder y de BlocListener en un sólo widget. Esto se consigue debido a que BlocConsumer, tiene una parte con la propiedad listener, que va a ser la encargada de escuchar el estado y realizar ciertas acciones basándose en el state del bloc. En el builder vamos a retornar un Widget basado en el state del bloc con el que estamos trabajando.

--Gracias a usar BlocConsumer, ya no vamos a tener que usar BlocListener por encima de nuestro BlocBuilder, tan sólo usando BlocConsumer vamos a poder tener ambos funcionalidades en un solo Widget.


-Cuando tengamos apliciones más grandes en lugar de tener un sólo provider, vamos a trabajar con MultiBlocProvider, MultiBlocListener y MultiRepositoryProvider.


### Arquitectura Bloc
La arquitectura de bloc, es simplemente una arquitectura que tiene a bloc como el centro de todo. Debemos tener en cuenta que necesitamos tener arquitectura en nuestras aplicaciones para poder tener ciertos orden en estas, así como poder tener aplicaciones escalables,sostenibles y organizadas.

Bloc es un patrón de diseño, una librería para las gestión de estado en nuestras aplicaciones, pero también un patrón de arquitectura.

Dentro de nuestras aplicaciones vamos a tener diferentes capas. Podemos dividir nuestras aplicaciones en 3 capas. 

-Capa de presentación. Esta va a ser la encargada de contener la UI de nuestra aplicación.

-Capa de lógica de negocio. Aquí es donde vamos a manejar los eventos que recibimos de la UI y vamos a realizar ciertas operaciones, tras estas operaciones vamos a enviar un state a la UI, en función del cual vamos a reconstruir nuestra UI.

-Data Layer: Capar de datos. Esta va a ser la encargada de almacenar los datos de nuestra aplicación, así como el backend, nuestra capa de lógica de negocio, se va a comunicar con esta para trear ciertos datos o realizar ciertas operaciones en el backend. 

Dentro de estas capas podemos encontrar diferentes divisiones. 

-La Data Layer contiene el repositorio, los proveedores de datos y los modelos.

--Un **modelo** es un plano de los datos con los que nuestra aplicación va a trabajar. Para nosotros poder almacenar datos en nuestra aplicación en Flutter vamos a necesitar crear clases con el modelo de los datos que vamos a manejar. Esto va a incluir todos los atributos que nuestra aplicación está recibiendo.

Cuando creamos los modelos, esta clase, usada para el modelo va a contener todos los atributos que necesitamos para mostrar los datos en nuestra aplicación. Cómo vamos a saber qué atributos necesitamos. Debemos tener en cuenta que estos atributos van  a estar un poco conectado (pero no completamente) con los datos que estamos recibiendo de la fuente de datos (AccuWeather API, themovideDB,etc...). 

Normalmente los datos que vamos a recibir de dicha fuente de datos van a estar en formato JSON String. 

Debemos recordar que un **API**, es interfaz de una aplicación de programación que nos permite comunicarnos con otras aplicaciones y productos sin tener que saber cómo esto fue implementado.

-Un modelos es realmente un clase que va a tener las propiedades que necesitamos para traer los datos necesarios en nuestra aplicación desde la fuente de los datos. Nuestros modelos deben ser independientes aunque estén un poco conectados con la fuente de datos. Debemos crear nuestros modelos de forma genérica y universal para que puedan funcionar con diferentes fuentes de datos. 

Debemos tener en cuenta que en nuestras aplicaciones vamos a tener múltiples fuentes de datos. Digamos que tenemos 2 APIs que se encargan de traer los datos necesarios a nuestra aplicación. Digamos que tenemos las APIs AccuWeather API y que tenemos OpenWeatherAPI. En este caso debemos tener un model que pueda trabajar con ambos sin tener problemas.  


-Los **data providers/proveedores de datos**. La responsabilidad de este es mostrar datos en bruto para su sucesor (los repositorios).

Un data provider, es una API para nuestra propia aplicación. Estos van a ser clases que se va a contener diferentes métodos y estos métodos van a tener una comunicación directa con las fuentes de datos. Aquí es donde vamos a realizar todas las peticiones que vamos a realizar para traer nuestros datos en nuestra aplicación. El tipo de retorno que vamos a tener en estos métodos van a ser del tipo crudo(raw) que vamos a recibir de nuestra fuente de datos. 


-Repositories: Aquí vamos a tener nuestro models instanciados como objetos. Los repositorios son como un envoltorio de una o más data providers. Esta es la parte de la data layer que bloc se va a comunicar con ella.

Un repositorio es también una clase que va a contener dependencias de los respectivos data provider. Por lo que nuestro repositorio/s van a tener dependencias de los data providers con la ayuda de estos va a poder llamar métodos de los data providers desde el repository y traer los datos que necesitamos.

El repositorio es donde el model va a ser instanciado para recibir los datos crudos que vienen de nuestro data providers, los cuales van a ser procesados para transformarlo a los tipos de datos de nuestro model.

El repositorio es el lugar perfecto para poder realizar ajustes a los datos al detalle antes de enviarselos como repuesta a nuestro bloc. Aqui podemos filtrarlos, sort y otros ajustes antes de enviarlo a las capa de negocio.

--Debemos tener en cuenta que la capa que media entre el backend/data y nuestro frontend/UI va a ser el bloc, esta capa va a ser la encargada de mediar entre ambas. Nuestro UI puede lucir bien, pero sin embargo cuando trabajamos con API que no son propias e incluso con las propias, vamos a tener errores y fallos y la capa que va a tener que lidiar con todas estas posibles situaciones va a ser nuestra capa de lógica de negocia, en este caso nuestro bloc.

--También debemos tener en cuanta que nuestros blocs se pueden comunicar unos con otros.

--Debemos tener siempre en cuenta que necesitamos close las streamSubscription que creemos para evitar memory leaks

**--TIP--**
Debemos tener carpetas separadas para cada una de las capas. Data, business logic y presentation. Dentro de cada una de estas vamos a tener los subfolders para cada una de las capas. 


### Bloc testing
[link | 1:12:00](https://www.youtube.com/watch?v=THCkkQ-V1-8&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=2)

Vamos a mostrar cómo se puede realizar testing a una aplicación bloc.

Debemos realizar testing en nuestra aplicación aunque no tengamos ningún fallo aparente. Esto puede salvarnos de tener fallos o caídas en el futuro.

-Debemos siempre tener en nuestra mente que el código es código y que este se va a romper.

--Cuando estamos creando las carpetas y archivos para realizar los test, debemos tener en cuenta que todos las carpetas y archivos que tenemos en nuestra aplicación deben ser testeados, por lo que tenemos que crearlo en forma de espajo, poer añadiendo _test al final del nombre de cada uno de estos.


--Dentro de nuestros test, vamos a tener una función main, dentro de esta vamos a crear un group, para poder organizar mejor los test que vamos a realizar para un feature en concreto. Dentro de este group, vamos a crear un setUp y un tearDown. El setup va a ser la función que vamos a llamar para crear lo que necesitamos para crear o inicializar los datos antes de realizar nuestros test. tearDown es una función que vamos a tener tras haber creado nuestros test, en nuestro caso puede ser cerrar los cubito bloc que tengamos abiertos

Tras esto vamos a crear una test funcion Estas funciones son usadas para testear nuestras funciones. Tras esto vamos a tener un espacio para dar una descripción a nuestro funcion test, así como vamos a tener espacio para poder crear una función closure, dentro de la cual en el cuerpo vamos a tener espacio para crear expect. Aquí tenemos que crear el valor actual y el valor que esperamos que tenga. Dentro de expect vamos a tener los argumentos actual y matcher. 


--Cuando estamos realizando nuestros test, debemos tener en cuanta que dos instancias de una clase son diferentes, ya que estas están almacenadas en distintas partes de la memoria de nuestra aplicación. Para que estos sean iguales vamos a tener que usar la librería equatable, para que ahora las clases que tengan las mismas propiedas, va a decir que sí son iguales. Para esto la librería aunque también podemos realizarlo manualmente. Para esto se ha realizado un override del 
== operator y del hashcode. Haciendo esto nuestros programa cuando comparemos dos instacias de la misma clase cuando estás tengan el mismo valor va a devolvernos que es true, que sí son iguales.

--En el caso de usar la libreria equatable en nuestro programa, tenemos que realizar el override del método props. En este método tenemos que pasar la lista de props que queremos que se comparen en nuestra clase.

--Tras realizar esto cuando nosotros realicemos la comparación entre varias instancias de una misma clase con las mismas propiedades, esto va a devolvernos que estas sí son iguales.

--Tras esto volviendo a nuestros test, dentr de blocTest, vamos a tener las siguiente propiedades. Build, act, expect. Asi vamos a poder realizar el build, que queremos, el act que queremos que haga nuestro programa y lo que debemos esperar de esto

-- Debemos tener en cuenta que nuestro programa puede funcionar bien cuando estamos realizando un test a nuestra aplicación en un dispositivo, pero debemos crear test para poder testear nuestra aplicación ya que puede haber problemas de los cuales realizando un test en un dispositivo no vamos a poder descubrirlos.


### Bloc access & Routing
Cuando queremos mostrar nuestro BLoC en diferentes lugares, no sólo en una pantalla, vamos a tener que realizar ciertas modificaciones para poder tenerlo disponible en donde queremos usarlo.

Flutter tiene un Flutter Navigation Feature que es el encargado de realizar la navegación dentro de nuestras aplicaciones. La navegación se puede realizar de diferentes formas, lo que siempre debemos tener en cuenta, es que requerimos una ruta inicial cuando estamos inicializando nuestra aplicación.

--Debemos tener en cuenta que en los ejemplos anteriores, hemos estado trabajando con cubit y bloc que sólo tenían acceso de forma local, esto significa que la instancia sólo está disponible de forma local dentro de esa pantalla. Por lo que fuera de la pantalla donde habíamos creado el cubit o bloc, no íbamos a tener disponible ninguno de estos. Para poder solucionar esto, vamos a tener que realizar que tener nuestro cubit o bloc, disponibles de forma general en nuestra aplicación.

Debemos tener en cuenta que local access, significa que estamos proveyendo una instancia de bloc o cubit a una sóla pantalla(Para todo el widget tree que hay en esa pantalla)

--Cuando no tenemos nuestro BLoc o Cubit de forma general en nuestra aplicación, si navegamos a esta, vamos a tener errores en nuestra aplicación. Para poder realizar esta navegación vamos a necesitar route access(Esto es realizar la navegación con rutas). 

Para poder navegar con rutas, vamos a necesitar un par de datos, (Route name, la página/screen asociadas).

Dentro de Flutter tenemos 3 opciones principales para realizar la navegación en nuestras aplicaciones:
A-Anonymous routing: Routing sin tener un nombre de las rutas. Para aplicaciones pequeñas.
B-Named Routing: Navegación con el nombre de las rutas. TEnemos que definir las pantallas asociadas a nuestras rutas. Para aplicaciones pequeñas o mediandas.
C-Generated Routing: Navegar con un nombre de rutas, pero para esto vamos a tener todas las rutas generadas en un archivo separado. Esta es la adecuada para aplicaciones grandes.


--Vamos a realizar una pequeña demostración de cada una de estas para mostrar cómo se realiza la navegación usando las diferentes formas principales que tenemos en Flutter para poder realizar la navegación en nuestras aplicaciones Flutter.

-Anonymous Routing & Access
[link](https://www.youtube.com/watch?v=THCkkQ-V1-8&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)

--Aquí estamos mostrando cómo realiazar la navegación de forma correcta en nuestras aplicaciones usando anonymous navigation.

Para esto tenemos que crear en un onPressed o donde queramos realizar nuestra navegacion a otra página, lo siguiente:

`onPressed(){`
 `Navigator.of(context).push(`
  `MaterialPageRoute(`
   `builder: (_) => BlocProvider.value(`
    `value: BlocProvider.of<CounterCubit>(context),`
    `child: SecondScreen(`
     `title:"Second Screen",`
     `color: Colors.redAcccent,`
 `),`
`),`
`),`
`),`
`}`


--Named Route Access
[link | 1:37:00](https://www.youtube.com/watch?v=THCkkQ-V1-8&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)

--Cuando estamos trabajando con Named Routes, vamos a tener en nuestro main, en la propiedad routes, ahí vamos a tener creado un json en esta propiedad en el que vamos a tener pares de valores, con el nombre de la ruta y el archivo que vamos a mostrar cuando estemos navegando a esta ruta que hemos indicado.


**--IMPORTANTE--**Cuando estamos trabajando en una aplicación grande tenemos que decidir cómo vamos a realizar nuestra navegación de antemano, para evitar tener ciertos problemas más tarde y tener que realizar un refactor de nuestra forma de realizar la navegación en la aplicación.

--Cuando estamos trabajando con BLoC no queremos enviar una instancia distinta de bloc cada vez que realizamos nuestra navegación. Para evitar esto, vamos a crear instancias de nuestro bloc/cubit en variables de forma separada en la parte superior de donde vamos a tener nuestra navegación. Para evitar esto, tenemos que hacer uso de BlocProvider en lugar de retornar el Widget de la screen que queremos mostrar. En valur vamos a tener la instacia que hemos creado para nuestro bloc/cubit. Como child vamos a pasar el widget que queremos mostrar en la aplicación.

**--IMPORTANTE--** Debemos tener en cuenta que tan sólo podemos tener en nuestras aplicaciones Flutter cuando estamos trabajando con BLoC, tan sólo debemos tener una instancia que funcione de bloc/cubit, no podemos tener varias de estas instancias. Debemos aplicar esto para evitar tener errores en nuestra aplicación. Para poder realizar esto correctamente sin crear varias instancias, vamos a tener que usar BlocProvider.value. Tenemos una imagen de cómo vamos a realizar esto adjunta guardada. 

--Debemos tener en cuenta , que siempre debemos hacer dispose de nuestros bloc/cubit.


--Generated Route Access
Esta forma de implementar las rutas es muy similar a Named route pero con ciertas ventajas sobre esta.

Algunas de las diferencias es que vamos a incluir la integración de la navegación completa dentro de un archivo y de una función.

Esto va a ordenar el archivo main.dart, haciendo nuestro código más visible y fácil de mantener y entender.

**--IMPORTANTE--**--La nevagación está relacionada con nuestra UI, por lo que cuando estemos estructurando nuestros proyecto debe estar dentro de la parte de presentación o UI.


**--Global Access**
[link | 1:47:00](https://www.youtube.com/watch?v=THCkkQ-V1-8&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)

-Debemos tener en cuenta que envolviendo el MaterialApp dentro de un BlocProvider o MultiBlocProvider nos va a proveer todos los blocs/cubits de forma global para toda nuestra aplicación. Esto vamos a ver más adelante cómo implementarlo de forma correcta.


### Bloc to bloc communication 
-Aquí vamos a tener el repositorio con el #7 Bloc Communication

Para poder escuchar un bloc/cubit a otro bloc/cubit vamos a tener que usar Stream Subscription o Bloc Listener, estas dos opciones son válidas, pero debemos tener en cuenta los pros y cons de cada una de estas opciones.

--Debemos tener en cuenta que cuando estamos crear un StreamSubcription debemos cerrarlo, bien dentro de su propia creación en caso de estas disponible la propiedad o bien tenemos que sobreescribir el método close.

**--Stream Subscription Implemetation**
[link | 1:54:00](https://www.youtube.com/watch?v=THCkkQ-V1-8&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)

--IMPORTANTE--
Debemos tener todas las constantes de nuestro programa, o enum. Es decir debemos tener todos los const y los enum, en una carpeta const, esto es un tip de arquitectura para nuestras aplicaciones.


--IMPORTANTE--
Cuando queremos crear una standalone function, esto es una función que no depende de ninguna más. Esto lo vamos a realizar creando la la instancia de esta en la  clase main, dentro del widget myApp o similar, vamos a crear esta instancia como una variable en la parte superior de esta, tras esto, vamos a inicializar en el   runApp de nuestra aplicación cuando estamos corriendo myApp o similar. ahí vamos a inicilizar como propiedad la instancia de la clase que hemos creado.

De esta forma cuando estamos creando un MultiProvider en nuestra main, vamos a retornar un MultiBlocProvider y como child vamos a pasar el materialApp. De esta forma creando las clases de forma standlone, vamos a poder tener nuestro bloc/cubit que va a tener acceso a  las dependencias que necesitamos ya que se las estamos proveyendo como funciones standalones creadas en nuestra función main.



**-BlocListener Implemetation**
[link |  2:08:00](https://www.youtube.com/watch?v=THCkkQ-V1-8&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)


--Tras ver las dos implementaciones, queda en nosotros decidir cual de las dos vamos a usar en nuestras aplicaciones.


### BuildContext in depth
Vamos a ver cómo es el BuildContext en Flutter usado cuando estamos implementando BLoC library en nuestras aplicaciones.

Tambien vamos a ver cómo solucionar el error común cuando estamos realizando la implementación de BlocProvider.of y nos dice que no enceuntra un contexto que contenga un bloc/cubit en específico.

[link | 2:11:00](https://www.youtube.com/watch?v=THCkkQ-V1-8&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)


--IMPORTANTE--
Debemos tener en cuenta que en Flutter todos los widgets tienen una función build, en la que pasamos el context para este widget. Este context es el encargado de posicionarlo en el Widget tree. Debemos tener en cuenta que no todos los widgets tienen el context accesible por defecto. Por ejemplo los widgets Text en su constructor por defecto van a contenter un context, pero este está oculto, ya que no es accesible por defecto para el programador. Ya que cuando estamos creando el Widget Text no hay un contexto pasado en el Text widget lo que lo convierte en anónimo.

Cuando estamos creando un blocProvider, vamos a tener un context en el cual va a ser creado el bloc y al cual va a tener acceso.

Todas las aplicaciones deben empezar en un punto determinado. En el caso de las aplicaciones en Dart, este punto es el main, dentro del main.dart. La función runApp es la que va a empezar la construcción o el build de nuestra aplicación. Esto va a ser la construcción de nuestro widget tree.

En las aplicaciones en Dart vamos a tener un root Widget. En nuestro caso este root widget va a ser MyApp, aquí también vamos a tener la construcción de nuestro context.

Debemos tener en cuenta y aclarar 3 supuestos que podmeos tomar por verdaderos pero que son completamente erróneos.
[link | 2:13:00](https://www.youtube.com/watch?v=THCkkQ-V18&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)
 

**--IMPORTANTE--**
un builder es un widget que nos ayuda a poder construir un context cuando estamos dentro de un Widget que tiene un context anónimo. Cuando esto pasa vamos a necesitar de un context en ciertas ocasiones. En estas ocasiones vamos a tener que crear un context para poder realizar ciertas acciones, en estos casos  vamos a usar un Builder.

--IMPORTANTE--
Podemos observar facilmente que dentro de nuestro MaterialApp, vamos a tener diferentes propiedades en para crear diferentes cosas en nuestra aplicación. Dentro de MaterialApp es donde encontrarmos nuestro widget Navigator, esta es la razón por la que nosotros dentro de MaterialApp, estamos creando nuestra ruta inicial, así como podemos pasar nuestras rutas que hemos generado, etc...


--Debemos tener en cuenta que el bloc/cubit proveído no es accesible desde dentro del context donde fue creado, para poder acceder a el, vamos a tener que hacer BlocProvider.of desde otro widget que sea hijo de este BlocProvider
[link | 2:27:00](https://www.youtube.com/watch?v=THCkkQ-V1-8&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)


--Cuando creamos el context usando _, es porque no estamos interesados en este context.


### BLoC 6.1.0
Aquí vamos a ver las mejorar que hemos tenido con el cambio de versión de bloc.

--Ahora tenemos un BlocBuilder que puede escuchar el el estado de diferentes bloc, esto es similar a los widgets que ya tenemos como MultiBlocPRovider y MultiRepositoryProvider, esto es una especie de MultiBlocProvider.

--context.watch
Este nuevo concepto nos ayuda a tener una instancia de bloc que vamos a mirar o suscribirnos a ellas, y cuando esta tenga un nuevo estado emitido por un bloc, va a reconstruir el widget el cual estaba controlando.
[link | 2:35:00](https://www.youtube.com/watch?v=THCkkQ-V1-8&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)

Debemos tener en cuenta que cuando usamos contect.watch y la instancia que está controlando se tiene que reconstruir el widget, esto va a provocar que todo el widget que está proporcionando el context dentro del cual se está creando context.watch va a ser reconstruído.


--context.select
[link | 2:39:00](https://www.youtube.com/watch?v=THCkkQ-V1-8&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)


--context.read
[link | 2:43:00](https://www.youtube.com/watch?v=THCkkQ-V1-8&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)


**Comparing 2 Objets in Dart**
[link | 2:47:00](https://www.youtube.com/watch?v=THCkkQ-V1-8&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)

--Para poder comparar 2 objetos en Dart, vamos a necesitar realizar override de nuestro == operator y del hashCode.

Para facilitar esta tarea, en lugar de override en todos los lugares que tenemos que usarla, vamos a usar , implementar la librería Equatable, esta va a ser la encargada de ayudarnos a realizar override de forma sencilla en nuestros programas.

--Para poder realizar la implementación de esta libreria tan sólo tenemos que extender de Equatable, tras haberlo instalado en nuestro proyecto. Tras esto tenemos que sobreescribir el método get props. Finalmente tenemos que incluir una lista de los props que queremos realizar la comparativa. Tras esto ya podemos realizar la comparativa de los diferentes objetos que queremos comparar. 

--IMPORTANTE--
**El código vamos a encontrarlo en #10 State not updating.**

**--ERRORES--**
[link | 2:51:00](https://www.youtube.com/watch?v=THCkkQ-V1-8&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)

--Nunca debemos mutar el estado existente, no podemos realizar:
` state.appNotifications = newValue;`
`emit(state);`

--> Esto resulta en una violación de uno de los princinpios de BLoC. En lugar de esto tenemos que realizar lo siguiente. `emit(state.copyWith(appNotifications: newValue));`

--Este error anterior nos va a llevar a emitir dos stats idénticos y esto nos va a provocar errores e nuestro programa, cuando sigamos trabajando en futuras líneas de código.


**--ERROR--**
Un error común que se suele cometer cuando estamos trabajando con Equatable es que se olvida anotar todos las variables con la que vamos a trabajar, por lo que si olvidamos esto, no vamos a poder realizar la comparación de Objetos posteriormente de forma correcta. Debemos siempre anotar todas las propiedades que vamos a comparar


### Maintain State with HydratedBloc
--Aqui vamos a ver como mantener el state de la aplicación cuando estamos realizando una recarga en nuestra programa, para volver a correr nuestra aplicación con hot restart o de cualquier forma. Para evitar la pérdida del state vamos a implementar en nuestra aplicación HydratedBloc

--CONCEPTO--
State: Debemos recordar que el state, es un grupo de datos que se almacenan en nuestra aplicación en un momento de tiempo determinado.

--> El proceso para usar HydratedBloc, es el siguiente:
--Tenemos que realizar la importación del paquete o librería hydrated_bloc en nuestro programa, tras esto tenemos que crear en nuestro main, la instancia en donde vamos a almacenar los datos de nuestro bloc. Para esto vamos a tener que convertir nuestro main, en una función async. 

--> Debemos especificar en dónde queremos almacenar los datos. En caso de no especificar en dónde queremos almacenarlos, estos van a ser almacenados en el almacenamiento temporal del sistema operativo. Esto NO debemos hacerlo, ya que estos archivos pueden ser eliminados del dispositivo en cualquier momento. En lugar de esto tenemos que especificar el lugar en donde queremos almacenarlos. Esto podemos almacenarlos en getApplicationDocumentsDirectory. Tambien vamos a tener que asegurarnos que los widget han sido inicializados antes de realizar la petición para almacenar el bloc, en caso de no hacerlo vamos a tener errores. Para asegurarnos de esto, tenemos que realizar lo siguiente.

`WidgetsFlutterBinding.ensureInitialized();`


--IMPORTANTE--
Tenemos la explicación y cómo generar automáticamente ciertos métodos necesarios cuando estamos trabajando con bloc. 
[link | 3:01:00](https://www.youtube.com/watch?v=THCkkQ-V1-8&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)

--Para poder realizar una implementación completa de Hydrated, vamos a tener que añadir with HydratedMixin, tras esto vamos a tener que realizar el override de los métodos necesarios. Terminaremos teniendo lo siguiente:

class CounterCubit extends Cubit<CounterState> with HydratedMixin. Así es cómo se verá el encabezado/header de nuestra clase.

Los métodos que tenemos que hacer override son fromJson y ToJson en la clase en donde queremos usar HydratedBloc. Esto va a ser necesario para poder guardar y consultar los datos que tenemos almacenados de nuestro state en nuestra aplicación.

Debemos tener en cuenta que cuando estamos usando toJson, este método va a ser llamado por cada state. FromJson va a ser llamado cada vez que la aplicación necesita almacenar datos para poder mantener el state en conjunción con nuestro HydratedBloc.

--Debemos tener en cuenta que hydrated bloc usa hive para poder almacenar el state. Por lo que es muy eficiente para almacenar el state, así como para traer el state que tenemos en nuestra aplicación.


### Debugging bloc/cubits and naming conventions
[Link | 3:06:00](https://www.youtube.com/watch?v=THCkkQ-V1-8&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=4)



# Riverpod
## Starting concepts
[link | Tadas Petra introduction to Riverpod](https://www.youtube.com/watch?v=ls8Jm-viQkc)

Riverpod es un gestor de estado reactivo y así como también podemos usarlo para la inyeción de dependencias.

--Debemos tener en cuenta que Riverpod, es una versión mejorada de la gestión de estados con Providers.

Partimos de los problemas que tenemos cuando estamos trabajando con Providers, para poder entender mejor cuál es la base de Riverpod.

--> Debemos tener en cuenta que Riverpod no dependen de Flutter, lo que significa que podemos hacer uso de este, sin tener que preocuparnos por el BuildContext context.



--> Los principales problems que podemos encontrar con  Providers son:
-Necesitamos confiar en un context cada vez que queremos usar un provider.
-No puedes tener Providers del mismo tipo sin tener que añadir un extra de lógica en estos.

**Riverpod's Documentation**
[Riverpod's doc](https://riverpod.dev/)


-->Debemos tener en cuenta que cuando vamos a trabajar con Riverpod, tenemos 3 opcioens:
1-Riverpod(Para Dart): Package name: riverpod
2-Riverpod(Para Flutter): Package name: flutter_riverpod
3-Riverpod con Flutter y Flutter_hooks:  Package name: hooks_riverpod + flutter_riverpod.


-Vamos a usar flutter hooks, este paquete nos ayuda a poder crear y usar todos los controller de una forma sencilla y reduciendo la cantidad de código/boilerplate que tenemos que crear para realizar ciertas funciones en nuestras aplicaciones
[Documentación flutter_hooks](https://github.com/rrousselGit/flutter_hooks)


--Debemos tener en cuenta cuando estamos creando un Provider en Riverpod, que se nos facilita el parámetro ref, esto nos va a servir para poder acceder a cualquier de los provider que creemos con Riverpod, así como poder realizar ciertas acciones con estos providers gracias al ref. Por ejemplo, podemos realizar ref.watch, y aquí podremos realizar ciertas acciones con este. Asi como podemos utilizar otros métodos.


-Podemos realizar una división entre los diferentes tipos de Providers que tenemos cuando estamos trabajando con Riverpod:

-Providers básicos: Entre estos tenemos textProvider, FutureProvider y StreamProvider .

-Providers avanzados: Aquí vamos a mostrar varios que pueden modificar el state de nuestra aplicación. Entre estos tenemos stateProvider, StateNotifierPorivder y ChangeNotifierProvider. StateProvider es más básico, en cuanto a los otros, debemos tener en cuenta que en su definición van a tener una clase como el tipo de dato, así como van a tener un instancia de una clase como retorno. Esto es así para que puedan tener un State definido con ellos, asi como para poder definir ciertos eventos o métodos que van a estar unidos a la creación de estos Providers. Nosotros vamos a tener que crear dichas clases, así como realizar a implementación o creación de los eventos o métodos que queremos que tengan.

Debemos tener en cuenta que estas clases que tenemos que crear para nuestros providers de Riverpod, van a tener que extends StateNotifier.


[Robert Brunhage | Flutter Riverpod ](https://www.youtube.com/watch?v=GVspNESSess&list=PLAdNzr8Sr88RBvzjj3_XQNFvlGRz4HLQX)

--Aquí vamos a ver cómo trabajarcon **Provider, StateProvider, StateNotifierProvider, ChangeNotifierProvider, StreamProvider, FutureProvider, ScopedProvider**.


-Para comenzar debemos importar el paquete flutter_riverpod, tras esto tenemos que envolver nuestro root de la aplicación con ProviderScope. Este va a ser el encargado de mantener el state de nuestra aplicación.

**Provider**
--Vamos a crear nuestro primer Riverpod **Provider**, este va a ser un Provider. Debemos tener en cuenta que cuando creamos un Provider, vamos a tener un parámetro llamado ref, este nos va a servir para poder acceder a otros provider en neustra aplicación. Podremos realizar lo siguiente con ref:

`final otherNumber = ref.read(otherNumberProvider);`

Aquí vamos a mostrar cómo sería la creación de nuestro primer Provider:

`final numberProvider = Provider<int>((ref) {`
  `return 42;`
`});`

-->Tras esto para poder leer el valor y mostrarlo en nuestra UI, vamos a realizar lo siguiente, vamos a tener que usar un widget Consumer, esto lo hacemos de la siguiente forma, dentro de la función Consumer, vamos a tener un builder que va a ser usado para crear la función que queremos mostrar, así como el Widget child. En este builder vamos a mostrar el context, watch, que va a ser nuestro ScopedReader y child(Aqu´´i vamos a mostrar un widget). Aquí vamos a mostrar todo el código que tendríamos dentro de nuestro Scaffold:

`    return Scaffold(`
      `body: Center(child: Consumer(builder: (context, watch, child) {`
        `final number = watch(numberProvider);`
        `return Text(number.toString());`
      `})),`
    `);`

--Debemos tener en cuenta que este approach es correcto pero puede llevarnos en aplicaciones medianas o grandes al llamado builder hell, en donde tenemos gran cantidad de builders dentro del Widget en la UI donde queremos mostrar nuestro Provider. Para evitar esto, el paquete nos proveé un ConsumerWidget, este nos va a ayudar a tener en el build de nuestra aplicación el ScopedReader watch.

Gracias a extnds del **ConsumerWidget**, esto nos ayuda a no tener que usar el Consumer dentro de nuestro Widget, y usarlo como extends. Esto nos facilita tras hacer este extends y añadir en nuestro build, ScopedReader watch, traso esto para acceder al valor tan sólo tene mos que realizar lo siguiente.

Vamos a mostrar el código cómo quedaría tras estos cambios:

`final numberProvider = Provider<int>((ref) {`
  `return 42;`
`});`

`class MyHomePage extends ConsumerWidget {`
  `@override`
  `Widget build(BuildContext context, ScopedReader watch) {`
    `final number = watch(numberProvider);`

    `return Scaffold(`
      `body: Center(`
        `child: Text(`
          `number.toString(),`
        `),`
      `),`
    `);`
  `}`
`}`


-->Ahora vamos a poder crear y acceder de forma más sencilla a esto. Para eso hemos creado un provider, para almacenar el valor de nuestro numberProvider. Tras esto extends de ConsumerWidget. Dentro de esto vamos a  crear una variable que va a tener un watch(providerCreado). Tras esto vamos a mostrar esta variables en un Text, para mostrar el valor en nuestra UI.


**StateProvider**
StateProvider es muy similar a Provider, pero este puede acceder y modificar el state del provider.

Asi hemos creado el StateProvider en nuestro programa:
`final numberStateProvider = StateProvider<int>((ref) {`
  `return 42;`
`});`

--Tras esto hemos creado una variable que se va a encargar de hacer watch a este numberStateProvider.state, esto tenemos que crearlo dentro de nuestro Widget de la UI, dentro del build:

`final numberState = watch(numberStateProvider).state;`

--Tras esto hemos creado una función que se va a encargar de aumentar el valor del state del provider:

`   void increment(BuildContext context) {`
      `context.read(numberStateProvider).state++;`
    `}`

-->Tras esto para llamar esta función, lo vamos a hacer desde dentro de un floatingActionButton, ahí vamos a llamar esta función para que cuando toquemos en él, se incremente el valor de nuestro numberStateProvider:

 `floatingActionButton: FloatingActionButton(`
   `onPressed: () {`
      `return increment(context);`
      `},`


**StateNotifierProvider**
-Para poder trabajar con StateNotifierProvider, primero vamos a tener que crear una clase separada que va a ser la encargada de contener los métodos que nuestro Provider va a manejar, así como va a ser el tipo de dato que vamos a tener en nuestro Provider. También dicha clase va ser retornada como una instancia en nuestro StateNotiferProvider. Debemos tener en cuenta cuando trabajamos con StateNotifier que es inmutable, por lo que vamos a tener que realizar la modificación de este de una forma inmutable.

--Aquí vamos a mostrar el código que hemos usado. Hamoe creado una clase aparte para tener la clase que vamos a pasar cuando creamos nuestro Provider. Aquí tenemos el código:

`import 'package:flutter_riverpod/flutter_riverpod.dart';`

`class NumbersNotifier extends StateNotifier<List<int>> {`
  `NumbersNotifier() : super([]);`

  `void add(int number) {`
    `state = [...state, number];`
  `}`

  `void delete(int number) {`
    `state = [`
      `for (final loopNumber in state)`
        `if (number != loopNumber) loopNumber,`
    `];`
  `}`
`}`

--Tras esto para crear el Provider, tenemos que realizar lo siguiente:
`final numbersNotifierProvider =`
    `StateNotifierProvider<NumbersNotifier, List<int>>((ref) {`
  `return NumbersNotifier();`
`});`

--Tras haber creado el Provider, vamos a crear una variable que va a encargarse del watch dentro de nuestro ConsumerWidget

`final numbersNotifierState = watch(numbersNotifierProvider);`

--Tras haber creado esta variable, para poder mostrar el valor que este provider tiene, realizamos lo siguiente, lo vamos a mostrar en un ListView.builder:

        `child: ListView.builder(`
          `itemBuilder: (context, index) {`
            `return Text(numbersNotifierState[index].toString(),`
                `style: TextStyle(color: Colors.red));`
          `},`
          `itemCount: numbersNotifierState.length,`
        `),`

--Para poder modificar el valor que este tienen realizamos lo siguiente:

`        onPressed: () {`
          `return context.read(numbersNotifierProvider).add(6);`
        `}`

**ChangeNotifierProvider**
Para implementarlos, tengo que crear una clase que extends ChangeNotifier. Tras esto tengo que crear las variabels y los métodos que quieromostrar después desde nuestro ChangeNotifierProvider. 

Vamos a tener que crear un UnmodifiableListview para que este no pueda ser modificado desde nuestra UI.

--Aquí para esto, vamos a tener que crear el siguiente código:

Esto es la clase que vamos a crear para el numbers_change_notifier:

`import 'dart:collection';`

`import 'package:flutter/cupertino.dart';`

`class NumbersChangeNotifier extends ChangeNotifier {`
  `final List<int> _numbers = [];`

  `UnmodifiableListView<int> get numbers => UnmodifiableListView(_numbers);`

  `void add(int number) {`
    `_numbers.add(number);`
    `notifyListeners();`
  `}`
`}`

--Tras esto tenemos que crear el provider, en este caso de tipo ChangeNotifierProvider:

`final numbersChangeNotifierProvider =`
    `ChangeNotifierProvider<NumbersChangeNotifier>((ref) {`
  `return NumbersChangeNotifier();`
`});`

--Tras definir el ChangeNotifierProvider, tenemos que crear la varable que se va a encargar del watch, dentro del build de nuestro widget, en este caso, ConsumerWidget:

`final numbersChangeNotfier = watch(numbersChangeNotifierProvider);`

--Para modificar el valor en el floatingActionButton, tengo que realizar lo siguiente para modificar el valor:

      `floatingActionButton: FloatingActionButton(`
        `onPressed: () {`
          `return context.read(numbersNotifierProvider).add(6);`
        `},`
        `child: Icon(Icons.add),`
      `),`


**StreamProvider**
PAra realizar la implementación de este, tenemos que realizar lo siguiente, primero tenemos que crear nuestro StreamProvider:

`final myStreamProvider = StreamProvider<int>((ref) {`
  `return Stream.value(18);`
`});`

--Tras crearlos tenemos que crear la variable que va a ser la encargada de realizar el watch de este Provider:

`final numberStream = watch(myStreamProvider);`

-Tras esto, gracias a estar dentro de un ConsumerWidget y a estar pasando ScopedReader en el build, tan sólo tenemos que realizar lo siguiente, así quedaría la implementación dentro del Scaffold:

    `return Scaffold(`
      `body: Center(`
        `child: numberStream.when(`
          `data: (data) => Text(data.toString()),`
          `loading: () => CircularProgressIndicator(),`
          `error: (e, s) => SizedBox(),`
        `),`
      `),`
    `);`

**FutureProvider**
--La implementación del FutureProvider, es exactamente igual a la del StreamProvider, tan sólo debemos tener en cuanta el diferente nombre del Provider. Lo demás todos es similar:

--Creamos nuestro FutureProvider:
`final myFutureProvider = FutureProvider<int>((ref) {`
  `return Future.value(18);`
`});`

--Tras esto creamos la variable dentro de nuestro build:

`final numberFuture = watch(myFutureProvider);`

--Tras crear esta variable que se va a encargar del watch del Provider, tan sólo tengo que realizar la siguiente implementación dentro de nuestro Widget encargado del build, así quedaría nuestro Scaffold:

    `return Scaffold(`
      `body: Center(`
        `child: numberFuture.when(`
          `data: (data) => Text(data.toString()),`
          `loading: () => CircularProgressIndicator(),`
          `error: (e, s) => SizedBox(),`
        `),`
      `),`
    `);`


**ScopedProvider**
Este es similar a un InheritedWidget, pero con la sintaxis de Riverpod. Para esto tenemos que crear un provider, igual que los demás, pero con el prefix Scoped, cuando trabajamos con ScopedProvider no solemos tener un valor inicial, por lo que en estos casos vamos a implementar un throw, para UnimplementedError();

Tras esto vamos a crear 2 Widgets para mostrar este ejemplo de forma más clara. En esta caso vamos a suponer que tenemos 2 widgets y que queremos pasar cierta información del widget 1 al 2. 

Esto nos va ayudar a poder pasar cierta información de un widget padre a uno hijo. En este caso hemos pasado un valor de HomePage al child que hemos pasado e el ProviderScope, DetailsPage. Tras esto en nuestro DetailsPage, hemos extends de ConsumerWidget y hemos accedido al scopedProvider que habíamos creado para poder mostrar esta información.

Aquí vamos a mostrar la implementacion con código, Primero vamos a crear el scopedProvider:

`final scopedNumberProvider = ScopedProvider<int>((ref) {`
  `throw UnimplementedError();`
`});`


--Tras crear esto, tengo que crear 2 widgets para poder mostrar el funcionamiento de scopedWidget.En el primero voy a hacer un return dentro del Widget de ProviderScope, en donde voy a realizar un overrides de scopedNumberProvder.overrideWithValue(valor que quiero pasar). Aquí también voy a pasar en child, el widget al que quiero enviar la información. 

`class HomePage extends StatelessElement {`
  `HomePage(StatelessWidget widget) : super(widget);`

  `@override`
  `Widget build(BuildContext context) {`
    `return ProviderScope(`
        `overrides: [scopedNumberProvider.overrideWithValue(18)],`
        `child: const DetailsPage());`
  `}`
`}`

--Tras esto en el segundo Widget tengo que realizar lo siguiente. Tengo que crear la variable para hacer el watch de la variable que va a contener el scropedNumberProvider. Tras esto voy a mostrarla en un text. Aquí tenemos el código de esto:

`class DetailsPage extends ConsumerWidget {`
  `const DetailsPage({Key? key}) : super(key: key);`

  `@override`
  `Widget build(BuildContext context, ScopedReader watch) {`
    `final myScopedNumber = watch(scopedNumberProvider);`
    `return Container(child: Text(myScopedNumber.toString()));`
  `}`
`}`


--Tras esto debemos tener en cuenta que en Riverpod vamos a tener acceso a **autodispose** y a **family**, estos son modificadores.

autodispose: Va ser el encargado de realizar un dispose tanto en nuestros Future como en nuestro Stream cuando no lo estemos usando. Para poder usarlos, tenemos que realizar lo siguiente.

`final myFutureProvider = FutureProvider.autoDispose<int>((ref) {`
  `return Future.value(18);`
`});`

`final myStreamProvider = StreamProvider.autoDispose<int>((ref) {`
  `return Stream.value(18);`
`});`

-En cuanto a family, este se usa, de igual forma como un método sobre nuestros Providers. Cuando queremos pasar valores a nuestros providers, para esto vamos a usar el modificador **family**. Para esto tenemos que definir el tipo de dato que vamos a usar, así como tenermos que darle un nombre usando los parámetros, lo hacemos al lado de ref. Tras esto, más tarde cuando estemos accediendo a este, vamos a usarlo como si fuera un método y vamos a pasarle un valor, esto hará que se sumen los valores de lo que ya hemos pasado a nuestro Stream o Future, más el valor que le estamos asignando a family. Esto lo realizamos de la siguiente forma. Este es el código para crearlo:

`final myStreamProvider =`
    `StreamProvider.autoDispose.family<int, int>((ref, familyNumber) {`
  `return Stream.value(18 + familyNumber);`
`});`

--> Tras esto para usarlo, vamos a tener que realizar lo siguiente, debemos pasar el valor que deseamos para el family entre paréntesis como si de un método se tratara:

`final numberStream = watch(myStreamProvider(18));`






-->Recopilación:
-Ahora hemos mostrado **Provider**, este es el encargado de mostrar un valor o un objeto

**StateProvider**, proveé un valor que puede ser cambiado en el widget. Este es muy similar a Provider. también podemos usar watch aquí. También podemos definir el state. Asi como podemos modificar el state de este Provider. Para esto podemos crear funciones o métodos que se encarguen de modificar el valor del state.

**StateNotifierProvider**
Para poder trabajar con StateNotifierProvider, vamos a tener que crear una clase separada, esta se va a encargar de contener los diferentes métodos que vamos a usar en nuestro Provider, así como va a contener el tipo de dato y va a retornar una instancia de dicha clase cuando creemos nuestro StateNotifierProvider. Debemos tener en cuenta cuando trabaamos con StateNotifier que el state es inmutable, por lo que tenemos que modificar el state de una forma inmutable.

**ChangeNotifierProvider** para poder realizar la implementación de este, también vamos a tener que crear una clase aparte que se va a encarga de tener el estado, así como los eventos que vamos a manejar en nuestro ChangeNotifierProvider. Cuando estamos trabajando con ChangeNotifier, debemos recordar que tenemos que llamar a notifyListeners();

**StreamProvider**
Tanto el StreamProvider como Future Provider tienen una implementación casi idéntica que vamos a usar para trabajar tanto con Streams como con Futures, dependiendo de las necesidades de nuestro programa

**FutureProvider**

Tanto el StreamProvider como Future Provider tienen una implementación casi idéntica que vamos a usar para trabajar tanto con Streams como con Futures, dependiendo de las necesidades de nuestro programa


**ScopedProvider**



**--Fin Video--**


**--Tadas Petra | Riverpod**
[link | Riverpod](https://www.youtube.com/watch?v=8qzip8tVmqU)

--Aquí vamos a mostrar los más sencillos para que tras esto podamos usar los más avanzados y sentirnos cómodos. Para la mayoría de las tareas que vamos a crear en nuestros programas no vamos a necesitar usar lo más avanzado del paquete Riverpod.

--Debemos tener en cuenta que para Riverpod, tenemos 3 paquetes que podemos usar:

_-riverpod:_ Este paquete es para Dart, por lo que no necesitamos usar Flutter para trabajar con este paquete, ya que no depende de Flutter
_-flutter_riverpod:_ Este es el paquete básico que necesitamos para poder trabajar con Flutter.
_-hooks_riverpod:_Este paquete es útil cuando sabemos trabajar con flutter_hooks bien, esto nos a va a ayudar a implementar hooks con Riverpod.


-->Aquí vamos a ver flutter_riverpod, este es el básico, es suficiente para trabajar con flutter.

Debemos tener en cuenta que flutter_riverpod, podemos dividirlo entre:

_A-Consumer:_Usado para monitorear y mirar los providers y cambiar la UI en caso que los datos cambien

_B-Providing:_ Aquí tenemos de 2 tipos. Para mantener el state y para proveer datos. En cuanto a mantener el state, vamos a tener:

--ChangeNotifierProvider y StateNotifierProvider.

En cuanto a proveer datos, vamos a usar:
--Provider, Future Provider, Stream Provider, State Provider. Dentro de estos tenemos más, pero estos son los que vamos a usar por ahora.

Debemos tener en cuenta que en ambas categorías podemos tener algunos más, pero estas son las principales opciones con las que vamos a trabajar.

-->Otro punto a tener en cuenta es que para mantener  y manupular el state podemos usar soluciones mutables o inmutables. La recomendada por los desarrolladores más expertos, es inmutable(Esto es el StateNotifier).

--> En el caso de proveer datos, nos basta con Provider, Future Provider y Stream Provider, aunque también vamos a encontrarnos con situaciones en donde nos va a ser de gran utilidad usar State Provider. Aunque en los casos en donde sólo queremos mantener el  state, nos basta con usar State Notifier.  

De esta forma vamos a poder entender de forma más sencilla Riverpod, ya que podemos usar solamente un paquete (Flutter Riverpod), vamos a tener 1 Consumer,  para mantener y modificar el state vamos a tener StateNotifier y para proveer datos vamos a tener 3 principales (Provider, Future Provider y Stream Provider). 


Debemos tener claro que con estos conceptos podemos crear lo que queramos en nuestras aplicaciones en el 99% de las situaciones. 

`En resumen para consumir o monitorear datos vamos a usar Consumer, para mantener o modificar el state ChangeNotifierProvider o StateNofitierProvider(Para una solución inmutable). Para proveer datos Provider, FutureProvider y StreamProvider.`


Tras esto vamos a ir a una aplicación de prueba para mostrar estos conceptos con código.
[link | Github Example Repo](https://github.com/tadaspetra/riverpod_examples)


En este ejemplo vamos a tener diferentes archivos para separar nuestra aplicación. Para empezar debemos tener en cuenta que tenemos que ir al yaml e instalar flutter_riverpod. 

Tras esto vamos a tener 3 archivos diferentes. En Database vamos a tener el Provider, database.dart que está simulando la conexión a una base de datos que nos provee información. Aquí en database estamos proveyendo esa archivo al resto de nuestro programa, gracias a la línea:

`final databaseProvider = Provider<Database>((ref) => Database());`

Esto no va a ser proveído a nuestra UI. Los providers que van a mostrarse o modificar nuestra UI, vamos a tenerlos en providers.dart.

En nuestros providers.dart, aquí vamos a crear los providers, para mostrar datos en la UI. Por ejemplo hemos creado userProvider, que va a ser el encargado de acceder al método getUserdata de nuestra database.dart para mostrar el nombre del usuario. Esto lo estamos realizando desde providers, aunque estamos llamando a un método de nuestra database.dart.

Tras crear este método para mostrar los cambios en la UI, tenemos que usar un Consumer, que va a ser el Widget encargado de consumir los datos para mostrarlos en la UI. El Consumer, nos proveé con un builder function que va a ser la función constructora. Dentro de esta función vamosa  tener watch, para usarlo con el Provider al que queremos hacer watch, después .when  y dentro de este when vamos a tener data, error, loading, para poder crear lo que quremos mostrar en función del estado de la petición a nuestro provider.

**-->IMPORTANTE--**Debemos tener en cuenta que cuando trabajamos con Providers, estamos creando un código más seguro, ya que estamos gestionando y creando la respuesta para las diferentes situaciones a las que puede enfrentrase nuestro codigo.

En lugar de .when, podemos usar .map. Este va a devolvernos el objeto en concreto, en lugar de traernos el contenido de este. Cuando usamos when, nos va a traer el contenido de este objeto. También podemos usar maybeWhen, este va a darnos 2 situaciones para manejar. Cuando tenemos datos y orElse para el resto de la situaciones ya sea esperar los datos o que  tengamos un error.

Aqui hemos estado trabajando con FutureProvider, para proveer datos. Tras esto ahora vamos usar StateNofierProvider. Con este vamos a poder mantener y manipular el state de nuestro programa. 

Para crera un StataNotifierProvider, vamosa crear un StateNotiferPRovder, este tiene que tener una clase como tipo de dato como primer 1 y el tipo de dato que vamos a manejar como tipo de dato 2. Así como tienen que retornar una instancia de una clase. Esta clase va a tener que ser creada, tiene que extends de StateNotifier. Por lo que tenemos que crear dicha clase y dentro de esta crearemos también las diferentes situaciones o eventos que queremos aquí dentro. Aquí tenemos el código al completo para esto:

`final counterController =`
    `StateNotifierProvider<CounterNotifier, int>((ref) => CounterNotifier());`

`class CounterNotifier extends StateNotifier<int> {`
  `CounterNotifier() : super(0);`

  `void add() {`
    `state = state + 1;`
  `}`

  `void subtract() {`
    `state = state - 1;`
  `}`
`}`

--Para mostrarlo en la UI, vamos a usar un Consumer. Cuando estamos trabajando con StateNotifier y vamos a hacer watch, debemos tener en cuenta que con StateNotifier, no estamos trabajando con el controller en sí, si no con el state de este, por lo que tenemos que hacer `return watch(counterController.state)`. Debemos usar .state, esto es importante. Aquí tenemos el código completo:

`       Consumer(`
              `builder: (BuildContext context,`
                  `T Function<T>(ProviderBase<Object, T>) watch, Widget child) {`
                `return Text("Basic: " + watch(counterController).toString());`
              `},`
            `),`


---Anteriormente tan sólo estamos mostrando el valor del contador, tras esto para poder modificar el counter, tenemos que crear un RaisedButton/ElevatedButton y en el onPressed, tenemos que acceder al provider que queramos y realizar la operación deseada, en nuestro caso sería aumentar y disminuir el counter, lo realizaríamos de la siguiente forma:

`context.read(counterController.notifier).add();`
`context.read(counterController.notifier).subtract();`


--> Este state que hemos creado es sencillo de manejar, vamos a mostrar ahora un ejemplo en caso de que el state sea más complejo, en este caso vamos a crear un state asíncrono. Vamos a crear la misma situacion realizar una suma y resta, pero en este caso de forma asíncrona.

Ahora en la clase que creamos para ser retornarda en nuestro StateNotifierProvider, va a tener como tipo de dato de retorno AsyncValue, este tendrá un tipo de dato de retorno. Al usar AsyncValue, nos ayuda a tener más opciones para trabajar en nuestro watch.

En la creación de la clase, en el super, vamos tener AsyncLoading, esto es igual a AsyncValue.loading. Aquí podemos tener data, loading o guard.

**--IMPORTANTE--**Aquí tenemos un problema, no tenemos ninguna referencia a database, para solucionar esto, vamos a usar en el retorno de la clase en nuestro StateNotifierProvider como parámetro ref.read. Ahora podemos crear un Reader dentro de la clase, así sería `final Reader read;` Tras esto vamos a poder usar dentro de los métodos que estamos creando `read(database)`, de esta forma podemos leer en la base de datos. Aquí podmeos crear un método init, que va a ser el encargado de tener el state inicial, dentro de este podemos usar read.initDatabase, para inicializar la base de datos que tenemos en database.dart, de esta forma estaremos inicializando para poder usarla en nuestra clase. Aquí también podemos realizar diferentes operaciones.

Todas estas operaciones son asíncronas, por lo que tenemos que manejarlas con async/await.

**--RECOMENDACION--** Para limpiar y mejorar nuestro código, podemos pasar cuando estamos haciendo ref.read como parátemros de nuestro StateNotifierProvider en el retorno de la clase que vamos a pasar el provider al que vamos a hacer read, así tras esto tan sólo creando la variables que contenga Read, vamos a tener acceso a este provider en concreto. 

Aquí tenemos el código que hemos creado para esto:

`final counterAsyncController =`
    `StateNotifierProvider<CounterAsyncNotifier, AsyncValue<int>>(`
        `(ref) => CounterAsyncNotifier(ref.read));`

`class CounterAsyncNotifier extends StateNotifier<AsyncValue<int>> {`
  `CounterAsyncNotifier(this.read) : super(AsyncLoading()) {`
    `_init();`
  `}`

  `final Reader read;`

  `void _init() async {`
    `await read(databaseProvider).initDatabase();`
    `state = AsyncData(0);`
  `}`

  `void add() async {`
    `state = AsyncLoading();`
    `int count = await read(databaseProvider).increment();`
    `state = AsyncData(count);`
  `}`

  `void subtract() async {`
    `state = AsyncLoading();`
    `int count = await read(databaseProvider).decrement();`
    `state = AsyncData(count);`
  `}`
`}`

--Tras esto para mostrarlo en la UI, vamos a usar un Consumer. Esto lo vamos a drealizar igual que hemos hecho anteriormente pero en el return watch, tenemos que hacer watch de counterAsynccontroller.  Aquí tenemos el código del Consumer:

`            Consumer(`
              `builder: (BuildContext context,`
                  `T Function<T>(ProviderBase<Object, T>) watch, Widget child) {`
                `return watch(counterAsyncController).when(`
                  `data: (int value) {`
                    `return Text("AsyncValue: " + value.toString());`
                  `},`
                  `error: (Object error, StackTrace stackTrace) {`
                    `return Text("error");`
                  `},`
                  `loading: () {`
                    `return CircularProgressIndicator();`
                  `},`
                `);`
              `},`
            `),`

--Tras esto para incrementar y decrementar el counter, tenemos que ir al onPressed del button y ahí vamos a crear lo siguiente para aumentar y decrementar el counter:

`context.read(counterAsyncController.notifier).add();`
`context.read(counterAsyncController.notifier).subtract();`


--Con esto que hemos realizado anteriomente tenemos lo básico para empezar con Riverpod, también debemos tener en cuenta que renemos ciertos modificadores en Riverpod:

**Riverpod modifiers:**
_autodispose_: Esto nos ayuda a hacer dispose automático de un provider.

_family:_ Nos ayuda a pasar datos en nuestros providers. Tenemos que usar un segundo parámetro en nuestro providers, ahora con el nombre del parámetro podemos crear condiciones y más eventos gracias a este. Podemos definir que en caso de tener un String en concreto, que el provider tenga un return de un dato en concreto. Aquí tenemos un ejemplo en donde estamos creando un provider y una condición, en caso de tener el parámetro igual al str vamos a tener un return, si no es así vamos a tener una consulta a la database.dart:

`final userProvider =`
    `FutureProvider.autoDispose.family<String, String>((ref, str) async {`
  `if (str == "Tadas") {`
    `return "Good Tadas";`
  `}`
  `return ref.read(databaseProvider).getUserData();`
`});`


--En la UI, tenemos que pasar una variable como parámetro que en caso de ser igual al str que hemos creado en el provider, vamos a devolvernos lo que hayamos creado para este:

            `Consumer(`
              `builder: (BuildContext context,`
                  `T Function<T>(ProviderBase<Object, T>) watch, Widget child) {`
                `return watch(userProvider("Tadas")).maybeWhen(`
                  `data: (String value) {`
                    `return Text(value);`
                  `},`
                  `orElse: () {`
                    `return CircularProgressIndicator();`
                  `},`
                `);`
              `},`
            `),`




**--FIN DEL VIDEO--**




--Fun with Flutter | Riverpod tutorial--
[link](https://www.youtube.com/watch?v=ttUNVsIl1tM&list=PLjr4ufdmNA4IjEQ6xIv_sQdyBhm2kn1Qv)

La gran ventaja de Riverpod es que nos da libertad para poder realizar cosas que no podemos hacer con Providers, pero debemos tener en cuenta que esta libertad tiene un coste. En ocasiones va a ser dificil saber que widget o qué tenemos que usar en concreto en cada una de las situaciones.


Para explorar las diferentes formas en la que podemos llevar a cabo la misma tarea con Riverpods, vamos a empezar creando una counter app, de 3 formas diferentes. Podemos encontrar el código tanto para esto como para los demás ejemplos en el siguiente repositorio.

[Github Repo](https://github.com/funwithflutter/riverpod_tutorials)

En este caso vamos a crear el mismo counter pero vamos a usar diferentes approach para realizarlo. Vamos a explorar cómo hacer esto con Change Notifier, State Notifier y con State Provider.

El primer ejemplo que vamos a mostrar es con **ChangeNotifier**(mutable), ya que al haber usado Providers, vamos a estar familiarizados con este.

--Aqui estamos extends de ConsumerWidget, esto no es totalmente necesario, pero es una forma de crearlo, al hacer esto, podemos tener en el build de la clase el parámetro ScopedReader watch, que nos va a permitir hacer watch de un Provider para poder manejarlo.

También tenemos que tener en cuenta que cuando estamos creando el Provider, lo estamos haciendo de forma inmutable al declararlo como final y como una variable privada.

**--IMPORTANTE--**
Debemos tener en cuenta que para poder añadir todos nuestros Providers a nuestra aplicación, vamos a tener que usar un ProviderScope como return en nuestra root de la aplicación, este tendrá como child MaterialApp, de esta forma vamos a tener todos nuestos Providers disponibles en todo nuestro programa. Cuando usamos ProviderScope, esto nos da acceso tanto a override como a observers pero esto vamos a verlo más adelante.

Debemos tener en cuenta que estamos creando en estos ejemplos los Providers en el archivo en donde vamos a usarlos, pero no necesitamos realizar esto. Podemos trabajar con un archivo para manejar y tener todos nuestros Providers juntos o podemos crearlos en donde vamos a usarlos, esto depende de nosotros y la forma de organizar nuestros proyectos.

Tras esto para crear los eventos que queremos manejar con este provider, tenemos que crear. Para esto tenemos que crear una clase CounterChangeNotifier, que tiene que extedns de ChangeNotifer. Dentro de esta tenemos que crear el evento increment, debemos tener en cuenta que cuando estamos trabajando con changeNotifier, tenemos que llamar dentro de nuestros métodos a notifyListeners(), para que se actualice en todos los lugares en donde estamos usando esto. 

Tras esto para watch y read el Provider, tenemos que crear dentro de nuestro widget. ref.watch(nombreProvider). Usamos **watch **para observar los cambios y mostrarlo. Hacemos ref.**read **para para poder acceder a increment de este Providers.

Debemos tener en cuenta que el principla problema de ChangeNotifier es que es mutable, lo que en tareas sencillas en aplicaciones pequeñas no es un problema, pero cuando trabajemos en programas más grandes esto nos supone un problema al trackearlo. Debemos tener esto en cuenta, así como tener presente las necesidades que tenemos para trabajar con mutable o inmutable approach. El lugar para usar ChangeNotifier, es cuando no podamos trabajar con un StateNotifier.


**StateNotifier** este es similar al anterior (ChangeNotifier). Aquí no tenemos que usar notifyListener() para actualizar nuestro métodos. También debemos tener en cuenta que cuando estamos creando un StateNotifier. Aquí cuando estamos creando el provider, en StateNotifierProvider<Clase que creamos, Counter>

Debemos tener en cuenta que StateNotifier está creado para que las modificaciones de state se realicen en la clase que se ha creado para ello. Por lo que si nosotros intentamos hacer counter.state (Esto sería acceder al state de nuestro provider, esto nos va a dar un errro o advertencia, ya que al trabajar con StateNotifier queremos evitar esto. Debemos recordar que estamos trabajando con el inmutable approach al trabajar con StateNotifier).

**StateProvider**. Aquí no tenemos un notifier, aquí tan sólo tenemos un state provider. Anteriormente tanto en ChangeNotifierProvider como en StateNotifierProvider teniamos que usar un Notifier (clase en donde manejábamos nuestros eventos).

Aquí en lugar de hacer una llamada a un método, vamos a llamar directamente al state. Por ejemplo anteriormente para incrementar el contador, realizábamos `ref.read(counterProvider).increment()`. Ahora realizamos `ref.read(counterProvider).state++,`

**--IMPORTANTE--**En todos los casos que hemos creado, estamos extends de ConsumerWidget para que sea más ensillo a la hora de mostrar nuestros Providers en la UI, en caso de no hacer esto tendríamos que usar el Widget Consumer, cuando queramos mostrar nuestros Providers en la UI, pero al hacer extends de ConsumerWidget, nos evitamos esto. 


_-->Ahora vamos a tener la siguiente pregunta. Cuándo tenemos que usar ChangeNotifier, StateNotifier y StateProvider?_

-En el caso de ChangeNotifier, este trabaja con un mutable approach, por lo que es mejor para modificar datos ya que tenemos mayor libertar y flexibilidad para hacerlo, pero esto también tiene una parte negativa y es que puede provocar que tengamos fallos al modificar datos sin querer o modificar unas datos pero no otros. El mutable state approach no es malo, pero debemos tener cuidado con este.

-En el caso de StateNotifier, este trabaja con inmutable state. Para poder mostrar esto de una mejor forma, vamos a tener que evitar el tipo de dato de retorno y en su lugar, tenemos que crear una clase encargada para manejarlo. Tras esto vamos a usar la clase como tipo de dato y como retorno. Ahora dentro del CounterStateNotifier, en caso de que queramos modificar este, vamos a tener que crear una variable en la que vamos a asignar el valor a una nueva instancia de la clase pero con un cambiando el valor de este. Ya **NO** podemos acceder directamente al count o cualquier otra variable y modificar el state de forma directa como hacíamos anteriormente con ChangeNotifier. Esto es el **inmutable state approach**


--Ahora vamos a crear más providers dentro de la clase en donde tenemos el StateProvider. Cuando estamos creando providers, tenemos el parámetro ref, este nos permite que podamos realizar diferentes funciones en nuestro providers, gracias a él vamos a poder llamar a otros providers en nuestra aplicación. Cone este ref, vamos a poder hacer watch, read y listen de nuestros Providers.

--Aquí también hemos mostrado como crear providers con otros providers. 
[link | 18:00](https://www.youtube.com/watch?v=ttUNVsIl1tM&list=PLjr4ufdmNA4IjEQ6xIv_sQdyBhm2kn1Qv)



--Riverpod | Reading Providers best practices
[link | Riverpod 2](https://www.youtube.com/watch?v=EtcJsUpvZMc&list=PLjr4ufdmNA4IjEQ6xIv_sQdyBhm2kn1Qv&index=2)

--Aquí debemos tener en cuenta que tenemos diferentes formas de read a provider. tenemos que familiazarnos con estas y saber cuando tenemos que usar cada una de estas, asi como sus peculiaridades. Aquí vamos a centrarnos en las formas estandar de leer los providers. Aunque también podemos trabajar con estos con flutter_hooks pero por ahora vamos a trabajar con las formas más simples, sin usar flutter_hooks.


Aquí vamos a tener el código de una aplicación con Todos creada con Riverpod.

Para poder explorar esta aplicación de forma sencilla, hemos creado comentarios para poder ir directamente a las partes que queremos resaltar. Estos son Method, del 1 al 12.

-En el método 1 vamos a tener un Consumer, para mostrar nuestro provider. Usamos el consumer para consumir nuestro provider y mostrar dentro de este consumer los cambos que vmaos a tener en la UI cuando estemos interactuando con el Provider. El Consumer es un Widget que podemos usar tanto en los statelessWidget como en los statefulWidget. Otra ventaja que tenemos al usar Consumer, es que cuando estamos trabajando con este y tenemos ciertos cambios en nuestra UI debido al Provider, tan sólo el Consumer va a ser el que se reconstruya, el resto del Widget stateless o statefull en donde se encuentre no. Esto nos ayuda a mejorar el rendimiento de nuestra aplicación.

Dentro del método 1 vamos a tener 3 ejemplos diferentes tanto en statelessWidget como en un statefullWidget. Estos van a ser totalmente iguales, la implementación es exactamente igual en ambos tipos de widget.

-Method 2: Aquí estamos extends de ConsumerWidget en lugar de usar stateless o statefull como extends de la clase. En la mayoría de los casos podemos usar un ConsumerWidget. Cuando lo usamos vamos a poder usar un parámetro más en nuestro build, el parámetro WidgetRef ref. Este nos ayuda a poder escuchar los cambios, así como realizar acciones en nuestros widgets. En los casos puntuales en donde necesitamos usar un statefullWidget, en esos caso vamos a usar un Consumer normal.

-Method 3: Aquí estamos usando read sobre el context de nuestro widget. La diferencia entre read y watch. Read es una operación que se realiza una vez, este nos sirve para tener el último valor que tenga el provider. Mientras que watch va a controlar los cambios y en caso de haberlos va a reconstruir la UI en caso de ser necesario. 

La razón para user read en las funciones es que en estos casos, la mayoría de las veces lo que queremos es escuchar y los cambios o escuchar y realizar una acción. Tenemos una regla y es que en caso de estar llamando un método, tenemos que usar read. Podemos usar varias veces read dentro de un mismo método.

-Method 4: Aquí estamos usando ref para acceder dentro de nuestros Providers, estamos usando ref.watch. Debemos tener en cuenta que no podemos usar ref.read dentro de un provider. Ya que dentro de un provider usar read, en estos casos deberíamos considerar usar ChangeNotifier y StateNotifier.

-Method 5: Aquí estamos usando read, para leer el state de un provider, y en función del state, vamos a realizar una acción u otra.

-Method 6: 

-->Aquí estamos mostrando un ejemplo en donde estamos usando el ProviderScope y estamos pasando una lista de  overrides. Podemos crear diferentes ProviderScope a lo largo de nuestra aplicación. Debemos tener en cuenta que ScopedProvider es un tipo de Provider especial que usamos para relizar ciertas acciones en nuestras aplicaciones. Un uso común de este es para evitar tener que pasar argumentos de un Provider.family en el widget tree.

En el caso de la aplicación que estamos creando cada TODO, va a estar envuelto en un ProviderScope y este está usando un ScopedProvider para sobreescribir el valor de este.

Debemos tener en cuent que podemos usar este ScropedProvider como un provider normal que podemos mostrarlo en nuestro Consumer, como el resto de los Providers.


**--Riverpod 3 | FutureProvider, AsyncValue y Error Handing**

[link | Riverpod tutorial 3](https://www.youtube.com/watch?v=2vcjEuIkU0g&list=PLjr4ufdmNA4IjEQ6xIv_sQdyBhm2kn1Qv&index=3)


Aquí vamos a mostrar conceptos importantes de cómo trabajar con FutureProvider y AsyncValue.


**FutureProvider** nos permite trabajar con código asíncrono. Aquí podemos realizar llamadas a una api o a ciertos endpoints para traer datos a nuestra programa. En estas peticiones en lugar de usarun tipo de dato primitivo, vamos a usar como tipo de dato en las llamadas AsyncValue. Un Asyncvalue es algo que nos proveé Riverpod para poder mapear sobre el estado de nuestras respuestas. **Un AsyncValue es una unión**. Las uniones nos da acceso a diferentes claseso a diferentes jerarquía de clases. Los AsyncValues pueden albergar diferentes tipos de clases de datos como son String, int, double, etc...


--Cuando estamos mostrando nuestro FutureProvider, además de when, también vamos a tener acceso tanto a maybeMap como a Maybewhen. Estos pueden ser usados también. maybeWhen tan sólo nos proveé 3 parámetros. Uno para mostrar los datos de nuestras llamada y otro para mostrar cualquier otras situación, esto sería en caso de tener un error o mientras que está cargando los datos. En el caso de maybeMap, vamos a poder realizar un map y tan sólo vamos a tener dos opciones como teníamos en maybeWhen pero con la diferencia que estamos trabajando con un Map. 


--Aquí en nuestro main.dart, hemos realizado un overrides de todoRepoositoryProvider.overrideWithValue(FakeTodoRepository). Esto lo hemos creado para cuando tengamos que realizar testing, pero en esta aplicación no es necesario que realicemos esto.


--En esta aplicación vamos a tener un archivo todo_state.dart dentro de ese vamos a tener inicializados todos los Providers que vamos a tener en nuestra aplicación.

--Aquí estamos usando `StateNotifer<AsyncValue<List<Todo>>>`, en los casos en donde estamos usando esto es debido a que queremos trabajar con valores de tipo Future pero no queremos crear un FutureProvider, de esta forma podemos trabajar con ellos sin la necesidad de crear un FutureProvider. Debemos profunfizar en este tema.

--Tenemos una forma corta de trabajar con AsyncValue cuando estamos accediendo a los diferentes métodos de este. En lugar de crear AsyncValue.data, podemos usar AsyncData, esto se aplica igual cuando tenemos un AsyncValue.error o cuando tenemos un AsyncValue.loading. Tenemos que tener en cuenta cuando nos interesa usar un tipo de sintaxis o la otra.

Aquí hemos estado mostrando como trabajar con **StateNotifier con AsyncValue.**

--Debemos estar consciente de que trabajar con AsyncValue puede ser un poco complicado. 


**ProviderListener**: Es un widget proveído por Riverpod que va a ser el encargado de escuchar los cambios en un Provider. Este es similar a un Consumer, pero este se encarga de escuchar tan sólo los cambios en el Provider. Cuando se han producido cambios en él se reconstruye la UI. El ProviderListener, va a tener un parámetro provider, en el cual tenemos que proveer el provider que queremos que este esté controlando. Tras esto tenemos una función onChange que va a ser en la que nosotros vamos a crear lo que queremos que se muestre cuando se produzca un cambio debido a la modificación o cambios en la UI debido al provider.

Aquí en el onChange podemos vamos a tener diferentes argumentos, en la segunda posición podemos pasar un Statecontroller.


--Riverpod tutorial 4 | Freezed: Unions and Data Classes

[link](https://www.youtube.com/watch?v=U8_Z_O5iC8s&list=PLjr4ufdmNA4IjEQ6xIv_sQdyBhm2kn1Qv&index=4)

Aquí vamos a ver cómo Freezed realza o ayuda a destacar a Riverpod.

Freezed es un code generator para unions/pattern-matching/copy. Aquí vamos a mostrar cómo poder usar y cómo freezed nos va a ser útil como desarrolladores.

Para trabajar con freezed tenemos que añadir el paquete freezed y build runner a las dependencias de desarrollo.

[link | 4:44 | Creando un Todo con Freezed](https://www.youtube.com/watch?v=U8_Z_O5iC8s&list=PLjr4ufdmNA4IjEQ6xIv_sQdyBhm2kn1Qv&index=4)


**--Riverpod Tutorial 5 | Whats neew in version 1.0.0**

[link](https://www.youtube.com/watch?v=cmPexCDz9PA&list=PLjr4ufdmNA4IjEQ6xIv_sQdyBhm2kn1Qv&index=5)


Aquí vamos a ver los cambios que se han producido con el lanzamiento de Riverpod 1.0.0. 

En la repo Riverpod_005 vamos a tener un Tutorial.md, en el cual vamos tener las epxlicaciones de los cambios que se han producido con el lanzamiento de Riverpod 1.0.0. 

--Aquí tenemos la documentación de los cambios que se han producido con el lanzamiento de la versión 1.0.0.
[link](https://github.com/funwithflutter/riverpod_tutorials/blob/main/riverpod_005_version_1.0/Tutorial.md)


**--IMPORTANTE-- Debemos tener en cuenta los cambios que ha sufrido el paquete con el lanzamiento de la versión 1.0.0, para no tener errores o evitar dudas cuando estemos trabajando con este.**


**--Johannes Milke | Riverpod**
[link | Riverpod](https://www.youtube.com/watch?v=8H3bwxxla4Y)

--Aquí vamos a mostrar el funcionamiento de los Providers de Riverpod, también vamos a mostrar los Notifiers y los Modifiers que hay en Riverpod:

--IMPORTANTE-- Vamos a tener el código fuente de este proyecto aquí:
[link](https://github.com/JohannesMilke/riverpod_providers_example)

--Para tener nuestros Providers disponibles en nuestra aplicación, vamos a tener que usar ProviderScope como el root de nuestra aplicación.

Los Providers son la parte más importante de Riverpod. Estos contienen un state y nos deja escuchar el state que este contiene.

La forma más sencilla de definir un Provider es de la siguiente forma:

`final numberProvider = Provider<int>((ref) => 42);` 

Esta es la forma más sencilla que podemos tener un Provider aunque, no podemos modificar su state, tan sólo podemos acceder a él.

Debemos tener en cuenta que la declaración de la variable va a estar de forma global, pero el state de nuestra aplicación va a estar disponible de forma local en el archivo en el que fue creado, en nuestro caso esto es en provider_page.dart

Tras la creacion de este Provider, para mostrarlo en nuestra UI, en este caso vamos a usar un Widget Consumer dentro de nuestro statelessWidget.

Hemos mostrado el mismo ejemplo, pero en lugar de usar un statelesswidget, vamos a usar un ConsumerWidget. Este nos ayuda a poder mostrar de forma más sencilla nuestros Providers. Para esto creamos una variable dentro de nuestro build. Tras esto podemos usar esta variable que contiene nuestro Provider para poder mostrarla en nuestra aplicación.

La diferencia entre Consumer y ConsumerWidget. Es que el Consumer es más optimizado para el rendimiento debido a que sólo este se reconstruirá cuando la UI cambie. Por el contrario cuando usamos un Consumerwidget en lugar de usar un stateless o stateful, esto va a provocar que todo se recontruya cuando tenemos cambios en la UI. Además de esto cuando usamos un ConsumerWidget, vamosa a tener parámetro adicionales en el build, que nos ayudan a hacer watch en nuestros Providers.




**StateProvider**: Cuando trabajamos con stateProvider, tenemos la ventaja de que podemos acceder al state. ESto nos permite tanto mostrar el valor actual del state como modificarlo. Recordemos que con el Provider anterior, no podíamos realizar cambios, tan sólo mostrar el valor que tuviera. Aquí para acceder al state,  tenemos que usar el nombreProvider.state. Debemos tener en cuenta que podríamos hacer `provider.state++`. Pero esto no es recomendable hacerlo. En su lugar tendríamos que crear una variable que va a ser la encargada de hacer el read del provider y tras esto desde esa variables accedemos al state y lo modificamos. Esto quedaría de la siguiente forma.

`final stateProvider = StateProvider<int>((ref) => 0);`

`final provider = context.read(stateProvider);`
`provider.state++;`

**--IMPORTANTE--** Cuando estamos en una pantalla y estamos usando un StateProvider en caso de que queramos mantener el state, lo creamos tal y como hemos hecho en este caso. Pero en caso de que queramos que el state se destruya cuando salgamos de la página o naveguemos a otra, para esto tenemos que usar **autoDispose**. En caso de que nosotros usemos autodispose, así quedaría la creación del Provider:

`final stateProvider = StateProvider.autoDispose<int>((ref) => 0);`




**FutureProvider**: Usamos el FutureProvider cuando tenemos que realizar una petición o una llamada a una API. En este caso hemos creado la función que queremos usar en el FutureProvider, tras esto creamos el FutureProvider y vamos a retornar en este la función que hemos creado. Tras esto para mostrarlo, tenemos que usar el nombre de la variable.when. El when nos va a proporcionar una serie de parámetros que son funciones en la que tenemos que crear las situaciones que queremos mostrar en función del estado de la petición. Estas son data, loading y error. Debemos tener en cuenta que además de tener when, vamos a tener maybeWhen, map, maybeMap y puede que algún método más para trabajar con los FutureProviders.

Aquí hemos usado un ConsumerWidget, dentro del cual hemos creado una variable para hacer watch de nuestro provider. Tras esto, esta variable es la que hemos usado para mostrar los datos.

Debemos tener en cuenta que Riverpod automticamente hace un cache de las peticiones, por lo que en caso de no estar interesados en este comportamiento, tenemos que usar autoDispose para que esto no ocurra. Por ejemplo, en caso de tener una petición a una API para ver el tiempo en una ciudad, esto va a hacer cache, por lo que la siguiente petición, ya tendrá los resultados de las peticiones anteriores, en caso de no estar interesado en esto, tenemos que hacer autoDispose.


**StreamProvider**: Lo usamos para trabajar con Streams, esto es una serie de datos que obtenemos de forma asíncrona. Aquí hemos visto el método buildWhen, que va a ser el encargado de crear las diferentes situaciones en las que se puede encontrar el stream y en el comportamiento que vamos a tener en función de cada una de ellas.


**ScopedProvider**: Creamos un ScopedProvider,en este podemos lanzar un unimplementedError. Este podemos realizar un override de su valor posteriormente. También vamos a usar un buildScroped que va a ser el encargado de contruir lo que vamos a mostrar en nuestro scopedProvider. Aquí estamos trabjando con un operador ternario, para que en caso de tener un value == null, vamos a mostrar nuestro Consumer, en caso de que el value no sea null, vamos a usar un ProviderScope, en este vamos a hacer un override del scopedProvider.



[Johannes Milke | Riverpod 2](https://www.youtube.com/watch?v=vD-I1ARIMnk)
--Aquí vamos a trabajar con los Notifiers. Debemos tener claras las diferencias entre ChangeNotifier y StateNotifier:

**ChangeNotifier **tiene un state mutable, necesita que la UI se refresque de forma manual. Expone el state y es cambiable desde fuera de la clase. Usamos changeNotifier para un state mutable.

**StateNotifer **tiene un state inmutable, el refresh de la UI es automático, no expone el state y no es cambiable desde fuera de la clase. Usamos StateNotifier para un inmutable state.

-->Debemos tener en cuenta que un mutable o inmutable no es mejor uno que otro, pero debemos saber cuando usar cada uno, en función de cómo queremos trabajar en neustro programa.


**ChangeNotifierProvider**: Cuando trabajamos con ChangeNotifier, tenemos que actualizar la UI, tenemos que llamar a notifyListeners para que la UI, se actualice cuando se realiza algún cambio debido a algún método. En todos los notifiers vamos a tener un método dispose, en donde podemos limpiar en caso de que nuestro state sea destruído.


**StateNotifierProvider**: Cuando estamos trabajando con stateNotifier, debemos tener en cuenta que estamos usando un inmutable state. Por lo que no podemos modificar directamente el state. Para poder modificarlo, primero tenemos que crear una clase, que va a servir como modelo para poder modificar nuestra clase ya existente. PAra poder modificar la clase tenemos que crear un método copyWith (Aunque podemos llamarlo de otra forma, pero este es la convención). Tras esto cada vez que tengamos que realizar una modificación del state de nuestra clase, tenemos que usar el método copyWith con las propiedades que queremos modificar.

Con StateNotifier, nuestra UI se actualiza de forma automática, por lo que no tenemos que usar notifyListener para que la UI se actualice.

Debemos tener en cuenta que cuando trabajamos con Notifiers(Cualquier tipo de Notifiers). Tenemos que crear la clase que va a actuar como notifier. Tras esto tenemos que crear el tipo de notifier con el que queremos trabajar, y pasamos la clase que hemos creado para el notifier, como tipo de dato del notifierProvider, así como pasamos una instancia de la clase como el retorno de este notifierProvider.

Para acceder al state, tenemos que hacer stateNotifierProvider.state, esto nos da acceso al state. En caso de querer acceder a los métodos que tenemos en dicho Provider, en ese caso tenemos que hacer stateNotifierProvider, y desde este vamos a tener acceso a los métodos. En ambos casos tenemos que crear una variable que sea la que albergue ambos notifierProvider dentro de ella, y usaremos dicha variable para acceder a los métodos.

Debemos tener en cuenta que este notifier, también contiene el método dispose, en caso de que queramos destruirlo.


--Otra consideración, cuando trabajamos con provider que contenga la palabra state, para hacer watch de estos, tenemos que hacer lo siguiente:

`watch(provider.state);`
 
En caso de no acceder al state, no vamos a estar escuchando los providers, esto aplica para los que llevan el nombre state dentro del nombre del Provider, como **StateProvider **o **StateNotifierProvider**.



**-Riverpod Modifiers**

**-Family Primitive**:Cuando usamos family, esto nos ayuda a pasar cierta información a nuestro Providers, en este caso, usamos `FutureProvider.family<User,String>((ref,username))`. El User es el tipo de dato que queremos de retorno y String es el tipo de dato para la información que queremos colocar dentro. Tras esto, vamos a tener el ref, que esto lo tenemos en todos los providers, pero también vamos a tener que colocar un parámetro adicional que va a representar el tipo de dato que hemos colocado como segundo parámetro en el family. Aquí podemos darle el nombre que queramos, pero debemos tener en cuenta el tipo de dato que hemos asignado a este

-**Family Object Modifier**: Aquí hemos creado una clase, asi como hemos override el == operator y el hashcode. En este caso estamos trabajando con un ejemplo en donde estamos pasando una clase, en lugar de pasar un String o un tipo de dato primitivo. Aquí estamos pasando una clase que hemos creado.

Aquí estamos mostrando como trabajar con un family cuando estamos usando una clase, en lugar de un dato primitivo, además estamos mostrando los datos de la llamada.


**-AutoDispose**: Aquí estamos mostrando los efectos cuando hacemos autoDispose y cuando no lo hacemos en nuestras aplicaciones. Cuando hacemos autoDsipose, el state de nuestra aplicación se destruirá cuando salgamos de esta página. En caso de no usar autoDispose cuando salgamos de la aplicación, esta seguirá con el resultado o el state que queremos mostrar. Debemos tener en cuenta en qué situaciones nos interesa usar cache y cuando no, y en función de esto usar autoDispose o no usarlo.



**Code with Andrea | Flutter state management with Riverpod 1.0.0.**
[link](https://www.youtube.com/watch?v=J2iFYZUabVM)

**--INTERESANTE| BUENA INFO--**Leer el artículo adjunto para mayor comprensión sobre Riverpod.
[link](https://codewithandrea.com/videos/flutter-state-management-riverpod/#what-is-a-widgetref?)

--Debemos tener en cuenta que en el artículo escrito, falta la explicación de ProviderListener. Pero en el vídeo sí tenemos aplicado el ProviderListener.





















































# Flutter hooks
[link | Flutter Hooks | Robert Brunhage](https://www.youtube.com/watch?v=A1DUBgIsCv8&list=PLAdNzr8Sr88RBvzjj3_XQNFvlGRz4HLQX&index=2)


Vamos a mostrar como trabajar con hooks en Flutter. Estos nos van a ayudar de tener que escribir menos código para realizar ciertas tareas en nuestro código. Sobretodo vamos a ver una gran reducción de código en nuestros controllers. Así como también nos ayuda a separar la lógica de nuestra aplicación de nustro UI, para así tener un código más limpio y reutilizable.

Para entender por qué los hooks nos ayudan a crear programas ahorrando código y de una forma más sencilla debemos partir desde los inconvenientes o procesos más tediosos que tenemos que realizar cuando no usamos estos hooks, para así entender el por qué usarlos nos van a facilitar nuestro vida como programadores.

Al trabajar con Flutter hemos trabajado con LifeCycle métodos anteriormente como son iniState y dispose. Estos nos son de gran ayuda pero también tienen ciertos inconvenientes. Uno de los problemas fundamentales que tenemos con estos es que su implementación se encuentra atada a un determinado Widget. Por lo que tenemos que crearlos en cada uno de los widgets en donde necesitamos el uso de estos.

Un ejemplo de esto puede ser un animationController, el cual vamos a tener que iniciar en el initState(), tras esto vamos a tener que cerrarlo o hacer dispose en el dispose(). Incluso puede que tengamos que comprovar si se han realizado cambios usando didUpdateWidget().

Esto no es un problema, el problema es cuando tenemos que replicar esto en numerosos widget. Para crear un animationController con hooks, tan sólo tendríamos que usar **useAnimationController**. Toda la lógica que necesitamos va a estar dentro de este useAnimationController.


--Tras esto vamos a crear un timer usando un StateFullWidget y tras esto vamos a realizar la misma implementación con Hooks.

Esta es la implementación con StatefullWidget:

Para esto tenemos que crear un Timer. Esto lo realizamos de la siguiente forma:
`late Timer _timer;`

Tras esto tenemos que realizar la inicialización en el initState:

  `@override`
  `void initState() {`
    `super.initState();`
    `_timer = Timer.periodic(Duration(seconds: 1), (timer) {`
      `setState(() {`
        `_number = timer.tick;`
      `});`
    `});`
  `}`

--Siempre que usando un Timer, vamos a tener que hacer dispose de este. Así lo hemos realizado:


  `@override`
  `void dispose() {`
    `_timer.cancel();`
    `super.dispose();`
  `}`


--> Tras crear esto, para mostrar el valor del timer, tenemos que realizar lo siguiente, así es como vamos a mostrar el valor del timer en un Text:

  `child: Text(`
            `_number.toString(),`
          `),`


--De esa forma ya tendríamos un Timer creado con un StatefullWidget. Tras esto vamos a crear un timer, pero esta vez usando Hooks.

Para esto vamos a crear un statelessWidget, pero tras haberlo creado, vamos a cambiar el Widget StatelessWidget por el widget HookWidget, esto nos va a permitir trabajar con Hooks.

--Ahora debemos tener en cuenta que los hooks no tienen lifecycle methods, por lo que no tienen ni initState, ni dipose.

-->para etner el valor inicial de nuestro timer, vamos a crear una varibale, esta va a ser una instancia de useState(valor que queremos asignar).

Tras esto, nosotros no podemos usar initState. En lugar de eso vamos a usar el hook, useEffect. Aquí dentro vamos a crear el timer, así como tras esto para hacer dispose de este, lo vamos a hacer con return `timer.cancel();`. Aquí tenemos el código de cómo realizamos esto.

`    useEffect(() {`
      `final timer = Timer.periodic(Duration(seconds: 3), (timer) {`
        `_nummberNotifier.value = timer.tick;`
      `});`

      `return timer.cancel;`
    `});`


Tras esto para mostrarlo en nuestra UI, tenemos que usar dentro del Text, nuestra variable que hemos creado inicialmente. _numberNotifier.value.toString(). De esta forma vamos a mostrar el valor que tiene nuestro timer, creado con hooks.


  `child: Text(`
            `_nummberNotifier.value.toString(),`
          `),`


--Aquí vamos a mostrar el código completo que hemos usado para crear el timer, usando los hooks useState y useEffect.

`class HomePageHook extends HookWidget {`
  `const HomePageHook({Key? key}) : super(key: key);`

  `@override`
  `Widget build(BuildContext context) {`
    `final _nummberNotifier = useState(0);`

    `useEffect(() {`
      `final timer = Timer.periodic(Duration(seconds: 3), (timer) {`
        `_nummberNotifier.value = timer.tick;`
      `});`

      `return timer.cancel;`
    `});`

    `return Scaffold(`
        `appBar: AppBar(`
          `title: Text("Testing Hooks"),`
        `),`
        `body: Center(`
          `child: Text(`
            `_nummberNotifier.value.toString(),`
          `),`
        `));`
  `}`
`}`


--Ahora vamos a crear nuestro propio hook, vamos a crear un custom hook

--> Para esto vamos a tener que usar un statelessWidget, tras crear este, tenemos que cambiar el Widget StatelessWidget, por un HookWidget. Esto es igual a como lo hemos realizado anteriormente. 

El Custom Hook, va a realizar la misma tarea que hemos realiazdo anteriormente con el Timer, pero esta vez con un Custom Hook que vamos a crear, la lógica de este hook la tendremos en un archivo separado del principal. 

Para esto vamos a crear un archivo separado, que va a ser un StatefullWidget.

--Para esto tras definir nuestro statefullWidget, tenemos que crear los siguiente. Vamos a tener que cambiar en StateFullWidget, por Hook<tipo de dato>. Además tenemos que cambiar en el state y en lugar de extends de State, tenemos que hacerlo de HookState<tipo de dato, nombre de clase que hemos creado en el Statefull>.

Tras haber creado esto, ahora tenemos que definir todo  lo que vamos a tener en nuestro Custom Hook. Para esto vamos a tener que crear el initHook (Esto es similar al initState, pero adaptado a nuestro Hook personalizado)

Dentro de este initHook, vamos a crear el estado inicial de nuestro Timer. Tras esto tenemos que hacer dispose del timer que estamos creando. Para hacer esto, tenemos que crear un método dispose, este es exactamente igual al que se usa en cualquier StatefullWidget.

--Debemos tener en cuenta que nuestro build, no va  hacer return de un Widget, este va a tener un tipo de dato de retorno, igual al tipo de dato que queremos retornar en nuestro hook, en este caso va a ser de tipo int.

Finalmente, tenemos que crear una función fuera de nuestro StatefullWidget, que tiene que ser llamado con el prefijo use. Esto lo vamos a usar como convención siempre que estemos creando un hook personalizado. 

Tras esto tenemos que crear un constructor para nuestro infiniteTimer dentro de nuestra clase InfiniteTimer que hace extends de Hook.

Aquí tenemos el código al completo que hemos usado para crear nuestro Custom Hook.


`import 'dart:async';`

`import 'package:flutter/material.dart';`
`import 'package:flutter_hooks/flutter_hooks.dart';`

`int useInfiniteTimer(BuildContext context) {`
  `return use(const _InfiniteTimer());`
`}`

`class _InfiniteTimer extends Hook<int> {`
  `const _InfiniteTimer();`

  `@override`
  `__InfiniteTimerState createState() => __InfiniteTimerState();`
`}`

`class __InfiniteTimerState extends HookState<int, _InfiniteTimer> {`
  `late Timer _timer;`
  `int _number = 0;`

  `@override`
  `void initHook() {`
    `super.initHook();`
    `_timer = Timer.periodic(Duration(seconds: 1), (timer) {`
      `setState(() {`
        `_number = timer.tick;`
      `});`
    `});`
  `}`

  `@override`
  `void dispose() {`
    `_timer.cancel();`
    `super.dispose();`
  `}`

  `@override`
  `int build(BuildContext context) {`
    `return _number;`
  `}`
`}`


--Tras esto tenemos que volver a nuestro main para implementar nuestro Custom Hook. En nuestro main hemos creado un StatelessWidget para mostrar nuestro CustomHook. Para esto tenemos que crear un StatelessWidget y cambiar el Widget StatelessWidget por un HookWidget para poder usar Hooks dentro de este.

Tras esto, tenemos que definir una variable que va a ser la encargada de almacenar una instancia de nuestro useInfiniteTimer. Debemos tener cuidado y crear esta variable dentro de nuestro build, de otra forma no vamos a poder pasar context en neusto hook, debido a que no tenemos context fuera del build y provocará un error.


--Tenemos una gran ventaja cuando usamos Hooks, esta es que una vez que hemos creado un Hook, podemos volver a usarlo en cualquier parte de nuestra aplicación en donde lo necesitemos, y ya no tendremos que volver a crear todo el código necesario para la creación de su funcionamiento base.



