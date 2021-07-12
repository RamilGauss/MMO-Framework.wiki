Обработчики нужны для обработки событий из модулей (GraphicEngine (mouse, keyboard events), PhysicEngine (collsion events), NetTransportEngine (new packet events), etc.) и из кастомных событий, которые могут испускаться из префабов или просто объектов (entity) сцены.

Handler types:  
 - Global. Глобальный, где бы не находился Entity.
Example: KeyBoardHandlerComponent {}
 - Local. ButtonClickComponent.
 - Descending. Если событие произошло, то поиск обработчика происходит путем поднятие по родителю вверх, пока не встретится обработчик, либо не встретится другой префаб. PhysicCollisionComponent, CustomPrefabComponent (можно декларировать свой).
 - Reference. Со ссылкой на Entity.

Пример работы кастомного обработчика. Допустим есть иерархия:
``` cpp
...  
|  
| Entity - {WindowComponent, CustomButtoPrefabHandlerComponent}  
   |   
   |  (Prefab)  
   |->Entity {ButtonComponent, ButtonClickHandlerComponent, ...}  
      |
      |->...
```
Метод объекта ButtonClickHandlerComponent вызовется в случае клика на кнопку и владеющее этой кнопкой окно получит событие через другой обработчик CustomButtoPrefabHandlerComponent. По сути префаб декларирует внешнему миру какие события от него можно получить. ButtonClickHandlerComponent - внутренняя кухня префаба.


``` cpp
class IHandler {}; // основа для всех обработчиков, std::map<Rtti, std::list<IHandler*>>

class IButtonClickHandler : public IHandler
{
public:
	virtual void Handle() = 0;
};

class Impl : public IButtonClickHandler
{
public:
	void Handle() override {}
};

struct TButtonClickHandlerComponent : public nsEcsFramework::IComponent
{
	IButtonClickHandler* p = nullptr;
	std::string buttonRef;// интерпретируется как комбобокс со списком всех кнопок в этом префабе
};
```