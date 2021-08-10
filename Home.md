# Dart 
## Programación orientada a objetos con Dart

### El método main
 Es la raiz de nuestra aplicación. Indispensable para poder correr la aplicación
 `void main() {
 }`


### Método print
Usado para mostrar en consolo cualquier tipo de datos(int,String,List)
`print();`
`print(18);`
`print("Hello World");`

Para imprimir una variable
`print(name);`

Concatenando Strings en un print
`print("${name} ${number} concatenando");`

Para imprimir el tipo de dato de una variable
`print("${name.runTimeType}");`

Pasando condiciones dentro de un print
`print("${4>2?"hola" : "adios"}");`

!!!Podemos imprimir variables sin llaves(Dentro de un print de tipo String) cuando no llamen a un método

`print("$name texto");` -->Esto funciona

`print("$name $number.runTimeType texto");` ---> Esto No imprime correctamente number.runTimeType---> para que lo imprima correctamente tenemos que hacerlo así
`print("$name ${number.runTimeType} texto");`

### Variables
`int number = 18;`
`int number;`  --> En caso de no inicializar una variable Dart le asignará un valor null por defecto
`String frase= "Hola Mundo;`
`bool isOk = true`
---Para tener múltiples líneas en una variable
`String phrase = '''
Hello world $number
Hello world $number
Hello world $number
''';`
---También podemos definir las variables usando:
-var:
---Es mejor la definición de variables indicando el tipo de dato, ya al usar var podemos crear una variable int y después intentar asignarla a otro tipo de dato y nos causará un error. **Es mejor usar el tipo de dato para crear las variables**
`var name;`
`var name = "Pepe;` --> el compilador le asigna el tipo de dato de forma automática

### Variables inmutables
-Cuando creamos una variable de esta forma (int age = 18;) podemos cambiar su valor después haciendo (age = 45;)
---Para evitar que se pueda modificar el valor de una variable después de crearla tenemos que hacerlo de la siguiente manera:
-Usando final al principio de la declaración de la variable
`final int age = 18;`
`var name;`
-NO podemos usar `final var`. Ya que implicitamente al usar final, el compilador de aplica el tipo de dato. 
-SI podemos especificar el tipo de dato.
`final int age = 18;`
-NO podemos crear una variable marcada como final sin usar un valor inicial.
`final int age;` --> Esto estaría mal
-``SOLEMOS usar final cuando el valor se calcula en TIEMPO DE EJECUCION``_.
`final DateTime date = DateTime.now();`
`final date = DateTime.now();`
-USAMOS const cuando el valor no va a cambiar en toda la aplicación. Solemos usarlo para urls o datos inmutables a lo largo de toda la aplicación. Conocemos el valor y sabemos que no va a cambiar.
`const int age = 18;` --> Esto es posible
`const String apiHost = "https://miapi.com";`
`const date = DateTime.now();` --> esto no es posible poruqe DateTime.now() es una asignación en TIEMPO DE EJECUCION- ESto no es posible realizarlo con const

### Variables dinámicas

Variables que pueden modificar su valor a lo largo de la aplicación. Podemos cambiar el valor de la variable, pero una vez que se agina el tipo de dato, no podemos cambiar el valor de la variable a otro tipo de dato.
`var name = "Pepe;`
`name = "Santiago;` --> Esto es correcto
`name = false;`     --> Esto no es Incorrecto

Aquí estamos creando una variable dinámica, a la que podemos asignarle diferentes tipos de datos, así como cambiar el tipo de dato de String a int, sin tener ningún error.
`dynamic myVar = 12;`
`myVar = true;` --> Esto es correcto
`myVar = "Pepe;` --> Esto es correcto
---Con valores dynamic podemos usar todo tipo de datos, incluso lista, pero debemos tener cuidado con los métodos que usamos para evitar errores. NO ES RECOMENDABLE USARLOS
-Los datos DYNAMIC son necesarios por ejemplo para el consumo de una api, ya que cuando hacemos la petición a esta api y usamos una libreria para haceer las peticiones. Esta librería al no conocer el tipo de dato, esto nos va a devolver el tipo de dato como dinámico.
-Cuando realicemos llamados DEBEMOS convertir los datos que recibimos de la llamada a un tipo de dato en específico para facilitar el manejo de estos datos. Al usar el tipo de dato concreto, nos va a permitir acceder a los métodos de cada tipo de dato.

### Nombrando variables
-NO:
---Podemos empezar variables con números
---Podemos usar caracteres especiales al inicio de una variable (Excepto _)

`String name = "pepe";`

