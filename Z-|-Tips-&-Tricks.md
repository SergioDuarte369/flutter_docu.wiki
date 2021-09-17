## Flutter Documentación
[Documentación de Flutter](https://flutter.dev/docs)

## Creando los iconos de un BottomTabBar recorriendo una Lista
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=6001b72fe8f136025ed8f42d&lesson=60035d10e8f136025ed8f487)

## Trabajando con FocusNode
-Aquí estamos trabajando con FocusNode para imprimir mensaje cuando tocamos en el campo de texto o tocamos fuera de esto, para que se ejecute algún tipo de acción

[link - 12:00](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=6022cd62e8f136025ed8fe62&lesson=6022cdaae8f136025ed8fe67)

## Creando una lista de preguntas a partir de una lista de estas para generar un juego quizz con preguntas y respuestas. 
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=6022cd62e8f136025ed8fe62&lesson=6023122ce8f136025ed8fe82)

## Future<void> vs void
-Diferencia entre usar <void> en una función y usar Future<void>. Si necesitamos ejecutar el código después en algún otro lugar usando async, tenemos que crear la función o método como Future<void> en caso de no tener que hacer, nos basta con usar void.
[link - 2:00](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=6022cd62e8f136025ed8fe62&lesson=60243c19e8f136025ed8ff3d)

## Trabajando con List de Map y mostrándo esta lista haciendo Map
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=602455fde8f136025ed8ff48&lesson=60245694e8f136025ed8ff4d)

## Tocando fuera del teclado para cerrarlo en iOS.
Este comportamiento está preestablecido en Android pero no en iOS, por eso debemos relizar esto cuando queramos tener ese comportamiento.

[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=602455fde8f136025ed8ff48&lesson=6025c293d7b0e7025d16fc95)

return Scaffold(body: GestureDetector(onTap:() => FocusScope.of(context).unfocus()))

## Calcular el tamaño de un Widget
### Tamaño de un Widget
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=603d0e1ce8f136025ed904d6&lesson=603d1168d7b0e7025d170129)

-Tengo que definir un globalKey en la clase que vamos a crear. Después tenemos que asignar este GlobalKey a el Widget que deseamos en sus propiedad Key.

-Después tenemos que llamar a nuestro GlobalKey.currentContext.findRenderObject() as RenderBox(). --Esto es para que la respuesta sea de tipo RenderBox().

-Después tenemos que crear una variable de tipo Size. Sería `final Size size = renderBox.size();`. Después de esto podemos hacer un print($size); para mostrar el tamaño del Widget.

-Podemos crear una función de tipo: 
`Size _getTextSize(){`
`final RenderBox renderBox = textKey.currentContext.findRenderObject();`
`final Size size = renderBox.size;`
`return size;`
`}`

-Haciendo esto podemos reutilizarla de forma sencilla en distintas partes de nuestro código. 

## Obtener el tamaño sin un GlobalKey
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=603d0e1ce8f136025ed904d6&lesson=603d139dd7b0e7025d17012e)

-Cuando estamos dentro de un StatefulWidget podemos acceder al context desde cualquier lugar de este StatefulWidget.

-Podemos usar una función así para acceder a nuestro contexto, así como al tamaño de este:

---Esta función siguiente puede causar errores si la ejecutamos en iniState, en ese caso crearemos la segunda función.

`Size getSize() {`
`final RenderBox renderBox = context.findRenderObject();`
`return renderBox.size;`
`}`

--Usando esta función nos aseguramos de no tener fallos si la vamos a llamar desde initState, addPostFrameCallback nos ayuda a evitar dicho error. 
`void getSize() {`
`WidgetBinding.instance.addPostFrameCallback((_) {`
``final RenderBox renderBox = context.findRenderObject();``
`widget.onSizeChanged(renderBox.size);`
`})`
`}`

## Crear una Launch Screen en Android
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604946e6e8f136025ed90868)

## Crear un Launch Screen en iOS
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=6049470ce8f136025ed9086c)

## initialRoute en MaterialApp
Cuando estamos trabajando con named routes, debemos crear nuestra ruta inicial en pages.dart (static const String INITIAL = Routes.ONBOARD). Ese código es aplicado a nuestro proyecto. Después en MaterialApp, tenemos que usar la propiedad initialRoute: Pages.INITIAL. 

--Cuando trabajamos con named routes, no usamos home: para mostrar la primera pantalla, usamos initialRoutes y le pasamos la ruta inicial de nuestra aplicación


## Usando puntos (dots) para mostrar la página en la que estamos
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=60494753e8f136025ed90872)

-Aquí también estamos viendo como trabajar con pageController para manejar nuestras páginas.

