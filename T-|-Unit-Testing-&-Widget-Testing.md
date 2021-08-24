# Testing
## Unit Testing & Widget Testing
-Lo ideal es ir testeando según vamos creando nuestra aplicación y no esperar a terminar la aplicación para empezar a realizar test.

### Extension methods
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=6059ede1d7b0e7025d170a0b&lesson=6059edf1d7b0e7025d170a0c)

### Creando una prueba unitaria
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=6059ede1d7b0e7025d170a0b&lesson=6059ee1bd7b0e7025d170a0e)

-Una prueba unitaria es código para testear otro código o funcionalidad específica de nuestra aplicación. Escribiremos código para simular fallos o casos de éxitos y ver cómo ser comporta nuestro código.

-El nombre de nuestros test, tenemos que escribirlos de la siguiente forma `date_format_test.dart`, es importante que terminen con _test.dart para que cuando vayamos a correr nuestros test, sepa que es un test y ejecutarlo.

-Cuando escribimos pruebas unitarias es deseable provocar primero un error para comprobar que está funcionando el test.

### Testeando la clase Get
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=6059ede1d7b0e7025d170a0b&lesson=6059ee4fd7b0e7025d170a10)

### Grupos
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=6059ede1d7b0e7025d170a0b&lesson=6059f772e8f136025ed90eaf)

-Cuando tenemos varios test que están relaciones unos con otros, por ejemplo para testear varios métodos de una clase, es coveniente agruparlos juntos. Así también a la hora de tener los resultados de los tests, será más organizado.

-Cuando creamos group dentro de este, podemos tener test y cada uno con un expect. Al tener cada test separado dentro de un grupo, es más sencillo ver el resultado de los tests. Podemos tener varios grupos dentro de nuestros test. Podemos tener varios expect dentro de cada test, pero esto depende de cada desarrollador. 

### setUp & tearDown
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=6059ede1d7b0e7025d170a0b&lesson=6059f784e8f136025ed90eb1)

-setUp, es una funcion, es una función callback, puede ser asincrona. Esta se ejecuta antes de nuestros tests. Aquí podemos ejecutar código antes de la ejecución del test.

-tearDown, es una función similar a setUp, pero que se ejecuta después de nuestros test. Aquí podemos ejecutar código después de la ejecución del test. 

-SetUpAll, esto se ejecuta antes que todos nuestros test y antes que todos los groupos que tengamos en nuestra función main. Aquí podemos definir constantes,API keys,etc..

-TearDownAll, se ejecuta después de todos nuestros test y grupos que tenemos en main. Aquí podemos desconectarnos de una base de datos, liberar recursos,etc...

-addTearDown, para ejecutar un código después de que se ejecute una función en específico. 

### Testing SplashController
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=6059ede1d7b0e7025d170a0b&lesson=6059f83fe8f136025ed90eb3)

### Mock
-Es una técnica en la que usamos datos ficticios para probar nuestras APIs. 

-En el pasado usábamos el paquete mockito, desde Dart ha migrado a Null Safety, esto se ha complicado, por lo que tenemos que realizar unos pasos adicionales. Tambien necesitamos instalar build_runner (Esta dependencia nos permite generar código, cuando trabajamos con mob_x o json_serialization también usamos este para la generación de código)

-Debido a los cambios que ha tenido este paquete y la mayor complejidad para usar mockito, vamos a realizarlos de otra forma. 

### Code Coverage
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=6059ede1d7b0e7025d170a0b&lesson=605f2d43e8f136025ed911e3)

-El test coverage, nos dice cuanto de nuestro código hemos cubierto con nuestros test.

COMANDOS:

`flutter test --coverage` --> Esto va a correr nuestros test como lo hemos hecho antes, pero crea una carpeta llamada coverage con un archivo. Debemos añadir esta carpeta a -gitignore. Para visualizar el % del código que hemos cubierto, tenemos que instalar un complemento llamado lcov (para ios). En caso de windows tenemos que investigar como hacerlo.

Tras esto ejecutamos el comando:
genhtml coverage/lcov.info -o coverage/html

--Tras esto vamos a ver la cantidad de líneas que hemos testeado sobre el total de líneas de nuestro código. Si tenemos la extensión live server de vscode instalada, podemos ver en línea index.html y ver en forma de gráfica la cantidad de código que hemos testeado en cada uno de nuestros archivos.

