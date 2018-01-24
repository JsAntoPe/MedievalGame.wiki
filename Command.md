El patrón Command se implementa mediante la clase Battle. Queremos poder modificar el sistema de batalla del juego sin tener que modificar las clases de tropas, además de añadir la posibilidad de poder deshacer una batalla. 

Si implementáramos una batalla como un método de las clases del Composite (ArmyElement, ArmyService y Troop), tendríamos que modificar ArmyService y Troop cada vez que quisiéramos modificar el sistema de combate y además sería muy difícil devolver los objetos a su estado anterior después de una batalla, ya que se podrían eliminar elementos de ambos grupos participantes.

Command soluciona ambos problemas. Guardando objetos "de repuesto" de cada participante en el objeto Battle podemos deshacer batallas sin dificultad y, al ser una clase independiente, podemos modificar el sistema de batalla sin tener que modificar dos clases diferentes.

Código:

./src/app/questhall/battle.ts

Referencias:

http://gameprogrammingpatterns.com/command.html
https://sourcemaking.com/design_patterns/command