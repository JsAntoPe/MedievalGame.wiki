El patrón TypeObject se implementa mediante las clases Job y Troop. Queríamos implementar varios tipos de tropas con diferentes valores fijos (precio, poder, vida, etc.) pero con un mismo comportamiento. Implementar una clase heredera de Tropa para cada tipo de tropa nos pareció redundante y además nos obligaba a crear una nueva clase para cada tipo de unidad que quisiéramos añadir.

Con el patrón TypeObject, podemos crear nuevos tipos de tropas de forma dinámica con una sola clase. Se implementa, además, el patrón FactoryMethod para crear objetos Troop con Job (más en su página).

Código:

./src/app/quarter/trooptypeobject.ts

Referencias:

http://gameprogrammingpatterns.com/type-object.html
http://www.cs.ox.ac.uk/jeremy.gibbons/dpa/typeobject.pdf
