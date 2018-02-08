##
Requirements / 需求設定集：
```java
  Requirements:
    Level: 1
    Quest: []
    Item:
      '1':
        ==: org.bukkit.inventory.ItemStack
        type: RAW_BEEF
    Money: 12345.6
    SkillAPIClass: "需求職業"
    SkillAPILevel: 87
// Level: [整數] 需求等級
// Quest: [清單物件] 需求任務
// - "ExampleQuest"
// - "ExampleQuest2"
// - "需求的任務內部ID"
// Item: [特殊物品物件(只能由系統讀取，無法手動)] 需求物品
// Money: [小數] 需求金錢
// SkillAPIClass / SkillAPILevel: 需求SkillAPI職業 / 等級
```
##