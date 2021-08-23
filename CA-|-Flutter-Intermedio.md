# Flutter Intermedio
## Validaciones y Performance
-Vamos a ver tips para mejorar la calidad del código, evitar renderizaciones innecesarios y evitar errores al escribir código.

### Asserts 
[link](https://meedu.app/me/course/5f01e2d1a0c908191266f5d3?section=604b8446d7b0e7025d1704de&lesson=604fe3bde8f136025ed90a77)

-Cómo realizar validaciones con Asserts para evitar valores nulos u otro tipo de validaciones que queremos evitar.

-Podemos realizar la validación con el cuerpo de nuestro constructor (en clases) o usando :

-Aquí tenemos un ejemplo de cómo realizar asserts en el cuerpo de la función
`class User {`
  `///El tipo de dato del id depende de la base de datos que usamos, cuando usamos NoSQL, normalmente el id suele ser de tipo String`
  `final String id, email, name, lastname;`
  `final DateTime birthday;`

  `User({`
    `required this.id,`
    `required this.email,`
    `required this.name,`
    `required this.lastname,`
    `required this.birthday,`
  `}) {`
    `assert(id != null);`
    `assert(email != null);`
    `assert(name != null);`
    `assert(lastname != null);`
    `assert(birthday != null);`
  `}`
`}`

--Esta es la otra forma de crear las validaciones
`class User {`
  `///El tipo de dato del id depende de la base de datos que usamos, cuando usamos NoSQL, normalmente el id suele ser de tipo String`
  `final String id, email, name, lastname;`
  `final DateTime birthday;`

  `User({`
    `required this.id,`
    `required this.email,`
    `required this.name,`
    `required this.lastname,`
    `required this.birthday,`
  `})  : assert(id != null),`
        `assert(email != null),`
        `assert(name != null),`
        `assert(lastname != null),`
        `assert(birthday != null);`
`}`

-En caso de no cumplir alguna de las validaciones vamos a tener un error que nos dirá que "Failed assertion" en nuestra consola y nos indicará la linea donde se produjo este error

--Podemos mostrar errores personalizados, en lugar de mostrar los errores por defecto, esto nos ayuda a mejorar el manejo y la solución de errores. También podemos pasar varios parámetros para la validación de los errores usando &&

`class User {`
  `///El tipo de dato del id depende de la base de datos que usamos, cuando usamos NoSQL, normalmente el id suele ser de tipo String`
  `final String id, email, name, lastname;`
  `final DateTime birthday;`

  `User({`
    `required this.id,`
    `required this.email,`
    `required this.name,`
    `required this.lastname,`
    `required this.birthday,`
  `})  : assert(id != null,`
            `"Aquí podemos mostrar un mensaje personalizado, en lugar de mostrar el mensaje básico de error"),`
        `assert(email != null && email.contains("@"), "id cant be null"),`
        `assert(name != null),`
        `assert(lastname != null),`
        `assert(birthday != null);`
`}`

--