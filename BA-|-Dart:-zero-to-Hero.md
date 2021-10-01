#Dart
-Aquí vamos a tratar la mayoría de las peculiaridades de Dart.

## What is Dart?

-Dart es el lenguaje que usamos para poder trabajar con el Framework Flutter.

Este nombre viene por una comparativa, como el dardo(Dart como el lenguaje), la persona que lanza el dardo (el desarrollador) y la diana como el completo ecosistema para crear aplicaciones con Flutter y Dart. 

Las particularidades son las siguientes:
-**Precisión**, este lenguaje tiene que ser preciso y optimizado tanto como sea posile.
-**Velocidad**, el lenguaje tiene que tener velocidad para realizar las recargas así como para trabajar con este en nuestras aplicaciones. Tiene que ser minimalista y ligero.
-**Duro**, tiene que ser escalable, mantenible y que sea fácil de leer.
-**Modificable**, que podamos modificar de forma sencilla todas las veces que sean necesarias. Aquí tenemos las ventajas de Hot Reload, en nuestras aplicaciones.
-**Framework popular**: Necesitamos tener una plataforma estable construída para dart. Este es Flutter.

--Esto es el envoltorio técnico de Dart, entendido este envoltorio por, las decisiones que se hacen durante el desarrollo que moldean las capacidades y fortalezas de un lenguaje

## Particularidades de Dart
-**Type Safe**: Las operaciones que se pueden llevar a cabo en el lenguaje, son las que están permitidas en función del tipo de dato.

Por ejemplo si tenemos un int, no podemos realizar ninguna operación que son para los tipos de datos String, como capitalize and others.

Dart usa static type check(compilte time) and runtime check (Run time).

--Hay un tipo de dato para evitar tener que preocuparnos para el check de nuestra aplicación, esto es con el tipo de dato dynamic. Pero debemos tener cuidado con esto y no usar métodos que no podemos, en caso de hacerlo, tendremos errores en nuestro run time, aunque en compile time no tengamos un error.

**--IMPORTANTE--**
Aunque los tipos de datos son obligatorios, no tenemos que estar anotándolos siempre, Dart puede inferir el tipo de dato por nosotros, para esto tenemos que usar _var keyword_ en la declaración de nuestras variables.

Cuando nosotros usamos var, el Dart analyzer va a inferir el tipo de dato de este en el compile time. Para que esto se realice en el momento de runtime, tenemos que usar dynamic.

--IMPORTANTE--
Cuando usamos var, el valor se le está dando en el compile time, por lo que la aplicación cuando compila, le asigna el tipo de dato con el que estamos trabajando. No podemos cambiar el tipo de dato una vez que se lo hemos asignado.Esto va a provocar un error en nuestra aplicación.

Cuando usamos dynamic, el tipo de dato se define cuando estamos haciendo en run time, esto permite que el tipo de dato pueda cambiar varias veces en nuestra aplicación. Esto va cambiar el tipo de dato tantas veces como nosotros lo hagamos a lo largo de nuestra aplicación.


**--IMPORTANTE--**
_**-dynamic vs var**_

--Debemos tener claro que dynamic es un tipo de dato. var es un keyword que usamos para definir nuestras variables sin asiganarles un tipo de dato en concreto.


**-Sound Null Safety**
-Esto se encarga de que las variables no puedan contener null, a menos que nosotros digamos que queremos que sean null. Estas comprobaciones se realizan tanto con staic como Runtime checks, lo que hace que nosotros seamos los encargados de decidir cuando van a ser null y evitando las variables null sin quererlo.

--Esto quiere decir que los datos pueden ser nullable o no nullable pero no los dos.

Si una variable de Dart is no nullable, esto será siempre así. La no nullabilidad se retiene en runtime


## Cómo Dart transforma el código en una aplicación que funciona en todas las plataformas que soportan Dart.

--Esto se debe al Dart Compiler, este es el encargado de convertir el Source Code en Dart en otros lenguajes intermediarios o código de máquinas. 


-Dart usa diferentes compiladores para diferentes trabajas en específico para **ARM32, ARM 63, x86_64,** estas son las arquitecturas de desktop y móviles. Para estas usa **JIT **(Just in time compiler) y **AOT**(Ahead of time Compiler), para la web usa **Javascript **por lo que necesita **dartdevc y dart2js**

