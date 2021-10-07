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

--Debemos tener cuidado, podemos realizar lo siguiente:
``final list4 = const [1,2,3];``
`list4.add(5);`
`list4.add(9);`
`list4.add(6);`

La primera declaración está haciendo const, el valor que le hemos asignado a la variable, aunque tras esto nos permite poder realizar add a nuestra lista, esto aunque no nos marque error el editor, cuando corramos el código vamos a tener un error, ya que las variables final se asignan el tiempo de ejecución.

-Debemos tener en cuenta que no podemos usar const (asignado en tiempo de compilación) para cálculos u operaciones que se realizan en tiempo de ejecución. Para esto tendremos que usar final (ya que esté es asignado en tiempo de ejecución).

-Si queremos tener una instancia const dentro de una Clase u Objeto, tenemos que declararla static para que  sea accedida en tiempo de compilación sin que tenga que ser instanciada la clase en tiempo de ejecución:
`static const b = 5;`

--const puede ser usado solo para top level, static o local variables. Variables de instancias no se puede realizar con const.

--Usar final y const para clases tiene un gran ventaja tiene que ver con el rendimiento. Si creamos una variable con una instancia, llamada a, de una clase con var que tenga una list similar a otra, llamada b. Tras esto corremos reaizamos un print para los hashcodes de estas variables vamos a ver que son totalmente distintos. Ej:
`var c1 = C(list: [1,2,3]);`
`var c2 = C(list: [1,2,3]);`

--Esto va a tener diferentes hashCodes.

**--IMPORTANTE--**El gran uso y ventaja de final y const en las clases es el siguiente. Cuando creamos una clase queremos que el valor sea const, pero que las propiedades de dicha clase deben ser final para poder ser modificadas. Para esto tenemos que declarar las propiedades de nuestra clase como final y nuestro constructor con const. Tras esto si volvemos a crear las variables con instancia de nuestra clase, y hacemos la comprobación del hashCode, vamos a poder comprobar que el hashCode es el mismo en ambos casos. EJ:

`class C {`
 `final List<int> list;`
`const C({`
 `required this.list,`
`});`
`}`

`var c1 = const C (list : [1,2,3]);`
`var c2 = const C (list : [1,2,3]);`

`print(c1.hashCode);`
`print(c2.hashCode);`

--Creando la clase con final para las propiedas, const para el constructor y usando const cuando estamos creando nuevas instancias de nuestra clase, podemos observar que vamos a tener el mismo hashCode cuando estamos creando instancias con el mismo valor de nuestras clases, esto va a suponer una mejora en el rendimiento de nuestros programas. Cuando nos muestra el mismo hashCode es porque está haciendo referencia al mismo espacio de memoria en nuestro programa.


## Dart Built-in types
-Debemos tener en cuenta que el valor al que está asignado una variable es un Objeto instanciado de una clase del tipo que hemos declarado nuestra variable. EJ:
`String s = "Hello";`
`int a = 5;`
`List<int> lista = [1,2,3];`

--Aquí tenemos variables, y el valor asignado sería un Objeto instanciado del tipo que hemos declarado cada una de las variables.

-Esto puede resultar inusual, ya que estamos acostumbrados a ver la creación de variables con instancias de una clase, de esta forma:
`Car car = Car(make:"BMW");`
`Person car = Person(name:"WCKD");`

-Entonces debemos preguntarnos, por qué Dart nos permite instancias objetos básicos de la primera forma. Esto es porque esto nos ayuda a optimizar el rendimiento y la facilidad para escribir el código.

--Debemos tener en cuenta que "Hello", 5 y list, son correspodientemente, String literal, int literal y list literal. Debemos saber que de cada uno de ellos, en el caso del String literal del cual un Objeto String puede ser creado.

--También debemos tener en cuenta que estos literales son realmente valores constantes. Por lo que si creamos 20 int variables, no vamos a tener 20 int Objets creados en la memoria, lo que vamos a tener es sólo un int const con todas las variables apuntando o teniendo una referencia a esta constante. Esto es la forma en que Dart maneja esto para poder optimizar el rendimiento.

-Tras esta aclaración debemos ver los Dart Built-in types:
 
**Qué son Built-in types?**
-Esto son los tipos que vamos a encontrar por defencto en el SDK de Dart core folder (dart.core). Para poder acceder a dart.core, debemos realizar ctrl + click en alguno de estos tipos como int, String, etc... esto nos va a llevar al archivo donde estos fueron declarados. También podemos acceder a esto podemos entrar desde tools/dart-sdk/lib, dentro de lib vamos a tener diferentes folder con los archivos de nuestro sdk. Dentro de core vamos a encontrar las core libraries de Dart. Aquí vamos a encontrar la mayoría de los built-in types de Dart.

Los built-in types, se llaman así porque vienen creados en el core libraries y no tenemos que realizar  ninguna importación para poder tener acceso a estos. EJ: Para declarar un int o String no tenemos que realizar la importación de ningún paquete, ya que estos vienen pre-creados en nuestra core library.

Hay otro tipo de tipos de datos, que vamos a tener que importar ciertas librerias como math, etc para poder tener acceso a estos .

Algunos de estos built-in types son los siguientes:
-Numbers(num, int, double);
-Strings(String)
-Booleans(bool);
-Lists(List)
-Sets(Set)
-Maps(Map)
-Runes(Runes)
-The null value (Null)
-Object
-Future & Stream
-Iterable
-Never
-dynamic
-void


**-->Numbers (num,int,double)**
[link | 2:47](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=6)

-Debemos tener en cuenta que la jerarquía es num en la cima y por debajo tenemos int y double, lo que convierte a int y double en subtipos de num.

-Esto nos dice que int y double pueden acceder a los métodos que tenemos en la clase num.

-El tipo num, puede albergar tanto valores int como double. Los métodos operadores dentro de estos van a funcionar almismo tiempo tanto en tipos int como en tipos double.

**--IMPORTANTE--** Debemos tener en cuenta que int y double al ser subclases de num, esto nos ofrece ciertas ventajas. Por ejemplo podemos sumar int + double aún siendo diferentes tipos de datos.

--Por que tenemos int y double, si tenemos num?
Esto se debe a que cada uno de estas subclases tienen sus métodos específicos que no están en la clase padre, por lo que tener subclases aporta ventajas para   nosotros al trabajar con estos. EJ: el método isOdd sólo está disponible en int, por lo que ni num, ni double podrá tener acceso a él, aún cuando int es hijo de num. Por esto es importante conocer las peculiaridades de cada uno de estos.

--Desde num tendremos acceso a los métodos que están disponibles para ambas subclases, pero no a las específicas de cada una de ellas.

--Cuando declamos una variable como num, el valor que se le asigna a esta puede ir cambiando de int a double a lo largo de nuestro programa, algo que no es posible si le asignamos un tipo de dato en concreto.


**--> Strings**
-Strings son listas de caracteres. Poemos acceder a cada uno de estos de forma sencilla usando ciertos métodos.

-Para crear un String podemos hacerlos entre comillas simples o comillas dobles.

-Para interpolar variables en un String, debemos usar $, en caso de tener que mostrar expressions values o métodos, vamos a tener que usar ${variable.método}

--Podemos concatenar varios String tan sólo escribiendo unos al lado del otro, o también usando el + entre ambos Strings. Ej:

`String a = "Hello";`
`String b = "World";`
`String simpleConcatenation = "Hello" "WCKD";`
`String plusConcatenation = a + b;`

--Cómo mostrar los Strings en varias líneas, para esto podemos hacer lo siguiente:

`String intro = "Hello, everyone! \n I'm WCKD";`
`String intro = """ Hello, everyone`
`i'm WCKD""";`

-Para poder mostrar todo el backslash sin que esto sea un salto, para esto tengo que prefijar el String con r:

`String rawString = r"Im sergio \n testing";`

--También podemos mostrar carácteres unicodes

--Debemos tener en cuenta que los literal String, son valores const por lo que tener 2 variables con el mismo valor, va a hacer que estos tengan el mismo hashCode  y que apunten al mismo lugar en la memoria de nuestras aplicaciones.

**-->Boolean**
-Los booleans pueden tener 2 valores, true o false.

--Debemos tener en cuenta que los if, también se evaluan en si es true o false, en las condiciones de estos. Por esto no es necesario realizar EJ:
`if(b == true){`
 `print(true);`
`}`

Realizar esto, es lo mismo:
`if(b){`
 `print(true);`
`}`


-Los if statements, sólo trabajan con expresiones que se pueden evaluar en un booleano.

--Por esto en los if statements podemos usar métodos que se evalúen a true/false, como los siguientes:

`if(a != 0)  || if(name.isNotEmpty) || if(passenger != null`)



**--> Lists**
-Las listas son uno de los tipos más cruciales, las list son el tipo de colleción más comun en todos los lenguajes de programación. Estos son un grupo ordenado de objetos

--Un objeto iterable es una colección de elementos que pueden ser iterados. Estos usando 0 based index. Por lo que 0 es el índice del primero y list.length - 1, es el último índice de estas listas.

--Las listas son un tipo genérico, esto significa que puede tener Objetos de múltiples tipos de datos. Podemos crear listas de int, bool, etc... 

--Al ser de tipo genérico, en las listas podemos crear incluso de tipos basados en un clase y una infinidad de posibilidades.

--También podemos tener listas de varios tipos de datos, usando dynamic (debemos recordar que los dynamic asignan el tipo de dato en tiempo de ejecución) o usando Object oriented programming concept.

--En caso de que queremos tener varios tipos de datos distintos en nuestra lista, debemos saber que nuestro top no nullable type, es Object por lo que podemos usar Object, como tipo de dato en las lista para poder usar varios tipos de datos en ellas, desde int, double, String,etc...

--En caso de que también queramos tener valores de tipo null, debemos usar Object? para que podamos albergar tipos de datos null dentro de nuestra lista.

**--IMPORTANTE--** Aunque creemos nuestra lista con diferentes tipos de datos usando Object, tras esto cuando queremos acceder a cada uno de los elementos que hay dentro de esto, es recomendable realizar un casting apropiado a su tipo de dato, para poder tener acceso a los métodos específicos de cada tipo de dato.  Ej:

`List<Object?> complexList = [3,2.55, 4, "Hola", true, null];`

--Cuando hemos creado este tipo de list, tras esto deberíamos realizar un casting adecuado, para tener cada tipo de dato en lugar de trabajar con Object, lo que nos puede perjudicar. Lo haríamos de la siguiente forma:

`var integerValue = complexList[0] as int;`
`var doubleValue = complexList[1] as double;`
`var stringValue = complexList[2] as String;`
`var boolValue = complexList[0] as bool;`

--Realizando esto, ahora vamos a poder acceder a los métodos específicos de cada tipo de dato, lo cual es la manera más apropiada de trabajar.

--Para realizar cast, debemos usar la keyword as.

--También debemos tener en cuenta cuando estamos realizando un cast, que podemos tener valores que sean null o no nullable, debemos tener cuidado cuando estamos trabajando con diferentes tipos de datos.


--Debemos tener especial atención con los tipos de datos trabajando con null safety, ya que podemos tener la siguiente variedad de valores en nuestras variables:

`-List<int> a = [1,2,3];` -Esta lista es no nullable y  los valores dentro de ella también son no nullable
-List<int?> b = [1,2,null]; -Las listas pueden ser no nullable y tener valores que sean de tipo null.
-List<int>? c = [4,5,6]; -Las listas pueden ser nullable, pero con datos de tipo no nullable.
-List<int?>? d = [7,8,null];
List<int?>? e = null;
 -Podemos tener listas que sean nullable, y los valores que contenga también puede ser de tipo nullable.

--Debemos tener especial cuidado en la declaración de nuestras listas, así como con el tipo de dato que van a manejar para que no tengamos errores que no esperamos en nuestros programas.


**_-Cómo crear una lista?_**
-Ya NO podemos crear una lista, de la forma tradicional:
!!Esto ya no es posible!!
`List<int> list = List();`

-En su lugar tenemos que usar lo siguiente, list literals:
`List<int> a = [];`
`List<int> b = [1,2,3];`

--Esto puede contener cualquier cantidad de elementos dentro o incluso estar vacía.

--También podemos usar otro tipo de constructores como:

`List<int> c = List.filled(3,3);`
`List<int> c = List.empty();`
`List<int> c = List.generate(3,(index) => index);`

--Debemos tener en cuenta que algunos de estos constructores, tienen una propiedad growable, que puede ser true o false. Esto es para que la lista pueda ampliarse tras su creación o no.

--Sin embargo cuando estamos usando list literals, estas listas van a ser growable por defecto.

--Las listas y colecciones son un tema demasiado grande por lo que tan sólo vamos a mostrar algunos de los métodos más importantes y relevantes de estas.

--Spread operator(esto es una forma eficiente de insertar gran variedad de elementos en una lista):

`List<int> a = [...a];`
[link | 3:08](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=6)

**--IMPORTANTE--**Debemos saber qué hacen los puntos:

