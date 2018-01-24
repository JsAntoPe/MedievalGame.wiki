El patrón Composite se implementa mediante las clases ArmyElement, ArmyComposite (implementada como ArmyService) y Troop. Queríamos que grupos de tropas y tropas individuales pudieran mostrarse de la misma forma y enfrentarse en batalla sin importar si los contendientes eran ambos grupos, individuales o uno de cada. 

Este caso es perfecto para el patrón Composite, que permite tratar a grupos de objetos y objectos individuales de la misma forma.

Código: 

./src/app/quarter/trooptypeobject.ts
./src/app/quarter/ArmyElement.ts
./src/app/quarter/army.service.ts

Referencias:

https://sourcemaking.com/design_patterns/composite