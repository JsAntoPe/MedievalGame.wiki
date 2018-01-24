FactoryMethod se implementa junto a [TypeObject](https://github.com/JsAntoPe/MedievalGame/wiki/TypeObject)
 en la clase Job. Usando FactoryMethod, cada Job tiene un método con una llamada al constructor de Troop que es la única forma de crear ese tipo de tropa, lo que nos permite realizar operaciones de construcción específicas para cada Job.

Código:

./src/app/quarter/trooptypeobject.ts

Referencias:

https://sourcemaking.com/design_patterns/factory_method
http://gameprogrammingpatterns.com/type-object.html
