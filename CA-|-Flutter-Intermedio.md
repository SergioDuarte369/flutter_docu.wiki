# Flutter Intermedio
## Validaciones y Performance
-Vamos a ver tips para mejorar la calidad del código, evitar renderizaciones innecesarios y evitar errores al escribir código.

### Asserts 
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604b8446d7b0e7025d1704de&lesson=604fe3bde8f136025ed90a77)

-Cómo realizar validaciones con Asserts para evitar valores nulos u otro tipo de validaciones que queremos evitar.

-Podemos realizar la validación con el cuerpo de nuestro constructor (en clases) o usando :

-Aquí tenemos un ejemplo de cómo realizar asserts en el cuerpo de la función
`class User {`
  `///El tipo de dato del id depende de la base de datos que usamos, cuando usamos NoSQL, normalmente el id suele ser de tipo String`
  `final String id, email, name, lastname;`
  `final DateTime birthday;`

  `User({`
    `required this.id,`
    `required this.email,`
    `required this.name,`
    `required this.lastname,`
    `required this.birthday,`
  `}) {`
    `assert(id != null);`
    `assert(email != null);`
    `assert(name != null);`
    `assert(lastname != null);`
    `assert(birthday != null);`
  `}`
`}`

--Esta es la otra forma de crear las validaciones
`class User {`
  `///El tipo de dato del id depende de la base de datos que usamos, cuando usamos NoSQL, normalmente el id suele ser de tipo String`
  `final String id, email, name, lastname;`
  `final DateTime birthday;`

  `User({`
    `required this.id,`
    `required this.email,`
    `required this.name,`
    `required this.lastname,`
    `required this.birthday,`
  `})  : assert(id != null),`
        `assert(email != null),`
        `assert(name != null),`
        `assert(lastname != null),`
        `assert(birthday != null);`
`}`

-En caso de no cumplir alguna de las validaciones vamos a tener un error que nos dirá que "Failed assertion" en nuestra consola y nos indicará la linea donde se produjo este error

--Podemos mostrar errores personalizados, en lugar de mostrar los errores por defecto, esto nos ayuda a mejorar el manejo y la solución de errores. También podemos pasar varios parámetros para la validación de los errores usando &&

`class User {`
  `///El tipo de dato del id depende de la base de datos que usamos, cuando usamos NoSQL, normalmente el id suele ser de tipo String`
  `final String id, email, name, lastname;`
  `final DateTime birthday;`

  `User({`
    `required this.id,`
    `required this.email,`
    `required this.name,`
    `required this.lastname,`
    `required this.birthday,`
  `})  : assert(id != null,`
            `"Aquí podemos mostrar un mensaje personalizado, en lugar de mostrar el mensaje básico de error"),`
        `assert(email != null && email.contains("@"), "id cant be null"),`
        `assert(name != null),`
        `assert(lastname != null),`
        `assert(birthday != null);`
`}`

[asserts - 2](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604b8446d7b0e7025d1704de&lesson=604fe3c3d7b0e7025d17066c)

-Vamos a realizar validaciones a la hora de crear nuestros Widgets

### Widgets constantes
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604b8446d7b0e7025d1704de&lesson=604ff199d7b0e7025d170680)
-Cuando estamos creando ciertos Widgets, podemos observar que algunos tienen delante la palabra const.
-Reazalizando unas  pruebas, podemos comprobar que estos no se vuelven a renderizar cuando recargamos nuestra aplicación. Esto se realiza para evitar la renderización de forma innecesaria de ciertos Widgets.

--Debemos recordar que en Dart existen 2 tipos de datos inmutables:

-datos de tipo final: Cuyo valor es calculado en tiempo de ejecución. String aleatorio, contador que convertimos a String.

-datos de tipo const: Cuyo valor es asignado en tiempo de compilación. Datos constantes API key, url,etc

--IMPORTANTE-- La compilación se realiza antes que la ejecucion. Cuando usamos datos que se asignan en tiempo de ejecucion, no podemos asignarlos antes. 

--Podemos realizar ciertas pruebas. Si usamos const MyTex(counter.toString());
--> Eso nos va a marcar un error. Si quitamos la palabra const, nos dejará de marcar este error. Esto es debido a lo que explicamos anteriormente de la asignación en tiempo de ejecución vs compilación.

--En lugares donde sabemos que no va a cambiar, podemos usar const para evitar la renderización innecesario de este, así mejoramos el rendimiento. Por ejemplo:
`const Text("Hello World");`

--Widgets de tipo Column, Row, ListView no pueden ser const. 

**TIP**
-Para saber si puedo usar const en un Widget, tenemos que ir a la definición de este y asegurarnos que lleva const en su constructor. Además de esto que el valor que se le asigna, no se realiza en tiempo de ejecución. Si el Widget tiene una función onPressed o similar que tiene un callback, tampoco podemos usar const. Incluso si el Widget puede llevar const, pero su hijo lleva un valor que se asigna en tiempo de ejecución, no podremos usar const. Al igual cuando usamos Widget cuyos valores son calculados en tiempo de ejecución no podemos usar const.

### ValueNotifier
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604b8446d7b0e7025d1704de&lesson=604ffaa1e8f136025ed90a89)

ValueNotifier, usa tipos de datos genéricos. Podemos usar el tipo de dato que queremos. En caso de crear un counter.
`ValueNotifier<int> counter = ValueNotifier(0);`

-Después para modificar el valor, usamos:

`counter.value = counter.value ++;`

-Para imprimir o mostrar el valor, tenemos que usar:
`counter.value`

--Para evitar la renderización innecesaria de nuestra pantalla, no tenemos por qué usar setState. Cuando usamos ValueNotifier, tenemos que usar el Widget, tenemos que usar el mismo tipo de dato que hayamos definido anteriormente:
`ValueListenableBuilder<int>(`
 `builder: (context, int value, widget){`
  `return Text("${counter.value}")`
`}`
`)`

