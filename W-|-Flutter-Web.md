# Flutter Web
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=606880ddd7b0e7025d171109&lesson=606880fed7b0e7025d17110a)

### Modos de renderizado
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=606880ddd7b0e7025d171109&lesson=6068811cd7b0e7025d17110c)

--TEnemos varios modos de renderizado (HTML & CanvasKit).

-Por defecto usa CanvasKit.

--Cuando usamos HTML, vamos a visualizar etiquetas HTML, CSS y elementos SVG. Esto nos proporciona un menor tamaño de la app. 

--Cuando usamos CanvasKit, todo el renderizado de nuestra aplicación será un canvas, mejora el performance de la app, aunque aumenta como mínimo 2 MB más de tamaño. 

--Podemos cambiar el modo de renderizado de nuestra aplicación de forma fácil corriendo un simple comando. 

-Este comando es para correr nuestra aplicación con renderizado de html
`flutter run -d chrome --web-renderer html`

**IMPORTANTE**
-Debemos tener en cuenta si estamos usando html o canvasKit para saber si tenemos que usar SVG.picture o Image.network.


### Detectando si estamos usando CanvasKit o Html renderer
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=606880ddd7b0e7025d171109&lesson=60688139d7b0e7025d17110e)

### SVGs con html render
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=606880ddd7b0e7025d171109&lesson=606881e5d7b0e7025d171110)

### Widgets para páginas que requiren autenticación
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=606880ddd7b0e7025d171109&lesson=606881f1d7b0e7025d171112)


## Flutter Web : Aplicaciones y páginas web profesionales.

[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26169418?start=0#overview)


--Instalaciones necesarias 
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26169436#overview)

### Flutter web - Introducción

-Aquí vamos a ver las consideraciones, los puntos fuertes y las debilidades que tenemos en Flutter Web.

--Uno de los puntos que no funciona bien, es que Hot Reload cuando trabajamos en Flutter Web, esto no funciona bien y la aplicación realiza un full refresh.

--Consideraciones importantes de Flutter Web
[link](https://www.udemy.com/course/flutter-web-fh/learn/lecture/26727974#overview)  