---VARIABLES DE VARIAS PALABRAS
-Usaremos camelCase(Recomendado por Dart)
-Usaremos _ entre varias palabras
-Podemos usar números entre palabras o al final.

### Funciones en Dart
Cómo crear una función:
-1-Antes del nombre de la Función indicamos el tipo de dato que va a retornar la función.
-2- Después nombramos nuestra función
-3- Usamos paréntesis, en los cuales definimos los parámetros en caso de haberlos
-4-Usamos llaves para definir el cuerpo de la función

Ejemplo de una Función 
`void printdate(){`
`print(DateTime.now());`
`}`
---Tras crearla tendremos que llamar a esta función en alguna parte de nuestro código, esto lo haremos de la siguiente forma:
`printDate();`

MAS EJEMPLOS DE FUNCIONES:

`int sum(int num1, int num2){`
`int value = num1 + num2;`
`return value;`
`}`

---LLAMANDO esta función con parámetros
(Estamos llamado a la función tras asignarla a una variable)
`int total = sum(10,2);`
`var total = sum(10,2);` --> Podríamos usar var, esto asignaría automáticamente en tipo de dato que estamos retornando en la función como tipo de dato de la variable var
`print("la suma es $total");`

-MAS EJEMPLOS DE FUNCIONES

`int sum(int num1, int num2, String message){`
`print("Sumando");`
`int value = num1 + num2;`
`return value;`
`}`

-LLAMAMOS a la función
`var total  = sum(10,5,"Sumando 10 + 5");`
`print("la suma es $total");`

------En caso de no DEFINIR EL VALOR DE RETORNO de una Función, el compilador le aplicará el tipo de retorno Dynamic. 
-ES RECOMENDABLE siempre especificarlo, void si no retorna nada o el tipo en concreto de lo que retorne.

### Funciones con Parámetros opcionales
-Para crear parámetros opcionales en las funciones tenemos que envolver entre {} los parámetros que quremos convertir en opcionales

`int sum(int num1, int num2, {String message}){`
`print("Sumando");`
`int value = num1 + num2;`
`return value;`
`}`

-Cuando usamos parámetros opcionales, cuando llamamos a la función tenemos que hacerlo de la siguiente forma. Tenemos que escribir el nombre del parámetro, después : y el parámetro en cuestión.
---LLAMANDO A LA FUNCION
`var total = sum(10,5 message: "mensaje");`

-Podemos crear como parámetros opcionales uno, varios o todos los parámetros de la función.
-Esto nos evita tener que crear todos los parámetros de forma obligatoria en la llamada a la función
-Al trabajar con parámetros opcionales NO es importante el orden en que pasamos los parámetros a la hora de llamar a la función
-IMPORTANTE -- Después de escribir parámetros opcionales no puedo escribir nada más detrás del cierre de {} que indica que los parámetros son opcionales

_**---TIP**_
-usar , al final de los parámetros de las funciones, así como de las clases para que se formatee el código de manera automática.

---Función completado con parámetros opcionales
`void printDate({String message, String name});`

-LLAMADA a la función
`printDate(message:"Hola",name: "Antonio");`

---OTRA FORMA DE DEFINIR PARAMETROS OPCIONALES
-USando []
`void printDate([String message, String name]);`
--LLAMADA A LA FUNCION
-Cuando usamos corchetes no es necesario escribir el nombre del parámetro antes de pasarle el valor
-Cuando usamos [] en lugar de llaves, SI es importante el orden de los parámetros, debemos pasarlos en el orden requerido de los parámetros opcionales, caso contrario tendremos un error
`printDate("Hola", "Antonio");`
-Caso especial USANDO []. Al crear una función como esta:
`int sum(int num1, int num2[String message, DateTime date]){cuerpo de la función};`
-En la LLAMADA a la función, tendríamos que hacer lo siguiente. Aunque no queramos pasar el tercer parámetro tenemos que pasar null para evitar errores, ya que usando [], es importante la posición de cada uno de los parámetros en la llamada a la función.
`var total = sum(10,5,null,DateTime.now())`;

-RECOMENDADO usar {} para PARAMETROS OPCIONALES, ya que es más legible en las llamadas y mayor facilidad en la creación sin usar todos los parámetros.

