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

-