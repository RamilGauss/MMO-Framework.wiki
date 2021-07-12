Обработчики нужны для обработки событий из модулей (GraphicEngine (mouse, keyboard events), PhysicEngine (collsion events), NetTransportEngine (new packet events), etc.) и из кастомных событий, которые могут испускаться из префабов или просто объектов (entity) сцены.

Handler types:  
 - Global. Глобальный, где бы не находился Entity.
Example: KeyBoardHandlerComponent {}
 - Local. ButtonClickComponent.
 - Descending. Если событие произошло, то поиск обработчика происходит путем поднятие по родителю вверх, пока не встретится обработчик, либо не встретится другой префаб. PhysicCollisionComponent, CustomPrefabComponent (можно декларировать свой).