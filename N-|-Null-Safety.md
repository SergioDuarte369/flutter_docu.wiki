# Null Safety
## Anuncio
A partir de Dart 2.12 o superior, todas las aplicaciones que usen esa versión o superior tenemos que usar Null Safety. 

-Null Safety no ayuda a evitar los errores cuando tenermos un valor null, como cuando nos olvidamos inicializar una variable o dejamos su valor null a propósito.

### Primeros pasos con Null Safety
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604e84b7e8f136025ed909df&lesson=604e852cd7b0e7025d1705b1)

--Otros lenguajes que implementan Null Safety son Kotlin o Swift. Este control nos evita que usemos datos nulos en parámetros de funciones o cuando creamos instancias de una clase. Para permitir que una propiedad o parámetro sea nulo, con null safety tenemos que escribirlo implicitamente usando !. Para permitir que pueda ser nulo un valor tenemos que usar ?. 

--Cuando creamos una clase para evitar errores, tenemos que asignar un valor por defecto, usar required o usar el signo de ? después del tipo de dato de nuestras propiedades. 

-Cuando usamos required en el constructor de una clase, no es necesario usar ? en el tipo de dato. Pero esto nos obliga a tener que asignar valor a los parámetros de nuestras clases cuando las creamos, ya que hemos especificado que será required en el contructor. Además tampoco podremos pasar datos de tipo null.

--Ya no necesitamos usar assert para evitar los valores null, pero podemos seguir usándolos para evitar los valores negativos en nuestras clases con assert.


--Constructores con parámetros opcionales y null safety
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604e84b7e8f136025ed909df&lesson=604e8552d7b0e7025d1705b3)
