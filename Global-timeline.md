``` xml
   Logic module                             Other modules:
  |                                        |  {Graphic,Physic,Network,Sound,ORM}  |
  |    SlotMng       SlotMng      SlotMng  |   SlotMng                  SlotMng   |
--|-------------|-------------|------------|-------------|----------|-------------|---->
  |    Begin        Project         End    |    Begin        Work         End     | time
  |                                        |                                      |
```

``` xml
SlotMng:
  | Slot0   Slot1   ...   SlotN |
--|-------|-------|-----|-------|---->
  |                             |time
``` 

``` xml
Slot:
  | Feature0   Feature1    ...    FeatureN |
--|----------|----------|-------|----------|---->
  |                                        |time
```
