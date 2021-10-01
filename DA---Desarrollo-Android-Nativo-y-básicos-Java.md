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


-**Intent Explícito con datos**(IMPORTANTE)
--En estos tenemos que decir desde dónde hasta dónde nos lleva nuestro intent.

[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945078#overview)

--Ahora vamos a crear otro activity, pasaremos datos desde nuestro mainActivity al otro, el segundo será el encargado de mostrar los datos.

--Vamos a trabajar con un botón, queremos que cuando toquemos en onClick, esto nos envíe un String a nuestro segundo activity.

--Para crear un nuevo activity, tenemos que hacer click derecho/new/acitivity --> aquí vamos a tener que seleccionar el tipo de activity que queremos en nuestra aplicación.

--Cómo vamos a acceder de una ativity a otro. Tenemos que crear un Intent, este es el encargado de realizar esto en Android.

--Para enviar desde un activity, tengo que realizar lo siguiente. Creo el intent, tengo que dar la clase en la que estoy y  a la que voy. Tras esto tengo que añadir putExtra de lo que voy a mandar con nuestro intent, finalmente tengo que hacer startActivity. Esto es lo que realizo desde la clase que quiero enviar. 

`       Intent intent = new Intent(MainActivity.this, SecondActivity.class);`
               `intent.putExtra("Testing", GREETER);`
               `startActivity(intent);`


--Ahora tenemos que trabajar desde la clase a la que estoy enviando el contenido. Desde esta vamos a crear un textView, tendremos que recibir el contenido que estamos enviando desde nuestro mainActivity.

--Para esto tenemos que crear una variable donde vamos a almacenar nuestra variables, tras esto asignamos nuestra variable a un findViewById, y tenemos que hacer referencia a nuestro textView. 

--Tras esto tenemos que conseguir la información que hemos enviado desde la otra clase para poder mostrarla aquí.

--Para mostrarla hacemos lo siguiente:
Bundle bundle = getIntent().getExtras();

--Tenemos que realizar la comprobación para saber que no sea null, dentro de esta comprobación hacemos que `textView.setText(greeter);`

--Aquí hemos usado nuestra variable greeter que ha venido como extra en nuestro bundle, para mostrarla en en nuestro textView.

--Aquí vamos a mostrar el código que hemos usado en el activity en donde hemos recibido los datos.

` textView = (TextView) findViewById(R.id.textViewMain);`
        `Bundle bundle = getIntent().getExtras();`
`String greeter = bundle.getString("Testing");`
`textView.setText(greeter);`


--Hemos manejado esto dentro de un if, para que en caso de ser null el valor no tengamos errores en nuestra aplicación.



-**Intent implícito** (Importante)
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945080#overview)

--Aquí vamos a usar un intent implícito para realizar llamadas desde nuestro código. 

--Aquí cuando estamos usando ImageButton, tenemos que especificar la ruta para los iconos que estamos usando. Para esto usamos `android:src="@android:drawable/ic_menu_call"`

--En caso de no querer tener el fondo del icono, hacemos lo siguiente.

`android:backgroud="@null" `o también podemos hacer
`android:background:color/transparent`

--De esta forma le estaremos quitando el fondo al icono.


--Otra forma de asignar la imagen del fondo es la siguiente:
`android:background="android:drawable/ic_menu_call"`


--La última forma es más directa pero debemos tener en cuenta que es lo que queremos realizar, así como si queremos poder modificar el fondo de nuestra ImageButton o no.


**--IMPORTANTE--**
--En nuestros layouts, tenemos un elemento root o que es el layout padre, dentro de este podemos crear más Layout para crear diferentes alineaciones y layouts dentro unos de otros. NO podemos dejar un elemento fuera del root layout.

--Esto lo podemos usar para dar un padding a unos elementos y otro padding a otros, debemos trabajar en esto con cuidado, para poder tener el padding que deseamos en cada uno de nuestro elementos.



--Tras esto para capturar nuestros elementos desde el código, tenemos que crear una variable para cada uno de estos, teniendo en cuenta del tipo que son. Tras esto tenemos que instanciarlos, asignándolos a `findViewById(R.layout.idName);`


--Así hemos creado las variables:

`    private EditText editTextPhone;`
    `private EditText editTextWeb;`
    `private ImageButton imgBtnPhone;`
    `private ImageButton imgBtnWeb;`
    `private ImageButton imgBtnCamera;`

--El segundo paso es asignarlas para a findViewBiId(R.layout.nombreVariable);

--Así lo hemos realizado:

`        editTextPhone = (EditText) findViewById(R.layout.editTextPhone);`
        `editTextWeb = (EditText) findViewById(R.layout.editTextWeb);`
        `imgBtnCamera = (ImageButton) findViewById(R.layout.ImageButtonPhone);`
        `imgBtnWeb = (ImageButton) findViewById(R.layout.imgBtnWeb);`
        `imgBtnCamera = (ImageButton) findViewById(R.layout.imgBtnCamera);`


--Tras esto tenemos que crear que cuando toquemos en estos, se produzca algo, para esto vamos a crear el método setOnClickListener.

-Intent implícito para teléfono - parte 1

--Aquí vamos a mostrar cómo se mostraban los permisos anteriormente a la API 23 y cómo se realizan ahora. Anteriormente en el momento de instalar la aplicación directamente desde el play store, teníamos que conceder los permisos necesarios. Ahora tras esto, tras descargar la aplicación e ir a usarla, es cuando vamos a tener que conceder los permisos para la aplicación.

--Cuando algún permiso es Granted, tendremos un 0, cuando es denegado, tendremos un 1.

--Esto sería el permiso para poder hacer llamadas con el teléfono.
 `  <uses-permission android:name="android.permission.CALL_PHONE" />`

--Ahora dentro de las comprobaciones que tenemos que realizar tenemos que comprobar la versión que está usando nuestro sistema operativo, para en función de cual sea esta versión, hagamos una comprobación como se realizaba anteriormente o realizar como se hace ahora.


--Aquí tenemos el código para realizar la comprobación del sistema operativo que tiene el dispositivo:
`            @Override`
            `public void onClick(View view) {`

                `String phoneNumber = editTextPhone.getText().toString();`
                `if(phoneNumber != null){`
                   `/* Intent intentCall = new Intent(Intent.ACTION_CALL, Uri.parse("tel: " + phoneNumber));`
                    `startActivity(intentCall);*/`

                    `if(Build.VERSION.SDK_INT >= Build.VERSION_CODES.M){`
                        `NewerVersions();`
                    `} else{`
                        `OlderVersions(phoneNumber);`
                    `}`
                `}`
            `}`


--Tras esto se ejecutará el método para dispositivos más nuevos o los viejos para realizar la petición de los permisos necesarios de forma correcta para cada uno de estos.

--Tenemos que sobreescribir el método onRequestPermissionsResult. En este método vamos a recibir varias parámetros, entro los que vamos a tener el requestCode, este requestCode, va a ser el código que nosotros le hemos proporcionado anteriomente cuando hemos creado requestPermissions(), dentro de esto hemos pasado el código y este es el que tenemos que pasar ahora cuando hemos override onRequestPermissionsresult, aquí vamos a rescatar este código para que la app sepa a que código de que permiso nos estamos refiriendo en este caso.


-Intent Implícito teléfono - parte 2
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945084#overview)

--Aquí vamos a trabajar con las versiones anteriores para ver cómo ser comporta nuestro código


--En caso de que tengamos que realizar varias peticiones para saber si tenemos los permisos, tenemos que crear el caso, tras esto tenemos que pasarlo en el swich, ahi vamos a realizar las comprobaciones para saber si todos los permisos están correctos.


-Intent implicito teléfono. Mejorando UX
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945088#overview)



--vamos a realizar unas mejorar para que en caso de que ya hemos sido preguntados por los permisos, no se nos pregunte de nuevo para mejorar la experiencia de usuario.

--Ahora vamos a crear un método para saber si se ha respondido o no y otro para comprobar cada uno de los permisos.

--Aquí vamos a añadir flags a nuestros intent, aquí vamos a añadir varias flags. Esto se usa para 


--Los flags son usados para crear una nueva tarea, por ejemplo cuando estamos en Instagram y nos lleva a un navegador, en caso de tocar atrás salimos de esta. Para esto usamos los flags, tanto para crear una nueva tarea, como para cuando volvemos atrás que esta se excluya de las recientes para que no sea tomada en cuenta en nuestro historial. Esto se hace para prevenir que cuando volvamos a tocar atrás vuelva a la pantalla anterior que sería volver al navegador, para evitar esto, tenemos que usar los flags. 

--Los flags también los vamos a usar para cuando estamos en el login, y tras esto tocamos en volver atrás o en un spashScreen, para evitar que en estos casos se pueda volver atrás, vamos a usar los flags.

--Esto se va a guardar en los datos de nuestra aplicación, en donde vamos a guardar los permisos que tenemos en nuestra aplicación, así como los datos que tenemos en esta.



-Intent implícito Web
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945092#overview)

--Aquí vamos a abrir un navegador web con la dirección web que escribamos en nuestro campo de texto que hemos creado.

--Para esto vamos a tener que crear un Intent. 

--Aquí tenemos el código que hemos usado para crear nuestra intent para abrir una nueva ventana para poder entrar en internet

`        imgBtnWeb.setOnClickListener(new View.OnClickListener() {`
            `@Override`
            `public void onClick(View view) {`
                `String url = editTextWeb.getText().toString();`
                `if(url != null && !url.isEmpty()){`
                    `Intent intentWeb = new Intent();`
                    `intentWeb.setAction(Intent.ACTION_VIEW);`
                    `intentWeb.setData(Uri.parse("https://" + url));`
                    `startActivity(intentWeb);`
                `}`
                
            `}`
        `});`



-Intent Implicitos - Otros
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945094#overview)

--Para esto tenemos que crear lo necesario para nuestro intent y tras esto tenemos que ejecutar startActivity(nombreActivity);

--Aquí también hemos realizado la llamada sin tener que pedir los permisos, la diferencia es que aquí te lleva al teclado con el número marcado y para poder llamar tienens que tocar en el botón de llamada. No es mucho más esfuerzo para los usuarios pero puede ayudar para poder crear las llamadas sin mucho esfuerzo en nuestra aplicación.


-Intent implícito - Forzar pregunta.

--Para poder mostrar nuestro dispositivo podemos usar aplicaciones como Mobizen o similares que nos ayudan a poder mostrar nuestro dispositivo en la pantalla de nuestro ordenador.


-Intent Implicity - Camara
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945102#overview)

--Tenemos la ventaja de que para mostrar los diferentes clientes que tenemos por ejemplo para enviar texto plano. creamos un chooser, esto nos va a mostrar las diferentes opciones que tenemos para enviar este tipo de datos que queremos enviar. Tras seleccionar el que queremos, lo que hemos creado, en caso de haber creado algo, vamos a tenerlo allí. Como en el caso de haber creado destinatarios y más.


-Icono, Nombre App y Up Button
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945104#overview)


--Para configurar imágenes desde Android Studio, tenemos que realizar lo siguiente.Vamos a File, new y tras esto image asset. Aquí podemos realizar la configuración para la imagen que vamos a usar.


--Para cambiar el nombre de la aplicación, tenemos que ir a Strings.xml,  allí podemos modificar el nombre de nuestra aplicación.

--Dentro de nuestro manifest, vamos a configurar para que cuando toquemos atrás en lugar de ir a otras páginas podamos regresar a la actividad que hemos configurado como nuestro parentActivityName.

--También podemos pasar metadatos dentro de nuestras actividades para decir cuanl va a ser la actividad del padre.


-Ejercicio:
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5944794#overview)

--Aquí vamos a implementar una interfaz, para esto vamos a tener que realizar override de todos lo métodos de la interfaz para realizar nuestra propia implementación.

--Después en nuestra interfaz tenemos que marcar el valor máximo y mínimo que podemos tener en nuestra seekBar.


--Cuando tenemos varios radioButton, y los ponemos dentro de un RadioGroup, esto nos va a ayudar a que en caso de tener uno marcado, el otro no se va a marcar.


### List View & Grid View

-Simple List View
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945146#overview)

--Aquí vamos a usar un List View, vamos a empezar implementándolo de forma simple.

--Un List View, es una lista de Views. Una lista de vistas que pueden ser desde una vista personalizada hasta un botón.  Por ejemplo el feed de twitter, las conversaciones de whatsapp, la agenda de contactos de nuestro teléfono.

--Lo primero que tenemos que realizar es crear el elemento en nuestro layout, tras esto vamos nos vamos a nuestro activity en Java y tenemos que traer el elemento aquí con código para poder manipularlo.

--Primero tenemos que crear una variable, después tenemos que asignar esta variable y usar findViewVyId, para poder acceder al elemento que queramos.

--Tras esto vamos a llenar nuestra lista con los datos con los que queremos trabajar.

--Para llenar esta lista podemos realizarlo de varias formas.

--Esta sería una forma de crear la lista y llenarla con los valores del tipo que deseamos.

 `       List<String> names = new ArrayList<String>();`
        `names.add("Sergio");`
        `names.add("Noelia");`
        `names.add("Pepe");`
        `names.add("Pepa");`

--Así es más parecido a como se realiza en C++.

`//        List<String> names2 = new ArrayList<String>(){{`
`//            add("Sergio");`
`//            add("Noelia");`
`//            add("Pepe");`
`//`
`//        }};`


--Cuando ya tenemos la lista de valores con la que vamos a trabajar, necesitamos un adapter, para ayudarnos a mostrar nuestros datos. Esto sería la forma que queremos usar para la renderización de nuestros datos. Para esto podemos crear nuestro layout personalizado o podemos usar algunos genéricos que tenemos en Android por defecto.

--En caso de trabajar con un array<String>, tenemos un ArrayAdapter para poder convertir los datos para mostrarlos en el layout.

--Un adapter es la forma visual en que mostramos nuestros datos.

--Después para crear la unión entre nuestro adaptador y el listView, vamos a usar `listView.setAdapter(adapter);`


--Normalmente no vamos a usar un adaptador por defecto, vamos a realizar ciertas modificaciones en este para que cumplan los objetivos que queremos mostrar en nuestra aplicación.


-Simple ListView - Click
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945148#overview)


--Ahora vamos a crear la funcionlidad para cuando toquemos en cada uno de los elementos de la lista para poder realizar un evento en estos.

--Para poder acceder a cada elemento de nuestro ListView, tenemos que crear un setOnOtemClickListener, dentro de este para acceder a cada una de las posiciones de nuestro array, tenemos que hacer `names.get(position)`

--Cuando hacemos names.get(position), aquí lo que estamos haciendo es que estamos accediendo a nuestro array y dentro de este usamos get para acceder a la posición. Tras esto para acceder a la posición tenemos que usar el nombre que hemos dado a la variables para la posición cuando hemos crear nuestro onItemClick. Así estaremos accediendo a la posición de cada uno de los elementos que queremos mostrar.


-ListView personalizado básico - layout
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945150#overview)

--Ahora vamos a ver cómo poder crear un layout con mayor personaslización.


**--TIP--**
--Aquí hemos usado una orientación  con LinearLayout, esto podemos configurarlo para que sea de tipo horizontal o vertical, esto nos va a ayudar a mostrar nuestros elementos unos detrás de otro, usando la alineación que nosotros le hemos dado, puede ser vertical y horizontal.

--Para poder centrar nuestra imagen, podemos usar layout_gravity, en este podemos realizar la orientación vertical y horizontal.

--Para dar un margen, vamos a usar layout_margin.

-ListView personalizado básico - adaptador
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945152#overview)

--Ahora tenemos que crear el adaptador personalizado para poder mostrar el layout personalizado que hemos creado.

--Para esto vamos a crear una clase que va a heredar de BaseAdapter, que es una clase abstracta, por lo que tenemos que realizar override para implementar estos métodos abstractos en nuestra aplicación.

--Si creamos esta clase en nuestro main, fuera de este, vamos a tener errores, por lo que vamos a tener que moverla a un archivo independiente para evitar estos errores.

--Dentro de esta clase vamos a crear las propiedades necesarios, en esta caso hemos creado context, layout y una lista<String> names.

--También hemos tenido que crear un constructor para este, con todas las propiedades de la clase.

--En el override que hemos hecho, los métodos getitem y getitemId no vamos a usarlos mucho, por lo que no merecen mucho la pena realizar su implementación, debido a su excaso uso.

--El método más importante va a ser getView, esto va  ser la vista que se va a transformar.

--En este método vamos a tener una vista, para esto vamos a tener que crear un view y vamos a tener que pasarle converView.


-ViewHoldder patter en Adapter
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945154#overview)

--Vamos a ver cómo mejorar el rendimiento de nuestra aplicación cuando estamos usando ListViews.

--Ahora vamos a implementar el patrón View Holder, este nos permite aumentar el rendimiento de nuestra aplicación, ya que no va a tener que realizar la llamada a findViewById, ya que esto provoca el consumo de gran cantidad de recursos. Cuando hemos aplicado el patrón View Holder, esto nos ayuda a que cuando queremos volver a elementos que ya hemos mostrado en algún momento va a mostrarlo de allí, por lo que no está cargando todo el tiempo. 

--Esto va a mejorar el rendimiento de nuestra aplicación cuando estamos trabajando con gran cantidad de datos en nuestras listas.


-GridView
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945156#overview)

--Aquí vamos a crear listas de tipo grilla.


--En nuestro Android Manifest, tenemos un intent-filter que nos ayuda a decir cual es nuestro activity principal en nuestra aplicación. Nosotros podmeos modificar para cambiar la actividad principal que quremos mostrar en nuestra aplicación.


-Botón option Menu
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945158#overview)

--Esto nos sirve para añadir nuevos valores a nuestro ListView o a nuestro GridViews.


--Tenemos que sobreescribir varios método onCreateOptionsMenu y onOptionsItemSelected.


-Context Menu
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5945160#overview)

--Aqui también tenemos que override dos métodos. 

onCreateContextMenu y onContextItemSelected 


### Card View & Recicler View
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5948844#overview)


--Este es un widget que  extiende de ListView, este es una versión más flexible y avanzada de este. Este tiene un elemento, el layoutManager, puede ser de 3 tipos:
-LinearLayoutManager
-GridLayoutManager
-StaggeredLayoutManeger


--ReciclerView nos obliga a tener que implementar el patrón View Holder.

--En nuestro Graddle, vamos a añadir algunas dependencias, para poder trabajar con estas en nuestro proyecto.

--Para esto tengo que crear una clase, en este caso llamada MyAdapter, la cual va a extender de `RecyclerView.Adapter<MyAdapter.ViewHolder>`


-Recycler View - Adapter - 2
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5948846#overview)


-Recycler view - Adapter - parte 3
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5948848#overview)

[Documentation](https://developer.android.com/guide/topics/ui/layout/recyclerview?hl=es-419)


-Recycler view  - Añadir y Borrar
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5948850#overview)


-recycler view - List y Grid
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5948852#overview)

-CardView 
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5948854#overview)


[Documetación CardView](https://developer.android.com/guide/topics/ui/layout/cardview?hl=es-419)

-CardView Ripple
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5948856#overview)


-Recycler view + CardView 1
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5948858#overview)

--Cuando usamos un CardView en nuestros layout, este hace de layout, por lo que podemos prescindir de el Layout que estemos usando en nuestra layout, en caso de tener un layout.


--Aquí vamos a usar una librería para poder trabajar con las imágenes, ya que si queremos implementarlo sin ninguna librería, va a ser complejo realizarlo. Esta librería se llama Picasso.

--Aquí vamos a realizar una implementación básica de este para poder manejar las imágenes con mayor facilidad.


### Persistencia de datos

-SqLite - Ejemplo
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5961580#announcements)

-RealM - Ejemplo
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5961584#announcements)


-RealM - Leer ficher db **--IMPORTANTE--**
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5961586#announcements)


-RealM - Crear modelos
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5961588#announcements)


--Para instalar RealM, tenemos que ir a nuestro Gradle, tenemos que añadir varias líneas para la instalación en los dos Gradle de nuestro project y del module app, para poder tener RealM en nuestra aplicación.


### Shared preferences
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6142876#announcements)

--Vamos a usarlas para almacenar ciertos valores en algunos caso de nuestra aplicación, esta será usada por ejemplo cuando queremos guardar un token o algún dato de menor importancia dentro de nuestra aplicación.


-Conceptos
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6142892#announcements)


-Añadiendo valores a Shared Preferences
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6143114#announcements)

-Cerrar sesión, borrar y leer Shared preferences 
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6143268#announcements)


-Implementado SplashScreen
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6143270#announcements)


-SplashScreens + SharedPreferences
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6143274#announcements)



### Fragments
[Fragment Documentation](https://developer.android.com/guide/components/fragments?hl=es)

--Cuando creamos un Fragment tenemos que crear un layout asociado a este.

--Aquí tenemos las opciones para incluir los factory methods y las interface para realizar las llamadas.


-Declarando Fragments
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6330190#announcements)

--Cuando estamos creando un Fragment, en lugar de extender de AppCompatActivity, tenemos que extender de FragmentActivity.


--Tras esto en nuestro layout, tengo que usar la etiqueta Fragment para poder crear nuestro layout.


-Visualizando Fragments básicos.
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6330308#announcements)


-Personalizando Fragments layout
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6330406#announcements)

-Comunicación entre Fragments **--IMPORTANTE--**
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6330564#announcements)


-Fragments para tablets
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6330780#announcements)

--Vamos a crear Fragments que sean adaptados a tablets para poder trabajar con tablets y mostrar el contenido de forma correcta.


-Fragments dinámicos
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6330782#announcements)


### Tabs y Toolbar
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6517388#announcements)

-Introducción Toolbar y Tabs
[Toolbar](https://developer.android.com/reference/android/widget/Toolbar)


[TabLayout](https://developer.android.com/reference/com/google/android/material/tabs/TabLayout)


-Implementando Toolbar
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6518598#announcements)


-Mejorando Toolbar
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6518600#announcements)

--Aquí vamos a invocar el mismo toolbar en diferentes lugares de nuestra aplicación. Por lo que tenemos que mejorarlo para poder mostrarlo de forma fácil en varios lugares.


-Creando Fragments para los Tabs
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6518652#announcements)


-Implementando Tabs
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6518712#announcements)

--Para esto necesitamos un tablayout y un viewpager. El viewpager, nos va a permitir hacer swipe hacia la izquierda o derecha para poder cambiar entre las páginas.



### Navigation Drawer
-Un Drawer es un menú lateral que se despliga del borde izquierdo para poder tener opciones de navegación o poder acceder a diferentes opciones en nuestra aplicación.


[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6602452#announcements)


-Creando layout para Navigation Drawer
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6602514#announcements)


-Creando Burguer Icon y abriendo menu


-Creando el Navigation Drawer
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6602780#announcements)


-Preparando los fragments
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6602838#announcements)


-Añadiendo funcionalidad Navigation Drawer
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6603074#announcements)

-Mejorando Navigation Drawer
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6603076#announcements)


### Mapas en Android
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6895144#announcements)

--Aquí vamos a trabajar con mapas en Android.

--Anteriomente a Google Maps esto era bastante difícil de trabajar con mapas. Ahora es más sencillo poder trabajar con estos en nuestra aplicación.


-Creando Google MAps en Activity.
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6895170#questions)


-Modificando el marcador
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6895196#questions)

-Camera Position
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6895462#questions)


-Eventos Google Map
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6895934#questions)


-Pasando el Google Map a Fragment
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6903154#questions)


-Implementando Google Map en Fragment
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6903168#questions)


-Controlando rotación 
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6909966#questions)

-Obtener dirección y mas información
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6910062#questions)


### Soporte Multilenguaje
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/7749664#questions)

-Fichero String.xml


-Multilenguaje desde el código (Activity, Fragment, case Java)

[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/7749956#questions)

-Traduciendo Tabby.
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/7750144#questions)

### Imágenes con Picasso
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6037658#questions)

--Introduccion a Picasso.

-Presentado la App
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6037660#questions)


### Publicar app en Google en Play Store
[Google play console](https://developer.android.com/distribute/console?hl=es)


-Documentación y creación de cuenta
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6089904#questions)


-Crear KEY y APK firmada
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6089908#questions)



### Stetho Realm


### Constraint layout
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6684932#questions)


### HTTP Request

-HttpRequest y Servicios web
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6716302#questions)

-Parseando con jsonObject
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/6716432#questions)


### Notificaciones en Android (Oreo)

-Notificacioens y canales en Android OREO


### Desarrollo de Juegos en Android

-Cómo instalar libGDX 
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5944864#questions)


-Como poner musica y sonidos
[link](https://www.udemy.com/course/programacion-de-android-desde-cero/learn/lecture/5944938#questions)




