# Null Safety
## Anuncio
A partir de Dart 2.12 o superior, todas las aplicaciones que usen esa versión o superior tenemos que usar Null Safety. 

-Null Safety no ayuda a evitar los errores cuando tenermos un valor null, como cuando nos olvidamos inicializar una variable o dejamos su valor null a propósito.

### Primeros pasos con Null Safety
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604e84b7e8f136025ed909df&lesson=604e852cd7b0e7025d1705b1)

--Otros lenguajes que implementan Null Safety son Kotlin o Swift. Este control nos evita que usemos datos nulos en parámetros de funciones o cuando creamos instancias de una clase. Para permitir que una propiedad o parámetro sea nulo, con null safety tenemos que escribirlo implicitamente usando !. Para permitir que pueda ser nulo un valor tenemos que usar ?. 

--Cuando creamos una clase para evitar errores, tenemos que asignar un valor por defecto, usar required o usar el signo de ? después del tipo de dato de nuestras propiedades. 

-Cuando usamos required en el constructor de una clase, no es necesario usar ? en el tipo de dato. Pero esto nos obliga a tener que asignar valor a los parámetros de nuestras clases cuando las creamos, ya que hemos especificado que será required en el contructor. Además tampoco podremos pasar datos de tipo null.

--Ya no necesitamos usar assert para evitar los valores null, pero podemos seguir usándolos para evitar los valores negativos en nuestras clases con assert.


--Constructores con parámetros opcionales y null safety
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604e84b7e8f136025ed909df&lesson=604e8552d7b0e7025d1705b3)

-Para crear constructores con parametros opcionales, tenemos que asignar un valor por defecto para los parámetros de nuestros constructores.

`void main() {`

`final d = User(name: "pepe", age:18);`
  `print(d.age);`
   
`}`


`class User{`
  `final String name;`
  `final int age;`
  
  `User({ this.name = "Sergio",required this.age});`
`}`

--Un ejemplo usando valores que pueden ser null y además realizando assert a nuestro constructor:

`void main() {`

`final d = User(name: "pepe", age:18, dni: null);`
  `print(d.age);`
  `print(d.dni);`
   
`}`


`class User{`
  `final String name;`
  `final int age;`
  `final String? dni;`
  
  `User({ this.name = "Sergio",required this.age, this.dni}) : assert(age > 18);`
`}`

-Un ejemplo sin usar named parameters en el constructor de nuestra clase y con un parámetro opcional en nuestro constructor. Cuando usamos parámetros opcionales no es necerasio crear ese parámetro en las instancias que creamos con nuestro constructor si no lo deseamos.

`void main() {`

`final d = User("pepe",18);`
  `print(d.age);`
  
   
`}`


`class User{`
  `final String name;`
  `final int age;`
  `final String? dni;`
  
  `User(this.name, this.age, [this.dni]);`
`}`


--Aqui usamos el mismo ejemplo pero con un valor por defecto, en caso de no definir un valor, tomará dicho valor por defecto

`void main() {`

`final d = User("pepe",18);`
  `print(d.age);`
  
   
`}`


`class User{`
  `final String name;`
  `final int age;`
  `final String? dni;`
  
  `User(this.name, this.age, [this.dni = "123"]);`
`}`

--Funciones y Null Safety
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604e84b7e8f136025ed909df&lesson=604e8565d7b0e7025d1705b5)

-Para permitir el retorno en funciones de datos null, tenemos que usar ? después del tipo de dato de la función. En caso de querer usar parámetros en la función que pueden ser null, tenemos que usar ?  después del tipo de dato del parámetro de la función. Cuando estamos accediendo o ejecutando métodos sobre retornos en funciones que pueden ser nulos, tenemos que usar ? en la variable o parámetro que puede ser null antes de usar .para invocar dicho método.

-Aquí tenemos un ejemplo:
`void main() {`

  `print(DateTime.now());`
  `print(getYear(DateTime.now()));`
   
`}`

`int? getYear(DateTime? date){`
  `return date?.year;`
`}`

--También podemos definir los parámetros de nuestra función como opcionales, pero en este caso tenemos que asignar ? como que puede ser null, o tenemos que crear un valor por defecto. 

--ES importante que los valores por defecto de los parametros opcionales tienen que definirse en tiempo de compilación, si usamos uno que se define en tiempo de ejecución como DateTime date = DateTime.now(), esto nos va a provocar un error en nuestra aplicación.


--Casting away nullability
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604e84b7e8f136025ed909df&lesson=604e8578d7b0e7025d1705b7)

--Esto lo usamos cuando estamos seguros que una función o variable nos va a devolver un valor diferente de null, en estos casos usamos !, para indicar que estamos seguros que ese dato no será null.

--Debemos tener cuidado, ya que en caso de usar ! y después en caso de tener un valor null, esto va a provocar un error en nuestra aplicación. Sólo debemos usar ! si estamos seguros que el dato no es null.

-Aquí tenemos un ejemplo:
`void main() {`
  
  `final DateTime? date = getDate(year:2021);`
  
  `print(date!.year);`

`}`

`DateTime? getDate({required int? year}){`
  `return DateTime(year ?? 2021);`
`}`

--También podemos usarlo en la llamada a métodos:

`void main() {`
`  `
  `final DateTime date = getDate(year:2021)!;`
  
  `print(date.year);`

`}`

`DateTime? getDate({required int? year}){`
  `return DateTime(year ?? 2021);`
`}`


--Inicializando las variables con late
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604e84b7e8f136025ed909df&lesson=604e85acd7b0e7025d1705b9)

-Usamos la keyword late antes del tipo de dato, para indicar que no va a ser null y que va a ser inicializado después. Debemos tener cuidado porque aunque no se inicialice este valor, no vamos a tener la advertencia, aunque esto nos provocará un error en tiempo de ejecución que nos dirá que nuestra propiedad no ha sido inicializada.



### Migrando una aplicación a Null Safety 
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=605243a1d7b0e7025d170798&lesson=605243b2d7b0e7025d170799)

-Actualizando dependencias a Null Safety
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=605243a1d7b0e7025d170798&lesson=60525605e8f136025ed90c0b)

