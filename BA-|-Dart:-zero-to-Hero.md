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


## The structure of a Dart Project

--El mejor editor para trabajar con Dart, es vscode, gracias a la gran cantidad de extensiones que tiene que nos ayudan a poder trabajar con Dart de una forma sencilla.


-Creación de proyectos:

--Podemos crear los proyectos directamente desde la consola. También tenemos la opción de instalar la extensión de Dart en vscode, lo que nos va a ayudar a poder crear proyectos de forma fácil desde nuestro editor.

--Cuando tenemos instalada esta extensión podemos crear facilmente un proyecto, desde vscode, esta extensión se va a encargar de correr los comandos necesarios pero sin que tengamos que escribir nosotros los comandos.

--Podemos correr el proyecto desde la termianl o usando vscode para ayudarnos a correr el proyecto sin tener que escribir los comandos necesarios.


--Aquí vamos a ver cómo pasar diferentes argumentos cuando estamos lanzando comando el flutter
[36:00](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=2)

-Debuggear una aplicación Dart.
--Para esto podemos usar el debug que tenemos en vscode, usando f5, para debuggear neustra aplicación. Esta es la forma más sencilla para poder hacerlo. Para poder hacerlo de una forma más avanzada, vamos a hacer uso de las Dart Dev tools, con estas podemos realizar un debuggeo más avanzado. 
[40:52 | Debuggeo Avanzado](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=2)

--Aquí podemos ver el rendimiento, CPU, Memoria, Debugger, Nwtwork y otras métricas para poder debuggear nuestra aplicación.


## Dart Components
--Vamos a ver los componentes de dart, para ayudarnos e entender mejor en general Dart. Aquí vamos a ver la distribución que tenemos en nuestros proyectos en Dart.

--.dart_tool, .packages, .pubspec.lock, pubspec.yaml: Están relacionados con los Dart Packages.
--lib: Está relacionado con las librerías 
--analysis_options.yaml: Dart Linting
--test: Dart Testing
--bin: CMD Apps (dart run)
--.vscode: Vscode run configurations.
--.gitignore, README.md: Git source control files


-El primer componente que vamos a ver son los Dart Packages:

**--Dart Packages:** Los proyectos de Dart, no existen, lo que llamamos proyectos o projects, en realidad es un package.

--Para conseguir package para nuestra aplicación, tenemos la plataforma pub.dev. Aquí tenemos los paquetes necesarios para ayudarnos a realizar tareas de una forma más sencilla. Aquí podemos encontrar paquetes para realizar peticiones a una API, interactuar con una base de datos y realizar otras tareas.

--Tenemos que diferenciar que los paquetes que se suben a pub.dev van a ser llamados Library Package. Los que no se van a subir a pub.dev son llamadas Application Package.

--Podemos usar gran cantidad de librerías, gracias al package manager para dart y flutter, llamado pub.dev.

--En el archivo pubscec.yaml, vamos a tener los paquetes que estamos usando en nuestra aplicación. Vamos a tener paquetes, o dependencias que va a ser usadas para el desarrollo o para producción. Es importante diferenciar esto.

--package_config.json, aquí vamos a encontrar gran cantidad de información de los packages. también podemos ir a pubspec.lock. Aquí vamos a tener gran cantidad de información también sobre los paquetes que estamos usando.

--En el package_config.json, si exploramos este archivo vamos a encontrar gran cantidad de información sobre nuestro proyecto. En la parte inferior vamos a encontrar el nombre de nuestro proyecto entre otra información.

**--IMPORTANTE--**
_¿Cuál es la diferencia entre un paquete o una librería?._

--Un package puede tener una o más librerías. Las librerías son la única parte que son accesibles para todos. Lo único que puedes acceder es a las librerías que están escritas en el **lib**. Esto es todo lo que podemos acceder cuando importamos un package.


**-Dart Linting**
--Este es el segundo componente. Para hacer linting, tenemos que crear una serie de lint_rules para definir las reglas que vamos a seguir para mostrar los errores en nuestro código.

--En el archivo analysis_options.yml, aquí vamos a ver las lint_rules que tenemos incorporadas. Ahí vamos a ver las rules que vamos a tener. También podemos encontrar un package como pedantic, en este caso, tenemos que ir a dependencias. y dentro de este ir a lib, ahi vamos a ver todas las lint_rules que vamos poder importar de este paquete.

--Aquí podemos usar very_good_analysis y pedantic como paquetes para poder usar las lint_rules dentro de nuestras aplicaciones para tener un conjunto de reglas para nuestro código. P


**-Dart Tests**
-Los tests son unos de los pilares en el desarrollo y mantenimiento de nuestro código, es recomendable hacer un test por cada una de las funciones que estamos agregando a nuestra aplicación.

--En vscode tenemos un panel dedicado para correr los test, también podemos correr estos desde nuestra terminal usando comandos.


## Dart running Workflow | JIT & AOT compilers

Debemos tener en cuenta que tenemos las fase de desarrollo y la fase de producción en nuestras aplicaciones. Debemos partir de esta fase para saber qué vamos a necesitar y qué podemos esperar de Dart en cada una de estas fases.