### Clases en Dart
-Crear clases en dart:
-1-Usamos la palabra class
-2-creamos el nombre de la variable, debe ir en mayúsculas. 
-3-Para hacer la clase privada, añadimos _ antes del nombre de la clase. Para que sea pública no añadimos nada delante de esta.
-4-Abrimos {} para crear el cuerpo de la clase.
-5-Usamos notación camelCase para cuando tenemos varias palabras en el nombre de la clase
-6-Definimos las propiedades de la clase dentro de {}
`class Vehiculo {`
`String placa;`
`String modelo;`
`String anio;`
`}`
-Para instanciar la clase usamos:
var myVehiculo = Vehiculo();
-También podemos crearla usando el nombre de clase (Recomendado)
Vehiculo myVehiculo = Vehiculo();
-PAra asignar valores a las instancias de la clase
myVehiculo.placa = "2424XXX";
myVehiculo.modelo = "Ibiza";
myVehiculo.anio = "2020";

-Para asignar los valores de forma más fácil, tenemos que crear un constructor dentro de la clase.
-En el constructor de la clase estamos igualando los parámetros que pasamos en la función con los parámetros que tenemos en la clase. Para ello podemos usar diferentes nombres en los parámetros. O también podemos usar this.placa = placa (placa hace referencia al parámetro y this.placa hace referencia a placa como propiedad de la clase Vehiculo)
`class Vehiculo {`
`String placa;`
`String modelo;`
`String anio;`

`Vehiculo(String placa, String modelo, String anio){`
  `this.placa = placa;`
  `this.modelo = modelo;`
  `this.anio =  anio;`
`};`

`}`

-Crear una instancia de la clase
Vehiculo myVehiculo = Vehiculo("1818XXX","Ibiza","2020");

---Tenemos otra forma más eficiente de crear el constructor de la clase
`Vehiculo(this.placa, this.modelo, this.anio);`
_-Esto es lo mismo que lo que hemos realizado anteriormente usando Vehiculo(this.placa = placa); pero de forma más eficiente_

---Tenemos otra forma más legible para crear el constructor de la clase. Llmada **named constructor** Usando {} envolviendo el los parámetros de las clases. 

Vehiculo({this.placa, this.modelo, this.anio});

-Instanciamos la clase de la siguiente forma:
`Vehiculo miVehiculo = Vehiculo(`
`placa : "1818XXX",`
`modelo : "Ibiza",`
`anio: "2020",`
`);`

---RECOMENDABLE USAR {}  para usar los nombres de las variables y hacer más legible el código.

### Clases en Dart parte 2

-Podemos crear las propiedades de nuestra clase como final para que no se puedan modificar los valores de dichas propiedades.

`class Vehiculo {`
`final String placa;`
`final String modelo;`
`final String anio;`

`Vehiculo(String placa, String modelo, String anio){`
  `this.placa = placa;`
  `this.modelo = modelo;`
  `this.anio =  anio;`
`};`

`}`

--Usando final antes del tipo de dato no podemos modificar después estas propiedades. Solo leerlas.

--Para poder crear variables finales y después poder MODIFICARLAS, haremos uso de un método dentro de la clase que nos devuelva la clase pero con ciertas modificaciones.
Este Método es GENERALMENTE LLAMADO copyWith(){}.
-La aplicación sería de la siguiente forma.

`class Vehiculo {`
`final String placa;`
`final String modelo;`
`final String anio;`

`Vehiculo(String placa, String modelo, String anio){`
  `this.placa = placa;`
  `this.modelo = modelo;`
  `this.anio =  anio;`
`)};`

`Vehiculo copyWith({`
`String placa,`
`String modelo, `
`String anio,`
`}){`
`return Vehiculo(`
`placa: placa ?? this.placa,`
`modelo: modelo ?? this.modelo,`
`anio:anio ?? this.anio,`
`)}`

`}`

-El método copyWith nos devulve una instancia igual de la clase pero modifica los parámetros en caso de que haya cambiado su valor, en caso contrario, nos devuelve el valor que tenía inicialmente en la instancia creada.
-Usamos ?? (null conditional). Esto comprueba si es null la propiedad, si no es null toma el valor del parámetro. En caso de ser null le agrega el valor que tenía inicialmente. Es decir si el valor del parámetro cambia le asigna el valor cambiado, en caso de no haber cambiado, le asigna el valor que tenía incialmente el parámetro.
-Para usar este método, usamos la variables usada para almacenar la instancia original y la igualamos a una instancia que llama a copyWith.
`miVehiculo = miVehiculo.copywith(placa: "0000ZZZ");`
-Haciendo esto vamos a tener la misma instancia que teníamos inicialmente, pero con el parámetro de placa modificado.

---IMPORTANTE. Cuando las propiedades son final, tenemos que crear el método copyWith para poder modificar alguno o todas las propiedades dentro de dicha clase.