-- **. & ?. & !.**
Usamos . en un Objeto para acceder a sus campos de las clase o propiedades, así como a los métodos de estas.

Usamos ?. (llamado null aware operator). Este coloca delante del . una ? --- esto se hace para asegurar que  accederemos a los que hay detras en caso de que no sea null. Por ejemlo, esto llamará al método de una variable, en caso de esta no ser null. Esto se puede ver como si creáramos una condición que dijera en caso de no ser null, llama a este método.

Debemos no mezclar esto con !, este se usa para llamar al método de una variable, independientemente de que sea este null o no. 

-- **.. & ?..**

Usamos .. (cascade operator). Este es usado para llamar multiples campos, objetos o métodos como si fuera una cascada, uno detrás de otro. Ej:
_En lugar de realizar esto:_
list<int> list1 = [1,2,3];
list1.sort();
list1 = list1.reverted.toList();
list1.addAll([4,5,6]);
list1.sort();
list1 = list1.map((e) => e +1).toList();
print(list1);

Vamos a realizar, lo anterior, pero usando el cascade operator:

`List<int> list2 = [1,2,3];`
 `..sort()`
 `..reversed`
 `..addAll([4,5,6])`
 `..map((e) => e + 1);`
`print(list2);`

**--IMPORTANTE--**Debemos tener en cuenta una diferencia importante. Cuando usamos el cascade operator. Debemos tener en cuenta que cuando usamos métodos que necesitan ser reasignados para no perderlos. Esto pasa cuando usamos método como .map o .reverted. En estos casos necesitamos realizar una reasignación de estos o en caso contrario vamos a perder el valor o lo que nos retornan estos método.

-En cuanto a ?.. (null aware cascade operator). El uso de este es al igual que el null aware operator, pero en caso de no ser null, vamos a realizar las operaciones en cascada .


-- **... & ...?**

-... (spread operator) es usado para poder insertar valores de una lista en otras de forma sencilla. En caso de tener 3 listas. Ej:
var a = [1,2,3];
var b = null;
var c = [...a, ...b];

--En el ejemplo hemos usado el spread operator para poder insertar de forma fácil las dos primeras listas en la tercera lista.

- ...? (spread null operator). Este es exactamente igual al anterior pero se usa para comprobar que lo que vamos a hacer spread en otra lista no sea null antes de realizar el spread.


**--IMPORTANTE--**Una gran funcionalidad que Dart nos ofrece es collection if y collection for. esto significa que dentro de la lista podemos usar if y for para construir el contenido. Ej:

`var salesActive = true;`
`var salesMenu = [`
 `"offers1",`
 `"offers2",`
`];`

`var menu= [`
`"Home",`
`"Store",`
`"About",`
`"Search",`
`if(salesActive)`
 `for (var item in salesMenu) item,`
`];`

`print(menu);`


--Como detalle debemos tener en cuenta que list literals, no son constante por sí, para que sean constantes, tenemos que añadir const precediendo al valor que le estamos asignando. Es decir 2 listas con los mismos elementos no van a ser constantes y van a tener 2 hashCodes distintos, a no ser que, nosotros hagamos estas listas constantes usando const delante del valor que le estamos asignando a estas.

--Los tipos de datos de list tienen gran cantidad de métodos que podemos sacar gran partido de estos.


**--> Sets**
Los sets son colecciones desordenadas que contienen elementos únicos. Por el contrario las Lists, son colecciones de objetos ordenados que contiene elementos que no son únicos.

-Para crear un set lo hacemos así, debemos tener en cuenta que set acepta datos de tipo genéricos:

var set1 = Set();

Set<String> set2 = {"Hey", "WCKD"};

--Para poder usar var sin especificar el tipo de dato, tengo que inicializar los elementos del set para que así el editor pueda inferir el tipo de dato por nosotros de forma automática.
var set = {1,2,3};

var set4 = <int>{};

_--IMPORTANTE--_
--No podemos realizar la siguiente forma de crear un set.

var set5 = {};

-Esto se debe a que el editor va a entender que esto es un map en lugar de un set. Debido a que los map se crearon previamente a que se crearan los set en Dart y que sus sintaxis es similar. Si nosotros intentamos crear de esa forma un set, lo que el editor asigna es que tenemos un map, ya que estos fueron creados previamente a los set. Para que el editor sepa que estamos usando un set, debemos darle más info que le ayude a diferenciarlos de los map. Ej:

--Esto es un set
var set5 = {1,2,3};
--Esto es un map
var map5 = {}

--Aparte de esto, los sets son idénticos a los list. Incluso comparten los spread operator y también para hacer los valores constantes, tenemos que preañadir const a los valores de los set, en la asignación de sus valores


**--> Maps**
Los maps son Objetos que relacionando claves con valores <key,value>. Ambos keys y values pueden ser del cualquier tipo de dato.

Los keys tienen que ser únicos, pero los valores pueden repertirse. Esto es similar a un json.

--Tenemos diferentes formas de crear un map.
-Esto es el literal por defecto para un map
var map = {};

var map2 = {1:2, 2:2, 3:3};

-Aquí tenemos un map vacío al cual tendremos que crear los keys y asignarles un valor
var map3 = Map();
map3["wckd"] = "yay";
map3["value"] = "key";

print(map3["key"]);


--También podemos añadir claves y valores a una lista de la siguiente forma:

map1.addEntries([MapEntry(1,2)]);

--Podemos hacer uso también del spread operator en los maps.

var map3 = {...map2};

--IMPORTANTE-- Vamos a tener que hacer bastante uso de los maps en nuestras aplicaciones, ya que son el built-in type que vamos a tener que usar cuando estamos trayendo datos a nuestra aplicación en forma de json o cuando estamos realizando llamadas a una API.


**--> Runes**
[link | 3:19](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN&index=6)

-Las runas son una colección que se forma puntos decimales de código Unicode de un String (Decimal unicode code points of a String). Un code point es un valor único int que se identifica dado un caracter unicode de dentro de un String.

-Debemos tener en cuenta que un String es una secuendia de UTF-16 unidades de código. Una unidad de código, es una unidad de almacenamiento de un punto de código codificado. Un punto de código de un carácter unicode ha sido codificado a una unidad de código de 16 bits (código de punto hexadecimal). Por lo que un código de punto es un número hexadecimal.

-Esto significa que en un String en Dart se divide en cada uno de los caracteres y que cada uno de estos caracteres tienen un código de punto hexadecimal. Por lo que por debajo, un Sting es una lista de estos puntos de código hexadecimales. 

--Esto quiere decir que si creasmos una variable de tipo Runes y con ella creamos un Objeto de tipo Runes. Cuando hagamos un print de esto vamos a ver un punto de código de utf-16 de esa String que le estamos pasando a Runes. 

--Es casi seguro al 100% que no vamos a usar esto nunca pero es importante conoerlo y tenerlo en cuenta.


## Dart Funtions
[link - 3:21](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)

Las funciones en Dart son realmente Objetos que tienen un tipo y una clase de la que son instanciadas. Podemos encontrar las Functions, en el dart.core. Por lo que las funciones similarmente a int, string, list, las funciones son un built-in types.

--Teniendo en cuenta que las funciones en Dart son Objetos y que las variables son instancias de Objetos, esto nos brinda la posibilidad de realizar lo siguiente:

_-Podemos asignar una función a una variable._ Ej:
`Function funtionObject = first;`

--> Debemos tener en cuenta un detalle, cuando estamos realizando estas asignaciones usando una variable, tenemos que usar el nombre de la función sin (). Si nosotros usáramos paréntesis, estaríamos diciendo que se ejecute la función y que asigne el valor que retorna de esta a la variable. Pero nosotro no queremos eso, lo que quremos es que asigne la función a la variable, por lo que tenemos que hacerlo sin (). En caso de usar (), estamos diciendo que se ejecute la función.

_-Podemos pasar una función como el argumento de otra función_

Para esto tenemos que crear una funcion que acepte como argumento, el tipo de retorno y en el tipo de argumento que usar la función que queremos pasarle como argumento. Aqui tenemos un ejemplo:

`var functionObject = first;`
`second(functionObject,5);`

`void second(int Function(int) f, int a){`
 `print(f.call(a));`
 `print(f(a));`
`}`


`int first(int a){`
 `return a;`
`}`

--Para mostrar llamar a la función podemos hacer f.call(argumento) o simplemente realizar f(argumento)

_-Podemos retornar una función de otra función_

EJ:
`int Function(int) third() {`
 `return (a) => 5;`
`}`


--Debemos tener en cuenta que todas las funciones en Dart van a retornar un valor. Esto va a ser siempre así, cuando no retornar nada tenemos que usar void, esto significa que lo que retorna la función no siempre va a ser usado.

En caso de que no puediéramos especificar el retorno, Dart cuando no ve un tipo de dato de retorno, al igual que en otras ocasiones, le asignaría null y esto no nos conviene.

--Cuando tenemos una función que retorna una single expression, podemos simplificarlo de la siguiente forma:

`int first (int a){`
 `return a;`
`}`
-->Esto lo simpleficamos de la siguiente forma, usando un arrow expression. Aquí sólo podemos realizar una single expression, no podemos usar un condicional expression como una operador ternario (a?b:c), aunque si podemos usar un 
`int first (int a) => a;`

_-Funciones anónimas. _
-La mayoría de las funciones que vamos a usar van a ser funciones con nombre, pero también podemos tener funciones que no van a tener nombre, estas son llamadas funciones anónimas. Estas no requiren un nombre, sólo los parámetros y el cuerpo de la función. Estas son llamdas funciones lambda o closure. 

Por ejemplo cuando usamos .map((e) => null); esto es una closure expression. EJ:

--> Suponemos que tenemos una lista y que queremos convertir a mayúsculas. EJ:

`var list = ["hello","everyone","wckd"].map((s) => s.toUpperCase()).toList();`

--Esto sería un ejemplo de cómo usar una función anónima. La función es desde `((s) => s.toUpperCase())`

--En caso de que nosotros queramos usar una función que no sea anónima, podemos crearla de la siguiente forma, aunque esto será menos legible. Esto lo realizamos de la siguiente forma. Vamos a ejecutar una función dentro, por lo que primero vamos a crear la función y después vamos a llamarla desde nuestro map.

`String applyUpperCaseChanges(String s){`
 `return s.toUpperCase();`
`}`

`var list = ["hello","everyone","wckd"].map(applyUpperCaseChanges).toList();`

--Así es como crearíamos una función que vamos a llamar dentro del map para que se aplique a cada uno de los elementos que tenemos dentro de esta lista.

--También tenemos la opción de crear la función anónima que está dentro del map, de una forma más extensa, esto se haría de la siguiente forma:

`var list = ["hello","everyone","wckd"].map((String s){`
 `return s.toUpperCase();`
`}).toList();`

--Esto que hemos creado sería lo mismo que usar una arrow function. Debemos tener en cuenta que no es necesario asignar el tipo de dato que vamos a usar en nuestros argumentos, pero por ahora lo hemos usado para mayor claridad en el ejemplo, aunque no es necesario usarlo.


-Es recomendable que nos hagamos maestros usando funciones anónimas, ya que en Dart, esto se usa en todos los widgets. 

--Debemos tener en cuenta que cuendo estamos trabajando con Widgets, dentro del widget tree de nuestra aplicación, vamos a trabajar con gran cantidad de closuse o anonymous function. Debemos tener en cuenta que en estas el nombre de los parámetros son opcionales y que nosotros podemos cambiar el nombre de estos a nuestro antojo. Debemos entender esto bien para no tener problemas cuando estemos trabajando con los widgets.


**-Parámetros de las funciones**
-En Dart, tenemos 4 tipos de parámetros:

**_a-Required positional parameters:_**
Este tipo de parámetros son lo que se usan tradicionalmente en cualquier tipo de lenguaje, son llamados posicionales, ya que la posición en la que estos parámetros son colocados es importante. Deberemos respetar ese orden cuando estemos invocando nuestra función y pasándole los parametros. EJ:

`void requiredPositional(int a, int b) => print("$a $b");`


_**b-Optional positional parameters**_
Esos son similares a los anteriores, ya que tenemos que respetar el orden en el que los hemos creado cuando estamos llamando a esto, la diferencia es que son opcionales y no tenemos por qué usar todos los que hemos creado. Debemos tener en cuenta, cuando creamos estos, que para evitar erroes y tener null, tenemos que asignarles un valor por defecto. Después cuando invocamos la función podemos pasarle un valor o no, pero para evitar tener null, tenemos que asignar un valor por defecto. Para poder tener valores null y no tener errores, tenemos que crear la variables nullable (int?) Ej:

`var optionalPositional([int a = 5, int b = 10]) => print("$a $b");`