-Aquí esperamos que Dart sea (Fase de Desarrollo | JIT):
(Enfocada a el desarrollador, la fase de desarrollo, proveyendo herramientas útiles para el desarrollo y el hot-reload)
-Rápido y estable flujo de trabajo
-Rápido analizando y reformateando
-Rápida compilación y recompilación
-Técnicas de optimización del código.
-Herramientas de debuggeo intuitivas.

--En esta fase es donde escribimos, corremos y debuggeamos nuestro código.


-Fase de Producción:
(Eliminando la herramientas del desarrollador, proveyendo arranque rápido y optimizando la aplicación | AOT)
-Centrada en la experiencia del usuario
-Arranque rápido
-Utilidad, confiabilidad y estabilidad
-Buena apariencia e interactividad
-Testear la aplicación en un entorno real.


--Los usuarios y desarrolladores quieren que la aplicación sea rápida y optimizada.


**_-Cómo Dart corre una aplicación._**
 
El Dart VM es una colleción de componentes que se est´n enfocados a ejecutar nuestro código dart  de forma nativa. Algunos de estos componentes destacados son:

--El sistema Runtime
--Los componentes de experiencia de desarrollo (Debugging y Hot Reload)
--JIT & AOT compilation pipelines

Dart VM es una máquina virtual ya que nos proporciona un ambiente para poder correr nuestras aplicaciones. El código dentro del Dart Vm está corriendo dentro dentro de unos isolates Dart Universe que tienen su propia memoria, conocida como Heap, su propio thread de control llamado el mutator thread y sus propios helper's thread. Heap es un collector de basura que se encarga reclamar la memoria que era usada, pero que ha dejado de ser usada. 

Cada isolate tienen su propio Mutator Thread que ejecuta el código Dart de múltiples helper threads los cuales manejan tareas internas.

_Cuál es el proceso para pasar del código fuente a nuestra aplicaciones finales_

-Dart Vm puede ejecutar el código de 2 formas distintas:
1-Puede pasar el código fuente usando JIT/AOT compiler
2-De snapshots (JIT, AOT o del kernel)

--La principal diferencia depende de cuando y cómo se convierte el código fuente a un código ejecutable.


_-Qué pasa cuando corremos el código fuente usando el JIT Compiler._

--Nuestro codigo fuente se pasa a un Kernel Binary (.dill), usando el paquete CFE (Commom front end). Cuando este .dill es pasado a nuestro Dart VM aquí este va ser parseado para crear varios objetos representatimos de las entidadesd del programa como clases, librerias. 


**-INTERESANTE-**
--En caso de que queramos ver cómo es el kernel binary, podemos ejecutar el siguiente comando para que convierta nuestro código que tenemos en Dart a .dill.

`dart compile kernel {file-path}`

--Esto se realiza de forma lazy, esto significa que primero pasa una información básica de cada una de estas entidades, cada entidad apunta al kernel binary, en caso de que sea necesario, just in time, en el momento que se tenga que usar (JIT). La información está completamente deserializado, esto permanece dentro de la memoria del vm's, es decir dentro de la memoria Heap. 

--Aquí tenemos más info detallada de lo que ocurre durante este proceso
[link | 1:04](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)

--Todo esto se realiza para poder generar código ejecutable rápido.

_-Corriendo el código funente usando AOT Compiler_
[link - 1:06](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)

--ESto empezó como una alternativa para las plataformas que no soportaban JIT


-Corriendo el código Dart de un snapshot
[link | 1:10](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)

--Un snapshot contienen un representación eficiente de todas las entidades que hay dentro del VM Heap. Esto es serializado en un binary, que puede ser deserializado.

Tenemos 3 tipos de snapshot:
--Jit-snapshot
--AOT-snapshot
--Kernel-snapshot

--Aquí tenemos la explicación prolongada de esto
[link | 1:12](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)

## Todo sobre los paquetes de Dart

--Para añadir paquetes a nuestro proyecto tenemos que hacer dart pub add

--El pubspec.yaml más simple contiene simplemente:
-El nombre del proyecto
-El environment del proyecto, que especifica la versión del SDK con la que vamos a trabajar

-Debemos tener en cuenta los campos que podemos tener en nuestro pubspec.yaml

--En esto podemos tener:

--Para más info, ver el vídeo
[link | 1:20](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)

-name: Aquí debemos tener el nombre del proyecto, en letras minúsculas, sin espacios y separado con barra baja.

-version: Aquí vamos a tener la versión de nuestro package. Ej: 1.2.3 --> El primero el major, el segundo es el minor, el tercero es el patch, después de esto puede venir el prerelease.

-descripcion: Contiene el pitch para nuestro paquete, tiene que ser en Inglés

-homepage, repository, issue_tracker, documentation. --> Aquí vamos a tener las URLs para cada uno de estos, pero estos son opcionales.

-executables: Aquí podemos tener más de un script ejecutable publicos. 

-publish_to: El uso por defecto es para pub.dev. Debemos especificar none, para evitar que el paquete sea publicado.