--Cuando estamos desarrollando tenemos por lo menos dos fases en el desarrollo. 

**-Fase de desarrollo:**
--Que sea facil de testear, fácil de debuggear el código, métricas, ciclos rápidos de código, recompilación incremental. Para esto vamos a usar el JIT, para que sea más rápida la compilacion de nuestro código. JIT, se encarga de compilar el código que necesita cuando lo necesita. Por ejemplo tenemos una aplicacion con 10000 líneas de código, JIT sólo va a compilar las que necesita y no toda la aplicación, también cuando hemos corrido la aplicación una vez, la siguiente sólo las líneas que han cambiado en lugar de cambiar todas las líneas. Esto incluye incremental recompilación. JIT es el principal responsable de hot reload lo que nos permite compilar la aplicación más rápido para ver los cambios instantaneos.  Aunque esto nos ayuda, este (JIT), no es el mejor ni el más óptimo para compilar aplicaciones en fase de producción. 

Esto es debido a lo siguiente:
--JIT, no transforma el códgio Dart a código de máquina, en su lugar corre un lenguaje intermedio para los cicles de desarrollo. Esto nos ayuda a la fase de desarrollo pero no vale para producción

--En la fase de producción, el usuario no le importan las características que JIT incluye, como la rapidez para testear, debuggear o hacer hot reload. Todo lo que importa es que la aplicación arranque y corra tan rápido como se pueda en el dispositivo.


-**Fase de producción** 
--En esta fase se usa Ahead of time Compiler. Este se encarga de compilar todo el código y lo hace antes de cada build de nuestra aplicación.

-La aplicación debe arrancar rápido
-La aplicación debe correr rápido
-La app no necesita características extra para el debug de esta aplicación.
-La app no necesita que se realicen Hot-reload.
-La app debe compillar a código de máquina.


-**Web Apps**
--En el caso de las aplicaciones web, dart usa:

**-Fase de desarrollo:**
En esta fase usar **dartdevc**. Dart development Compiler

**-Fase de producción:**
Para la fase de producción usa, **dart2js**




--------------------
Recursos

--Esquema del contenido del curso.
[link](https://academy.binance.com/es/articles/history-of-cryptography)

--Repositories
[Repositories](https://github.com/TheWCKD/Dart-from-Novice-To-Expert)


-------------------------




## Installing the Dart SDK
--SDK: Doftware Development Kit, colleción de herramientas que facilitan la creacion de aplicaciones. Esto incluye compiladores, analizadores, debuggeadroes, librearías,etc...

-Cuando instalamos Dart SDK, podemos usar la línea de comando, aplicaciones en el servidor y aplicaciones que no son de flutter.

-A partir de Flutter 1.21, Flutter SDK incorpora Dart SDK. Por lo que teniendo una versión posterior a 1.21, vamos a tener Flutter y Dart en nuestro ordenador.

--TIP-- Podemos usar Dartpad, para realizar pequeñas pruebas en dart o flutter sin tener que crear un proyecto.

-Dart SDk está soportando en Windows, Linux, MacOS.


--TIP--
Debemos tener en cuenta que dart tiene canales de release:

-Estable: para producción, cada 3 meses tenemos una nueva versión. Ej: 2.12.4 (Major, minor, patch) 

-Beta: Preview releases, antes de tenerlos en beta, pero esto es recomendable sólo para testar, este suele actualizar cada mes. Ej: 2.13.0-211.6.beta (prerelease, prerelease patch)

-Dev:  Aquí se suelen incluir los últimos cambios. Este canal suele actualizarse dos veces por semana. Ej 2.14.0-32.0.dev (prerelease, prerelease patch)

En los canales Beta y Dev, tenemos la siguiente numeración para las versiones. 

--Es recomendable usar siempre la última versión estable.


-Installing the SDK, aquí vamos a realizar la instalación usando Chocolatey packet manager

--Una de las ventajas de realizar las instalaciones con chocolatey, es que va a realizar las instalacios de las variables de forma automática, por lo que se facilita la instalación de cualquier paquete.


