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

