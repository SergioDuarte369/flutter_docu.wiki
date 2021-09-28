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

--Cuando usamos this, para el activity, usamos this, para saber desde donde tenemos que renderizarlo. Podemos usar this, en un activity para referirnos al context de dicho activity.


--Los lifecycles dentro de nuestra aplicación. Dentro de nuestras apps vamos a tener.

-En una aplicación Android vamos a tener onCreate, después tenemos onStart, tras esto podemo ir a onResume o onRestart, después a onPause o onStopped. Finalmente cuando se destruye nuestra aplicación vamos pasamos a onDestroy.

--Todos los activities van a tener estos ciclos de vida.

--Aquí vamos a realizar un ejemplo para mostrar el funcionamiento de los ciclos de vida, lanzando Toast en nuestra pantalla para que podamos ver en que momento se lanza cada uno.


--Cuando la palicación está en started (es visible), cuando está resumed (tambien es visible), cuando está paused (parcialmente visible), cuando está stopped (está oculta). Cuando hacemos onDestroy, se destruye la aplicación por lo que ya no tendremos aplicación.

**--TIP--**
Aquí vamos a usar this, para llamar al context o al activity desde dentro de un activity. Esto va a ser necesario en diversos métodos.



-Librerías de terceros mediante Gradle
--Ahora vamos a ver cómo importar las librerías de terceros en nuestra aplicación mediante gradle.
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5964908#overview)


-Recursos externos para Temas Material Design e iconos.

[Material Paletter icons](https://www.materialpalette.com/icons)

[Material design icons](https://materialdesignicons.com/)

[icon monster](https://iconmonstr.com/)

[icons8](https://icons8.com/icons/android)

[flaticons](https://www.flaticon.com/)

[Material colors](http://materialcolors.com/)

[Material Palette](https://www.materialpalette.com/)


### Diseñando en Android

-Elementos de la UI

-Propiedades de elementos de la UI
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945070#overview)


_**Cómo implementar funcionalidad a la UI - 3 Formas**_

-Añadir Funcionalidad a elementos UI - 1
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945072#overview)

--Aquí vamos a crear métodos y los vamos a llamar desde nuestro activity.xml

--Estos métodos deben ser públicos, así como van a requrir un View como parámetro del método, para poder ser mostrados.

--Cómo va a saber nuestro método en qué vista tiene que renderizarlo. Esto es debido a que tenemos el método setContentview(R.layout.activity_main). Gracias a esto podemos mandar las funciones y que sepa dónde tiene que pasarlas a pesar de tener gran númeto de activities en nuestra aplicación.

--Cada activity tiene un contect, van de la mano en las aplicaciones Android, esto nos va a ayudar para poder referenciar los métodos y funciones en nuestras aplicaciones, así como para ayudarnos en dónde queremos mostrar nuestros métodos.

--Para hacer referencia a un context en un activity, haremos MainActivity.this, para haer referencia a este. En caso de estar en otro activity, haremos lo mismo, usamos el nombre del activity.this.

--Tenemos que crear un toast, tenemos que tener en cuenta que al final de este toast, tenemos que usar.show(), para poder enseñar este método.

--Los Toast, es un método que se suele usar para mostrar mensajes en nuestras aplicaciones de forma 
sencilla.


-Añadir funcionalidad a elemento UI - parte 2
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945128#overview)

--Ahora vamos a crear el onClick para poder trabajar con este desde el código para poder hacer el onClick desde nuestro código en Java en lugar de crear esto desde nuestro xml.

--Esto lo vamos a realizar creando una variable Button en nuestro código Java, tras esto tenemos que buscar el id de nuestro botón desde nuestro Java. Para esto vamos a usar findViewById(R.id.button). Esto significa que tenemos que hacer referencia a R.id.nombreIdButton.

--Debemos tener en cuenta que findViewById, este hereda de View, por lo que debemos tenerlo en cuenta para evitar tener errores en nuestra aplicación.

--Tras esto asignamos nuestra variable button a findViewByID, para que lo tengamos en esta variable. Debemos realizar un casting a findViewById para que este se comporte como un Button. Esto lo realizamos de la siguiente forma `btn = (Button) findViewById(R.id.buttonMain);`

--Tras esto tenemos que realizar btn.setOnClickListener, en esta método tenemos que sobreescribir el onClick. Ahora dentro de este onClick podemos crear lo que queramos que se muestre cuando toquemos el botón, esto podría ser, mostrar un Toast cuando tocamos en el botón.

**--IMPORTANTE--** Es recomendable crear las funciones desde nuestro código Java en lugar de crearlo desde el xml, esto podría crear errores en nuestra aplicación.


-Añadir funcionalidad a elementos UI - 3
--Aquí vamos a mostrar otra forma para poder mostrar el onClick cuando toquemos en un botón en nuestra aplicación.

**--TIP--** --Debemos buscar la mejor forma de crear nuestro código en nuestra aplicación. Crear los métodos en nuestro xml (interfaz) no es una buena práctica ya que esto va a provocar que mezclemos la lógica con la interfaz y esto no es recomendable.

--La tercera forma para implementar nuestro botón, va a ser de la siguiente forma. Vamos a realizar una implmentación en nuestra clase, para esto hacemos implements View.OnClickListener, tras esto vamos a tener un error, y nos va a pedir que realicemos la sobreescritura del método onClick en nuestra clase, dentro de esta vamos a crear la lógica del método.

--Ventajas de esta forma, nos ayuda a tener el código más limpio.

--Desventajas, en caso de tener que volver a implementar otro onclick, nos vamos a poder crear otro onClick en nuestro archivo. 

--Debemos tener en cuenta que cuando hagamos esto, sólo podemos tener un evento del que estemos implementando. 


-Intent Explícito con datos
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945078#overview)

--Ahora vamos a crear otro activity, pasaremos datos desde nuestro mainActivity al otro, el segundo será el encargado de mostrar los datos.

--Vamos a trabajar con un botón, queremos que cuando toquemos en onClick, esto nos envíe un String a nuestro segundo activity.

--Para crear un nuevo activity, tenemos que hacer click derecho/new/acitivity --> aquí vamos a tener que seleccionar el tipo de activity que queremos en nuestra aplicación.