### Clases Abstractas en Dart
-Las clases abstractas no pueden ser INSTACIADAS, unicamente pueden ser HEREDADAS.
-Las clases abstractas pueden tener método sin un cuerpo
-Generalmente cuando una clase es abstracta, lo ideal es que los métodos no tengan ningún cuerpo para que las clases que hereden de esta puedan implementar su uso de este método. Después cuando vayamos a hacer la implementación de esta clase Abstracto tenemos que usar el keyword `implement`. Para implementar los métodos tenemos que hacer `@override` de los métodos de la clase padre abstracta.
-Una clase puede implementar `(implements) n` cantidad de clases
-En JAVA usamos interface para crear interfaces, en Dart esto se consiguen haciendo lo siguiente
`abstract class AuthenticationRepository{}`

-Para crear una clase abstracta, tenemos que añadir el keyword `abstract `delante de `class`
-Ejemplo
`abstract class Vehiculo {}`


[Clases Abstractas en Dart](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=5fbc0e64e8f136025ed8e2ac&lesson=5fc1943fe8f136025ed8e4d3)

### Sobreescribiendo el método toString
-Este método pertenece a la clase padre de todas las clases en Dart. **La clase padre es Object();**
-Esta nos ayuda a convertir en String diferentes tipos de datos como int, double,etc.
---Toda instancia, toda clase tiene una super instancia que hereda de Object(). Por esto tenemos toString() por defecto sin crearlo
-Los bol, int ,etc... sobreescriben el método toString de la clase Object().
---Nosotros también podemos sobreescribir el método toString de la siguiente forma:

@override (usamos esta anotación para sobreescribir la clase padre)

-Los haríamos de la siguiente forma:
@override 
String toString(){
 return "lalala";
}
-Usándolo para mostrar el contenido de nuestra clase
@override 
String toString(){
return """
placa: $placa,
marca: $marca,
anio: $anio
""";
}

### Mixins 
-Los Mixins son una forma de reutilizar código de una clase en múltiples jerarquías de clase.