-Cuando trabajamos con PageController estamos consumiendo recursos, por lo que debemos hacer dispose cuando ya no estamos trabajando con esta clase.

-Si estuvieramos usando StatefulWidget, tendríamos que hacer dispose en el Widget Stateful. Como estamos trabajando con Provider, tenemos que hacer este dispose en la clase que extiende de PRovider, en este caso OnBoardController, ahí vamos a hacer dispose en caso de estar usando StatelessWidget, ya que al trabajar con provider la clase que extiende o que es de su tipo tiene acceso al método dispose

--Después de este trabajo la animación no es muy fluída por lo que vamos a crear una con mayor fluidez con la ayuda del paquete **dots_indicator**

-Dots indicator nos ayuda a poder crear esto de forma mucho más sencilla

## Instalando Google Fonts
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604a6c39d7b0e7025d170424)

-.También vamos a crear una configuración global para evitarnos tener que estar creando lo estilos en cada lugar en donde queremos usar nuestra fuentes. PAra esto tenemos que crearlo en theme: ThemeData, en nuestro main(Esto tenemos que hacerlo en MaterialApp, puede que tengamos MaterialApp en otra clase que no sea la clase main, debemos tener esto en cuenta).

--Para manejar la lógica de las fuentes, podemos crear un archivo en utils, y después llamar a las variables que hemos creado en este archivo para definir las fuentes que vamos a usar en nuestra aplicación

## Layout Builder
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604a6c96d7b0e7025d17042e)

-Usamos LayoutBuilder, este widget nos ayuda a calcular las dimensiones de la pantalla para evitar tener errores de OverFlow, entre otros tipos de errores. 
LayoutBuilder(builder: (context, constraints){

});

--En la mayoría de casos no será necesario usar el context, por que usaremos _, en caso de no estar interesados en este parámetro. 

--Después gracias al uso de constraint, podemos usar constraints.maxWidth o constraint.maxHeight para calcular la máxima altura o anchura en los parámetros de otros Widgets. 

--**IMPORTANTE**
-En lugares donde los tamaños de la altura o anchura se puedan modificar en la ejecución de la aplicación, como en el caso de teclados que se abren o se cierran, esto puede que no nos ayuda a solucionar el problema. Pero podemos usarlo en otros lugares debido a su importante funcionalidad.

--En estos casos podemos usar MediaQuery para poder definir el tamaño de las variables de forma adecuada.

**final Size size = MediaQuery.of(context).size;**

-Después en el lugar donde queremos usar esta variable que accede a MediaQuery usamos:

height: size.height;

-Usando size.height, así estamos accediendo al MediaQuery de dispositivo para asignarlo a la altura, también podemos usar esto con anchura y más. 

En caso de tener statusBar y un bottomMEnu, tenemos que tener el cuenta el tamaño de estos para poder mostrar correctamente todos nuestros widgets.

En caso de tener estos, tenemos que realizar lo siguiente:
**final MediaQueryData data = MediaQuery.of(context);**
**final padding = data.padding;**

--Después de crear esto, en el lugar donde estoy añadiendo la altura por ejemplo, tendría que realizar lo siguiente:

height: size.height - padding.top - padding.bottom;

--Con esto tendremos solucionado nuestro problema de overflow, cuando aparece el keyboard en pantalla.

## Creando campo de texto para contraseñas.
-Aquí vamos a mostrar y ocultar nuestra contraseña
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604a6ca1d7b0e7025d170430)

## Clases Abstractas
Cuando una función no tiene un cuerpo la creamos como una clase abstracta.

`abstract class AuthenticationRepository {`
  `Future<User> login(String email, String password);`
`}`

--Esto se le conoce como Interface en lenguajes como Java.

## Implementando el patrón Repository
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604aa5fbd7b0e7025d17049c)

-Usando este patrón nos facilita, el cambio al usar un tipo de provider u otro. Esto nos ayuda a realizar migraciones y moficiaciones en la fuente de donde obtenemos los datos.

## Creando una clase para mostrar diálogos
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604b921ee8f136025ed90939)

## Creando una clase para inyección de dependencias
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604b9236e8f136025ed9093b)

## Creando un TabBarView 
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604d1ed6d7b0e7025d17057d)