-environment: Es la versión sobre la que va a estar creada nuestra aplicación, estas versiones van evolucionando con el tiempo, esto va a ser un String.

-dependencies: aQuí vamos a tener los packages de los que nuestro package(proyecto) va a depender de estos.

--Cuando estemos creando proyectos, vamos a oir de:

-Dependencias inmediatas. La diferencia entre estas y la transitivas. Es cuando nuestro paquete depende directamente de una dependencia.

-Dependencias transitivas. Las diferencias transitivas, es cuando un paquete del que depende nuestra aplicación, depende de otros paquetes que no estamos usando directamente en nuestra aplicación.

-Dependencias de desarrollo. La diferencia entre estas y las de desarrollo. Es que estas sólo van a ser usadas en el desarrollo de nuestra aplicación

-Dependencias regulares o normales. Estas son las que van a ser usadas tanto en la fase de desarrollo como en la fase de producción de nuestra aplicación.


**-TIP-**
Cada depedencia tiene un rango de versiones que vamos a usar. Dart usa versionamiento semantico. 
--Si sabemos que nuestro paquete funciona con una versión digamos de ^1.2.3, esto significa por regla general que va a funcionar con cualquier versión que no sea la versión anterior a la versión 2.0.0

--Podemos expresar la versión de 2 formas:

-Caret syntax: Ej ^1.2.3 | ^.1.2

-Traditional syntax: Ej >= 1.2.4 < 2.0.0 | >=0.1.2 < 0.2.0

--En ambos casos estamos expresando el mismo versionamiento pero usando diferentes formas de dar versión a nuestras dependencias.

**-IMPORTANTE**
-Se recomiendo usar Caret Syntax, excepto para la versión del SDK constraint, para esto debemos usar traditional syntax


--Cuando descargamos nuestras versiones, el archivo pubspec.lock, va a tener las dependencias exactas, por esto debemos incluir este archivo en nuestro control de versiones(Github).


-Las dependencias podemos tenerlas de más sitios que no sea pub.dev, podemos dependen de:

-Hosted Packages, esto puede ser pub.dev, o puede ser cualquier otro servicio cualquier que sea un servido http que tenga la misma API de pub.dev

-git packages: esto significa que podemos trabajar con las versiones que están el Github, podemos trabajar con un paquete que esté directamente en github. Para esto tenemos que realizar lo siguiente. Esto podemos hacerlo de la siguiente forma, incluso podemos depender de una determinada rama.

`dependencies:`
 `testing_package:`
  `git:https://github.com/testing/testing_package.git`

--En caso de que queramos hacer referencia a una rama en concreto:

`dependencies:`
 `testing_package:`
  `git:https://github.com/testing/testing_package.git` 
`     ref: master_dev`


-Path packages: Podemos depender de local package. Cuando necesitamos aplicaciones grandes que dependen de gran cantidad de paquetes. Esta es la forma de trabajar con esto:

--Debemos tener en cuenta que el path, va a empezar en la raiz de nuestro directorio de nuestros paquetes

`dependencies:`
 `package_a:`
  `path:/packages/package_a`
 `package_n:`
   `path:/packages/package_b`
  
-SDK packages: Podemos depender de paquetes dentro de nuestro SDK. Esto se usa para cada SDK que usamos, actualmente sólo flutter es soportado para realizar esto. Así se veria esto:

`dependencies:`
 `flutter_driver:`
  `sdk:flutter`
  `version: ^0.0.1`


-Dónde Pub guarda estos packages cuando los descargamos, esto se descarga en un system cache directory. Esto tiene una ruta específica, pero nosotros podemos modificar esta. Esta ruta es específica para cada plataforma, pero podemos cambiarla, cuando estos están en el sistema, esto va a reaizar un mapeo, para poder acceder a la ruta donde están almacenados cada uno de estos paquetes, aquí podemos ver el path donde se encuentran. Para esto tenemos que ir a nuestro package_config.json, el nombre de cada uno de los packages, y ver la rootUri.

--Qué es lo que le toma a un directorio para convertirse en un paquete? Esto es tener un yaml file

-Para poder incluir nuestras optiones de lint, tenemos que crear el archivo analysis_options.yaml, en aso de no tenerlo, ahí vamos a tener todas las reglas que queramos usar para nuestro linting rules

--Usamos el comando `dart pub get ` para descargar estos packages a nuestra aplicación.

--Para que otros packages puedan depender de nuestro proyecto aunque estos sean locales, tenemos que crear la carpeta lib, dentro de esta vamos a tener todas las funcionalidades de nuestra aplicación. Dentro de lib podmeos crear más carpetas y archivos tanto dentro como fuera de estas.

--Aquí vamos a crear un package, calculator que va a incluir operaciones básicas. El cual después vamos a importarlo dentro de nuestra misma aplicación para tener acceso a estas

--Para exportar nuestro archivos vamos a usar `export "path del archivo";`

--Después para usar estas, tenemos que realizar la importación, en pubspec.yaml. usando:

path: "path";

--En este caso el path es el siguiente:
`path: "packages/calculator`

--Tras esto vamos a tener acceso a los métodos que he creado en el paquete calculator, en nuestra aplicación para poder hacer uso de estos.