[Mixins](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=5fbc0e64e8f136025ed8e2ac&lesson=5fc1944cd7b0e7025d16e12e)
[Mixin Medium](https://medium.com/comunidad-flutter/dart-qu%C3%A9-son-los-mixins-5f2ab880a4ce)

Los mixins son definidos implícitamente a traves de declaraciones de clase ordinarias:

`class Walker {`
  `void walk() {`
    `print("I'm walking");`
  `}`
`}`

Para evitar que el mixin sea instanciado o extendido, puedes definirlo así:

`abstract class Walker {`
  `// This class is intended to be used as a mixin, and should not be`
  `// extended directly.`
  `factory Walker._() => null;`

  `void walk() {`
    `print("I'm walking");`
  `}`
`}`

Para usar un mixin, use la palabra clave with seguido de uno o más nombres de mixin:

`class Cat extends Mammal with Walker {}`

`class Dove extends Bird with Walker, Flyer {}`



### Modificadores acceso en clases de Dart
-Para convertir en privada una clase, usamos _ antes del nombre de la clase.
-Cuando usamos clases privadas sólo podemos instancar dicha clase dentro de ese archivo
-También podemos convertir en _ privadas alguna propiedad dentro de una clase en donde tenemos propiedades públicas.
---CREANDO E INICIALIZANDO una clase privada con una propiedad privada
-Aquí no puedo usar final en kilometraje, ya que si lo hiciera no podría inicializar la variable de la forma que necesitamso hacerlo

class _Vehiculo{
final String placa;
final String marca;
int _kilometraje;
}

_Vehiculo({
this.placa,
this.marca,
int kilometraje
}){
this._kilometraje = kilometraje;
}

---VAMOS a instanciar nuestra clase
_Vehiculo miVehiculo = _Vehiculo(
placa: "1818XXX",
marca: "ibiza",
kilometraje : 0
)

---Podemos usar la propiedad _kilometraje dentro de la misma clase. Por ejemplo podrías crear una método y usar la propiedad _kilometraje dentro de ella.
---Aquí si quisiéramos crear el método como privado, tan sólo tendríamos que añadir _enNuevo(). Y nuestro método sería privado y no podríamos acceder a él desde fuera de la clase en donde fue creada
`bool esNuevo(){`
`return _kilometrajo == 0;`
`}`

--Aquí vamos a usar el método que hemos creado
print("es nuevo ${miVehiculo.esNuevo()}");

### Estructuras de control en Dart
-Creamos un if (condicional) y dentro la condición creamos una condición que en caso de cumplirse se ejecutará lo que esté dentro de los {}

`if(number < 1){`
 `print("HOLA");`
`}`

-Creamos if else. En caso de no cumplirse la primera condición se ejecuta la segunda parte del condicional

if (number < 1){
  print("HOLA");
} else {
  print("ADIOS");
}

-Podemos añadir más condiciones con if, else if (podemos crear tantos como necesitemos), en último lugar creamos else 
if (number > 1 ){
print("HOLA");
} else if (number == 0){
print("Como estas");
} else {
print("ADIOS");
}


---Bucles while y do-while
-Estos ejecutarán algo mientras que se cumple la condición que le asignemos al while, cuando no se cumpla dejarán de ejecutarse.
while(i < 18){
print(i);
i++;
}

-Tenemos que tener cuidado, si no aumentasemos el valor de i, en while entraría en un bucle infinito, y nunca saldría de esa condición.

---Bucle do-while. Este se ejecuta al menos una vez. A diferencia de while que puede que nunca se ejecute.

do{
print(i);
i++;
} while(i < 10);

---Bucles For
-Usamos los bucles for para recorrer una lista. También podemos usarlo para recorrer un String.

`for (int i = 0; i < name.lenght; i++){`
`print(name[i])`
`};`

-Esto aplica igual para listas. Aquí vamos a recorrer la lista
`List<int> numbers = [1,2,3,4,5,6];`

`for (int i = 0; i < numbers.lenght; i++){`
`print(numbers[i])`
`};`

-Vamos a recorrer la lista de forma invertida
`List<int> numbers = [1,2,3,4,5,6];`

for (int i = numbers.length - 1; i >= 0; i--){
print(numbers[i]);
}

---También podemos usar forIn para iterar sobre una lista
for(int item in numbers){
print(item);
}

---También podemos iterar usando forEach

numbers.forEach((int item){
print(item);
})

---Función Anónima. En el forEach estamos viendo un caso de función anónima, eso es una función dentro de otra función la cual no tiene nombre
-Así crearíamos una función anónima dentro de nuestro forEach((_Esto serían los parámetro de la funición anónima_){
_Aquí tendríamos el cuerpo de la función anónima_
});


---Break y Continue
-Break dentendrá la ejecución de nuestro programa.
`List<int> numbers = [1,2,3,4,5,6];`

`for(int i = 0; i < numbers.length; i++){`
`print(numbers[i]);`
`if(numbers[i] == 28){`
`break;`
`}`
`}`

print("FIN");

-Continue, hará que la ejecución del programa continúe, en lugar de forzar a la salida del bucle

`for(int i = 0; i < numbers.length; i++){`
`print(numbers[i]);`
`if(numbers[i] % 2 != 0){`
`continue;`
`}`
`}`

---Switch case
-Switch es equivalente a hacer un gran número de else if, en un if else.
if(action == "OPEN"){
} else if(condicion){
}else if(condicion){
}else if(condicion){
}else{
}

-Esto podemos hacerlo de forma más fácil con un Switch:

switch(action){
case "OPEN":
//aquí escribimos la acción
  break;
case "CLOSE":
//aquí escribimos la acción
  break;
case "SEND":
//aquí escribimos la acción
  break;
case "SWITCH-OFF":
//aquí escribimos la acción
  break;
default:
//aquí escribimos la acción por defecto
}


---El operador Ternario

//condition ? expresion1 : expresion2;

`double price = isFree ? 0.00 : 9.99;`

-También podemos encontrarnos un operador ternario dentro de otro operador ternario, aunque es algo poco común.

`double finalPrice = day == 1 ? (normalPrice/2 < minPrice ? minPrice : normalPrice/2) : normalPrice;`

### Fechas en Dart
-Tenemos la clase DateTime para trabjar con fechas en Dart.

`DateTime currentDate = DateTime.now();`

`print(currentDate);`

-Para acceder al año

`int year = currentDate.year;`
`int month = currentDate.month;`

--IMPORTANTE. Los meses en Dart comienza en 1, en otros lenguajes como Java o Javascript comienzan en 0

-La clase DateTime tiene gran cantidad de propiedades y funciones. Para más info 
[Fechas en Dart](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=5fbc0e64e8f136025ed8e2ac&lesson=5fc193ace8f136025ed8e4c9)

### Funciones Lambda
-Las funciones lambda nos permite simplificar la creación de funciones. Nos permiten ahorrarnos las llaves y la palabra return y sustituirlo por =>

-Ejemplo de una función lambda
int getCurrentYear() => DateTime.now().year;
-Este sin usar lambda sería así:
int getCurrentYear(){
return DateTime.now().year;
}

### Comentarios en Dart.
-Comentarios de una sóla línea
//nuestro comentario en una línea
-Comentarios en varias líneas
/*
Esto sería un comentario en varias líneas
*/

-Usar comentariso para dar una descripción sobre una función o método. Para documentar esto usamos ///
--Esto es un comentario de documentación
/// Suma de dos números
`void sum(){`
`print(9+9);`
`}`

/// suma de dos números
///para documentar los parámetros de la función usamos[variable] 
///
///si dejamos un /// vacío vamos a tener un salto de línea en la documentación
///en caso de tener parámetros opcionales también usamos [] ///para documentarlos
/// [num1] y [num2] deben ser los números enteros a sumar
///[return] la suma de [num1] [num2] como un entero
`void sum(int num1, int num2, {bool isGreat}){`
`print(int1+int2);`
`}`

### Operador de acceso condicional
-Esto es usar ? en instancias que nosotros podemos pensar que tendrán un valor de null, para evitar tener errores en tiempo de ejecución.
Usando ? evitamos el error en tiempo de ejecución

---Ejemplo de uso
-Aquí estaríamos declarando una variable basándonos en la edad de un animal pero en caso de estar creadas esa variable  y para evitar un error en la ejecución de la aplicación, haríamos usado dee operador de acceso condicional
`int age = animal?.age;`

---Otro ejemplo
-Gracias a usar el operado de acceso condicional vamos a evitar que tengamos un error en tiempo de ejecución, ya que dicha variable es null
`DataTime currentDate; ` --> Esto es null, al no estar inicializado

`currentDate?.isAfter(DateTime(2020,10,1));`


### Herencia en Dart
-Cuando una clase hereda de otra clase, esto le otorga a la clase hija el acceso a las propiedades y métodos de la clase padre
-Para realizar herencia en Dart usamos el keyword extends.
-Dart no soporta herecia multiple, una clase sólo puede extends de otra clase, NO de varias clases.

[Herencia en Dart]( https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=5fbc0e64e8f136025ed8e2ac&lesson=5fc1942fe8f136025ed8e4d1)

### Listas en Dart
-Creando listas en Dart
--Aquí estamos inicializando una lista vacía
List<int> numbers = List();
--también podemos inicializar una lista vacía con corchetes:
List<int> numbers = [];

-Para añadir elementos podemos hacerlo con:
numbers.add(0);
numbers.add(6);

-También es posible inicializar los valores iniciales de la lista dentro de los corchetes:
List<int> numbers = [0,3,6];

-Para agregar a una lista otra lista:
numbers.addAll([3,6,9]);

-Para encontrar el elemento cuyo valor es igual a un valor int
`int index = numbers.indexWhere((int e){`
 `return e == 4;`
`});`
`print("index $index = ${numbers[index]}");`

---Para obtener los elementos de la lista que son pares
`final filteredList = numbers.where((int e){`
 `return e % 2 == 0;`
`});`

`print(filteredList.runtimeType);`

-En iterable no puedo acceder de esta forma al elemento en una determinada posición
`print(filteredList[0]);`
-Para hacer eso tendría que hacer
`print(filteredList.elementAt(1));`
-También podemos convertir en una lista

### La clase Map
En java tenemos Map y hashmap, esto no existe en js.

[Clase Map - parte 1](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=5fbc0e64e8f136025ed8e2ac&lesson=5fc1946ad7b0e7025d16e132)

Para crear un Map, tenemos que asignar el tipo de valores que vamos a usar. Los map están compuesto por un par de llave : valor. Entre <>, definimos el tipo de dato para la lleva y para el valor.

`Map<String, String> data = {`
`"name":"Sergio",`
`"lastName":"Duarte",`
`"age":"18",`
`}`

-Después para imprimir el valor dentro de nuestro Map. Por ejemplo para imprimir el valor de nuestra llave "lastName". Lo haríamos de la siguiente forma:
`print(date["lastName]);`

-Para crear Maps que puedan tener diferentes tipos de datos, usamos dynamic para que esto se pueda lograr:
`Map<String, dynamic> data = {`
`"name":"Sergio",`
`"lastName":"Duarte",`
`"age":18,`
"isMale": true
`}`

-Podemos definir Maps dentro de otro Maps, usando el tipo correspondiente de dato, por ejemplo:

`Map<int, dynamic> products = {`
`123: {`
 `"id":123,`
 `"productName" : "Curso Android",`
 `"price":9.99`
`},`
`124: {`
 `"id":124,`
 `"productName" : "Curso iOS",`
 `"price":1.99`
`},`
`} `

 -Podemos tener gran variedad de tipos de datos dentro de un Map, al aceptar valores dynamics podemos pasarle todo tipo de datos

`Map<int, dynamic> products = {`
`123: {`
 `"id":123,`
 `"productName" : "Curso Android",`
 `"price":9.99`
`},`
`124: {`
 `"id":124,`
 `"productName" : "Curso iOS",`
 `"price":1.99`
`},`
`345: false,`
`} `

-Podemos crear un Map dentro de otro Map, esto podría ser una respuesta a una llamada a una API:
`Map<int,Map<String,dynamics>> apiResponse = {`
 `"status": 200,`
 `"data": {`
 `"message" : "ok",`
 `"items": [`
 `{"id":212, "productName":"Curso Android", "price":0.0},`
 `{"id": 213, "productName":"Curso iOS} : "price" : 29.99}`
`]`
`};`
`}`

-Aquí vamos a mostrar el precio de un curso para android
`print(apiResponse["data"["items"][0]["price"]);`

--Para cambiar un valor dentro de nuestro Map, hacemos lo siguiente

`apiResponse["status"] = 500;`
`apiResponse["data"]["message"] = "Hello World";`
`apiResponse["data"]["items"][0]["productName"] = "Curso de Node";`
`apiResponse.remove("status");`
`apiResponse["data"].remove("message");`

-También podemos hacer un casting.
`final deleted = (apiResponse["data"] as Map).remove("items");`

--Otra forma de crear un Map:
-Esta es la forma que vimos anteriormente, esto se puede simplificar.
`Map<String, dyanamic> data = Map();`
-Así vamos a simplificarlo:
`Map<String, dynamic> data = {};`

-Después para agregar elementos a un Map vacío:
data["product"] = 200;

-Si queremos vaciar todos los datos de un Map, vamos a asignar a nuestro Map un Map vacío, de esta forma vaciará todos los elementos que hay dentro:
`data = {};`

`data.forEach((String, int){`
`print("key: $key, value: $value");`
`});`

-Otra forma de recorrer un Map sin usar forEach, es usando un for

--Si no usamos data.keys, vamos a tener un fallo, porque esto espera que se comporte como una List, y para eso tenemos que hacer .keys
`for(String item in data.keys){`
  `print("key: $key, value: ${data[key]}");`
`}`

### Valores por defecto en Parámetros opcionales
-Creamos valores por defecto en parámetros opcionales. Aquí estamos creando parámetros opcionales

`double getPrice(double normalPrice, {int discount}) {`
 `if(discount != null){`
 `return normalPrice - normalPrice * discount / 100;`
`}`
`return normalPrice;`
`}`

`final price = getPrice(400, discount:50);`

`print(price)`

-Ahora vamos a crear parámetros opcionales con valores por defecto.

`double getPrice(double normalPrice, {int discount = 10}){`
 `return normalPrice - normalPrice * discount / 100;`
`}`

`final price = getPrice(400);`

`print(price);`

-Cuando queramos modificar el valor por defecto, hacemos lo siguiente:

`final price = getPrice(400, discount:40);`

`print(price);`

--También podemos definir parámetros por defecto usando corchetes, pero al usar corchetes en la llamada al método no usamos el nombre del parámetro:

`double getPrice(double normalPrice, [int discount = 10]){`
 `return normalPrice - normalPrice * discount / 100;`
`}`

`final price = getPrice(400, 40);`

`print(price);`


### Código Asíncrono
[Código Asíncrono](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=5fbc0e64e8f136025ed8e2ac&lesson=604e86d9d7b0e7025d1705bd)

-Cuando creamos una función que va a tardar o tomar tiempo en realizarse, para evitar que se bloqueé la ejecución del código usamos código asíncrono. 

Para indicar que una función va a tardar en realizarse y que en el futuro retornará algo, usamos Future antes del nombre de la función. Entre <> podmeos indicar el tipo de dato que va a contener la respuesta.

Para poder usar await(esto indica que tenemos que esperar a que se termine de ejecutar esa variable, función antes de continuar con el código), tenemos que marcar nuestra función o método con async. Después del nombre de la función tenemos que usar async, para marcarla como asyncrona, esto nos va a dar la posibilidad de usar await dentro de dicho método o función.

Al haber marcado el tipo de retorno como String, el valor que debe retornar nuestra función es de tipo String.

`Future<String> pickContact() async{`
 `///vamos a simular que la respuesta tardar unos segundo en llegar`
`await Future.delayed(Duration(seconds:3));`
`return "phone";`
`}`

-Cuando trabajamos con datos de tipos Future, podemos usar then(), esto va a ejecutar una acción cuando la función dentro del result se haya terminado de ejecutar. Esto quedaría de la siguiente forma:

`final result = pickContact();`
`result.then((String phone){`
`print(phone);`
`})`

--No todas las funciones asíncronas retornar un Future, muchas de estas no van a retornar nada, y simplemente usamos async function para poder manejar las llamadas o la ejecución de funciones para no bloquear o tener errores en nuestras aplicaciones.

-También podemos hacer uso directamente de .then() en la llamada a una función o método.

-Aquí estamos haciendo uso de then, y el parámetro onError para capturar los errores, en caso de no usarlo vamos a provocar un fallo en nuestra aplicación.

`pickContact((int value){`
 
`}, onError:(e){`
`print(e);`
`})`

--También podemos usar try y catch cuando trabajamos con async await para capturar los errores y evitar fallos en la ejecución de nuestra aplicación

`void main() async {`
 `try{`
///en caso de tener un error en la llamada, este error será capturada en el catch
 `final phone = await pickContact();`
`} catch(e,s){`
`  print(e);`
///Al usar s, para el parámetro stactTrace, esto nos va a ayudar a capturar mejor el error, ya que nos dará mayor información de dicho error
 `print(s);`
`}`
`}`

--Ahora vamos a ver cómo es el código **sincrono**
-Este código se ejecuta en el momento de la ejecución del código. En el mismo instante de la llamada a este método sin ninguna dilación o retraso.

`int parse(String value){`
 `return int.parse(value);`
`}`

`parse("2s");`

-Al ejecutar la función de esta forma, si tenemos un error, esto provocará un crash en nuestra aplicación. Para evitar esto, y para una mejor gestión de lo errrores en nuestra aplicaciones podemos implementar try y catch también con código síncrono. 


`try{`
`parse("2s");`
`} catch {`
 `print(e);`
`}`

--try & catch puede ser usado tanto con código **Síncrono **como con código **Asíncrono**.

--Podemos usar código Síncrono y Asíncrono dentro de un mismo try y catch. Vamos a usar await en pick, ya que dicha función en su creación fue creada como async, de no ser así no podríamos usar await en dicha función.

`try{`
`await pick();`
`parse("2s");`
`} catch(e){`
`print(e);`
`}`

### Spread Operator
[Spread operator](https://www.woolha.com/tutorials/dart-using-triple-dot-spread-operator-examples).

Usado para agregar elementos a una lista de forma sencilla, podemos usar en este caso numbers.addAll, pero también podemos hacer uso del spread operator, lo que hace la tarea más sencilla.

`List<int> numbers = [0,1,2,3];`

//Aquí vamos a añadir número a nuestra lista original de numbers
`numbers = [...numbers, 12,24];`

-Esta operación previa añadiría los elementos de numbers de forma previa a los elementos que vamos a añadir después, para añadir los elementos nuevos al principio, lo realizamos así:

`numbers = [12,24 ...numbers];`

--El Spread operator también funciona cuando trabajamos con Maps. Para añadir nuevos keys: values a nuestro Map, lo podemos hacer de la siguiente forma.

`Map<String, dynamic> json = {`
 `"name" : "Sergio",`
 `"lastName" : "Duarte",`
`}`

///Aquí vamos a añadir nuevos keys:values a nuestro Map

`json["age"]  = 27;`
`json["country] = "España";`

--Esta operación la podemos realizar de forma más sencilla de la siguiente forma, gracias al spread operator.

json = {
 ...json,
 "age" : 27,
 "country" : "Ecuador",
};


--Podemos usar el Spread operator con list:

List<String> list = ["hola","adios"];

list = [...list, "123"];


### Castings
[Castings en Dart](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=5fbc0e64e8f136025ed8e2ac&lesson=604e875cd7b0e7025d1705c1)

-Para hacer casting usamos la keyword as. Para convertir algún tipo de dato en otro usamos as.

String age = "18";
///Ahora para trabajar con age como un entero hacemos el casting
int ageInt = age as int;
//Ahora tenemos en nueestra variable ageInt, nuestra edad que en un primer momento era un String convertida en un int. Esto nos brinda el acceso a todos los métodos y propiedades que tienen los tipos de datos enteros.

### Dart Keywords
-Aquí tenemos una lista de todas las keywords que usamos en Dart.

[Dart Keyword](https://dart.dev/guides/language/language-tour#keywords)








