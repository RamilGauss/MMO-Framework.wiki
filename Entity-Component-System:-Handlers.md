Handler types:  
 - Global. Глобальный, где бы не находился Entity.
Example: KeyBoardHandlerComponent {}
 - Local. ButtonClickComponent.
 - Descending. Если событие произошло, то поиск обработчика происходит путем поднятие по родителю вверх, пока не встретится обработчик либо не встретится другой префаб. PhysicCollisionComponent, CustomPrefabComponent (можно декларировать свой).