--Tras realizar la importación de estos, tenemos que importar estos, realizando un import "package:path";

--Así podremos trabajar con los métodos que hemos creado para nuestro package.



## Effective Dart Analysis Options
-Vamos a ver ciertas opciones de linting, que nos ayuden a poder tener mejor orden y correción en nuestro código.

**--IMPORTANTE--**
--3 reglas que debemos tener en cuenta:
-Ser organizado y consistente con nuestro código. Aquí debemos tener en cuenta cómo y cuándo formatear el código. Nombre de Funciones y Variables. Cuándo refactorizar, cómo estructurar los archivos y directorios. Esto está dentro de nuestra fase de desarrollo

-Escribir código minimalista  y simple de entender. (Esto se refiere a escribir código más inteligente, simple para entender y que pueda darnos más rendimiento en nuestra aplicación). 


-Siempre testear el código. Para aplicaciones muy pequeñas podmeos evitar realizar esta fase. En cambio en aplicaciones medianas a grandes, el proyecto debería tener siempre test para cada una de los features que estamos creando en nuestra aplicación.


--Podemos buscar Dart effective, para poder encontrar una serie de reglas que podemos usar en nuestras aplicaciones para poder crear mejores aplicaciones. Esto es más como la biblia de Dart para escribir código eficiente.

