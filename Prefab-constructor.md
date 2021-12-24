Конструирование префаба в памяти.

Процесс инстанцирования префаба с помощью PrefabManager по сути неизвестно когда закончится. Конечно, можно использовать Handler или лямбду. Но настроить
результат хотелось бы сразу в этот же момент времени. 

Пример использования:

``` cpp
void Handler(nsECSFramework::TEntityId eid, const TSomeComponent* pC)
{
    auto pPrefabConstructor = ...;
    auto prefabRootEid = pPrefabConstructor->Instantiate(prefabGuid);
    auto childEid = pPrefabConstructor->GetChilds().at(0);
   
    TNewComponent newComponent;
    newComponent.value = "xxxx";
    pPrefabConstructor->SetComponent(childEid, newComponent);

    auto sceneInstanceGuid = GetEntMng()->ViewComponent<TSceneInstanceGuidComponent>(eid);
    pPreabManager->InstantiateObjectInMemory(prefabRootEid, sceneInstanceGuid->value);
}
```