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