`class HomePage extends StatelessWidget {`
  `@override`
  `Widget build(BuildContext context) {`
    `return ChangeNotifierProvider<HomeController>(`
      `create: (_) => HomeController(),`
      `builder: (_, __) {`
        `return Scaffold(`
          `bottomNavigationBar: HomeBottomBar(),`
          `body: DefaultTabController(`
            `length: 4,`
            `child: TabBarView(`
              `children: [`
                `Container(`
                  `alignment: Alignment.center,`
                  `child: Text("home"),`
                `),`
                `Container(`
                  `alignment: Alignment.center,`
                  `child: Text("favourites"),`
                `),`
                `Container(`
                  `alignment: Alignment.center,`
                  `child: Text("notifications"),`
                `),`
                `Container(`
                  `alignment: Alignment.center,`
                  `child: Text("more"),`
                `),`
              `],`
            `),`
          `),`
        `);`
      `},`
    `);`
  `}`
`}`


--Aquí tenemos la opción de usar en el bodu DefaultTabController o tenemos que crear el controller como un parámetro de otro Widget.

--También podemos usar en el child del DefaultTabController otro tipo de Widget como child, esto cambiará el posicionamiento del Widget, para permitirnos crear diferentes TabBar en distintas posiciones  de nuestro pantalla.

--Creando un home indicator para nuestro TabBar
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604d1eded7b0e7025d17057f)

--Aquí también estamos usando TickerProviderStateMixin

[link - 2](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604d41efe8f136025ed909af)


[link - 3](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604d41f7e8f136025ed909b1)

--Usando AutomaticKeepAliveClientMixin
[link - 4](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=6061c961d7b0e7025d170ea0)

## Botón que simular ser un campo de texto

[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604e19f0e8f136025ed909c2)

## Creando una lista de categorías de comida en la parte superior de la app
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604e1a10e8f136025ed909c4)

## Usando el Widget AspectRatio
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604e45e6e8f136025ed909cf)

## Widget Hero
-Animaciones cuando estamos navegando a una pantalla
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604e473ee8f136025ed909d3)

-Tags únicas para el Widget Hero
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=60494636d7b0e7025d1703ed&lesson=604e47dae8f136025ed909d5)

## Extension methods
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=6059ede1d7b0e7025d170a0b&lesson=6059edf1d7b0e7025d170a0c)

## Orientación de la pantalla 
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666b4a678a5385f431026&lesson=5ef6b2b7a678a5385f431031)

## Tipo de keyboard
[link](--Tipo de teclado minuto 9  [link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666b4a678a5385f431026&lesson=5ef7e623a678a5385f431079))

## SingleChildScrollView en Formularios
-Usamos este Widget para evitar errores cuando tenemos poco espacio en la pantalla.
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666b4a678a5385f431026&lesson=5ef6b2aca678a5385f43102f)

## Calcular altura de dispositivo
--_**TIP**_ - Cómo tener la altura de nuestro dispositivo

-Minuto 2
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666b4a678a5385f431026&lesson=5ef6b2aca678a5385f43102f)

## Definiendo Constraints para un Container
[link](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666b4a678a5385f431026&lesson=5ef913e8a678a5385f4310a7)

## Widget Form para obtener el valor de los campos de texto, así como realizar validaciones
[link - minuto 6:00](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666b4a678a5385f431026&lesson=5ef91648a678a5385f4310a9)

