## Flutter Documentación
[Documentación de Flutter](https://flutter.dev/docs)

## Creando los iconos de un BottomTabBar recorriendo una Lista
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=6001b72fe8f136025ed8f42d&lesson=60035d10e8f136025ed8f487)

## Trabajando con FocusNode
-Aquí estamos trabajando con FocusNode para imprimir mensaje cuando tocamos en el campo de texto o tocamos fuera de esto, para que se ejecute algún tipo de acción

[link - 12:00](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=6022cd62e8f136025ed8fe62&lesson=6022cdaae8f136025ed8fe67)

## Creando una lista de preguntas a partir de una lista de estas para generar un juego quizz con preguntas y respuestas. 
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=6022cd62e8f136025ed8fe62&lesson=6023122ce8f136025ed8fe82)

## Future<void> vs void
-Diferencia entre usar <void> en una función y usar Future<void>. Si necesitamos ejecutar el código después en algún otro lugar usando async, tenemos que crear la función o método como Future<void> en caso de no tener que hacer, nos basta con usar void.
[link - 2:00](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=6022cd62e8f136025ed8fe62&lesson=60243c19e8f136025ed8ff3d)

## Trabajando con List de Map y mostrándo esta lista haciendo Map
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=602455fde8f136025ed8ff48&lesson=60245694e8f136025ed8ff4d)

## Tocando fuera del teclado para cerrarlo en iOS.
Este comportamiento está preestablecido en Android pero no en iOS, por eso debemos relizar esto cuando queramos tener ese comportamiento.

[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=602455fde8f136025ed8ff48&lesson=6025c293d7b0e7025d16fc95)

return Scaffold(body: GestureDetector(onTap:() => FocusScope.of(context).unfocus()))