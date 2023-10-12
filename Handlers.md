Обработчики нужны для обработки событий из модулей (GraphicEngine (mouse, keyboard events), PhysicEngine (collsion events), NetTransportEngine (new packet events), etc.) и из кастомных событий, которые могут испускаться из префабов или просто объектов (entity) сцены.

Handler types:  
 - Global. Глобальный, где бы не находился Entity.
Example: KeyBoardHandlerComponent {}
 - Descending. Если событие произошло, то поиск обработчика происходит путем поднятия по родителю вверх, пока не встретится обработчик, либо не встретится другой префаб. PhysicCollisionComponent, CustomPrefabComponent (можно декларировать свой).
 - Reference. ButtonClickComponent. Со ссылкой на Entity.

Пример работы кастомного обработчика. Допустим есть иерархия:
``` cpp
...  
|  
| Entity - {WindowComponent, CustomButtonPrefabHandlerComponent}  
   |   
   |  (Prefab)  
   |->Entity {ButtonComponent, ButtonClickHandlerComponent, ...}  
      |
      |->...
```
Метод объекта ButtonClickHandlerComponent вызовется в случае клика на кнопку и владеющее этой кнопкой окно получит событие через другой обработчик CustomButtonPrefabHandlerComponent. По сути префаб декларирует внешнему миру какие события от него можно получить. ButtonClickHandlerComponent - внутренняя кухня префаба.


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

Хотелось бы иметь класс для обработки всех событий для всего объекта (на первых порах для низкого порога входа).
В идеале, я считаю, должно быть одно событие - один класс. Так проще разруливать кирпичиками и проще писать тесты.
Теория:
Можно для такого класса сделать наследование от IHandler (для того чтобы генератор "видел" его). 
Далее в редакторе настраиваем связи, например, для 2 кнопок на форме указывать один и тот же класс, но разные методы.
Тут проблема в том, что надо знать входные аргументы под это событие:
``` cpp
class TDirectoryChooseFormHandler: public IHandler
{
public:
    void OkHandler(TEntityID eid);
    void CancelHandler(TEntityID eid);
};
```
Потом после редактирования нужна кодогенерация связывания вызова лямбды для кнопок и методов класса (по имени класса и имени метода).
С точки зрения разработчика будет понижен порог вхождения после опыта с ООП. Все обработчики будут локализованы в одном классе. Но нужно по 
документации знать аргументы обработчика в соответствии с событием.