## Trabajar con DateTime para averiguar la diferencia entre fechas
[link 7:00](https://meedu.app/me/course/5ef66697a678a5385f431025?section=5ef666bfa678a5385f431028&lesson=5fa1f63c0cab4f041ccdc036)
 --Cuando trabajamos con varios tipos de DateTime, podemos usar diferentes métodos que nos proveén este tipo de datos. Usando variable1.difference(variable2); --de esta forma podemos obtener la diferencia entre varias propiedades que deben ser de tipo DateTime

## Creando un model para trabajar con un Map en llamadas a una API

[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f30614414071a44dec5f02f)

## Cómo retornar datos de una clase al navegar entre pantallas GetX.
[link - 6:00](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f3097aeda96d044fb9c2031)

## Retornar datos de una página con GetX
[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f3097e414071a44dec5f052)

## Creando model para un archivo json en nuestra aplicación

[link 4:00](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f3159e614071a44dec5f092)

## Agregando productos a una lista de favoritos
[link - 4:52](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f316af9da96d044fb9c2072)

## Trabajando con listas de elementos seleccionados
--Cuando trabajamos con listas de elementos seleccionados, es preferible trabajar con Maps, ya que es más sencillo añadir y realizar diferentes tareas con estos que con listas.

[link](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f316b38da96d044fb9c2075)

--**IMPORTANTE**
  Cuando creamos un Map vació lo hacemos Map();
  Cuando creamos un lista vacía, lo hacemos [];

--Código de ejemplo:

`  List<Product> _products = [];`
  `List<Product> get products => _products;`

  `//Cuando creamos un Map vació lo hacemos Map();`
  `//Cuando creamos un lista vacía, lo hacemos [];`
  `Map<String, Product> _favourites = Map();`
  `Map<String, Product> get favourites => _favourites;`


## Creando copyWith y explicación
[link 6:00](https://meedu.app/me/course/5f30605c14071a44dec5f02a?section=5f30608014071a44dec5f02b&lesson=5f31bd66da96d044fb9c20cc)

## Tener cuentra al trabajar con ListView
[link](https://www.youtube.com/watch?v=ZnevdXDH25Q&list=PL3wGb9_yWsvJ-QUBbkXvhjhQFRsb4wqbY&index=2)

--Cuando estamos trabajando con ListView.builder, tenemos que asignar una altura a nuestro ListView. En caso de no asignar una altura vamos a tener un error. Esto podemos solucionarlo usando Expanded o usando otro tipo de Widget como padre de nuestro ListView para solucionar este problema.

## Creando un Favourite item
[link - 13:13](https://www.youtube.com/watch?v=-FAiH638BHo&list=PL3wGb9_yWsvJ-QUBbkXvhjhQFRsb4wqbY&index=3)

## Repasando algunos temas avanzandos como la creación de un cliente http para manejar mejor las llamadas y los errores

[link](https://www.youtube.com/watch?v=QT2LFIe794I&list=PL3wGb9_yWsvIM3_ck9s4j5KmB4FoSyq4z)

## Mastering Scroll Animations in Flutter
[link](https://www.youtube.com/watch?v=2KxSCezo1DQ)


## Usando LayoutBuilder and AspectRatio para construir diseños avanzados

[link](https://meedu.app/me/course/5ef8cabea678a5385f431088?section=5efb3b8dad54c101d8cdef6c&lesson=5efb3c10ad54c101d8cdef76)

## Usando SingleProviderStateMixin para crear una animación
-Aquí también vamos a usar un AnimationController, así como implementación de SingleProviderStateMixin

[link](https://meedu.app/me/course/5ef8cabea678a5385f431088?section=5efb3b8dad54c101d8cdef6c&lesson=5efb3c1aad54c101d8cdef78)

## Trabajando con BoxDecoration
-Cuando estamos trabajando con un Botón o cuando estamos en un Container y queremos realizar algún tipo de decoración más avanzada, tenemos que usar el parámetro BoxDecoration, este nos permite realizar mayor personalización que la que podemos crear por defecto en Botones y Container. 

En el caso de estar en un Botón, ya sea de tipo Material o Cupertino. Tenemos que pasar como su hijo un Container y dentro del Container crear el BoxDecoration. Después dentro de este vamos a definir el shape, color o los parámetros que queremos crear para la decoración de este.

[link - 5:50](https://meedu.app/me/course/5ef8cabea678a5385f431088?section=5efb3b8dad54c101d8cdef6c&lesson=5efb3c3aad54c101d8cdef7e)

## Usando el theme para cambiar el color de nuestros - - Scaffold o de algunas partes de nuestra aplicación. En esta caso tan solo hemos moficado el color del Scaffold, pero podemos modificar gran variedad de componentes. Aquí tenemos el código usado para cambiar el color al Scaffold.

[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26187150#overview)

## Inkwell vs Gesture Detector in Flutter

GestureDetector class is very broad. you can detect every type of interaction the user has with the screen or widget using it. it includes pinch, swipe, touch, plus custom gestures.

InkWell has a limited number of gestures to detect but it gives you ways to decorate the widget. you can decorate

colors: splashColor, focusColor, hoverColor...

border: borderRadius,customBorder, ...


They both provide many common features like onTap, onLongPress etc. The main difference is GestureDetector provides more controls like dragging etc. on the other hand it doesn't include ripple effect tap, which InkWell does.

You can use either of them according to your needs, you want ripple effects go with InkWell, need more controls go with GestureDetector or even combine both of them.

--En términos generales podemos decir que Gesture Detector nos ayuda a realizar más acciones como dragging y muchas más. Por el contrario InkWell está más enfocado en actividades ontap pero podemos realizar una mejor decoración en nuestro Widget.


## Tip trabajando con statefulWidgets

--Cuando estamos estamos trabajando con un StatefullWidget  y estamos creando algo dentro del State, por ejemplo estamos creando cómo se verá nuestro widgets. En este punto cuando queremos hacer referencia a las propiedades de nuestro contructor que tenemos en nuestros StatefullWidget y NO dentro de nuestro State, para poder acceder a estas tenemos que usar widget.text o el nombre de la propiedad que hemos creado, pero importante, debemos usar widget. para acceder a las propiedades creadas fuera del State.