--En caso de querer usar el parámetro child, tengo que definir child de nuestro builder. `child: Row()`. Después tan sólo usando child dentro del builder podré tener acceso al child que he creado en el parámetro. Al crear un widget dentro de child, no podemos volver a re-renderizar lo que hay dentro de este child, que después es llamado en el parámetro Widget. Esto no se vuelve a renderizar, por lo que debemos tenerlo en cuenta a la hora de crear nuestros widgets


--ValueNotifier con un String y otros tipos de datos
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604b8446d7b0e7025d1704de&lesson=604ffaa9e8f136025ed90a8b)

--Cuando trabajamos con List y Maps en ValueNotifier. tenemos que crear una copia  de esta, después modificar la copia y finalmente asignar el valor de la copia modificada a nuestra copia inicial.

`final copy = List<int>.from(data.value);`
`copy.add(number);`
`copy.add(number);`
`data.value = copy;`

### Flutter DevTools

[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604b8446d7b0e7025d1704de&lesson=6050ac3ce8f136025ed90af7)

--Cuando usamos el modo debug es mejor abrir las herramientas devtools en vscode debido a que esto consume menos recursos de nuestro ordenador.

[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604b8446d7b0e7025d1704de&lesson=6050ac45e8f136025ed90af9)

-Aquí vamos a usar los devTools para identificar errores de tipo overflow

[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604b8446d7b0e7025d1704de&lesson=6050ac4ee8f136025ed90afb)

### Simulando Notificaciones y Preferencias del dispositivo
-Creando el código para simular notificaciones
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60577cb4e8f136025ed90e05&lesson=60577cd4e8f136025ed90e06)

-Creando la pestaña para notificaciones
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60577cb4e8f136025ed90e05&lesson=60577d0be8f136025ed90e0a)

-Badges 
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60577cb4e8f136025ed90e05&lesson=60577d18e8f136025ed90e0c)

--SharedPreferences
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60577cb4e8f136025ed90e05&lesson=6057ab79d7b0e7025d17095f)

--**NOTA** -Los paquetes de código que trabajan con código nativo o dependencias nativas son llamados plugins, Los que no paquetes. Cuando instalamos un plugin, tenemos que detener y volver a ejecutar nuestra aplicación para evitar errores.



### Flutter Slivers