_**c-Required named parameters**_
Cuando usamos required named parameters, vamos a tener la ventaja de que cuando estamos invocando la función no tenemos que pasar estos en el orden en que los creamos, además vamos a tener el nombre el parámetro que estamos creando, esto ayuda a saber qué parámetros estamos asignándole valor. Estos son uno de los principales cimientos de los widgets de Flutter, ya que cuando estamos creando un widget en Flutter, los campos que vemos, son en realidad los nombres de los parámetros (named parameters) del constructor de cada clase específica. Para tener esto, tenemos que envolver entre {} los nombre de los parámetros de las funciones.

`var requiredNamed({required int b, required int a}) => print("$a $b");`

`requiredNamed(a: 20, b:30);`


_**d-Optional named parameters**_
Estos son exactamente igual que los anteriores, debemos saber que cuando usamos named parameters, estos son opcionales por defecto. Por lo que podemos tener tanto required como opcionales en la misma función. Pero debemos tener en cuenta las reglas para evitar null y errores del editor en nuestras funciones(Crear nullable values o asignarles un valor por defecto).

`var optionalNamed({int a = 6, required int b}) => print("$a $b");`

`var namedHybrid({required int a, int b = 9}) => print("$a $b");`

**--IMPORTANTE--**Debemos tener en cuenta una regla, en Dart podemos tener el número que queramos de required positional parameters y tener también parámetros opcionales, pero para poder llevar esto a cabo, tenemos que crear los required positional parameters al principio de nuestros parámetros y el resto detrás de estos. Los que podemos crear después de los requiredPositional, pueden ser tanto optional parameters [], o podemos crear named parameters tanto opctional comor required.

`var mixOfParams(int a, int b, {})`


-La mejor opción es trabajar con named parameters, ya sean required o optional, estos nos ayudan a poder trabajar de forma más sencilla.

**-Lexical scope--IMPORTANTE--**
[link | 3:36](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)


**-Dart operators**
[link | 3:42](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)

