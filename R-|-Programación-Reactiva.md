# Programación Reactiva
Aquí vamos a mostrar cómo trabajar con programación reactiva en Dart.

## Programación Reactiva | Reactive programming
La programación reacitva es programación asynchronous with observable data streams. Esto quiere decir que es programación asíncrona con streams observables.

--Los Streams son similares a los Futures, la diferencia es que los futures, nos devuleven un único resultado, o nos devuelven ningún resultado. En cambio cuando trabajamos con Streams, estos nos pueden devolver ningún resultado  o múltiples resultados. Puedo devolver estos resultados en diferentes momentos del tiempo.


--Para crear una función Stream en Dart, tenemos que crear una función de forma regular pero con el tipo de retornar Stream. Además de esto tenemos que añadir a la función async, pero aquí con un *, para que sea un async generator. Esto nos va a permitir emitir valor en la función. Para mostrar estos valores vamos a usar yield. 

Para suscribirnos a esta función tenemos que usar el nombre de la función.listen().


**--> Getting data from a Stream**
[link](https://www.youtube.com/watch?v=zH6arYHP25I&list=PL_Wj0DgxTlJc8E3ulwdekyVI4Wc819azh&index=3)

**--> Streams Operator**
[link](https://www.youtube.com/watch?v=T0rsPZc3JCY&list=PL_Wj0DgxTlJc8E3ulwdekyVI4Wc819azh&index=4)

Aquí vamos a ver cómo trabajar con distintos operadores en nuestro Streams, para poder realizar diferentes operaciones en estos.

**--> Handling errores in Streams**
[link](https://www.youtube.com/watch?v=uPIYGqhJf2Y&list=PL_Wj0DgxTlJc8E3ulwdekyVI4Wc819azh&index=5)


--> StreamController Basics
[link](https://www.youtube.com/watch?v=JbWBSUSK9Zw&list=PL_Wj0DgxTlJc8E3ulwdekyVI4Wc819azh&index=6)


--> Streams, StreamControllers y StreamBuilders
[link](https://www.youtube.com/watch?v=73umqao9460&list=PL_Wj0DgxTlJc8E3ulwdekyVI4Wc819azh&index=7)

--> Building an App with Streams
[link](https://www.youtube.com/watch?v=oGkHZy635Ng&list=PL_Wj0DgxTlJc8E3ulwdekyVI4Wc819azh&index=8)


### RxDart
[link](https://www.youtube.com/watch?v=wAek1jKyW98)

Aquí vamos a mostrar la diferencia entre PublishSubject y BehaviourSubject


