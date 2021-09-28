# Desarrollo Android Nativo y básico Java 

## Introducción a Java
-Android no es un lenguaje de Programación, para programar en Android usamos Java como lenguaje para programar para Android.

--Para programar en Android tenemos que usar las herramientas de Oracle que es el dueño de Java. 

--Como herramientas de desarrollo podemos usar NetBeans y otras alternativas. Esto sería para programas en Java. 

[Java Downloads](https://www.oracle.com/java/technologies/downloads/)

[Compilador Java Online](https://www.tutorialspoint.com/compile_java_online.php)

[compilador online -- main java net](https://www.compilejava.net/)


-Sintaxis en Java

--Para poder trabajar en Java siempre necesitamos una clase y una clase main, para poder correr nuestra aplicación.

-Variables 
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5944750#announcements)

--Son una zona de memoria en donde se almacena un dato. La variable es la zona de memoria en donde este dato está almacenado.


-Arrays
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5944752#announcements)

--Debemos tener en cuenta que un String, es en realidad una array de caracteres, pero lo creamos de forma más sencilla usando un String, aunque esto no se maneja como un array. Debido a que esto se almacena de una forma diferente.


-Matrices
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5944754#announcements)

--Usamos matrices para poder almacenar posiciones en dos dimensaiones, aquí podemos trabajar con más tantos como nosostros deseemos.

--Por ejemplo para crear las posiciones de un tablero de ajedrez. Tendríamos que crear una matriz para mostrar todas las posiciones posibles que podemos tener en el tablero.

Así crearíamos todas las posiciones posibles para nuestro tablero de ajedrez.

String tablero [][] = new String[8][8];

--Debemos tener en cuenta que la primera posición sería la [0][0], y la última la [7][7]. 

--Esto se debe a que los índices empiezan en 0,0. Por lo que al tener 8 posiciones y empezar en 0, la última es la posición 7.


--Cuando una variable o una posición no tienen valor, vamos a tener null. 


-if y operadores de comparación
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5944756#announcements)

-Operadores de cálculo
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5944758#announcements)


-Operadores lógicos
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5944760#announcements)


-Switch
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5944762#announcements)

-Bucles while y do-while
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5944764#announcements)


-Bucles for
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5944766#announcements)

-Bucles anidados
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5944768#announcements)


-Ejercicio práctico
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5944770#announcements)

-Objetos
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5955230#announcements)

-Herencia
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5955232#announcements)


## Introducción a Android

-Hacer diseño previo de app
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5968262#overview)

-Creando dispositivo virtuales AVD
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5968260#overview)

-Conectando Android Studio a teléfono o tablet

-Entorno de desarrollo integrado Android Studio
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5944776#overview)


-Estructura de un proyecto Básico Android - 1
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5944778#overview)

--En nuestro AndroidMAnifest, tenemos la información del nombre del package, iconos, label, esc... También tendremos la información de nuestros activities, así como de los intents. Cuando tengamos varios activities, tendremos que elegir el orden en el que se va a mostrar los activities que tenemos en nuestra aplicación.

--En AndroidManifest, también tenemos que realizar cambios cuando necesitamos permisos en nuestra aplicación.

--Dentro de Java, tenemos los test, AndrodTest y el otro es el que va a tener nuestro archivo, en donde vamos a tener nuestra aplicación, nuestro mainActivity

**--TIP--** Cuando usamos R (Esto esta hace referencia a un archivo de referencias). Cuando se usa R.layout.activity_main. Esto está haciendo referencia a la carpeta de res.layout y dentro de este a activity_main. El archivoo R.java, se encuentra en nuestra aplicación, este lo que hace es crear una referencia en memoria para que después podamos acceder a estos archivos de forma fácil desde nuestra aplicación. Nosotros no tenemos que tocar el archivo R.java, ya que manipular este puede provocar fallos en nuestra aplicación.

--Documentación--
[hdpi y conversor de resolución de pantalla](https://developer.android.com/training/multiscreen/screendensities?hl=es-419)

--Para la instalación de librerías de terceros , tenemos que ir al archivo que tenemos en Gradle scripts, dentro de esto tenemos build.gradle(Module). Aquí abajo en el apartado de dependencies, es donde vamos a realizar la instalación de librerías de terceros para instalar librerías en nuestra aplicación.


-Estructura de un proyecto básico Android - Parte 2


-Creando Hola Mundo en Android
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5964872#overview)

-Debugging
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5944780#overview)

--Aquí vamos a ver cómo debugear y cómo manejar la consola de errores en Android

-Activity, Context y Ciclos de vida de Activities.
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5964884#overview)

--Un **activity **es una ventana en donde tenemos una parte de código,parte lógica. También tenemos una parte de interfaz que vamos a usar para mostrar la parte lógica y para renderizar nuesto activity.

--**Context** es una clase abstracta que tenemos en Android y es algo que viene asignado a un activity. Cada Activity tiene un Context siempre. 

--Cuando estamos creando elementos en nuestra parte lógica, necesitamos un context, ya que necesita saber donde vamos a renderizar ese Toast, ese elemento. 

--Cuando usamos this, para el activity, usamos this, para saber desde donde tenemos que renderizarlo.

