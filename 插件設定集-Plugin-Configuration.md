**Requirements / 需求設定集：**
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

**TriggerEvents / 觸發任務設定集**
```java
TriggerEvents:
  TRIGGER_ON_TAKE:
  - SEND_SUBTITLE &f這是測試用的&c[接受時觸發]&f副標題
  TRIGGER_STAGE_FINISH:
  - 1 SEND_TITLE &f這是測試用的&6[第1階段完成觸發]&f標題
// 觸發事件類別：
// TRIGGER_ON_TAKE -接受時觸發
// TRIGGER_ON_FINISH - 完成時觸發
// TRIGGER_ON_QUIT - 放棄時觸發
// TRIGGER_STAGE_START - 階段開始時觸發(必須要在觸發物件前加上指定階段)
// TRIGGER_STAGE_FINISH - 階段完成時觸發

// 觸發事件物件：
// SEND_TITLE - 發送標題
// SEND_SUBTITLE - 發送副標題
// SEND_TITLE_AND_SUBTITLE - 發送標題及副標題(需要以%分隔)
// TELEPORT - 傳送玩家(格式：[世界名稱]:[x]:[y]:[z])
// SEND_MESSAGE - 發送訊息
// COMMAND - 由小黑窗執行指令(玩家參數為<player>，不須打/)
// OPEN_CONVERSATION - 開啟對話(後面需輸入對話內部名稱)
// WAIT - 等待(秒)
```
##