[link | Dart Effective](https://dart.dev/guides/language/effective-dart)

-analysis_options.yaml
--Vamos a desglosar los diferentes apartados que tenemos dentro de este archivo:

-include: Aquí vamos a incluir la URL, de algún archivo en específico

-analyzer: Entrada para customizar el static analyzer.

-exclude: Entrada para excluir algunos archivos del static analysis.

-strong-mode: Aquí dentro tenemos las opciones: implicit-casts/ implicit dynamic, para chequos más estrictos.

-errors: aquí vamos a ignorar una serie de severidades de analizadores de errores

-enable-experiments: Las entradas para ejemplos de features experimentales.

-linter: aquí vamos a tener las rules:, dentro de estas vamos a tener el nombre de cada una de ellas acompañadas de un true/false.


## Sound Null Safety:
Vamos a explicar cómo se aplica Sound Null Safety en Dart.

-La creación de Null Safety se realizó debido a que anteriormente se producían numerosos fallos cuando las aplicaciones estaban en produción. Arreglar el problema cuando estas aplicaciones están en produción puede llevar mucho tiempo y esto puede ser la destrucción total de la reputación de nuestra aplicación.

Esto hace que ahora los errores se van a mostrar en tiempo de edición, cuando estamos trabajando escribiendo el código. No en el run time como se realizaba anteriormente, ya que esto puede ser demasiado tarde para nuestra aplicación.

-Para evitar esto se introdució Sound Null Safety en nuestras aplicaciones.

-Esto se ha traducido en que no tengamos valores null donde no queramos o experemos tenerlos. 

-Con Sound Null Safety cuando decimos que un tipo no va a ser null, entonces eso no puede ser null. Esto también va a ayudarnos a tener binarios más pequeños y  ejecuciones más rápidas.

-Null safety Changes:
--Los tipos no pueden ser nulls, al menos que nosotros digamos que estos sí pueden ser null
--Los errores de valores nulls en tiempo de ejecución, se han convertido en errores en tiempo de edición, lo que nos ayuda a poder ver estos errores y arreglarlos de una forma más rápida.
-El objetivo de Null Safety no es eliminar el null:
--Null va a seguir existiendo en Dart
--NUll muestra la ausencia de valor
--El problema no es tener null en nuestra aplicación, es tener null donde no queremos tenerlo.
-El objetivo de Null safety es tener el control de donde, cómo y cuándo null puede fluir a lo largo del programa.



-Diferencias en el Dart's Type System:
[link | 1:48](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=3)

--Before: La clase padre en Dart, es la clase Object, esta es la clase de la que todas las demás subclases extienden.

--After: Object sigue siendo la clase padre, pero a diferencia de lo que teníamos anteriormente, null no es una instancia de la clase Null, esta ha pasado a estar más arribar jerárquicamente en incluso separado de estas, ya que todos los tipos en null safe Dart son non nullable por defecto.

Esto significa que cualquier tipo de dato puede ser null por defecto. Lo que ha separado a Null del resto para poder tener un mejor uso del null en Dart. El objetivo no es eliminarlo, es convertirlo es algo con mayor utilidad en Dart.

--También debemos tener en cuenta que _implicit downcast_ has sido eliminado. Esto se ha eliminado a partir de Dart >=2.12.0


-Ahora podemos decir que los tipos de datos han quedado divididos, en dos grandes tipos:

-Non-nullable types. Object,double,num,etc...

-Nullable types. Object?, double?, num?

--La única diferencia es que estos pueden ser iguales

--Debemos tener en cuenta que algunos métodos que usamos en non-nullables no van a estar permitidos en nullables. Para esto vamos  a tener que hacer uso de un signo para que nos permita poder acceder a estos métodos sin problemas.

--Los métodos que tenemos dispobibles para nullables, son toString(), == y hashCode, pero para poder acceder a más métodos tenemos que hacer uso del signo que antes hemos mencionado, el cual, vamos a verlo más adelante.

--El tipo Never fue un tipo añadido en la parte inferior del arbol de tipos y puede ser usado para interrumpir el flujo de la aplicación, para esto lanzará una excepción.

_-Podemos resumir que Null Safety se basa en que no tendremos un valor null, a menos que nosotros deseemos que un valor sea null._


-Esto ha eliminado Implicit Downcast
-Ha eliminado Null de ser un subtipo de algún tipo


**--IMPORTANTE--**En Dart y en la mayoría de lenguajes. Cuando creamos una función, esta tiene que retornar algo, a no ser que sea void. En caso de no retornar algo, por default va a retornarnos null. Lo que vamos a tener un error, ahora con Null Safety, vamos a ver el error en tiempo de edición.


--Variables no iniciadas. Debemos tener en cuenta que:

-Variables top level y static fields pueden ser accedidos desde cualquier parte de nuestra aplicación, deben estar inicializadas.
-En las propiedades de las clases no podemos tener, debemos tener parámetros y tenerlas inicializadas antes de que estemos en nuestro constructor. Los parámetros opcionales deben tener un valor por defecto.

Debemos tener en cuenta que las variables locales, no tienen por qué ser inicializadas, pero las variables top level, sí deben serlo.


--Dart Enhanced control flow analysis.
[link | 2:00](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=4)

--Debemos tener cuidado cuando usamos el null assertion operator !, ya que esto puede conllevar a errores en nuestras aplicaciones.


## Dart Variables
--Dart es un lenguajes de programación orientada a objetos. Esto es facilmente comprobable ya que la mayoría de Dart está creado sobre una clase. Los objetos son instacian de estas clases. 

-Todo lo que colocamos dentro de una variable en Dart en un objeto, esto es una instancia de una clase.

-Dart es un lenguaje fuertemente tipado, esto significa que todo tiene un tipo.

-Las anotaciones de tipos explícitas son opcionales. Dart es capaz de inferir el tipo de dato por sí sólo
**--IMPORTANTE--**
[link](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=4)

_--> Para esto tenemos los ejemplos de var keyword (que asigna el tipo de dato en tiempo de compilación) y dynamic que asigna el tipo de dato en tiempo de ejecución._

**--PRUEBA--**
Podemos realizar facilmente una prueba para comprobar esto. De la forma siguiente podemos ver cómo funciona esto en un editor:

`var a = 5;`
`dynamic b = 9;`

--Tras escribir esto, si pasar el cursor por encima de var, podemos ver que nos dice int, en cambio si lo hacemos enciame de dynamic, esto será de tipo dynamic,  hasta que estemos en la ejecución de nuestra aplicación, en este momento es cuando se le asignará el tipo de dato. Podemos realizar otra comprobación para esto. 
`print(b.runTimeType);`

--Si hacemos esto, nos va a devolver int, como el tipo de dato de b.


-Dart es un sistema de tipado seguro, esto no puede nunca ser evaluado en un estado desconocido.

-Las variables no pueden contener null, a menos que nosotros digamos que queremos que tengan null.
int a; (Non nullable)
int? b;(Nullable);

En caso de que queremos poder decir que no va a ser null, podemos añadir la !, null assertion operator, para decir que este no va a ser null, y que el no tiene por qué preocuparse por este.

Esto vamos a tener que realizarlo en ocasiones como cuando realicemos lo siguiente:
`String? nullableString;`
`String nonNullableString;`
--Esto nos va a lanzar un error que para evitarlo tenemos que usar ! en la variable nullableString para evitar este.
`nonNullableString = nullableString;`
Esta sería la forma de evitar este tipo de error
`nonNullableString = nullableString!;`


-Dart es un ecosistema basado en paquetes. Ya hemos dicho que cada proyecto de Dart es realmente un paquete.

-Cada paquete puede depender en otros paquetes.

-Los paquetes de Dart usan librerias para compartir el código unas con otras.

-Las librerías son almacenadas dentro de la carpeta lib.

-Los archivos fuera de la carpeta lib, no son compartido con otros paquetes.



## Keywords
--Debemos tener conocer las diferentes keywords que tenemos en Dart
[link - 2:14](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=4)

--Debemos tener en cuenta que tenemos que EVITAR usar estos keywords reservados como identificadores.

-Bajo algunas circunstacias podemos usar los que están marcados con los identificadores (1,2,3)

[keywords | documentation](https://dart.dev/guides/language/language-tour)

--En algunas ocasiones puede que tengamos que usar estos keywords como identificadores, un identificador de una variable, es el nombre que le damos a esa variable.


-->Las marcadas con 1 -- son llamadas Contextual keywords. Esto significa que tienen significado sólo en ciertos lugares dentro del código, esto es en función del contexto. EJ: async, show, sync


--> Las marcadas con 2 -- Estas son llamadas built-in identifiers. Ej as, covariant, deferred, dynamic.

--> Las marcados con 3 -- son soporte asíncrono. Ej yield, await.

--El resto de keywords que no tienen un número, no pueden ser usadas como identificadores bajo ninguna circunstacia.


## Variables de Dart
Podemos tener 4 tipos de variables de Dart. Esto va a depender de donde las declaramos en nuestro programa

-Top-level: Estas no van a estar conectadas a ninguna clase y objeto. Estas también son llamadas globales, ya que pueden ser accedidas desde cualquier parte de nuestro programa. Estas van a estar fuera de los objetos y clases y podemos acceder a ellas desde cualquier lugar de nuestra programa.

-Static: Las variables que están conectadas con clases y objetos. Estas son las static e instance variables. Para las variables static, usamos el keyword static delante previo al tipo de dato que van a tener estas.

-Instance: Estas van a ser campos o propiedades de dentro de una clase.

-Local: Las variables locales, son las que tienen un local scope. Esto significa que sólo pueden vivir en un contexto local de un método o función y que no puede ser accedidas desde fuera de estas.




--Declaración estándar de variables.

`String car = "BMW";`

Esto se puede complicar hasta llegar a tener lo siguiente en la declaración de variables.

`static late final int temp = checkTemperature();`


--Antes de llegar a las declaraciones de variables complejas, vamos a empezar por las declaraciones simples, así como viendo las diferentes partes que las componen.

String car = "BMW";

--car= es el nombre de la variable o el identificador
--"BMW"; = Es el valor de la variable, y es una instancia del Objeto del tipo que hemos declarado en delante de la variable. En nuestro caso "BMW" es una instancia del Objeto String, que ha sido asignada a la variable car String.
--String: Es el tipo de la variable, que puede ser nullable o no nullable.

-Las variables en Dart almacenan referencias de un Objeto. Por lo que car, es una referencia a un Objeto String que tiene un valor de "BMW" que está almacenado en la memoria interna de Dart.

-El operador de asignación = es opcional. Dart no permite que una variable no tenga valor. Por lo que en caso de no dar un valor a esta, Dart va a asignar null como el valor de esta variable.

-Las variables que no son nullable, no pueden tener null como valor, estas deben ser inicializadas antes de accederlas a un valor que no sea null antes de ser accedidas o usadas, pero no tiene por qué ser necesariamente en su declaración.


_-How to declare a variable?_
[link - 2:20](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=5)

Cómo debemos declarar una variable en función de si es Top-level, static, instance o local.

**-Top level nullable variables.** Pueden ser no asignadas en su declaracion y van a tener un valor de null o podemos asignar el valor del tipo que hemos declarado. También podemos declararla sin inicializarlas y más tarde realizar la declaración de estas. Pero debemos tener en cuenta de que de no hacerlo, tendremos un valor null en nuestras variables.

**-Top level no nullable variables:**
Las variables no nullable, tienen que ser inicializadas en su declaración con un valor del tipo que hemos declarado. Estas no pueden ser no inicializadas. Podemos usar el keyword late, en caso de que estemos 100% seguros de que estas van a ser inicializadas más tarde. Debemos estar seguros de que van a ser asignadas antes de que se accedan.

**-Static variables:**
Estas son variables que pueden ser accedidas sin tener que crear una instancia del objeto o clase dentro de la cual fueron creadas. Ej: en lugar de tener que hacer esto: 
--Aquí estamos creando una instancia
`print(A().s);`
--Debido a su declaración como static, estas pueden ser accedidas de la siguiente forma, sin tener que crear una instancia de dicha clase u objeto:
`print(A.s);`

--Debemos tener en cuenta que como consecuencia de su comportamiento, debemos tener en cuenta, que estas no pueden ser inicializadas en el constructor de una clase. Por lo que debemos asignarlas en la declaracion de la variable o después usando el operador late en caso de estar trabajando con non nullable variables.


**-Static Nullable variables:**
-Estas pueden no ser inicializadas en la declaración, en este caso van a tener un valor de null hasta que se le asigne un valor a estas variables. También podemos asignar el valor en la declaración usando el tipo que hemos declarado para la variable o con null. También podemos asignarles el valor más tarde. Esto podemos realizarlo antes o después de usar la variable, pero debemos tener en cuenta que si no asignamos el valor antes de usarlas, este será null y tendremos un no exception errors.

**-No nullable static variables:**
-Estas deben ser asignadas en la declaracion con un valor del tipo que hemos declarado. También podemos no inicializarlas en la declaración lo que nos va a arrojar un error en caso de no usar late, para decir que estamos seguros que esta va a ser inicializada con un valor antes de que tengamos acceder a esta o usarla. Para inicializarla después tenemos que usar late, para decir que esta será inicializada, y debemos inicializarla para evitar errores en nuestro programa.


**-Instance variables**
-Estas sólo existen dentro de la instancia de una clase, por lo que debemos tener en cuenta el constructor de la clase en la inicialización de esta variable.

**-nullable instancia variables**
-Pueden no ser declaradas en la declaración y serán null. O podemos asignarles un valor o null. También podemos asignasrlas dentro del constructor. Esto puede ser como un argumento del constructor, en la lista de inicializaciones o puede ser inicializada dentro del cuerpo del constructor. También podemos asignarlas después del constructor o antes, pero debemos tener en cuenta que pueden ser null y provocar un error 

--Aquí vamos a mostrar las diferentes formas:
-->Dentro del constructor como un argumento;
`double? nullableInstance;`
`A({required this.nullableInstance});`
--> En la lista de inicialización:
`A({required this.i}) : nullableInstance = 30;`
--> Dentro del cuerpo del constructor:
`A({required this.i}){`
 `nullablaInstance = 30;`
`};`


**-No nullable instance variables:**
-Estas pueden ser asignadas en la declaración con un valor del tipo que hemos usado en la declaración de la variable, estas no pueden tener un valor de null por defecto. No tienen por qué ser asignadas en la declaración de la variable, pueden ser asignadas en la declaración del constructor como un argumento del constructor o en la lista de inicialiazaciones. Pero no pueden ser inicializadas en el cuerpo del constructor. Tambien podemos usar late en la declaración de la variable, pero tenemos que asignarle valor antes de acceder o usar la variable. Incluso podemos realizar la asignación dentro del cuerpo del constructor.

**-Variables locales**
-Las variables locales, son variables que tienen un scope local, estas pueden ser declaradas dentro de una función, y sólo va a estar disponible dentro de esta función.

**-Nullable local variables:**
-Estas pueden ser nullable y no asignarle el valor en la declaración, podemos asignarle el valor. Podemos asignarle el valor antes o después de usarla, pero debemos tener en cuenta que el valor puede ser null y esto nos provoca un error null exception error.

**-Non nullable local variables:**
-Estas variables pueden ser asignadas en la declaración con un valor del mismo tipo que hemos declarado.  No es necesario asignarlas en la declaración, en este caso tendremos que declararlas antes de usarlas, en este caso vamos a tener un error. Para poder hacer esto vamos a tener que usar late keyword, para poder usarlo más tarde, pero siempre antes de que hagamos uso de estas.


--Usando late:
-Hemos usado late para decir que vamos a inicializar más tarde una variable no nullable antes de ser usada para evitar errores en nuestro editor. Pero late puede ser usado con otro contexto. Cuando declaramos una variable y al mismo tiempo le asignamos un valor, aquí SI usamos late, va a tener el significado de inicializar nuestra variable de forma lazy. Ej:
`late int value = 100;`

--Aquí no necesitamos usar late para declarar y asignar el valor de nuestra variable, pero al hacerlo esta será lazy. Esto puede ser útil cuando estamos declarando variables y realizando una asignación que va tomar cierto tiempo en realizarse. Al usar late, estamos haciendo que esta no sea inicializada cuando la estamos asignando, si no que esto ocurrirá cuando la accedamos a ella por primera vez. EJ

`class WeatherStation{`
`late int temperature = readTemperature();`
`int readTemperature() => 25;`
`}`

`void main{`
`//La campo temperatura no es inicializado aquí`
 `var weatherStation = WeatherStation();`

`//En su lugar este es inicializado aquí, cuando es accedido por primera vez`
`print(weatherStation.temperature);`

`}`



**-Las anotaciones de tipos de datos son opcionales en Dart** _-IMPORTANTE-_
-Como dijimos anteriormente estas son opcionales, ya que podemos usar var, en la declaración de las variables para que estas sean asignadas en tiempo de compilación. Usando dynamic, hacemos que sean asignadas en tiempo de ejecución.

-var (tiempo de compilación)
-dynamic (tiempo de ejecución)

--Vamos ver las diferencias de forma más profunda.
-Cuando usamos var, vemos que el tipo de dato es asignado en tiempo de compilación, por lo que cuando estamos usando var y estamos trabajando con un editor, con simplemente pasar el cursor encima de estas vamos a ver cuál es el tipo de nuestras variables. Para asegurarnos de esto podemos realizar lo siguiente:
`print(variable.runTimeType);`

--Cuando estamos usando dynamic, esto va a ser asignado en tiempo de ejecución, si pasamos el cursos por encima van a ser dynamic, lo que nos dice que puede ser cualquier tipo de dato, hasta que realizamos la ejecución de este, no sabemos el tipo de dato que vamos a tener. Aquí también podemos realizar la prueba que hemos hecho antes para comprobar esto.

En dynamic debemos tener en cuenta que cuando usamos dynamic, aunque nosotros sepamos el tipo de dato que vamos a estar trabajando, no vamos a poder usar los métodos exclusivos de cada tipo de dato, ya que el progama no sabe el tipo de dato que estamos usando hasta que no se ejecuta nuestro código.

-Por qué nos interesa entonces usar dynamic en lugar de var??

--Cuando declaramos una variable con var y le asignamos un valor, este no puede volver a ser reasignado a otro tipo de dato, esto provocará un error en nuestro programa. Ej:
`var v = 5;`
`v = 5.55;`
--Esto va a provocar un error en nuestro programa.

--Por el contrario cuando usamos dynamic, podemos declarar una variable y asignarle un tipo ded dato y después podemos asingar otro tipo de valor sin problemas en nuestro programa.

`dynamic a = 5;`
`a = "String";`

--ESto es completamente válido cuando usamos dynamic.


--IMPORTANTE--Qué pasa cuando declaramos una variable con var sin inicializar su valor. EJ:
`var x;`

Cuando realizamos esto, se le va a asignar el tipo dynamic, por lo que vamos a tener los mismos beneficios que si hubiéramos usado dynamic x;
Entre otras ventajas vamos a poder asignar un valor de un tipo de dato y después poder volver  a realizar una re-asignación del valor de este a otro tipo de dato sin problemas en nuestro programa.

--En caso de no asignar ningún valor a esta variable, el valor de esta va a ser igual que cuando declaramos cualquier otra variable y no le asignamos un valor, este será de asignado con una valor null.

-dynamic is nullable, aunque no tengan ? al final de el tipo de valor.

-dynamic es muy útil tenemos una lista de diferentes tipos de valores, de esta forma cuando se realizar la ejecución del programa, vamos a tener el tipo de dato correcto en cada momento. Ej:
`List<dynamic> randomList = [1,"String", 5.0];`


## dynamic vs var vs final vs const
--Este es el orden del tipo de declaración de variables menos restrictiva a las más restrictiva an Dart.

Siendo dynamic, la menos restrictiva y const la más restrictiva de todas.

-dynamic: Puede cambiar el tipo de dato de la variable, y puede ser reasignada a otro valor, ya sea este del mismo tipo de dato o distinto.

-var: No puede cambiar el tipo de dato, pero puede reasignar el valor a otro valor siendo este del mismo tipo de dato.

-final: No puede cambiar el tipo de dato, la variable no puede ser reasignada a otro valor.

-const: No puede cambiarl el tipo de dato, la variable no pueder ser reasignada a otro valor.


**-Cuál es la diferencia entre final y const?**

-const: puede ser usado para variables, valores y para constructores que van a tener un valor constante o para un objeto.

--Cuando usamos `int a = 5;` aunque nosotros no nos damos cuenta, realmente lo que está ocurriendo es la siguiente asignación. `int a = const int(value:5);`
Lo que declara como constante es 5, por lo que a, no es constante y este valor si puede ser reasignado. Nosotros podemos realiar `a = 6; a = 9;` sin tener ningún error en nuestra programa. Esto lo que significa que nuestra variable no es constante, pero sí está siendo asignada a un valor constante.


-Cuando usamos `const int a = 5;`. Cuando realizamos este tipo de declaración de variables, aquí estamos diciendo que no sólo el valor pero que toda la variable va a ser constante, por lo que no podemos realizar reasignación del valor de esta. 

--> Debemos tener en cuenta que cuando declaramos una variable como constante, no sólo estamos diciendo que está será constante, si no que su valor también va a ser constate también. Ej:
`const list = [1,2,3];`

--> Sin embargo cuando lo realizamos al revés, esto no es así. Cuando asignamos un valor constante a una variable esto no hace que la variable sea constante. Ej:
`var list2 = const [1,2,3];`
--Esto no hace que list2 sea una variable constante. Como si lo era el ejemplo anterior. Estos detalles son importantes.


-Las variables final, similarmente como las variables const, no pueden ser reasignadas, pero la diferencia es que estas no hacen que el valor con el que son asignadas como constantes (como ocurre con const). Ej:

`final list3 = [1,2,3];`

Tras esta declaración nosotros podemos añadir más elementos o modificar los elementos de esta lista de la siguiente forma:

`list3.add(4);`
`list3.add(6);`
`list3.add(5);`

Al ser final y no const, podemos cambiar/modificar el valor del contenido de la variable a la que han sido asignadas. Pero no podemos asignar la variable a otro tipo de lista, esto no es posible.

Para que los valores no puedan ser modificados, tendríamos que declarar la lista de la siguiente forma:
`final list4 = const[1,2,3];`
Asignándolo de esta forma, los valores no podrán ser cambiados/modificados, pero realizar eso sería igual a realizar lo siguiente:
`const list4 = [1,2,3];`
--> Por lo que no tendría sentido realizarlo como hemos mostrado anteriormente, ya que es lo mismo que declarar la variable como const. Incluso en este caso el editor nos dirá que prefiere const a usar final para la declaracion de esta variable.

Incluso podemos realizar una prueba para saber el hashcode de estas variables.Esto lo realizamos de la siguiente forma:
`final list4 = const[1,2,3];`
`const list5 = [1,2,3];`

`print(list4.hashCode);`
`print(list5.hashCode);`

--> Tras realizar esto vamos a comprobar que ambos tienen el mismo hashcode ya que apuntan a la misma lista en tiempo de compilación.

**-RESUMEN-**
-Podemos concluir que final fue creado para marcar las variables como no reasignables, que puede tener valores no constantes que pueden ser modificados más tarde. Por el contrario, const, va a tener un valores constantes que van a ser absolutamente inmutables por defecto. 

Por otra parte debemos tener en cuenta que los valores de final deben ser conocidas en tiempo de ejecución. Mientras que los valores de tipo const deben ser conocidos en tiempo de compilación. De lo constrario esto provocará un error en nuestro programa.















