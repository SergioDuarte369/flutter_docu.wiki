#Provider
###El Widget Provider
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=603d27d5d7b0e7025d170139&lesson=603d2981d7b0e7025d17013b)

-Provider es usado para gestionar el estado de nuestras aplicaciones móviles. 

-Provider usa InheritedWidget por debajo para el manejo del estado

-Para trabajar con Provider tenemos que envolver el Widget de mayor rango con Provider, si el de mayor rango es un Scaffold, tenemos que envolver ese Scaffold con Provider, y pasamos como child el Scaffold.

-Tenemos que crear un archivo para manejar nuestro estado, en este caso le hemos llamado login_controller, este archivo va a ser una clase. Después en donde estamos usando el Provider para envolver el Scaffold, tenemos que asignar el tipo de dato, LoginController a nuestro Provider <>.

-En el archivo en donde estamos usando nuestro Provider quedaría de la siguiente forma, ya que tenemos que crear una instancia de LoginController en create y y pasar como child el Widget al que estemos envolviendo:
`class LoginPage extends StatelessWidget {`
  `@override`
  `Widget build(BuildContext context) {`
    `return Provider<LoginController>(`
        `create: (_) => LoginController(), child: Scaffold());`
  `}`
`}`

-Provider funciona similar a InheritedWidget, ya que lo que hacemos return, dentro de create, podemos usarlo desde cualquier Widgets que se encuentre dentro del contexto de este, al igual que hacíamos con Provider.

-Para acceder a este desde otra parte donde queremos hacer uso:
`Provider.of<LoginController>(context, listen: false)`.
-Normamelte vamos a guardar esto en una variable:
`final controller = Provider.of<LoginController>(context, listen: false)`

-Entre <> Definimos en tipo de dato que quremos retornar

-En caso de tener un error por no tener el contexto todavía renderizado cuando estemos haciendo uso de nuestro Provider, podemos envolver el widget en un Builder widget, ya que este nos proveé un contexto que sí está dentro del contexto bajo el que se está construyendo el Provider y nos ayuda a evitar dicho error.

--En return Provider, la propiedad create, nunca puede ser null, esto nos provocará errores en nuestra aplicación.

--En este caso estamos haciendo comprobaciones con un validator en un TextFormFieldm para hacer estas validaciones vamos a necesitar un GlobalKey, quedaría así:
final _ formKey = GlobalKey<FormState>();

-Después de haber creado este GlobalKey, tenemos que pasárselos a nuestro Form en la propiedad key.

-Creamos una función para nuestro submit, al estar trabajando con statelesswidget, tenemos que crear la función submit con el parámetro BuildContext context para poder trabajar con un contexto, en caso de estar en un StateFulWidget, no sería necesario ya que tenemos un contexto en el Widget.

-Esta sería nuestra función subimt, después de haber agregado el GlobalKe y para realizar la validación:
`  void _submit(BuildContext context) {`
    `final bool isOk = _formKey.currentState!.validate();`
    `if (isOk) {`
      `final controller = Provider.of<LoginController>(context, listen: false);`
      `controller.submit();`
    `}`
  `}`

-Después sólo tenemos que pasar en onPressed la función _submit(context). Para que realice la validación.

-Tras esto hemos creado dos funciones en login_controller para trabajar con los cambios tanto en el email como en la contraseña.

--**IMPORTANTE**-- Cuando vayamos a pasar estas funciones a nuestro TextFormField, vamos a tener el mismo problema que tuvimos anteriormente cuando usamos la función en el FlatButton, No va a encontrar un context de un Widget por debajo de Provider y eso va a provocar un error. _**SOLUCION**_ -> Podemos envolver cada uno de nuestros TextFormField en un Widget Builder para crear el contexto necesario o podemos eliminar el Builder anterior y envolver algún Widget de mayor jerarquía en un Builder, al hacer esto tendremos contexto tanto para ambos TextFormField como para el FlatButton con la función de submit.

-La solución usada en este caso ha sido envolver en Scaffold en un Builder, así tenemos un contexto para todos los Widgets debajo de este, así podemos usar con traquilidad Provider