[Dart operators](https://dart.dev/guides/language/language-tour)

-La mayoria de los operadores que vamos a usar, son funciones, esto lo podemos ver si vamos a la libreria core y entramos en num.dart

--Por ejemplo debemos tener en cuenta que la mayoría de los operadores son funciones, cuando estamos realizando una suma (+). EJ:

`int a = 5;`
`double b = 6;`
`var c = a + b;`

--Un detalle importante a tener en cuenta, es que cuando realizamos una operación de este tipo, la + al ser una función, cuando realizamos esta suma, el operador + se llama sobre la primera variable. Esto quiere decir que en nuestro caso este + se está llamando sobre un int. En este caso esto no es de gran importancia, ya que los dos extienden de num, por lo que será igual, ya que llama a los mismos métodos. Pero debemos tener esto en cuenta.

--Debemos tener en cuenta que los operadores aritméticos de Dart tiene soporte  prefix y postfix para estos operadores. 


-Equality & relational operators
--Debemos tener en cuenta que en ciertos momentos, vamos a tener que sobreescribir el operador de igualdad ==, para esto podemos usar el vscode data class generator plugin para que nos sobreescriba este operador y el hashcode para poder comparar dos clases que tienen el mismo valor para que pueda decirnos si estos son iguales o no.


-Para esto también podemos implementar el paquete Equatable para extender nuestra clase de este paquete, esto va a ayudarnos a poder comparar 2 clases de forma sencilla.

-Type test operators
[link | 3:51](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)

_is, as !is_


-Assigment operators
[link | 3:54](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)


-Bit operators
[link | 3:57](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)


-Conditinal Expressions

## Control Flow statement
[link | 4:00:00](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)

--Dentro de estos tenemos gran variedad:

**if/else** --Esto podemos escribirlo usando un operador ternario (a?b:3). Para ahorrar líneas y mayor concrección en nuestro código

for loop(Aquí vamos a tener el tradicional for, for in(es menos robusto), forEach).


while loop (while(este examina la condición previamente antes de iterar) y do while(itera primero y después examina la condicion para saber si prosigue iterando))


break/continue (aquí podemos usar estos para interrumpir la ejecución de un programa(para parar la ejecución de este podemos usar break;)(usamos break para para una parte de un if, también podemos usar continue para poder continuar con la ejecución de algo)).

--Debemos tener en cuenta que en ocasiones es más limpio y concreto usar where o foreach  (de igual forma que usábamos los map) para encontrar o mostrar ciertos elementos dentro de una lista,etc...

switch case (Esto es similar a un if, pero aquí estamos trabajando de una forma más controlada, ya que aqui podemos controlar cada una de las situaciones que van a ocurrir en nuestro código). 

enum (Esto es una clase especial que muestra un número concreto de valores que son constantes, esto se suele usar para mostrar un número limitado y inmodificable de opciones). Debemos tener en cuenta que los enum no pueden ser instanciados, tan sólo podemos acceder a cada uno de sus valores. Ej `Condition.sunny`. Esto seria uno de los valores del enum Condition.


assert: Este es usado para para un programa en caso de no cumplirse una condición, esto va a mostrarnos un mensaje de AssertionError. Los asserts sólo se muestran cuando estamos trabajando en desarrollo, cuando estamos en producción estos van a ser ignorados


Exceptions(try,throw,catch,finally): Debemos tener en cuenta que va a haber lugares en donde nuestra aplicación va a pararse y mostrar un error. Para evitar esto vamos a utilizar e implementar las excepciones para evitar que capturar estas excepciones. Tenemos que capturar esta exception para evitar que nuestra aplicación tenga un crash.


## Dart Classes
[link | 4:22:00](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)

Dart es un lenguaje que es un Object oriented programing language. Todo en Dart es principalmente un Objeto. Un objeto que ha sido instanciado de una clase. Por lo que debemos entender bien, qué es una clase.

--Debemos tener en cuenta que incluso cuando creamos una clase vacía, como esta:

`class A{`
`}`

--Debemos saber que aunque una clase esté vacía, tiene componentes que han sido creados a pesar de esta no tener nada en su interior. Vamos a poder instanciar esta clase a pesar de no haber creado un constructor por defecto. Por lo que podemos instanciar, dicha clase vacía en otro lugar. Ej:

`void main(){`
 `var a = A();`
`}`

--Debemos tener en cuenta, que el ese constructor no es constant, por lo que si creamos otra instancia de este, van a ser diferentes, para que sean iguales tenemos que usar const, para que estos sean iguales y apunten al mismo lugar en memoria.

-También debemos tener en cuenta que todas las clases excepto Null, son hijas de Object, por lo que aunque no hagamos extends de Object, todas las clases tendrán acceso a la clase Object, así como sobreescribir las propiedades y métodos dentro de Object. esto se debe a la herencia que tenemos dentro de OOP. Al estar todas las clases heredando de Object, excepto Null, debemos tener en cuenta, que podemos acceder a sus métodos aunque en este caso no hayamos hecho extends de Object, pero podemos trabajar con sus métodos.

Podemos sobreescribir los métodos de la clase padre. Debemos tener en cuenta el keyword `**super**`. Este keyword, está haciendo referencia a la clase de la que extiende el método hijo. En algunas ocasiones vamos a ver que tenemos super.toString(), o algo similar, en estos casos debemos decidir si vamos a usar este super.método o no. En caso de no querer usarlo, tenemos que eliminarlo.

--Debemos tener en cuenta que para heredar en Dart, tenemos que usar el keyword extends.


-Dentro de nuestras clases tenemos 2 principales componentes:

**A --> Instance variables** (instance variables == fields, las instancia de variables dentro de nuestras clases se conocen también como fields)

--Tenemos gran variedad de formas para declarar las variables dentro de nuestra clases, pero se recomienda usar el tipo de dato que vamos a usar (mejor que usar var, lo recomendable es usar el tipo de dato). Debemos tener en cuenta una serie de reglas que aplican a las variables que se han creado dentro de nuestra clases:

**--IMPORTANTE--**
1-Cualquier campo que creamos dentro de una clase va a tener un getter generado automáticamente por este. Este es la razón por la cual sin tener que definir ningún getter, vamos a poder realizar lo siguiente. Class.field. Debemos tener en cuenta que esto es una particularidad de Dart, que no vamos a tener en otros lenguajes, e incluso aquí también vamos a tener que crear getter en algunas ocasiones para propiedades privadas y otras situaciones peculiares. Debemos tener en cuenta que las variables privadas (estas son declaradas con _delanteDelNombre, estas no va a poder ser accedidas desde fuera de la clase en donde fueron creadas).

2- Sólo no final fields y late final fields van a tener un método setter por defecto. Los fields normales no van a poder ser setteados desde fuera de la clase. Sólo podemos settear su valor en su declaración o en el constructor de la clase. 

--Vamos a realizar un repaso de las diferentes formas que vamos a poder declarar nuestras variables y las diferencias que esto va a tener en nuestros programas.

`int? a;`
`int b = 1;`

`late int d;`
`late final int e;`
`late final int f = 5;`

`static int g = 6;`
`static late int h;`
`static late int i = 9;`
`static late final int j;`

`static const int k = 18;`

--> Tras esto debemos recordar lo siguiente:
-Las variables dentro pueden ser:

nullable: contener un valor nulo o no. Las variables que no son finales, ya sean nullable o no nullable, estas pueden ser asignadas más de una vez a lo largo de nuestro programa

no nullable: No pueden contener un valor null, por lo que tienen que ser inicializadas en la declaración o en el constructor. Para poder inicializarla después vamos a tener que usar late en estas variables.

late: Significa que vamos a asignarle el valor más tarde, antes de realizar acceder a estas. Esto puede arrojarnos null o un error. Esto va a depender de si le damos un valor o no antes de acceder a ellas. Así como arrojará un error o no en función de si es nullable o no nullable. Importante, debemos tener en cuenta que cuando usamos late, pero inicializamos dicha variable en ese momento, esto significa que esta ha sido inicializada de una forma lazy, por lo que la asignación del valor a la variable no va a tomar efecto hasta que usemos dicha variable por primera vez, esto se usa para mejorar el rendimiento en ciertas ocasiones en donde realizamos cálculo pesado u operaciones que pueden tomar cierto tiempo en realizarse y de las cuales no necesitamos el resultado en el mismo momento.

final: Significa que sólo vamos a poder asignar el valor una vez a estas variables, tras asignarles un valor, no vamos a poder realizar una modificación de este. Estas variables van a tener la asignación de su valor, en la declaración de su variable o en el constructor

static: Significa que no tenemos que crear una instancia de la clase en donde está esta variable para poder acceder a ella. Para acceder a ella, sólo vamos a tener que usar el nombre de la clase y el field o propiedad que queremos acceder o usar.

-const significa que el valor es constante e inmodificable. Debemos recordar que const se asigna en tiempo de compilación y final en tiempo de ejecución. Debemos tener esto en cuenta para saber cuando debemos usar cada una de estas. Así como const, va a tener un valor predeterminado que no puede cambiarse asignado en la declaración de la variable, mientras que en final , este valor sólo puede ser asignado una vez y después no puede cambiarse.

**--CONSEJO--** Para poder entender mejor las variables es recomendable leer los modificadres de dichas variables de izquierda a derecha, de esta forma vamos a tener mejor comprensión de cómo se va a comportar esta variable.

--> En la mayoría de las situaciones vamos a usar _final _variables o _late final_ variables en nuestros programas. Idealmente desde una OOP perspectiva no es recomendado modificar las propiedades de una clase desde fuera de dicha clase. Por lo que vamos a tener idealmente van a ser propiedades final que van a ser asignadas desde dentro de la clase


**B --> Métodos**
-Los métodos son funciones que son definidas dentro de una clase. Uno de los métodos más importantes que debemos conocer son los constructores.

Como hemos mencionado anteriormente cualquier clase que creamos en Dart, va a tener un constructor, aunque no lo hayamos creado, este viene por defecto. Un constructor es un método que es llamado cuando una clase es instanciada en un objeto. Podemos crear un constructor de diferentes formas. 

Para crear un constructor, tenemos que crear usando el mismo nombre que hemos usado para nuestra clase. Esto lo podemos hacer simplemente con el nombre de la clase y añadiendo (). Ej:

`class A{`
`A();`
`}`

Pero también podemos crear el cuerpo del constructor añadiendo un cuerpo. Debemos tener en cuenta dos grandes diferencias a cuando estamos creando funciones. En los constructores no tenemos que usar ; al final de la creación de estas. También debemos tener en cuenta que los constructores no tienen un return type (Esto es el tipo de retorno que usamos en las funciones). Esto se debe a que los constructores simplemente están instanciando un objeto del mismo tipo que la clase.

--Debemos tener en cuenta que cuando instanciamos una clase, las propiedades que hemos creado en esta, son instanciadas primero, esto nos va a permitir poder asignar valor a propiedades que no han sido asignadas en nuestro constructor usando propiedades que sí tienen un valor asignado. Debemos tener en cuenta que las propiedades static no pueden ser setteadas dentro del constructor de una clase, ya que existen previamente a la instancia de la clase, debemos tener esto en cuenta para evitar errores. Esto se debe a que las propiedades static son class wide accesible o accesible desde toda la clase.


-Como el contructos es una función podemos crear parámetros en estos.

-El uso del keyword _this_, es usado cuando tenemos ambigüedades en nuestras clases, cuando usamos this, nos estamos refiriendo a this.class, esto significa que cuando lo usamos nos estamos refiriendo a la clase en la que estamos. Sólo debemos usar esto cuando tengamos ambigüedades en nuestro código. En caso de no tener ambigüedades, no tenemos que usar el keyword this en nuestros programas.

Debemos tener en cuenta que los constructores de nuestras clases son un tipo especial de funciones por lo que estas funciones especiales nos aportan ciertas ventajas para trabajar con las clases en nuestro programa. Por lo que en el caso de tener propiedades que no han sido inicializadas en nuestra clase, vamos a poder realizar la inicialización de estas en un lugar especial del constructor llamada la lista de inicializaciones o initializer body. Para acceder a esta tenemos que usar (:), esta lista de inicializaciones va a ser accedida antes que el cuerpo de nuestro constructor, por lo que podemos inicializar nuestras propiedades ahí de forma segura. En la lista de inicializaciones podemos realizar la inicialización de todas las propiedades que deseemos e incluso podemos realizar la inicialización de todas ellas, así no tendremos que usar el cuerpo del constructor. Por lo que podemos realizar la asignación de valores tanto en el cuerpo del constructor como en la lista de inicializaciones, pero debemos tener cuidado con las propiedades que deben ser inicializadas antes del cuerpo del constructor, estas deberán ser inicializadas en la lista de inicializaciones. Ej:

--> Vamos a crear un constructor con el cuerpo del constructor, debemos recordar que cuando usamos this, estamos haciendo referencia a la clase en la que estamos, por lo que si hacemos this.a, estamos haciendo referencia al a de nuestra clase y no al parámetro que estamos pasando en el constructor:

`class A {`

`int a,b,c;`

`A(int a, int b, int c){`
`this.a = a;`
`this.b = b;`
`this.c = c;`

`}`
`}`

--> Ahora vamos a usar la lista de inicializaciones, aquí podemos realizar ciertas inicializaciones, por ejemplo en el caso de que tengamos que inicializar algunas propiedades antes de hacer uso de estas. Pero también podemos realizar la inicialización de todas las propiedades de nuestra clase en esta lista y podemos prescindir del cuerpo del constructor. Pero debemos tener en cuenta que no podremos dar una nuevo valor a las propiedades que ya han sido asignadas/inicializadas previamente, desde la lista de inicialización, para eso tendremos que hacerlo desde dentro del cuerpo del constructor:

`class A {`

`int a,b,c;`

`A(int a, int b, int c) : 
 this.a = a, this.b = b, this.c = c;
`}`


--Ahora que ya sabemos esto, vamos a mostrar otra forma para crear un constructor, vamos a inicializar todos los parámetros usando this. Debemos tener en cuenta que aunque hagamos esto, vamos a poder inicializar algunas propiedades dentro de la lista de parámetros de nuestra función. Incluso podemos hacer esto dentro de para las propiedades que no sean finales dentro del cuerpo de nuestro constructor:

`A(this.a, this.b, this.c);`

--Para que este constructor en lugar de tener argumentos posicionales, tenga argumentos con nombre, named parameters. Tenemos que rodearlos con {}. Cuando hacemos esto, estamos convirtiendo a todos los parámetros en opcionales, por lo que vamos a tener que usar el keyword required para los parámetros que sean requeridos y no usar esto para los que no sean requeridos o que sean final. Debemos tener en cuenta que los parámetros privados no pueden estar dentro de los parámetros de opcionales, por lo que cuando tengamos que manejar este tipo de situaciones, vamos a tener que pasar primero los parámetros privados como positional parameters y después dentro de {}, vamos a pasar los named parameters ya sean estos opcionales o required.

--Estamos mostrando los diferentes tipos de constructores que vamos a tener, no obstante la mayoría del tiempo vamos a tener varias propiedades de tipo final que va a ser inicializadas en el constructor de la clase. Algunos de estos puede que sean late o no, pero la mayoría del tiempo vamos a estar usando esto, y no vamos a necesitar usar lo demás que hemos estado viendo.

-Podemos tener un número ilimitado de constructores para nuestras clases. Para esto podemos crear tantos constructores como necesitemos. Para esto vamos a usar el nombre de nuestra clase y . con un nombre para este constructor. Ej:

--> Esto sería un constructor básico
`A();`
--> Named constructor para nuestra clase:
`A.zero();`

`A.zero() : x = 0, y = 0;`

--Este tipo de constructor va a tener las mismas propiedades que los constructores anteriores. Por lo que vamos a poder usar la lista de inicializaciones y el cuerpo de la función en los casos en los que esto sea necesario.

--La mayoría de las veces vamos a usar named constructor cuando estemos creando constructores para parsear json a una clase que tengamos en nuestro programa. Esto es cuando creamos nuestro constructores(En caso de ser A.fromJson) fromJson y toJson, para poder parsear de json a una clase o de una clase a json.


-Otra funcionalidad especial de los constructores de Dart es que podemos usarlos para redireccionar a otro constructor. 
[link | 4:49:19](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)


--Ahora debemos recordar las diferencias que hay entre const y final. Debemos tener esto en cuenta ahora que vamos a crear un compile time constant Object convirtiéndolo en un objeto constante.

--Para esto tenemos que crear un constructor con const, para poder crear un constructor usando la palabra const, todos los campos que tenga este constructor tienen que ser final, de otra forma, no vamos a poder crear un constructor usando el keyword const. **--IMPORTANTE--**. A pesar de haber creado el constructor de la clase como const, cuando vayamos a crear las instancias de las clases, vamos a tener que usar const también, esto lo podemos reazalir precediendo al nombre de la variable o cuando estamos asignando el valor a nuestra variable, pero debemos hacerlo. En caso de no hacer esto, la instancia de nuestro constructor no va a ser constante y no vamos a estar mejorando el rendimiento nuestra aplicación. Debamos estamos mostrando como tenemos que crear las instancias de nuestra clase para que sean constantes. Ej:

`class Point{`

 `const Point({required this.x});`

`final int x;`

`}`

`void main(){`

`const p1 = Point();`
`var p2 = const Point();`
`Point p3 = const Point();`
`}`

--Debemos tener en cuenta el siguiente caso, cuando estemos trabajando con una lista de valores de una clase. En estos casos en lugar de tener que usar const delante de cada una de las instancias de la clase, nos basta con usar const delante del nombre de la lista que estamos creando. Ej:

`const listOfPoints = [`
 `Point(),`
 `Point(),`
`];`



**-Factory constructor**
--Hasta ahora todos los constructores han retornado una instancia de la clase en donde los hemos declarado. Pero en caso de que queramos tener más control sobre estos, como en caso de querer crear un punto que sea generado de forma automática aleatoriamente y queremos evaluarlo para ver si es true o false. Tras haber creado esto, vamos a darnos cuenta que no podemos retornar (return) un valor en un constructor normal. Por lo que vamos a tener que convertir el constructor en un factory constructor, usando el keyword factory. Para convertir un constructor normal en un factory, tan sólo tenemos que preceder este con un factory. Debemos tener en cuenta que tampoco podemos usar this, en los factory. Ej:

`Point.random({required bool isPositive}){`

`int x = 0;`
`}`

--> Para poder convertir este named constructor en un factory, tan sólo tenemos que hacer lo siguiente:

`factory Point.random({required bool isPositive}){`
 `return isPositive;`
`}`


--Como no podemo usar this, dentro de los factory, no podemos inicializar valores dentro de estos. Gracias a los factory, podemos retornar valores en estos tipos de constructores.

--Debemos realizar una puntualización. Lo que retornemos en los factory tiene que ser un return de una instancia de la misma clase que fue creada o de la clases que extienda. Pero no podemos retornar un String.


**-Singleton pattern**
--El patrón Singleton dice que sólo tiene que haber una instancia de cierta clase en todo nuestro programa. Los factory pueden usarse aquí también. La forma de crear un Singleton es la siguiente:

`class Singleton{`

 --> A `Singleton._privateConstructor();`
 --> B `static final _instance = Singleton._privateConstructor();`
--> C `factory Singleton() => _instance;`

`}`

Primero vamos a crear un named constructor privado para nuestra(A). Tras esto vamos a crear una instancia de una variable que va a ser static final y privada, a esta le vamos a asignar el valor de nuestro constructor privado (B). Como último paso vamos a crear un factory Singleton(), que va a retornar la instancia privada que hemos creado en el paso B (C).

--Este patrón nos va a permitir que sólo tengamos una instancia de esta clase a lo largo de todo nuestro programa, por lo que en cualquier lugar que creemos una instancia de Singleton, en realidad vamos a estar refiriéndonos a la misma instancia de esta clase, ya que tan solo tenemos una instancia única. Esto lo podemos comprobar con una simple prueba. Creamos don instancias de la clase que hemos creado como Singleton. Tras esto vamos a comprobar con el operador identical si estas son exactamente iguales. Así lo hacemos:

`Singleton s1 = Singleton();`
`Singleton s2 = Singleton();`
`identical(s1,s2);`
`print("identical(s1,s2) --> ${identical(s1,s2)}");`

--Ahora podemos hacernos la pregunta de por qué creamos un Singleton cuando podemos crear clases y usar const. Incluso cuando creamos un constructor con const, después cuando creamos las instancias tenemos que usar const en estos, por lo que el patrón Singleton nos está ayudando a poder crear esto de forma más sencilla. Aparte de esto tenemos otra diferencia pero la vamos a ver más adelante


**-Instance methods**
--ESto son los métodos(llamamos métodos a las funciones que se crean dentro de una clase) que tenemos dentro de nuestras clases que van  a servir para un propósito concreto.


**-Operators**
Esto son instance methods con un nombre especial. Estos nos ayudan a realizar operacioens como sumas, restas y así con gran cantidad de operaciones. Estos se crean de la siguiente forma:

`Point operator +(Point p) => Point(x: x + p.x, y: y + p.y);`

`Point operator -(Point p) => Point(x: x - p.x, y: y - p.y);`

--> Después de haber creado esto podemos realiazr p1 + p2; --> Así como realizar p1 - p2;

--De esta forma podemos realizar ciertas operaciones específicas en nuestros programas.


**-Getters & Setters**
-Estos también son métodos que podemos encontrar dentro de una clase en Dart.

Cuando estamos accediendo a una propiedad de una clase, realmente estamos llamando un getters de esa propiedad. Una ventaja de Dart es que cada propiedad dentro de una clase va a tener un getter implícito, esto es similar al constructor que se crea de forma automática cuando creamos una clase, aunque nosotros no lo hayamos creado, es invisible pero existe. Podemos crear getter adicionales para poder realizar operaciones adicionales. Aquí tenemos los getters corrientes que vienen creados de forma automática con las propiedades de nuestra clase, así como vamos a crear otros para realizar ciertas operaciones. Ej:

`final int x;`
--> Getter normal
`int get x => x;`

-->Getters creados para que nos traigan o devuelan algo en concreto, esto va a ser usado para realiazr distintas operaciones:

`int get sum => x + y;`
`int get diff => x - y;`

--Después para poder acceder a estos getters, vamos a usar el `nombreClase.getter`

-Los setters son usados para settear el valor de una propiedad, estos los creamos de la siguiente forma:

`set manufacturedYear(int value) => age = 2021 - value;`

Tras esto podemos hacer uso del setter de la siguiente forma, sólo realizando lo siguiente vamos a estar setteando el valor:

`car.Manufacturer = 2006;`


**-Static methods**
-Estos son similares a las propiedades static, estos métodos existen sin la necesidad de que tengamos que crear una instancia de la clase en la que viven. Como resultado, esto pueden interactuar con las propiedades static en nuestra clase, sin tener que crear instancias de estas. 


## Dart Classes part 2 (Advance topics)
Vamos a ver concetos de varias clases, ya que cuando trabajamos vamos a crear numerosas clases y vamos a trabajar cómo realiazr implementaciones y cómo nos apoyamos entre todas las clases que tenemos en nuestro programa.


### Inheritance
Dart es un verdadero Object oriented programming language. Todo lo que hay en Dart es un Objeto. Esto nos lleva a deducir lo siguiente:

A--> Todo lo que crear será un objeto instanciado de una clase.

B--> Todas las clases que creemos van a heredar por defecto de la clase Objeto. Ya que Objeto es la clase top en la jeraquía de Dart.

Todas las clases por defecto heredan de Object aunque nosotros no veamos el keyword extends en estas, todas heredan de Object, excepto la clase Null.

**-Qué signigica herencia?**
--La herencia es la capacidad por la que podemos compartir el comportamiento de una clase en diversas clases haciendo que estas hereden de la primera. Cuando esto ocurre, vamos a tener una clase hija que es la que hereda de nuestra primera clase y una clase padre que es la que está siendo heredada por la clase hija.

Cuando hacemos herencia de una clase, los métodos(incluso los constructores de la clase padre) y propiedades de la clase padre van a poder ser accedidos desde la clase hija. Cuando extendemos de una clase padre, la clase hija va a tener que implementar los constructores de la clase padre. Para esto tenemos que hacer uso del keyword super(), Ej Así estaríamos creando el constructor de la clase padre en nuestra clase hija, estamos usando super(name: name); ya que la clase padre tenía un constructor así:

`Animal({required this.name});`

`class Bird extends Animal {`

`Bird(String name) : super(name: name);`
`}`


**--Super**
[link | 5:05:00](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)


Este keyword viene de super-class o baseclass o de la clase que esta asentada encima de la clase que estamos creando.

Debemos tener en cuenta que anteriormente hemos mencionado que:

_this_: se usa para referirnos a la clase actual.
_super_: se usa para la clase que está justo encima de la clase en la que estamos.


--Debemos tener en cuenta que siempre tenemos una clase encima de nosotros, esta puede ser la clase de la que estamos extendiendo o la que clase que está por defecto por encima de las que nosotros creamos, es decir, la clase Object.

--Por lo que cuando usamos super, en una clase hija es para acceder a la clase padre, cuando estamos haciendo super(), aquí estamos ejecutando la clase padre. Cuando vemos el siguiente código.
`Bird(String name) : super(name : name);`

--El código anterior es el constructor de la clase hija con el argumento name, usamos los : para la lista de inicializaciones, en este caso vamos a inicializar el constructor de la clase padre, pero le estamos pasando el name que hemos creado en la clase Bird para el argumento de la clase padre, que estamos llamando en este caso con super();

En caso de que tuviéramos un named constructor en la clase padre, podríamos haber accedido a este desde la clase hija usando _super.namedConstructor_. No debemos tener miedo y tenemos que hacer uso de super para acceder a la clase padre.


--Ahora que tenemos estos conecptor, podemos crear otra clase que va a extender de la clase Bird (Bird es hija de la clase Animal)


--En esta caso la clase hija de la clase hija de Animal, va a ser mostrando los métodos de la clase padre de su padre. 


**-Polimorphism**
-El polimosfismo es cuando tomamos un método de la clase padre pero realizamos nuestra propia implementación en la clase actual. Para poder realizar esto vamos a tener que usar el keyword @override, tras esto vamos a escribir el método tal y como lo teníamos anteriormente pero con los cambios que quremos realizar en este método.


**--IMPORTANTE--**
-Debemos tener en cuenta que a diferencia de otros lenguajes de programación, la herencia en Dart sólo puede extender de una sóla clase. Esto quiere decir que si tenemos una clase B que hereda de A. La clase B no puede extender de C también. Esta clase sólo puede heredar de una clase. Aunque una clase puede ser usada como padre para heredar en múltiples clases en nuestro programa.

--En este momento debemos estar preguntándonos, que todas las clases extiende de Object por defecto, entonces que ocurre cuando estamos heredando de una clase con la herencia que recibimos de Object. En estos casos cuando heredamos de una clase, la herencia que teníamos por defecto de Object, es sustituída por la clase que hemos indicado que queremos extender de ella. Pero la clase padre de nuestra clase hija, si no está extendiendo de una clase, esta va a extender/heredar de Object, por lo que la clase hija de su clase hija, la cual su herencia fue sustituida por la herencia de otra clase, de forma indirecta está recibiendo la herencia de la clase Object aunque no sea de forma directa.


**--IMPORTANTE--** Covariant. Usamos este keyword en determinados casos. Podemos destacar que cuando creamos varias clases que extiende de una clase padre, pero tras esto queremos sobreescribir un método de la clase padre usando en los argumentos de un método un tipo de dato distinto, para evitar los errores que nos va a arrojar el editor, vamos a usar el keyword covariant previamente al argumento que estamos modificando en la clase hija y que queremos que lo implemente de forma diferentes al método de la clase padre. Además de esto vamos a tener que usar el keyword @override al igual que cuando realizamos cualquier sobreescritura de métodos normal. En resumen usamos covariant cuando queremos apretar y obligar a que un tipo de dato de una super clase pueda estar en una subclase.


-Resumen de Herencia:
--Herencia es un concepto que se consigue usando el keyword extends.
--La clase Pato hereda de Bird, por lo que Pato es una subclase o deriva de Bird(Esta es la clase base o superclase).
--Extends es usado para compartir el comportamiento entre una superclase y una subclase.
--Las propiedades y métodos dentro de la superclase están disponibles dentro de la subclase.
--La superclase es accesible usando el keyword super.
--Todas las clases de Dart, sólo pueden hereda de una clase(Por defecto estas heredan de Object)
--El concepto de polimorfismo se puede conseguir de 2 formas:
1-Sobreescribiendo los métodos(@override)
2-Sobrecargando los métodos con parámetros opcionales.
--Podemos obligar/apretar un tipo de dato de una superclase en un subclase usando el keyword covariant.


### Abstraction
-Esto es un concepto que se puede aprender, aprendiendo 3 particularidades de esta:

1-Abstract classes.
2-Abstract methods
3-Interfaces

--En otros lenguajes existen las interfaces, estas son usadas como un tipo de contrato el cual nos dice los métodos que tenemos que implementar cuando usamos esa interface. En Dart no existen las interface como tal, por lo que tenemos que hacer uso de las abstract class para poder conseguir esto.

Dentro de las clases abstractas tenemos un conjunto de método que sólo tienen la cabecera, pero que carecen de cuerpo del método, esto son llamados métodos abstractos y son creados de esta forma, para que cuando nosotros realicemos la implementación de esta interface o abstract class, nosotros podamos crear la implementación de estos métodos según las necesidades que tengamos en cada una de las implementaciones que hagamos de nuestra interface o clase abstracta.

--Tras haber creado una interface, para realizar su implementación en otra clase tenemos que crear una clase y usar el keyword implements para poder usarla.

--Debemos recordar para mostrar las diferencias entre extends e implements.

--> Extends keyword es usado para compartir el comportamiento de la clase base o padre con la clase derivada/subclases o la clase que va a recibir la herencia de la clase padre.

--> Implements keyword fuerza el comportamiento de las interfaces a la clase derivada de estas. Por lo que las clases que implementan una interface o clase abstracta tienen que realizar la implememntación de cada uno de las propiedades o métodos de esta. Mientras que en la herencia comparten pero no obligan a tener que realizar la implementación de estas.


-Debemos tener en cuenta que no podemos crear una instancia de una interface o clase abstracta, por lo que no podemos instanciarlas.

-Las interfaces o clases abstractas son como un contrato que al implementarlas nos obligan a tener que realizar la implementación de todas las propiedades y métodos que esta tiene.

-Otra diferencia entre extends e implements. Con exteds tan sólo podemos extends/heredar de una clase padre, mientras que implements podemos hacerlo de todas las clases que nosotros queramos, pero debemos realizar la implementación de todas las propiedades y métodos que están contenga.


**--IMPORTANTE--**
Tenemos que distinguir entre las interfaces explicitas (las que nosotros creamos usando abstract class) y las interfaces implicitar (las que no creamos, estas son todas las clases).  Debemos tener en cuenta que en Dart todas las clases son implicitamente una interface. Esto quiere decir que sin que nosotros creemos estas, por defecto estas son interface, esto nos permite que podamos realizar implements de cualquir clase en Dart. Cualquier clase puede hacer implements de otra clase aunque esta no haya sido creada como una abstract class, esto es un comportamiento por defecto de Dart. En cuanto a las interfaces explícitas, son las que nosotros creamos usando abstract class.

--También podemos realizar extends de una clase y a la vez implementar varias clases.


--Anteriormente dijimos que los métodos abstractos sólo podían ser creados dentro de una clase abstracta. Los métodos abstracto son aquellos que sólo tienen la cabecera del método pero que no tienen un cuerpo, para que nosotros podamos realizar la implementación que deseemos de estos. Pero esto no es 100% cierto. Para poder crear métodos abstractos en una clase normal, vamos a tener que realizar lo siguiente.

**--IMPORTANTE--**
external keyword, para poder realizar la implementación de un método abstracto en una clase que no es abstract class, vamos a tener que usar external precediendo el tipo de dato de retorno y el nombre de la clase. Esto dirá a Dart que este método va a ser usado fuera de esta clase y gracias a este keyword podremos acceder a él sin tener que crear una clase abstracta.


**-Vamos a realizar un resumen sobre la abstraction**
--Las clases abstractas, métodos abstractos e interfaces. En Dart las clases abstractas se comportan como interfaces, ya que en Dart no tenemos interfaces como tal.

--El concepto de Abstraction se consigue gracias a usar el keyword implements. Para poder implementrar otras clases en una clase en particular, vamos a tener que usar este keyword.

--Cuando tenemos class A implements B, en este caso B es una interface que necesita se implememntada por A para poder tener vida, dentro de A, vamos a tener que realizar la implementación de los método que tiene B.

--En Dart, todas las clases son una interface implicita, por lo que cualquier clase puede ser implementada por otra, aunque estas no hayan sido creadas usando abstract class. Tenemos una interface explicita cuando creamos abstract class, en estos casos nosotros estamos creando una interfaz explicita.

--Cuando implementamos una interface, tenemos que sobreescribir todas las propiedades y métodos dentro de esta interfaz.

--Debemos saber que podemos extender/herencia sólo de una clase, pero podemos realizar la implementación/implements de todas las interfaces/abstract classes que nosotros queramos.


**--Por qué Dart sólo soporta single inheritance o herencia simple?**

-Esto se debe a que en los primeros días de OOP, los lenguajes con herencia múltiple y polimorfismo tenían un problema conocido como (DDD - deadly diamond of Death). 

--Este problema se crea cuando tenemos una clase padre, por ejemplo Performer, esta clase va a ser la clase padre para Guitarist and Drummer. Cada una de estas va a realizar su propia implementación(override) de perform. Tras esto vamos a tener una clase Musician(Estamos planteando este problema, que ocurría en los lenguajes con multiple herencia y polimorfismo) que va a heredar tanto de Guitarist como de Drummer. Ahora la clase Musician va a tener un bloqueo, ya que no sabe si tiene que realizar la implementación de perform de la clase Guitarist o de la clase Drummer. Este es el DDD de los lenguajes con múltiple herencia y polimorfismo.


-Este es el motivo por el que Dart sólo tiene herencia simple, por lo que una clase sólo puede heredar de otra clase, de esta forma al no poder heredar de dos clases al mismo tiempo vamos a evitar este tipo de dead lock en nuestros programas.

-Para esto Dart ha creado los mixins.


**-Qué son los mixins?**
-Los mixins son una clase que no tiene constructor. Una clase en la cual, su comportamiento puede ser compartido con otras clases.


-Cómo podemos declarar mixins?
Tenemos 3 formas para poder declarar un mixin, aunque recomendamos usar la tercera, ya que es el approach adecuado para trabajar con estas.

1-Creando una clase simple que no tenga un constructor. Pero como sabemos que aunque no tengamos un constructor, cuando creamos una clase, esta viene con un constructor invisible por defecto, por lo que sí podemos realizar una instancia de esta clase. Pero no debemos crear una isntancia, ya que esto es un antipatrón de los mixin. Por lo que esta forma de crear un mixin no es la más correcto ni las recomendada.

2-Podemos crear una clase abstracta, cuyos métodos sean abstractos y sólo tengan cabecera y no tenga el cuerpo. Esto hace que no podemos crear una instancia de la clase ni que podamos usar estos métodos sin realizar nuestra propia implementación de estos.

3-Declarar un mixin. Para esto vamos a usar el keyword mixin. Esto es básicamente como una clase abstractaya que no podemos instanciar esta clase y sólo puede contener métodos abstractos. La diferencia con las clases abstractas es que los mixin no se implementan como las interfaces o clases abstractas, si no que vamos a tener que usar el keyword with para poder usar un mixin en nuestra clase. Los mixins también pueden ser implementado/implements, pero vamos a centrarnos en realizar la implementación de mixins con with en nuestras clases.

_Basicamente el propósito de mixins es contener métodos específicos que pueden ser reusados o reimplementados por otra clase_

--Debemos tener en cuanta que podemos realizar usar todos los mixins que queramos en una clase, al igual que cuando realizamos implements. La gran diferencia es que cuando usamos mixins, no tenemos que sobreescribir todos los métodos. En cambio cuando estamos usando interfaces o abstract class, sí vamos a tener que realizar la implementación de todos sus métodos haciendo un override en la clase en donde queremos usarlos.

--Para poder implementar más de un mixin o una interface, tan sólo tenemos que usar (,) entre cada uno de los nombres de los mixin o interface.


--En este momento podemos estar planteando que con los mixin podemos tener el mismo problema que con la herencia múltiple. Pero no, en el caso de los mixins, los problemas cuando por ejemplo tengamos varios mixin que tienen los mismos métodos siendo usados sobre una clase, los problemas para decidir qué metodo de qué mixin va a usar nuestro programa va a ser en función de la jerarquía, por lo que tenemos que tener cuidado con la jerarquía en nuestros programas para no tener problemas o ver resultados que no esperábamos en nuestras aplicaciones.

Debemos entender que cuando creamos una clase digamos:

`class Musician extends Performer with Guitarist, Drummer{}`

--Cuando hacemos eso estamos diciendo que la clase Performer está por encima de Musician, ya que Musician hereda de Performer. También debemos entender que los mixin se están haciendo sobre la clase Performer y no sobre la clase Musician. Por lo que cuando creamos una claso como lo hemos mostrado anteriormente. Cuando llamemos al método perform que esta en ambos mixin desde la clase Musician, tenemos que tener en cuenta que el mixin más cercano a Musician es el último que tengamos en el mixin, por lo que el método en nuestro caso que se ejecutaría sería el método que tengamos en la clase Drummer().

--En caso de que tengamos varios mixin en una clase que no recibe una herencia explícita, debemos tener en cuenta que de for implícita, esta clase va a heredar de Object por defecto.


--Debemos tener en cuenta que podemos especificar qué clase va a poder realizar un mixin en específico. Para esto tenemos que usar el keyword **on**. Por lo que cuando creamos lo siguiente:

--> Aquí estamos diciendo que el mixin Guitarist va a ser usado con la clase Performer. Por lo que las clases que quieran poder usar este mixin, van a tener que heredar/extends de la clase Performer, si no, no puede usar dicho mixin
`mixin Guitarist on Performer{}`

--Debemos tener en cuenta que aunque realicemos el on, para designar que una clase sólo puede usar un mixin. Si volvemos al ejemplo anterior en donde tenemos diversos métodos iguales en los diferentes mixin y clase. En el caso de que lo invoquemos, el método que nos va a retornar va a ser el primero que está por enciame de la clase en la que estamos realizando extends y los mixins. En nuestro caso sería la última en el orden que tenemos en nuestra clase. Ej:

`mixin Guitarist on Performer{}`

`class Musician extends Performer with Guitarist, Drummer{}`

--> En este caso aunque tengamos el on, este no afecta al orden o jerarquía que vamos a tener entre la clase que hemos creado el extends y los mixin. Va a recurrir a la que está justo encima, en este caso es Drummer, por lo que va a ejecutar el método de esta.


-Resumen Checklist:
--Mixins son creados para compartir el comportamiento entre una o más clases
--En Dart, puede realizar extends/herencia de una sóla clase, pero podemos implements o mixin una o más clases sin tener un número limitado de estas.
--El orden el cual escribimos los mixins detrás del keyword mixin importa.
--Un mixin no puede ser instanciado, tampoco puede tener un constructor.
--Un mixin que mezcla en una clase puede usar sus métodos y puede inclso sobreescribirlos.


-Debemos tener en cuenta la importante diferencia entre:

**extends vs implements vs with**
-extends es usado para la herencia
-implements es usado para la abstraction
-with es usado para los mixins


### Extensions methods
-Cuando estamos en una clase ya creada y queremos crear una clase para poder añadir más funcionalidad a esta, podemos realizar lo siguiente. Supongamos que queremos añadir un método a la clase int, que ya vienen creada en la libreria core de dart.

-En casos en los que por ejemplo queramos añadir un método a una clase, por ejemplo a la clase int, pero tras esto no vamos a poder extender esta clase, ya que en su creación para prevenir a los desarrolladores realizar esto, se ha creado un constructor privado para evitar que podamos extender esta clase. Esto nos va a permitir que podamos extender dicha clase dentro del archivo donde fue creada pero no fuera de este archivo. Fuera de este archivo no va a ser posible realizar extends de esta clase. Así es como creamos un constructor privado para evitar que esta clase se extienda fuera de donde fue creada. Con este constructor privado ya no vamos a dejar que esta sea extendida fuera de nuestro archivo donde se creó.

`class A{`
 `A._();`
`}`

--Para poder crear extensions methods, vamos a realizar lo siguiente, estos métodos son usados para añadir funcionalidades a clases y librerías ya existentes. Para esto tenemos que usar el keyword extension y también on. Por ejemplo para crear un extension method en la librería core int. Vamos a realizar lo siguiente:

`extension IntegerExtension on int{`
 `int get luckyInteger => 12;`
 int add15() => this + 15;
`}`

--Tras haber creado esta extensión en int, vamos a poder usar el método luckyInteger en cualquier lugar en donde estemos usando la librería int. En cualquier lugar podremos hacer uso de las extensiones que hemos creado. Ej:

variable.luckyInteger; esto va a retornarnos el método que hemos creado en la clase int. 

Los Extensions methods son una gran forma de poder añadir funcionalidades a clases y librerías ya existentes para que puedan realizar ciertas acciones concretas que nos gustaría que estas tuvieran para cubrir nuestras necesidades.


## Generic types
[link | 5:40](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)

-Los tipos de datos genéricos son usados en gran cantidad de clases y métodos. 

-En los primeros lugares donde hemos encontrado estos han sido en las listas, maps etc...

--Los tipos de datos genéricos nos ayudan a poder reusar nuestros métodos y clases en diferentes lugares, si no existieran, tendríamos que realizar gran cantidad de pasos extra para poder conseguir lo msimo que conseguimos de forma fácil, así como reutilizar métodos y clases.

--Los tipos de datos genéricos pueden albergar cualquier tipo de dato en ellos.

--Debemos tener en cuenta que los datos de tipo genérico, siguen una convención en sus nombres. Los tipos de datos son nombrados usando una letra mayúscula. En el caso de las listas, vamos a tener un a E, que se refiere a element. Esto vamos a encontrarle en cualquier lista de elementos, list, set, hasSet y así. En caso de usar Map, vamos a tener <K,V>. Esto es para clave y valor. Tras esto vamos a ver también iniciales como T y S. Estas se refieren a type y source. En caso de ver R, esto se refiere a Return, al tipo de retorno de una función o clase. Podemos usar el nombre que nosostros queramos, pero debemos usar iniciales o nombres que puedan ser facilmente reconocidos por otros programadores.

--En caso de que queramos crear una estructura que tenga 3 valores dentro. Esto lo llamamos tuple de form a coloquial. En este caso creamos una clase con un constructor que va a tener 3 argumentos. Para que estas propiedades no puedan ser accedidas desde fuera, así como para mejorar la readbility del código vamos a crear estos argumentos como privados, estos van a ser pasados al constructor. Tras esto vamos a crear getter que nos devuelvan el valor que tenemos en cada una de las propiedades. También vamos a crerar un constructor que va a recibir una lista condatos y en caso de tener valor va a usar dicho valor, en caso de ser null, va a tomar el valor null en cada uno de estos. Aquí vamos a usar list.asMap y containsKey juntos, tras esta comprobación en caso de existir la key en la positición que queremos, le asignamos el valor al lugar 0 de la lista, en caso de no tener un key, vamos a asignarle un valor null. También podríamos haber creado que el valor en lugar de ser null, fuera 0 y no tendríamos que haber usado null, pero como queremos convertir esto a tipos de datos genéricos, esto no nos sirve para esta situación. También vamos a sobreescribir el operador para que podamos subar y restar los valores de nuestra Tuple EJ:

`class Tuple{`
`final int? a;`
`final int? b;`
`final int? c;`

`const Tuple(this._a,this._b,this._c);`

`Tuple.fromList(List<int> list) `
 `: _a = list.asMap().constainsKey(0) ? list[0] : null,`
 `: _b = list.asMap().constainsKey(1) ? list[1] : null,`
 `: _c = list.asMap().constainsKey(2) ? list[2] : null,`

`int? get first => _a;`
`int? get first => _b;`
`int? get first => _c;`

Tupla operator +(Tupla t) => Tupla(_a! + t._a!, _b! + t._b!, _c! + t._c!,);

Tupla operator -(Tupla t) => Tupla(_a! - t._a!, _b! - t._b!, _c! - t._c!,);

`}`

`void main(){`

`Tuple tuple = const Tuple(1,2,3);`
`Tuple tuple2 = Tuple.fromList([4,5,6]);`
`Tuple tuple2 = Tuple.fromList([7]);`
`Tuple tuple4 = tuple1 + tuple2;`
`}`

--Si nos fijamos, estamos limitados a usar int? en nuestras Tuplas, para poder usar datos de tipo genérico, vamos a realizar una refactorización, vamos a cambiar cada tipo de dato por un tipo de dato genérico. 

`class Tuple<E>{`
`final E? a;`
`final E? b;`
`final E? c;`

`E? get first => _a;`
`E? get first => _b;`
`E? get first => _c;`

`const Tuple(this._a,this._b,this._c);`

`Tuple.fromList(List<E> list) `
 `: _a = list.asMap().constainsKey(0) ? list[0] : null,`
 `: _b = list.asMap().constainsKey(1) ? list[1] : null,`
 `: _c = list.asMap().constainsKey(2) ? list[2] : null,`



Tupla<num> operator +(Tuple<num> t) => Tupla(_a! + t._a!, _b! + t._b!, _c! + t._c!,);

Tupla<num> operator -(Tuple<num> t) => Tupla(_a! - t._a!, _b! - t._b!, _c! - t._c!,);

`}`

--Para poder comprobar que nuestra Tupla es de tipo num, vamos a usar lo siguiente:

`Tuple<num> operator+(Tuple<num> t){`
 `final thisAsTupleNum  = this as Tuple<num>;`
 `return Tuple(thisAsTupleNum._a! + t._a!, thisAsTupleNum._b! + t._b!, thisAsTupleNum._c! + t._c!);`
`}`
`return const Tuple(0,0,0);`

--En este caso vamos a crear un condicional que va a funcionar en caso de que Tuple sea de tipo nu, en caso de no ser de tipo num, vamos a tener una Tupla por defecto con los valores 0,0,0. Aquí podríamos lanzar una excepción y manejar esto de una forma más avanzada  pero vamos a manternerlo de una forma simple por ahora.

--Tras haber realziado estas modiciaciones, ya vamos a tener unas Tuple que va a ser creada de forma genérica.

-Un detalle importante es que siempre que podamos, debemos que asignar el tipo de dato en nuestras variables, aunque estas puedan ser inferidad por Dart, es mejor que nosotros demos el tipo de dato que queremos tener, también esto nos va a ayudar a encontrar nuestros errores de forma fácil.

--También podemos restringir para que nuestros tipos de datos genéricos sólo  acepten ciertos tipos de datos, pero que  no acepten otros tipos de datos. Para esto tenemos que realizar lo siguiente cuando estamos declarando el tipo de dato. Esto lo hacemos de la siguiente forma:

`class Tuple<E extends num>{}`

--De esta forma vamos a tener restringido el tipo de dato que podemos usar en nuestra Tuple, a datos de tipo num.

Para practicar con los tipos de datos genéricos, podemos entrar en internet e intentar hacer migraciones de diferentes estructuras de datos a Dart. Algunos de esto pueden ser Stack, Queue and tree.

[link | 5:49:00](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)
Por ejemplo un Stack es una lista que funciona como un lifo, esto quiere decir last in first out, el último elemento que entra en la lista, va a ser el primer elemento que va a salir de esta.


--Lo mejor de los tipos de datos genéricos es que podemos usarlos tanto en las clases como en los métodos. Los genéricos hacen que todo sea más abstracto, más universal, más ampliamente compatible.

Podemos plantear que en lugar de usar genéricos, podríamos usar datos de tipo dynamic. Esto no es correcto, ya que cuando estamos creando datos de tipo dynamic, estos no se comprueba el tipo y si todo lo relacionado con estos es correcto hasta que se corre la aplicación. Por el contrario cuando trabajamos con datos genéricos todo es type safe por lo que vamos a poder ver las correciones y fallos en el momento y esto va a ayudarnos, por lo que cada error o warning va a poder ser detectado antes incluso de la compilación del código.

--Cuándo y cómo usar tipos de datos genéricos. 
-1-Cuando necesitamos implementar estructuras de datos de nuestra propia creación.
-2-El porque de usarlos es que nos van a evitar tener que reimplementar la misma clase para cad tipo de dato, esto nos ayuda a mejorar tanto nuestro código, como nuestra productividad, así como a crear un código de mayor nivel.
-3-Ciertas partes de nuestro código es repetitivo, cuando tenemos ciertas funciones de forma repetitiva pero con diferentes tipos de datos, en estas ocasiones es recomendable crear tipos de datos genéricos para poder mejorar nuestro código y evitar tener que crear métodos individuales para cada una de estas.
-4-Este nos va a ayudar a tener que crear código repetido
-5-La mayoría del tiempo nos vamos a encontrar pedazos de código que implementan genéricos sin darnos cuenta.


## Dart Libraries & Private Fields
-Las librerías en Dart son una parte importante de Dart.

Todos los archivos que tienen una extensión .dart, es una librería, cada vez que creamos un proyecto nuevo, en realidad estamos creando una librería. Todo las implementaciones tienen que ser creadas en el lib. Todo lo que está fuera sigue siendo una library, pero lo único que podemos acceder desde fuera de esta clase es lo que tenemos en el lib. Por lo que si creamos archivos fuera de lib, no vamos a poder realizar la importacion de esto al resto. Por ejemplo si creamos una carpeta bin y dentro de esta creamos un archivo, este no va a poder ser importado a nuestra carpeta lib.


--No necesitamos usar el keyword library, ya que este es creado por defecto. Cuando este no es definido vamos a tener un library que va a ser definido por defecto. Cuando no usamos el keyword library con un nombre, automaticamente se va a crear un tag único basado en su path. Nosotros podemos usar el keyword library para poder crear un nombre que nosotros deseemos a nuestra library. En ciertas ocasiones en requerido usar el keyword library.

En cuanto a los private fields, debemos tener en cuenta que estos sólo se pueden usar dentro del mismo archivo en donde fueron creados. Hay una peculiaridad y es que podemos usarlos incluso en otras clases que creamos dentro de dicho archivo, aunque estas clase sea distinta de la clase en la que fue creada. Quizás nos preguntamos por qué se puede hacer esto.

--Dart tiene una particularidad, Dart no ofrece class private fields. Esto pasa en otros lenguajes en los que las propiedades privadas tan sólo son accesibles dentro de la clase en la que han sido creadas. En Dart tenemos Library private fields, lo que significa que las propiedades privadas van a existir dentro de la librería en donde fueron creadas. Como hemos dicho anteriormente en Dart todos los archivos son librerías, lo que nos lleva a que las propiedades privadas en Dart van a estar accesibles en todo el archivo en donde fueron creadas y no sólo en la clase en la que fueron creadas.

--Esto nos lleva a que cada archivo o librería va a estar separado por 1 feature en 1 archivo, esto se realizar para evitar errores y mezclar propiedades que nos lleven a errores en nuestra aplicación.

--Sólo los métodos y propiedades van a poder ser usadas cuando importamos nuestras librerías. Incluso las top level propiedades y métodos sólo van ser compartidos cuando importamos una librería cuando estos son públicos, cuando son privados esto no van a ser importados ni accedidos desde otro archivo.

--Una librería puede estar compuesta por una o múltiples archivos. Estas dejarán de ser librerías independientes y van a ser parte de la misma librería aunque estén en diferentes archivos. Para poder realizar esto vamos a tener que usar **part y part of keywords**
[link | 6:06:00](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)

--Cuando queremos que una librería sea parte de otra tenemos que realizar lo siguiente. En la primera librería usaremos el keyword **library **con el nombre que queramos darle a esta librería, tras esto vamos a usar **part **"nombre_segunda_librería", o el path de la segunda librería para sea incluída como parte de esta. En la otra librería que queremos que sea parte de esta, vamos a usar **part of **"nombre_primera_librería". En la segunda que quremos que forma parte de la primera librería vamos a usar **part of** y el nombre de la primera librería, o el path de la primera.

Podemos tener más de un archivo que extienda a nuestra librería.

Debemos tener en cuenta un par de detalles.

-1-Sólo podemos usar part of en los archivos que son extensiones del archivo principal, en caso de que queramos realizar la importación de otra librería, esto vamos a tener que realizarlo en la clase principal, ya que en las clases que son "extensiones" de la librería principal, no vamos a poder realizar otras importaciones, aunque tras realizar la importación en la clase padre, vamos a tener acceso desde las clases que extienden a la principal.

-2-Todas las extensiones de los archivos pueden acceder tanto a las propiedades y métodos privados y públicos ya que son parte de la misma librería aunque estén en diferentes archivos.

-3- Cuando queremos tener acceso a algo que está dentro del método de extension, todos los demás archivos que son parte de esa librería serán también incluídos en la importación.

--Cuando tengamos librerías en las que los métodos que tenemos en una librería que lo componen podemos usar lo siguiente para sólo mostrar una parte de esta librería en lugar de tener toda la librería. Esto nos va a ayudar a poder ahorra espacio en nuestros programas.

--Cuando queremos exportar las diferentes librerías que tenemos dentro de una librería grande, vamos a usar **export **keyword, seguido del path que tiene la librería, así vamos a exportar tan sólo lo que queremos exportar de dicha librería.

--Tras esto podemos querer tener todas la librería principal o tan sólo tener una de las librerías más pequeñas que lo componen. En caso de que sólo queramos tener una de estas librerías que componen nuestra librería grande. Para esto vamos a usar el keyword show y usar el nombre de la parte que quremos mostrar de esta librería.

--Las librerías tienen que ser creadas dentro del lib, debemos tener en cuenta que cuando estamos en lib y queremos traer una librería que está fuera de lib, o cuando estemos fuera de lib y queramos traer una librería que está dentro de lib, tenemos que usar package y el nombre del paquete. No debemos usar el path hacia este paquete sin usar package. NO debemos hacer eso

--Nunca debemos alcanza dentro o fuera de la carpeta folder usando importaciones relativas, cuando lo necesitemos tenemos que usar la directiva package.

--Cuando estemos dentro del lib folder si podemos usar path relativos para hacer esto, pero NO debemos hacerlo cuando estemos fuera de lib ni cuando estemos dentro para traer una librería que vive fuera de lib.

--Debemos tener en cuenta que cualquier librería que contenga implementaciones específicas de un paquete debería estar situado dentro del lib folder.

--Todos los archivos son una librería a menos que:
a-Queramos tener múltiples archivos dentro de nuestra librería, usando el part & part of approach.
b-Que queramos tener múltiples librerias dentro de una más grande para lo que vamos a usar el export approach.

--No debemos traer librerias dentro o fuera del lib folder usando path relativos, para esto tenemos que usar siempre el **package **directive.


## Dart Testing
Vamos a ver todos los tipos  de test que podemos tener.

-Unit testing
-Componenet testing
-End to End testing

-Debemos tener en cuenta la importancia que tiene realizar test a nuestro código.

--Debemos tener en cuenta la importancia de los test, cuando estamos creando código ya sea para un proyecto personal, o para un concurso, la forma de comprobar de rapidamente que todo funciona va a ser creando test. Supongamos que estamos en un concurso, el jurado para comprobar si el código es correcta va a tener unos test previamente escritos, que van a correr y comprobar si nuestro programa los supera o no y en función de esto determinar si hemos superado los objetvos.

--Debemos tener en cuenta que probar nuestra aplicación usandola y probando que no tenemos errores, incluso podemos ir a nuestro main, usar ciertos valores en nuestros métodos y así probar nuestra aplicación. Puede que esta opción sea más rápida en ciertas ocasiones, pero no es la apropiada ni la más correcta. En cambio podemos escribir ciertos test que se van a correr de forma automática y vamos a ver cómo se ha comportado nuestro código. Esta es la forma correcta de hacerlo, aunque no es la más rápida. Cuando llevamos a cabo test automatizados y tenemos un 100% de los test pasados, en estos caso vamos a saber que la implementación que hemos realizado funciona como esperábamos.


--Debemos tener en cuenta que cuando estamos creando un programa grande vamos a tener archivos que van a depender unos de otros, realizar implementaciones unos de otros y estas dependencias van a provocar errores, por lo que cuando vamos a crear una aplicación mediana o grande vamos a tener que crear test para poder estar seguros que nuestra aplicación funciona, cuando esta haya pasado nuestro test en la aplicación.


--Para poder tener un 100% cobertura de nuestro código, esto significa que tenemos un test para cada línea de nuestro código, vamos a tener que clonar nuestro lib folder y tenerlo en nuestra carpeta test, pero en cada archivo vamos a concatenar _test para saber que este archivo es un test para nuestro código.

**-Unit test**
Estos son los tipos de test más sencillos y directos que podemos tener, esto se centran en pequeños pedazos de código testeable como las funciones, clases, métodos y variables.

--Cuando estamos escribiendo tests, debemos tener en cuanta las variantes en las que la aplicación puede funcionar, las que no pueden funcionar, así como las que pueden causar el crash de nuestra aplicación.

--En estos tipos de test vamos a tener test para crear cada uno de estos, dentro de cada test, vamos a tener una descripción para este test, debemos crear una que nos ayude a identificar el tipo de test que estamos trabajando para que en caso de tener errores podamos identificar de qué test se trata facilmente. También vamos a tener la función expect, en donde vamos a tener las funciones o variantees que esperamos que funciones como que no funciones. Aquí vamos a tener que crear la función o lo que queremos testear, así como el resultado que esperamos tener cuando es test se ejecute.

--También tenemos groups aquí vamos a tener una forma de poder organizar de forma más fácil los diferentes tipos de test que vamos a tener en nuestra aplicación.

--Todos los test pueden ser ejecutados tanto desde la terminal como desde nuestro desde vscode.


**-Component "Widget" Test**
Estos van a ser los encargados de verificar que un componente , el cual usualmente consiste de múltiples clases se va a comportar como se espera.

Un test de componentes va a requerir frecuentemente, el uso de mock objets (estos son objetos que imitan la acciones del usuario, los eventos, así como las instancia hijas de los componentes,etc)

--Mocking significa que nosotros no vamos a tener que presionar un botón para ver cómo se comporta, si no que vamos a crear test que van a imitar este comportamiento y que van a realizar esto por nosotros.

**-Integration "E2E"(End to End) Test**
Verifican el comportamiento de una aplicación o gran parte de ella.

Un test de integración generalmente se ejecuta en un dispositivo real o simulado y consiste normalmente de 2 piezas, la apliación en sí, y la apliacación de test que pone a prueba la aplicación.


## Dart Synchronous & Asynchronous workflows
Cuando realiamos una tarea de forma síncrono, tenemos que trabajar con el input que tenemos en un momento para poder ir al siguiente, tenemos que ir una tras otras si poder saltarnos ninguna.

Cuando tenemos un proceso que de dilata en el tiempo pero para el cual no tenemos que estar esperando para realizar otras tareas mientas que esta llega o se realiza, esto es una tarea asíncrona

-Un Dart Isolate es el componente en el cual todo el código Dart corre.

Debemos tener en cuenta que **Dart **es un lenguaje **single threaded**, esto significa que nuestra lenguaje tan sólo tiene un hilo por donde todos los procesos que tenemos que realizar en neustra aplicación van a fluir, esto comparado con una fábrica es como si la fábrica tan solo tuviera una cinta para mover los inputs que llegan a esta. Este single thread de ejecución es llamado el mutato thread(esto se refieree al motor que mueve la cinta que transporta los inputs). Las cajas que llegan a nuestra cinta, isolate, esto van a ser eventos/events (traer datos, realizar acciones,etc). Por esto el conjunto de los eventos que tenemos en nuestra cinta se va a llamar event queue, o cola de eventos. Cuando Dart está buscando por eventos, esto lo hace de forma síncrona, una tras otra, va línea por línea desde la línea 1 hasta la ultima linea. Los eventos son tratados de forma síncrona cuando recorremos cada línea de nuestro programa, pero son procesados tanto síncrona como asíncramente. El componente encargado de procesar todo esta fila o cola de eventos es el event loop, es el encargado de procesar cada uno de los inputs que tenemos. Dentro del event loop, el cerebro que se encarga de procesar todos estos eventos es el Event Handler.

El event handler va a analizar cada uno de los eventos que llegan, uno tras otro, y estes va a diferenciarlos sin son síncronos o asíncronas. La única diferencia entre estos es que en los asíncronos son tratadas y se  ponen en estado de espera hasta que tenemos un valor que asignarle, mientras tanto nuestro event handler va a seguir recibiendo eventos que va  a procesar, cuando tengamos el resultado o contenido del evento asíncrono, en ese momenta va a asignarle el valor. Cuando un evento llega al event handler, este se encarga de almacenar cada uno de los eventos que recibe, mientras que la envoltura o caja que se usa para transportarlos, va a ser tirada a la basura.  Esta basura se va a recoger cada cierto tiempo de forma automática.

--Como desarrolladores tenemmos que usar tareas asíncronas cuando no sabemos el tiempo que va a tomar en completarse una tarea para no detener el programa hasta que esto se resuelva. En las tareas que se van a ejecutar al mismo tiempo o que no va a tomar tiempo realizarlas, estas las vamos a llevar a cabo de manera síncrona. Todo lo que puede llevar un tiempo indeterminado en completarse, esto va a llevarsea cabo de manera asíncrona.

-La estantería que hemos usado para guardar los inputs que hemos tenido, para almacenar todos los eventos que hemos recibido. Esta estantería es la memoría interna del Isolate (Isolate VM Heap memory).

-Por lo que cuando nosotros estamos creando una variable en nuestra aplicación. Digamos `var a = add(5,3);`, lo que va a ocurrir es que se va a crear un nuevo int Object con el valor de 8 ocupando un espacio en esta memoria que va a almacenar la variable que hemos creado. Tras esto va a asignar la variable a, a un pointer para que esta variable apunte a esta, para que acceda a esta en la memoria.

Debemos tener en cuenta que no todos los eventos, terminan almacendos en la memoria. Por ejemplo cuando un usuario toca en la pantalla. Esto no va a ser almacenado en la memoria, lo que hará el event loop y e event handler(el cerebro de este event loop), van a manejar este evento y van a tirarlo a la basura cuando ya hemos terminado de usarlo o este evento ha terminado.

-Debemos tener en cuenta que la papelera a donde van los envoltorios de los eventos, asi como los eventos que no van a ser almacenados en nuestra memoria tras esto ser usados. Vamos a tener un thread que va a ser el encargado de manejar y limpiar esta basura cada cierto tiempo, este thread se llama helper thread. Este thread está especializado en garbage collection o recoger la basura que ha quedado tras lo diferentes eventos.

-Hemos dicho anteriormente que Dart es single thread, en estos momentos debemos estar preguntándonos por qué entonces tenemos otro thread, llamado helper thread. Es single threaded relativo a los eventos o al thread que se encarga de procesar nuestros eventos. Pero para la recolección de la basura vamos a tener otro thread que va a ser el encargado de limpiar la basura que hemos generado con nuestros eventos cada cierto tiempo.

-Esto nos plantea la siguiente pregunta, cuando corremos una aplicación, Dart genera sólo un isolate?
--> Si Dart, sólo genera/spawns un isolate, este se llamado main. Esto puede llevarnos a pensar que esto es algo muy limitante el solo tener un isolate en nuestras programas.

-Qué va a pasar si nuestro event loop tiene que calcular una expresión realmente complicada?
-->Cuando hacemos esto vamos a tener nuestra aplicación parada por un tiempo hasta que esto se resuelva.

-Hay una solución para esta limitante, esta solución se llama paralelismo/parallelism. Esto va a ser usado para poder solucionar la limitante de tan sólo tener un thread en nuestro programa. El paralelismo es que podamos correr el código de forma paralela. Para esto vamos a tener que generar/spawn otro isolate (sum). Esto vamos a poder usarlo cuado queremos no tener nuestra aplicación bloqueada cuando tenemos que realizar operaciones que son muy pesadas y que van a bloquear la ejecución de otros eventos durante un largo periodo de tiempo.

-Aunque esto desafortunadamente, crear varios isolate tiene un coste caro, esto es bastante intenso en cuando a consumo de recursos. Esto se debe a que para poder comunicar un thread con el otro, vamos tener que usar un communication ports. Aunque por ahora es la única solución que tenemos para lidiar con este problema.

-Supongamos que creamos 150 isolates, pueden llegar a  ocupar un espacio de 850MB de RAM, 1000 isolates pueden llegar a ocupar 4.5 GB RAM. 

--En el futuro vamos a tener una mejora en los isolate, esta es llamada isolate groups, esto va a estar disponible para la versión Dart 2.15 aproximadamente. La mejora que esto va a introducir se calcula que puede ser la siguiente:

--> Normal isolates: 1000 isolates = 4.5 GB of RAM
--> Group isolates : 10000 isolates = 350 MB of RAM


[Microtask queue y ejemplo con event queue| 7:03:00](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)

-Debemos tener en cuenta que aparte de la el event queue que se genera en nuestra aplicación, tenemos otro queue, llamado microtask queue, que va a ser el encargado de manejar tareas pequeñas que tienen una alta prioridad comparada con eventos futuros, por lo que estos van a ser calculados antes que los demás futures.

--Debemos tener en cuenta que normalmente no vamos a tener microtask en nuestras aplicaciones


## Synchonous and Asynchronous part 2
[link | 7:06:00](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)

-Una tarea síncrona,es la que necesita ser solucionada antes de poder proceder con la resolción de la siguiente tarea.

**-Cual es la diferencia entre una list y un iterable**
-Un iterable es una colección más abstracta que sólo se construye lazily, esto quiere decir que sólo se va a generar sus elementos,cuando accedemos a algunos de los elementos de esta.

Para recorrer un iterable necesitamos la ayuda de un iterador (curr, nextItem()). Los iterables no necesitan tener una longitud específica.

-Cuando accedemos a un elemento, esto va a regenerar todos los elementos hasta que encuentra el elemento deseado.

-Una lista en un iterable especial que no es lazily, por lo que se construye tan pronto comom es llamado. Tienen un tamaño definido y los items son almacenados en un index específico. Este tienen un tamaño definido. Vamos a tener que usar un for para poder recorrerlo.

[link | 7:12:00](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)

--Vamos a mostrar la diferencia entre un método normal, creando una lista de valores, y tras esto vamos a tener un iterable para mostrar cual es a diferencia entre ambos con un ejemplo práctico.

--Ver imagen listvsiterabes, para ver el código que hemos usado en cada uno de los ejemplos.

--Tras realizar esta prueba nos hemos dado cuenta que le función normal va a cargar todos los datos que le pidamos que genere, si le decimos que genere 10 datos y que tras esto, acceda al último valor, va a generarlos todos. Esto va a ser igual en ambos casos. En cambio cuando queremos que acceda al primer valor, aunque genera 10 valores, el iterable va a mostrar tan sólo el primer valor, sin generar el resto de valores porque no los necesita, sin embargo si realizamos esto usando la función normal, va a generar todos los valores y tras esto nos va a mostrar el primer valor.

--> De este ejemplo se deduce lo siguiente:
1-Los iterables son cargados lazy (no son generados hasta que no vamos a acceder a ellos o vamos a hacer uso de estos).
2-Los iterables generan justo la cantidad correcta de elementos/items que necesitan.
3-También debemos tener en cuenta siempre que trabajamos con iterables, tenemos que trabajar con funciones sync*.


--Debemos tener en cuenta que los iterables se encuenta en gran cantidad de metodos. En el caso de que usemos list.where, esto va a ser un iterable.
También podemos generar un iterable, usando Itarable.generate();

--Debemos recordar que todo esto, es generado síncronamente, se genera un valor tras otros y que mientras tanto no podemos realizar otra tarea.

-Debemos tener en cuenta y no confundir los siguientes términos:
**--Asynchrony/asíncronía**: Esto significa que vas a generar items en el background mientras que puedes seguir procesando otras tareas.
**--Laziness**: Esto significa que voy a generar los items síncronamente pero que sólo en el momento que voy a necesitarlos.

--Debemos tener en cuenta que dentro de una función sync* también podemos llamar a una función dentro de esta. Esto lo vamos a realizar usando el keyword yield*. Usamos yield para mostrar el valor que se está generando en cierta operación o en el iterable, pero para poder ejecutar otra función desde dentro del sync*, vamos a tener que usar yield*, así podremos ejecutar una función dentro de nuestro Iterable o sync*.


### Synchronoues and Asynchronous part 3
[link | 7:21:00](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)

-Aquí vamos a ver cómo funcionan los futuros y los streams.

--Debemos tener en cuenta que una operación async, es una tarea que no necesita ser resuelta antes de proceder a la siguiente. Por lo que mientras que esta se resuelve podemos ejecutar otras tareas.

### Futures
[link | 7:24:00](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)

-Cuando pensamos en un future, tenemos que verlo como un evento asíncrono. 

-En los future podemos usar await, para esperar  a que se complete la ejecución de un future antes de realizar una acción o de asignar un valor. Debemos tener en cuenta que para poder usar await, vamos a tener que usar async en nuestras funciones o métodos,  de otra forma no vamos a poder usar await. Cuando usamos await estamos trastocando el propósito inicial de async, de poder realizar tareas de forma asincrona.  Pero en ciertas ocasiones es necesario.

En cuanto a then, esta podemos usarla en ciertos lugars para asignar ciertos valor o realizar acciones cuando han sido completadas.


### Streams
[link | 7:51:00](https://www.youtube.com/watch?v=F3JuuYuOUK4&list=PLptHs0ZDJKt9bJOOuaOXdCLSo7ir6gfVN)

**--IMPORTANTE--**
Si comparamos los Futures con Streams, debemos tener en cuenta que un Future, nos va a devolver un unico valor, mientras que los Streams, puede devolvernos ningun valor, un valor, varios valores. Los Streams son igual a los Iterables, la diferencia, es que los Iterables nos retornan valores síncronos, pero los Streams, nos van a devolver valores asíncronos. Cuando estamos generando los valores tanto en los Future como en los Streams, tenemos que escuchar los valor o cambios que estos nos están devolviendo. En el caso de Future para poder escuchar dichos cambios tenemos que usar **.then**. En el caso de los Streams tenemos que usar .listen para escuchar los cambios que se están produciendo en el Streams, en caso de no usar .then o **.listen **no vamos a poder escuchar los cambios que se están produciendo en estos. 

-Debemos tener en cuenta que cuando hablamos de **Streams**, esto es similar a tener una tubería por donde pasa agua o un canal por donde pasa agua. En este caso vamos a tener una autoridad que va a controlar la entrada, esto va a ser un **Stream Controller**, el encargado de enviar los valores a los valor del **Streams**, en la tuberías/Stream vamos a tener los valor es fluyendo desde el **Stream Controller **hasta el final del Stream, ahí vamos a tener a un **Stream Subscription**. Debemos tener en cuenta que por defecto sólo un **Single Stream Subscription** puede escuchar los cambios que están ocurriendo en nuestro Stream. El Stream necesita ser un **broadcast Stream **para que múltiples subscription puedan escuchar a esta.


--Teniendo esto en cuenta, vamos a poder crear nuestros propios Streams.

--Ahora vamos a mostrar las diferentes partes que tenemos en los Streams:

1- tenemos que crear un StreamController, cuando creamos dicho streamcontroller, por defecto hemos creado un stream, al que podemos acceder.
2- Para añadir valores al stream vamos a usar streamcontroller.add
3-Para escuchar los cambios que se producen dentro del stream, tenemos que hacer listen de estos cambios.

--Aquí tenemos un ejemplo de cómo se realiza esto con código,en este ejemplo vamos a mostar cómo se aumneta el valor de un timer que cada segundo cambia su valor, en el closure de la función estamos aumentando el valor del value. Tras esto estamos escuchando los cambios  que tenemos en nuestro Timer:

`final StreamController streamController = StreamController();`

`int value = 0;`
`Timer.periodic(const Duration(seconds:1), (timer){`
 `streamController.add(value++);`
`});`

`streamController.stream.listen(print);`

--Podemos asignar el stream.listen a una variable. Debemos tener en cuenta que tenermos que cerrar nuestros streams cuando ya no los estamos usando. Ya que si no hacemos esto va a seguir ejecutando la función y vamos a tener un memory leak.

Por lo que después de lo anterior o cuando lleguemos a un valor en concreto o un evento que nosotros decidamos, vamos a cancelar esto. Lo hacemos de la siguiente forma:

--> En caso de tener un timer, tenemos que cancelarlo también. También tenemos que cerrar el StreamController y tengo que cancelar el StreamSubscription.

`timer.cancel();`
`streamcController.close();`
`StreamSubscription.cancel();`

--Cuando queremos tener múltiples StreamSubscription escuchando a un Stream, tenemos que crear este añadiendo broadcast, esto va a hacer que podamos escuchar los cambios de este Streams, desde varios StreamSubscription. Para crear un Stream broadcast, lo hacemos de la siguiente forma:

`StreamController<int>.broadcast();`

--Tras esto podremos crear varios streamsubscription que van a poder escuchar los cambios que se escuchan en este.

--Ahora podemos tener la siguiente pregunta, como en los Futures. Podemos saber cuándo un valor este pasando por el Stream?

Cuando estamos en un Future, usamos el keyword **await**. Para poder realizar un for, en un función vamos recibiendo los valores, vamos a usar **await for**, para que este vaya realizando un bucle según va recibiendo los datos de nuestro Stream.. También en lugar de usar un await for. Vamos a poder usar un await StreamController.stream, y aquí realiar un forEach para que este itere sobre todos los valores.

--Debemos tener en cuenta que al igual que anteriormente hemos generado funciones sync* (sync generator). De igual forma vamos a poder crear funciones async* (async generator). Esto es igua que cuando hemos creado un sync*. Igualmente tenemos que usar yield para mostrar los valores que tenemos en esta función. 

--Debemos tener en cuenta que cuando creamos un Stream, vamos a tener siempre acceso a las diferentes partes que hemos mencionado anteriormente en este. Aquí vamos a mostrar un ejemplo de un async*.

`Stream<int> asyncGenerator() async*{`
 `for( var i = 0; i < 5; i++){`
 `yield i;`
`}`
`}`

--> Tras crear esta función, vamos a poder usar en nombre de la función con listen para poder escuchar los cambios. Lo hacemos de esta forma:
`asyncGenerator().listen(print);`

--También debemos tener en cuenta que igual que en los sync*, podemos usar yield*, para poder ejecutar una función dentro de un sync*, en los async*, vamos a poder usar de igual manera yield*, para poder ejecutar una función dentro de un async*.


--En caso de que queramos tener más funcionalidad cuando trabajamos con nuestros Streams, tenemos que ir y ver la librería RxDart, la cual nos aporta gran cantidad de métodos para poder trabajar con Streams, en nuestras aplicaciones.