[link](https://meedu.app/me/course/5ef20c9215147c7e8a4337bb?section=5ef20ddc15147c7e8a4337bc&lesson=5ef20e3015147c7e8a4337c0)

-Tenemos que definir las dimensiones de los GridView, así como de otros elementos que tienen scroll para evitar errores. Esto también se aplica a los ListView, GridView etc, tenemos que definir sus dimensiones de alguna forma, lo solemos hacer envolviendo en un widget padre y dándole ciertas dimensiones a este.

--El problema cuando estamos trabajando con **ListView **y **GridView **es que no podemos tener varios widgets o varias vistas que compartan el scroll. Esta es la gran limitación de ListView y de GridView. Para paliar este problema, tenemos que trabajar con **Slivers**

--SliverList
[link](https://meedu.app/me/course/5ef20c9215147c7e8a4337bb?section=5ef20ddc15147c7e8a4337bc&lesson=5ef20e5915147c7e8a4337c2)

-Para poder trabajar con Sliver, primero tenemos que definir un CustomScrollView, esto es un scrollview cualquiera que nos ayuda a implementar Slivers en nuestra aplicación. Después dentro de este, tenemos que usar el parámetro slivers y definir los widgets que vamos a usar dentro de este. Tenemos una limitación, todos los Widgets que coloquemos dentro tienen que ser de tipo RenderSlivers.

-Dentro del parámetro sliver, debemos usar Widgets de tipo RenderSlivers. Entre esto Widgets tenemos el SliverLists, dentro de este debemos definir el parámetro delegate. El más sencillo dentro de los delegate es **SliverChildListDelegate**. Dentro de este SliverChildListDelegate, tengo que pasar una lista de los elementos que quiero renderizar. Aquí tenemos el código:

` child: CustomScrollView(`
          `slivers: [`
            `SliverList(`
              `delegate: SliverChildListDelegate([`
                `Container(`
                  `height: 90,`
                  `color: Colors.red,`
                `),`
                `Container(`
                  `height: 90,`
                  `color: Colors.yellow,`
                `),`
                `Container(`
                  `height: 90,`
                  `color: Colors.blue,`
                `),`
              `]),`


--Cuando queremos crear una lista, al igual que antes hacíamos con listView.builder. Para esto tenemos que crear un SliverList dentro del CustomScrolView y después en el parámetro delegate, tenemos que usar SliverChilBuilderDelegate. Aquí tenemos el código.

`            SliverList(`
              `delegate: SliverChildBuilderDelegate((_, index) {`
                `return Container(`
                  `color: Colors.purple,`
                  `margin: EdgeInsets.all(9),`
                  `padding: EdgeInsets.all(15),`
                  `child: Text("Sliver 2: $index"),`
                `);`
              `}, childCount: 36),`
            `)`

--Gracias a los Slivers y a la forma en que son creados podemos tener diferentes listas y elementos que comparten un mismo Scroll ya que están dentro de un mimso scrollView


--SlivierSafeArea y SliverBoxToAdapter
[link](https://meedu.app/me/course/5ef20c9215147c7e8a4337bb?section=5ef20ddc15147c7e8a4337bc&lesson=5ef20e6b15147c7e8a4337c4)

--Cuando hemos creado nuestro SliverList, podemos apreciar que este queda por detrás de nuestro statusBar, esto puede provocar problemas de visualización en nuestra aplicación. Para evitar esto normalmente usamos SafeArea, pero en este caso no podemos usarlo dentro de un CustomScrollView en slivers, por lo que tendremos que sustituirlo por un SliverSafeArea, este es el equivalente a SafeArea. Después a este SliverSafeArea podemos pasar en sliver: SliverList.

-Cuando queremos mostrar un Container dentro de la lista de nuestro CustomScrollView en sliver, u otro Widget entre las listas, en estas ocasiones podemos SliverToBoxAdapter y como child pasar el Widget que queremos mostrar.

Aquí tenemos el código de esto:

`import 'package:flutter/cupertino.dart';`
`import 'package:flutter/material.dart';`

`class HomePage extends StatefulWidget {`
  `const HomePage({Key? key}) : super(key: key);`

  `@override`
  `_HomePageState createState() => _HomePageState();`
`}`

`class _HomePageState extends State<HomePage> {`
  `@override`
  `Widget build(BuildContext context) {`
    `return Scaffold(`
      `body: Container(`
        `width: double.infinity,`
        `height: double.infinity,`
        `child: CustomScrollView(`
          `slivers: [`
            `SliverSafeArea(`
              `sliver: SliverList(`
                `delegate: SliverChildListDelegate([`
                  `Container(`
                    `height: 90,`
                    `color: Colors.red,`
                  `),`
                  `Container(`
                    `height: 90,`
                    `color: Colors.yellow,`
                  `),`
                  `Container(`
                    `height: 90,`
                    `color: Colors.blue,`
                  `),`
                `]),`
              `),`
            `),`
            `SliverToBoxAdapter(`
              `child: Container(`
                `height: 200,`
                `margin: EdgeInsets.all(6),`
                `color: Colors.red,`
                `child: Row(`
                  `children: [`
                    `CupertinoButton(`
                      `onPressed: () {},`
                      `child: Text("Cupertino Button"),`
                    `),`
                    `CupertinoButton(`
                      `onPressed: () {},`
                      `child: Text("Cupertino Button"),`
                    `),`
                  `],`
                `),`
              `),`
            `),`
            `SliverSafeArea(`
              `top: false,`
              `sliver: SliverList(`
                `delegate: SliverChildBuilderDelegate((_, index) {`
                  `return Container(`
                    `color: Colors.purple,`
                    `margin: EdgeInsets.all(9),`
                    `padding: EdgeInsets.all(15),`
                    `child: Text("Sliver 2: $index"),`
                  `);`
                `}, childCount: 36),`
              `),`
            `)`
          `],`
        `),`
      `),`
    `);`
  `}`
`}`


--Para usar lista de tipo grilla. SliverGrid.
[link](https://meedu.app/me/course/5ef20c9215147c7e8a4337bb?section=5ef20ddc15147c7e8a4337bc&lesson=5ef20e7715147c7e8a4337c6)

--Usar SliverGrid.count, es el equivalente de usar GridView.count. Este SliverGrid podemos envolverlo con un SliverSafeArea para evitar que haya partes de este que no sean visibles. Así sería el código..

`        child: CustomScrollView(`
          `slivers: [`
            `SliverSafeArea(`
              `sliver: SliverGrid.count(`
                `crossAxisCount: 3,`
                `crossAxisSpacing: 9,`
                `children: [`
                  `Container(`
                    `color: Colors.red,`
                  `),`
                  `Container(`
                    `color: Colors.orange,`
                  `),`
                  `Container(`
                    `color: Colors.grey,`
                  `),`
                `],`
              `),`
            `),`


--Cuando queremos crear listas tipo grilla de gran tamaño, usábamos GridView.builder. El equivalente en Slivers de esto sería SliverGrid. Aquí tenemos el código para crear este SliverGrid para generar grandes listas de grilla en nuestras aplicaciones.

`            SliverGrid(`
              `delegate: SliverChildBuilderDelegate((_, index) {`
                `return Container(`
                  `color: Colors.orange,`
                `);`
              `}, childCount: 60),`
              `gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(`
                  `crossAxisCount: 3,`
                  `mainAxisSpacing: 4,`
                  `crossAxisSpacing: 4,`
                  `childAspectRatio: 16 / 9),`
            `),`


--Cuando queremos que cada uno de los elementos de nuestra grilla tenga un ancho fijo y que el número de columnas se calcule de forma automática. Para esto tenemos que usar dentro de SliverGrid, en el parámetro gridDelegate, en lugar de usar SliverGridDelegateWithFixedCrossAxisCounter,  este es el que estábamos usando antes, debemos usar  SliverGridDelegateWithMaxCrossAxisExtent y usar el parámetro dentro de este, maxCrossAxisExtent para elegir la dimensión que quiero como ancho para cada uno de los elementos de nuestra grilla. El dispositivo de forma automático creará los elementos que se puedan crear por grilla que serán calculados de forma automática para cada dispositivo. Así quedaría el código.

`            SliverGrid(`
              `delegate: SliverChildBuilderDelegate((_, index) {`
                `return Container(`
                  `color: Colors.orange,`
                `);`
              `}, childCount: 60),`
              `gridDelegate: SliverGridDelegateWithMaxCrossAxisExtent(`
                  `maxCrossAxisExtent: 150,`
                  `mainAxisSpacing: 4,`
                  `crossAxisSpacing: 4,`
                  `childAspectRatio: 16 / 9),`
            `),`


--SliverAppBar
[link](https://meedu.app/me/course/5ef20c9215147c7e8a4337bb?section=5ef20ddc15147c7e8a4337bc&lesson=5ef20e8815147c7e8a4337c8)
 
-Dentro de nuestro CustomScrollView, definimos nuestro SliverAppBar. Para mostrar un appbar en el top de nuestra página. Aquí en nuestra SliverAppBar podíamos realizar diversas actiones antes y trabajar con varios parámetros, pero después de las últimas versiones esto ha cambiado y tenemos que investigar cómo realizar ahora.

--SliverPersistentHeader 
[link](https://meedu.app/me/course/5ef20c9215147c7e8a4337bb?section=5ef20ddc15147c7e8a4337bc&lesson=5ef20ebe15147c7e8a4337ca)

--Usamos SliverPersitentHeader para poder realizar tareas más avanzadas que usando sólo SliverAppBar no podríamos realizarlas.

--Cuando estamos creando un PersistentHeader y queremos crear un SliverPersistentHeader, tenemos que crear una clase para realizar la implementación de la clase SliverHeaderDelegate. Esta clase es abstracta por lo que nosotros tenemos que realizar nuestra propia implementacion. Para esto creamos una clase para nuestro PersistentHeaderDelegate la cual tiene que extender de SliverPersistentHeaderDelegate. Al realizar esta extension tenemos que sobreescribir 4 métodos para realizar nuestra implementación de esta clase abstracta.

-Después para hacer la implementación de la clase que hemos creado, tenemos que pasar en nuestro SliverPersistentHeader en su parámetro delegate: tenemos que pasar una instancia de nuestra clase. En el caso de nuestro ejemplo sería MyPersistentHeaderDelegate.

-Después en nuestro SliverPersitentHeader podemos usar otros parámetros que tenemos en nuestro sliverPersistentHeader, entre otros pinned:true, para dejar fijada nuestro appbar en la aplicación. Aquí vamos a mostrar el ejemplo del código que hemos usado.

`import 'package:flutter/material.dart';`

`class PersitentHeaderPage extends StatefulWidget {`
  `PersitentHeaderPage({Key? key}) : super(key: key);`

  `@override`
  `_PersitentHeaderPageState createState() => _PersitentHeaderPageState();`
`}`

`class _PersitentHeaderPageState extends State<PersitentHeaderPage> {`
  `@override`
  `Widget build(BuildContext context) {`
    `return Scaffold(`
      `body: CustomScrollView(`
        `slivers: [`
          `SliverPersistentHeader(`
            `delegate: MyPersistentHeaderDelegate(),`
            `pinned: true,`
            `floating: true,`
          `),`
          `SliverList(`
            `delegate: SliverChildBuilderDelegate((_, index) {`
              `return ListTile(`
                `title: Text("index: $index"),`
              `);`
            `}, childCount: 90),`
          `),`
        `],`
      `),`
    `);`
  `}`
`}`

`class MyPersistentHeaderDelegate extends SliverPersistentHeaderDelegate {`
  `@override`
  `Widget build(`
      `BuildContext context, double shrinkOffset, bool overlapsContent) {`
    `return Container(`
      `color: Colors.red,`
    `);`
  `}`

  `@override`
  `double get maxExtent => 300;`

  `@override`
  `double get minExtent => 100;`

  `@override`
  `bool shouldRebuild(covariant SliverPersistentHeaderDelegate oldDelegate) {`
    `return true;`
  `}`
`}`


--Vamos a crear algo más complejo con nuestro MyPersistentHeader

[link](https://meedu.app/me/course/5ef20c9215147c7e8a4337bb?section=5ef20ddc15147c7e8a4337bc&lesson=5ef20ec415147c7e8a4337cc)

--Cuando hemos creado una variable y la hemos mostrado dentro del Container que teníamos en nuestro MyPersistentHeaderDelegate, la altura del container ha estado definida por el espacio que ocupaba su child. Para evitar esto y que el container tome todo el espacio disponible, hemos tenido que crar SizedBox.expand como padre de ese Container, de esta forma ahora el espacio tomado por este es igual a todo el espacio que tengamos disponible.

-Ahora hemos creado variables para que en lugar de tener valores quemados en maxExtent y en minExtent podamos tener estas variables para calcular de mejor forma. Después tenemos que dar valor a las variables que hemos creado en nuestra clase cuando estemos creando una intancia de esta en donde queramos usarla.

-Después de haber creado diversas variables necesarias para establecer la altura correcta en nuestro PersistentHeader, vamos a crear dentro del build de la clase en donde lo estamos llamando, tenemos que crear nuestra instancia de MediaQuery. Este mediaQuery lo vamos a crear de la siguiente forma para poder averiguar la altura de nuestro statusBar.

`    final statusBarHeight = MediaQuery.of(context).padding.top;`

-Tras esto vamos a usar esta variable que contiene la altura de nuestro statusBar como una variable dentro de nuestro SizedBox.expand en su parámetro `padding: EdgeInsets.only(top: this.statusBarHeight);`

-Así tendremos la altura de nuestro status bar como padding y evitaremos que este quede detrás de nuestro statusBar. 

-Así quedaría el código después de haber creado esto:

`import 'package:flutter/material.dart';`

`class PersitentHeaderPage extends StatefulWidget {`
  `PersitentHeaderPage({Key? key}) : super(key: key);`

  `@override`
  `_PersitentHeaderPageState createState() => _PersitentHeaderPageState();`
`}`

`class _PersitentHeaderPageState extends State<PersitentHeaderPage> {`
  `@override`
  `Widget build(BuildContext context) {`
    `final statusBarHeight = MediaQuery.of(context).padding.top;`
    `return Scaffold(`
      `body: CustomScrollView(`
        `slivers: [`
          `SliverPersistentHeader(`
            `delegate: MyPersistentHeaderDelegate(`
                `username: "Sergio Duarte",`
                `statusBarHeight: 60,`
                `maxExtentHeight: 300),`
            `pinned: true,`
            `floating: true,`
          `),`
          `SliverList(`
            `delegate: SliverChildBuilderDelegate((_, index) {`
              `return ListTile(`
                `title: Text("index: $index"),`
              `);`
            `}, childCount: 90),`
          `),`
        `],`
      `),`
    `);`
  `}`
`}`

`class MyPersistentHeaderDelegate extends SliverPersistentHeaderDelegate {`
  `final String username;`
  `final double maxExtentHeight, statusBarHeight;`
  `double? minExtentHeight;`
  `final double appBarSize = 60;`

  `MyPersistentHeaderDelegate(`
      `{required this.maxExtentHeight,`
      `required this.statusBarHeight,`
      `required this.username}) {`
    `this.minExtentHeight = this.appBarSize + this.statusBarHeight;`
  `}`

  `@override`
  `Widget build(`
      `BuildContext context, double shrinkOffset, bool overlapsContent) {`
    `return SizedBox.expand(`
      `child: Container(`
        `color: Colors.red,`
        `padding: EdgeInsets.only(top: this.statusBarHeight),`
        `alignment: Alignment.center,`
        `child: Text(`
          `this.username,`
          `style: TextStyle(`
            `color: Colors.white,`
            `fontSize: 36,`
          `),`
        `),`
      `),`
    `);`
  `}`

  `@override`
  `double get maxExtent => this.maxExtentHeight;`

  `@override`
  `double get minExtent => this.minExtentHeight!;`

  `@override`
  `bool shouldRebuild(covariant SliverPersistentHeaderDelegate oldDelegate) {`
    `return true;`
  `}`
`}`


--Vamos a crear un efecto de escalado en el texto del appbar para que se vaya desvaneciendo y que cuando llegue arriba haya desaparecido.

[link](https://meedu.app/me/course/5ef20c9215147c7e8a4337bb?section=5ef20ddc15147c7e8a4337bc&lesson=5ef20ecb15147c7e8a4337ce)

-Para hacer esto vamos a crear una serie de variable para nuestra medidas y usaremos el Widget Opacity para hacer desvanecer el texto. Pero para que a la vez que desaparece se transforme el texto y vaya escalando a menor tamaño, para esto tendremos que envolver el opacity con un Widget Transform.scale. Así quedaría el código hasta el momento:

`import 'package:flutter/material.dart';`

`class PersitentHeaderPage extends StatefulWidget {`
  `PersitentHeaderPage({Key? key}) : super(key: key);`

  `@override`
  `_PersitentHeaderPageState createState() => _PersitentHeaderPageState();`
`}`

`class _PersitentHeaderPageState extends State<PersitentHeaderPage> {`
  `@override`
  `Widget build(BuildContext context) {`
    `final statusBarHeight = MediaQuery.of(context).padding.top;`
    `return Scaffold(`
      `body: CustomScrollView(`
        `slivers: [`
          `SliverPersistentHeader(`
            `delegate: MyPersistentHeaderDelegate(`
                `username: "Sergio Duarte",`
                `statusBarHeight: 60,`
                `maxExtentHeight: 300),`
            `pinned: true,`
            `floating: true,`
          `),`
          `SliverList(`
            `delegate: SliverChildBuilderDelegate((_, index) {`
              `return ListTile(`
                `title: Text("index: $index"),`
              `);`
            `}, childCount: 90),`
          `),`
        `],`
      `),`
    `);`
  `}`
`}`

`class MyPersistentHeaderDelegate extends SliverPersistentHeaderDelegate {`
  `final String username;`
  `final double maxExtentHeight, statusBarHeight;`
  `double? minExtentHeight;`
  `final double appBarSize = 60;`

  `MyPersistentHeaderDelegate(`
      `{required this.maxExtentHeight,`
      `required this.statusBarHeight,`
      `required this.username}) {`
    `this.minExtentHeight = this.appBarSize + this.statusBarHeight;`
  `}`

  `@override`
  `Widget build(`
      `BuildContext context, double shrinkOffset, bool overlapsContent) {`
    `double? headerHeight = this.maxExtent - shrinkOffset;`
    `if (headerHeight < this.minExtent) {`
      `headerHeight = this.minExtent;`
    `}`

    `// double delta --> queremos que delta sea igual a 1 cuando esté extendido pero que sea igual a 0 cuando esté encogido.`
    `final tmp1 = headerHeight - this.minExtent;`
    `final tmp2 = this.maxExtent - this.minExtent;`

    `double delta = tmp1 / tmp2;`

    `return SizedBox.expand(`
      `child: Container(`
        `color: Colors.red,`
        `padding: EdgeInsets.only(top: this.statusBarHeight),`
        `alignment: Alignment.center,`
        `child: Transform.scale(`
          `scale: delta,`
          `child: Opacity(`
            `opacity: delta,`
            `child: Text(`
              `this.username,`
              `// "tmp1: ${tmp1.toStringAsFixed(0)}, tmp2: $tmp2, delta: ${delta.toStringAsFixed(2)}",`
              `style: TextStyle(`
                `color: Colors.white,`
                `fontSize: 36,`
              `),`
            `),`
          `),`
        `),`
      `),`
    `);`
  `}`

  `@override`
  `double get maxExtent => this.maxExtentHeight;`

  `@override`
  `double get minExtent => this.minExtentHeight!;`

  `@override`
  `bool shouldRebuild(covariant SliverPersistentHeaderDelegate oldDelegate) {`
    `return true;`
  `}`
`}`




-Aquí vamos a continuar con la implementación de nuestro SliverPersistentHeader. Crearemos el espacio para mostrar la foto de perfil en el PersistentHeader
[link](https://meedu.app/me/course/5ef20c9215147c7e8a4337bb?section=5ef20ddc15147c7e8a4337bc&lesson=5ef20ed015147c7e8a4337d0)

-Para poder colocar mejor nuestro texto, vamos a envolver nuestro Transform.scale con un Positioned.

-Además queremos que cuando se vaya desapareciendo y haciendo más pequeño, que se transforme a la izquierda la foto de perfil que tenemos en el SliverPersistent

--**TRUCO**:
Para averiguar la anchura de nuestro dispositivo podemos usar lo siguient:
`final double devideWidth = MediaQuery.of(context).size.width;`

-Creamos esta variable para después asignarla a nuestro eje X del OffSet, así se realizá una transformación que moverá nuestro avatar desde el centro a la izquierda, además de reducir su tamaño.

`final double avatarOffSetX =`
        `(delta - 1) * (devideWidth / 2 - avatarSize / 2);`

-Aquí tenemos el código que hemos usado para conseguir ese efecto:

`import 'package:flutter/material.dart';`

`class PersitentHeaderPage extends StatefulWidget {`
  `PersitentHeaderPage({Key? key}) : super(key: key);`

  `@override`
  `_PersitentHeaderPageState createState() => _PersitentHeaderPageState();`
`}`

`class _PersitentHeaderPageState extends State<PersitentHeaderPage> {`
  `@override`
  `Widget build(BuildContext context) {`
    `final statusBarHeight = MediaQuery.of(context).padding.top;`
    `return Scaffold(`
      `body: CustomScrollView(`
        `slivers: [`
          `SliverPersistentHeader(`
            `delegate: MyPersistentHeaderDelegate(`
                `username: "Sergio Duarte",`
                `statusBarHeight: 60,`
                `maxExtentHeight: 300),`
            `pinned: true,`
            `floating: true,`
          `),`
          `SliverList(`
            `delegate: SliverChildBuilderDelegate((_, index) {`
              `return ListTile(`
                `title: Text("index: $index"),`
              `);`
            `}, childCount: 90),`
          `),`
        `],`
      `),`
    `);`
  `}`
`}`

`class MyPersistentHeaderDelegate extends SliverPersistentHeaderDelegate {`
  `final String username;`
  `final double maxExtentHeight, statusBarHeight;`
  `double? minExtentHeight;`
  `final double appBarSize = 60;`

  `MyPersistentHeaderDelegate(`
      `{required this.maxExtentHeight,`
      `required this.statusBarHeight,`
      `required this.username}) {`
    `this.minExtentHeight = this.appBarSize + this.statusBarHeight;`
  `}`

  `@override`
  `Widget build(`
      `BuildContext context, double shrinkOffset, bool overlapsContent) {`
    `double? headerHeight = this.maxExtent - shrinkOffset;`
    `if (headerHeight < this.minExtent) {`
      `headerHeight = this.minExtent;`
    `}`

    `// double delta --> queremos que delta sea igual a 1 cuando esté extendido pero que sea igual a 0 cuando esté encogido.`
    `final tmp1 = headerHeight - this.minExtent;`
    `final tmp2 = this.maxExtent - this.minExtent;`

    `double delta = tmp1 / tmp2;`

    `double avatarSize = delta * 60 * 2;`
    `if (avatarSize < this.appBarSize) {`
      `///En caso que avatarSize sea menor que appBarSize, avatarSize tendrá el valor de appBarSize`
      `avatarSize = this.appBarSize;`
    `}`

    `final double devideWidth = MediaQuery.of(context).size.width;`
    `final double avatarOffSetX =`
        `(delta - 1) * (devideWidth / 2 - avatarSize / 2);`

    `return SizedBox.expand(`
      `child: Container(`
        `color: Colors.red,`
        `padding: EdgeInsets.only(top: this.statusBarHeight),`
        `alignment: Alignment.center,`
        `child: Stack(`
          `alignment: Alignment.center,`
          `children: [`
            `Transform.translate(`
              `///Aquí estaremos posicionando nuestro Circle Avatar para posicionarlo en nuestro Header`
              `offset: Offset(avatarOffSetX, 0),`
              `child: Padding(`
                `padding: const EdgeInsets.all(6.0),`
                `child: CircleAvatar(`
                  `radius: avatarSize / 2,`
                  `backgroundColor: Colors.white,`
                `),`
              `),`
            `),`
            `Positioned(`
              `bottom: 20,`
              `child: Transform.scale(`
                `scale: delta,`
                `child: Opacity(`
                  `opacity: delta,`
                  `child: Text(`
                    `this.username,`
                    `// "tmp1: ${tmp1.toStringAsFixed(0)}, tmp2: $tmp2, delta: ${delta.toStringAsFixed(2)}",`
                    `style: TextStyle(`
                      `color: Colors.white,`
                      `fontSize: 36,`
                    `),`
                  `),`
                `),`
              `),`
            `),`
          `],`
        `),`
      `),`
    `);`
  `}`

  `@override`
  `double get maxExtent => this.maxExtentHeight;`

  `@override`
  `double get minExtent => this.minExtentHeight!;`

  `@override`
  `bool shouldRebuild(covariant SliverPersistentHeaderDelegate oldDelegate) {`
    `return true;`
  `}`
`}`


## Custom Clippers

-Vamos a trabajar con Custom Clippers que nos ayudan a crear mejores y más avanzadas interfaces gráficas para nuestras aplicaciones.

[link](https://meedu.app/me/course/5ef8cabea678a5385f431088?section=5efb3b8dad54c101d8cdef6c&lesson=5efb3bf7ad54c101d8cdef70)

--Aquí vamos a mostrar cómo trabajar con ClipOval y ClipRRect.

-Cuando usamos ClipOval, este crea una zona delimitadora con forma de óvalo, lo que esté dentro de esta será lo que se muestre, lo que quede fuera de esto no se mostrará.

-Cuando usamos ClipOval, cuando tenemos establecido la misma altura que ancho, creará un círculo. Cuando no tenemos la misma altura y anchura. Se adaptará a las medidas para general la circunferencia. Aquí tenemos el código para usar el ClipOval:

`import 'package:flutter/material.dart';`

`class BasicPage extends StatefulWidget {`
  `const BasicPage({Key? key}) : super(key: key);`

  `@override`
  `_BasicPageState createState() => _BasicPageState();`
`}`

`class _BasicPageState extends State<BasicPage> {`
  `@override`
  `Widget build(BuildContext context) {`
    `return Scaffold(`
      `body: SafeArea(`
        `child: Center(`
          `child: ClipOval(`
            `child: Container(`
              `width: 300,`
              `height: 200,`
              `color: Colors.black12,`
              `child: Image.asset("assets/flutter.jpg"),`
            `),`
          `),`
        `),`
      `),`
    `);`
  `}`
`}`


--Cuando usamos ClipRRect, tenemos más opciones en las que podemos asignar diferentes valores de forma más específica que usando ClipOval. Aquí tenemos un ejemplo de código usando ClipRRect:

`import 'package:flutter/material.dart';`

`class BasicPage extends StatefulWidget {`
  `const BasicPage({Key? key}) : super(key: key);`

  `@override`
  `_BasicPageState createState() => _BasicPageState();`
`}`

`class _BasicPageState extends State<BasicPage> {`
  `@override`
  `Widget build(BuildContext context) {`
    `return Scaffold(`
      `body: SafeArea(`
        `child: Center(`
          `child: ClipRRect(`
            `borderRadius: BorderRadius.only(`
              `topLeft: Radius.circular(30),`
            `),`
            `child: Container(`
              `width: 300,`
              `height: 200,`
              `color: Colors.black12,`
              `child: Image.asset(`
                `"assets/flutter.jpg",`
                `fit: BoxFit.cover,`
              `),`
            `),`
          `),`
        `),`
      `),`
    `);`
  `}`
`}`


--**PathLineTo **
[link](https://meedu.app/me/course/5ef8cabea678a5385f431088?section=5efb3b8dad54c101d8cdef6c&lesson=5efb3c04ad54c101d8cdef72)

--Usando ClipPath nos va a ayudar a poder crear diseños más avanzados y personalizados. 

Cuando usamos ClipPath tenemos que definir nuestro parámetro clipper. Para esto tenemos que crear una clase que extienda de CustomClipper, overridelos métodos necesarios y después pasamos una instancia de esta clase al parámetro clipper de nuestro ClipPath. ES importante que tenemos que especifica en CustomClipper<Path> como el tipo de dato.


--Aquí vamos a craer un área de forma triangular con ClipPath
[link](https://meedu.app/me/course/5ef8cabea678a5385f431088?section=5efb3b8dad54c101d8cdef6c&lesson=5efb3c0aad54c101d8cdef74)


--Aquí vamos a realiazar el diseño propuesta para nuestra aplicación de cartelera de cine.

[link](https://meedu.app/me/course/5ef8cabea678a5385f431088?section=5efb3b8dad54c101d8cdef6c&lesson=5efb3c10ad54c101d8cdef76)

--Path arcTo
[link](https://meedu.app/me/course/5ef8cabea678a5385f431088?section=5efb3b8dad54c101d8cdef6c&lesson=5efb3c1aad54c101d8cdef78)

--Aquí vamos a usar arcos en lugar de las líneas para poder diseñar nuestras interfaces.

-Usamos path.arcTo, esto nos permite crear arcos como zonas delimitadoras. Después vamos a agregar el código para ver cómo podemos crear esto.


[link | 17:25](https://meedu.app/me/course/5ef8cabea678a5385f431088?section=5efb3b8dad54c101d8cdef6c&lesson=5efb3c1aad54c101d8cdef78)

-Aquí vamos a crear una animación en la que está girando este triángulo para ir mostrando la imagen del fondo. 

-VAmos a usar también SingleProviderStateMixin para trabajar con las animaciones, así como vamos a crear un AnimationController.

-Por último hemos realizado una optimización sustituyendo nuestro setState por usar un AnimatedBuilder


--artToPoint 
[link](https://meedu.app/me/course/5ef8cabea678a5385f431088?section=5efb3b8dad54c101d8cdef6c&lesson=5efb3c25ad54c101d8cdef7a)

-ArtToPoint nos permite crear un arco dando los puntos.


--Después vamos a crear una figura para crear estilo a bottomNavBar cuando estamos navegando entre distintas categorías.
[link - 12:00](https://meedu.app/me/course/5ef8cabea678a5385f431088?section=5efb3b8dad54c101d8cdef6c&lesson=5efb3c25ad54c101d8cdef7a)


--Curvas de Bezier.
[link](https://meedu.app/me/course/5ef8cabea678a5385f431088?section=5efb3b8dad54c101d8cdef6c&lesson=5efb3c32ad54c101d8cdef7c)

-Usamos las Curvas de Bezier para generar curvatura en nuestros diseños. Para crear Curvas de Bezier necesitamos 3 puntos. P. inicio, punto de anclaje y  un punto final. Podemos tener más de 3 puntos, para esto tendremos varios puntos de anclaje para nuestra Curva de Bezier.

--Vamos a empezar creando curvas cuadráticas. 

Curvas de Bezier-- Continuamos creando la curva cuadrática.

[link](https://meedu.app/me/course/5ef8cabea678a5385f431088?section=5efb3b8dad54c101d8cdef6c&lesson=5efb3c3aad54c101d8cdef7e)

--Cuando nuestro punto de control p1 se encuentra por debajo del punto p0 y p2 tendré una curva hacia dentro. Cuando el valor se encuentra por debajo, la curva será hacia fuera. Debemos tener en cuenta el valor de nuestro punto de control ya que va a ser el que marque la curvatura.

-Vamos a crear también la decoración de forma avanzada para nuestro botón, haciendo uso de BoxDecoration.



--Curvas de Bezier
[link](https://meedu.app/me/course/5ef8cabea678a5385f431088?section=5efb3b8dad54c101d8cdef6c&lesson=5efb3c43ad54c101d8cdef80)

--Aquí vamos a realizar una curva que tenga 2 puntos de control

[link](https://meedu.app/me/course/5ef8cabea678a5385f431088?section=5efb3b8dad54c101d8cdef6c&lesson=5efb4e21ad54c101d8cdef8d)

-Tenemos el código fuente para realizr este tipo de curvas.


## Flutter Isolates
--Debemos conocer el uso de Isolates, así como su aplicación y en qúe situaciones debemos usarlo para mejorar el rendimiento de nuestras aplicaciones.

[link](https://meedu.app/me/course/60b3a3802f67382cf886b81f?section=60b3a399c15bc42cdc40e869&lesson=60b3a3a9c15bc42cdc40e86a)

--Aquí tenemos los modos de ejecución de código en Flutter
[link](https://medium.com/comunidad-flutter/modos-de-ejecuci%C3%B3n-de-c%C3%B3digo-en-flutter-f7941030e3a1)

--Cuando trabajamos con lenguajes como Java, c++, estos son MultiThread, estos pueden compartir un mismo espacio de memoria en comun. Cando trabajamos con Dart, esto no es posible, Dart es single Thread por defecto pero podemos crear más Thread en caso de ser necesario. En dart estos se comunican con messages.

--Usar varios threads nos ayuda a mejorar el flujo y velocidad de nuestra aplicación. 

--AQuí en el primer vídeo vamos a ver diferentes test para probar cuando se bloquea la app al crear una serie de fibonacci. 

También vamos a craer un nuevo Isolate de la forma más sencilla usando compute, para ver cómo mejora el rendimiento de la aplicación al usar Isolates.

--Para usar compute, tenemos que importar el paquete foundation, después tenemos que llamar a la función **compute**<int,int>(), el primer tipo de dato es el dato de entreda, el segundo el dato de salida. Esta función lo único que va a hacer es crear un nuevo isolate para que podamos ejecutar nuestra función. Entre los paréntesis tenemos que llamar a nuestra función. Podemos usar código async para nuestra función para ejecutar el código de forma asíncrona.

La función que pasamos como primer parámetro a compute, tiene que ser una función top level function o static function. En caso de no hacer esto vamos a tener un error en nuestra aplicación.

Ahora cuando implementamos compute, no tenemos errores en la aplicación aunque seguimos realizando las mismas operaciones. Tampoco tenemos retardo en la ejecución de nuestras operaciones.

**--IMPORTANTE--**
--Una Top leve funtion es una función que está definida fuera de una clase. Una función estática es aquella que lleva static keyword en su declaración, esto significa que tendremos la misma instancia a lo largo de la aplicación.

**--IMPORTANTE--**
No debemos imprimir mucho en nuestra consola, esto consume gran cantidad de recursos de nuestros dispositivos.

--Espacios de memoria
[link](https://meedu.app/me/course/60b3a3802f67382cf886b81f?section=60b3a399c15bc42cdc40e869&lesson=60b3a41dc15bc42cdc40e86c)

--Cuando usamos compute o Spawn estamos creando un nuevo espacio de memoria, este va a ser independiente del espacio de memoria que tenemos en nuestra app por defecto, debemos tener esto en cuenta. Cuando ejecutamos datos en diferentes isolates, debemos tener en cuenta que están en diferentes espacios de memoria. Esto es importante recordarlo para evitar errores.



--Isolate.spawn 
[link](https://meedu.app/me/course/60b3a3802f67382cf886b81f?section=60b3a399c15bc42cdc40e869&lesson=60b3a5432f67382cf886b820)

--Vamos a usar compute en conjunción con isolate.spawn para crear nuestro nuevo isolate. 

-isolate.spawn retornar un Future.

-Para crear un isolate, usamos Isolate isolate.
Después usamos Isolate.spawn. Debemos liberarlo en dispose para evitar problemas, para que esté sea liberado cuando ya no sea necesario.

En dispose vamos a realizar isolate.kill();, antes de nuestro super.dispose().

Debemos tener en cuentra que en nuestro spawn, debemos crear en nuestro entryPoint, la función debe ser top level o ser static. Al igual que cuando trabajamos con compute();

--En la mayoría de los casos nos vale con usar Compute, pero cuando necesitamos realizar algo más complejo o pesado, entonces tenemos que usar Isolate.spawn. Esto puede ser usado para traer gran cantidad de datos desde una BBDD u otras tareas que puedan tomar gran cantidad de tiempo.

--Los isolates funcionan de forma similar a los Streams.

Tenemos que crear un ReceivePort. Después en el Isolate.spawn tenemos que hacer _isolate.sendPort.

Después tenemos que crear una variable con una instancia de StreamSubcription. 
StreamSubscription _subscription;

Tras esto asignamos a esta variables al _receivePort.listen. 

Debemos tener en cuentra que en dispose tenemos que cancelar nuestra subcription. _subscription.cancel();

--Cuano vayamos a crear un nuevo isolate, es aconsejable usar. Isolate?.kill() antes de crear uno nuevo cuando realizamos esto dentro de un método. Cuando usamos compute, este por sí sólo se encarga de eliminarse pero cuando trabajamos con isolate.spawn, debemos realizar esto de forma manual. Es recomendable comprobar si existe un isolate anterior para evitar crear varios isolate que al no ser destruídos puedan provocar confusiones y desperdiciar nuestro recursos.


-Después en donde queramos usarlo tenemos que usar sendPort.send();en la función donde queremos enviar los datos a nuestro isolate para tenerlo allí.


-Ios por defecto cuando algo se ejecuta en segundo plano, el sistema operativo pausa ciertas funcionalidades cada cierto tiempo, entre estas están por ejemplo un timer. Sin embargo cuando se trata del GPS, reproductor de música, etc... Esto sí va a seguir reproduciéndose en segundo plano.

-Por el contrario en Android aunque minimice la aplicación y siga en segundo plano, esta va a seguir ejecutando el isolate con nuestro timer (creado para  mostrar el ejemplo).


--Isolate.spawn
[link](https://meedu.app/me/course/60b3a3802f67382cf886b81f?section=60b3a399c15bc42cdc40e869&lesson=60b3a54bc15bc42cdc40e875)


--Ahora vamos a simular que estamos realizando una llamada a una base de datos. Cuando realizamos una tarea demasiado pesada puede conllevar la ralentización de nuestro dispositivo. Para mejorar esto vamos a usar un isolate para realizar nuestra llamada a la base de datos para mejorar el rendimiento de esta.

-Para poder pasar propiedades, tenemos que crear una clase para los arguments de nuestra clase. Por ejemplo esta sería de la siguiente forma.

`class IsolateArguments{`
`final DB db;`
`final SendPort sendPort;`
`IsolateArguments(this.db. this.sendPort);`
`}`

Tenemos que crear esta clase para pasar los argumentos a nuestro Isolate.spawn. Después pasamos como parámetro para los arguments en nuestro isolate.spawn como segundo parámetro. Después para añadir datos a nuestra instancia de db, tenemos que usar dentro de la función entryPoint. arguments.sendPort.add("lala",123). Aquí dentro tenemos que añadir todo lo que queremos a nuestra db. Tras esto tenemos que hacer arguments.sendPort.send("message");
para agregar el mensaje. 


--También vamos a realizar un ajuste para que nuestro isolate.spawn se comporte como un compute();





