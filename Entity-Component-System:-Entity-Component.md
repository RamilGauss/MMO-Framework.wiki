# 0. Prepare entity
Create entity and get entity identity - eid.  
``` cpp
auto eid = entityManager.CreateEntity();
```

## 1. Adding
``` cpp
Component c;
entityManager.SetComponent(eid, c);
```
## 2. Modifying
2.1. Poor performance, but you can quickly implement the source code.  
Use this approach in all cases: entity has no component or entity already has component.  
``` cpp
Component c;
c.x = 42; // first copying
entityManager.SetComponent(eid, c);// second copying
```
2.2. High performance, but long entry in the source code.   
Use this approach when entity already has component.  
``` cpp
auto pC = entityManager.ViewComponent<Component>(eid);
if (pC != nullptr) {
    pC->x = 42;// Copy at once
    entityManager.UpdateComponent(eid, pC);
}
```
## 3. Removing
``` cpp
entityManager.RemoveComponent<Component>(eid);
```
## 4. Does it has?
``` cpp
auto hasComponent = entityManager.HasComponent<Component>(eid);
```
## 5. Get an entity by unique value of the component
``` cpp
struct TNameComponent : nsECSFramework::IComponent
{
    std::string value;

    bool IsLess(const IComponent* pOther) const override
    {
        return value < pOther->value;
    }
    bool IsEqual(const IComponent* pOther) const override
    {
        return value == pOther->value;
    }
};
// Syntax sugar
auto entityManager.GetByUnique<Component>({"some str"});
```