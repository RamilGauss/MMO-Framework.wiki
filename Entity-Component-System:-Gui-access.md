Когда на сцену или префаб добавляется компонент типа TWindowComponent или TMainWindowComponent, то по значению TNameComponent генерируется класс с именем TNameComponent::value + "_GeneratedFile". Класс содержит перечисление всех gui, которые есть в этом префабе/детях окна (по нисподающей пока не закончатся дети или не встретится другой префаб). Также генерируется компонент TMyForm_GuiAccessComponent, то появляется возможность менять gui. Имя компонента формируется так: "T" + TNameComponent::value + "_GuiAccessComponent".

``` cpp
struct TMyForm_GeneratedFile
{
    TButton* btn = nullptr;
    // other gui elements
};

struct TMyForm_GuiAccessComponent : public nsEcsFramework
{
    TMyForm_GeneratedFile* value = nullptr;
};
```

Значения наполняются на этапе загрузки сцены или префаба.