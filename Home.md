# Dart 
## Programación orientada a objetos con Dart

### El método main
 Es la raiz de nuestra aplicación. Indispensable para poder correr la aplicación
 `void main() {
 }`


### Método print
Usado para mostrar en consolo cualquier tipo de datos(int,String,List)
`print();`
`print(18);`
`print("Hello World");`

Para imprimir una variable
`print(name);`

Concatenando Strings en un print
`print("${name} ${number} concatenando");`

Para imprimir el tipo de dato de una variable
`print("${name.runTimeType}");`

Pasando condiciones dentro de un print
`print("${4>2?"hola" : "adios"}");`

!!!Podemos imprimir variables sin llaves(Dentro de un print de tipo String) cuando no llamen a un método

`print("$name texto");` -->Esto funciona

`print("$name $number.runTimeType texto");` ---> Esto No imprime correctamente number.runTimeType---> para que lo imprima correctamente tenemos que hacerlo así
`print("$name ${number.runTimeType} texto");`

### Variables



