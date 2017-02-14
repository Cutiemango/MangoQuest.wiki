#Future Updates:
- 指令權限的設定
- In-game editor 可以支援新建任務、編輯任務內容(物件) 【完成】
- API撰寫
- Events & Listener

#Version 1.6.3:
- 修復兩個BUG：
- 20170206-PM124147：附魔物品重讀後消失之問題
- 20170208-PM071506：對話指令無法執行問題
- 加入新的「任務版本」系統：
- 玩家的任務進度將會由一個「任務版本」來保存，只要下次登入時該伺服器運行之任務版本與上次紀錄不符，紀錄將會馬上移除。
- 上述為為了避免任務資料不同，無法繼續進行的解決方案，未來可能加入config，可關閉此選項
- 每次編輯器儲存資料時，將會覆蓋上次的「任務版本」，這表示，使用上個「任務版本」的玩家將不能繼續他的任務進度(被強制退出)。
- 修改了一些編輯器的內部編碼，較為易讀
- 加入了在編輯器模式內無法與NPC對話防呆的提示：請退出編輯模式！

#Version 1.6.2:
- 正式支援Shopkeepers(修復了無法開啟商店視窗的BUG)
- 現在只要為NPC型態的Shopkeepers開啟時將會有一個交易選項，點擊即可進行交易
- 物品儲存系統改善(現在可以正確地儲存物品副ID、附魔資料)
- 改善前置支援插件讀取的code(移除了Double-trycatch)
- 修復觸發任務需求必須剛好等於數量的BUG
- 修復非op玩家可以打/mq reload指令
- 對各位感到很抱歉，i18n(語系系統)會盡快推出，但因為工程龐大又因作者課業繁忙只能緩慢更新

#Version 1.6.1_V1:
- 修復萬年BUG-任務重讀或是伺服器重啟時，任務NPC會遺失的問題(兩個人找我回報，我居然一直都沒發現...囧)
- 修復NoSuchMethodError: 1.8無getItemInMainHand方法所造成的錯誤
- 修復AsyncPlayerChatEvent所拋出之訊息，將其同步執行
- 修復NPC不存在造成的BUG
- 物品類現在可以利用GUI保存，不用再一個個右鍵點擊

#Version 1.6_V3:
- 修正編輯器無法移除任務的BUG
- 新增物品與友好度獎勵部分改以文字新增呈現
- 修正yml讀取時，因為過低的版本使用不同的編碼讀取，現在一律改用UTF-8格式讀取(這讓我煩惱了整個禮拜，終於解決了)

#Version 1.6_V2:
- 修正任務編輯器開啟任務需求編輯會出現紅字的BUG
- 修正殺死怪物時因未安裝MTM插件會出現錯誤的BUG

#Version 1.6:
- 任務編輯器已完全開發完畢，不管是新增任務，編輯任務，移除任務，一個介面全部搞定。
- 修正了v1.5.9v3無法使用快捷點擊開啟GUI的問題
- 所有yml檔案之中文路徑移除，改用英文路徑(我已經受夠編碼問題了，怒
- 修復任務儲存時無法儲存MythicMob的BUG
- 經過大量蒐集資料後，最終修正發送書本的code(我為了這個去翻spigot源碼超多遍...

#Version 1.5.9_V3:
- 新增對1.11版本的支援
- 修正使用Unicode編碼，會發生parsing error的BUG
- 改善了發送書本的code(沒錯，又一次，因為API的方法非常有問題...
- 改善了NoClassDefFoundError發生在前置插件未安裝時的提醒
- 修復PaperSpigot無法使用SpigotAPI發送書本視窗，導致插件無法使用的BUG

#Version 1.5.9_V2:
- 新增對1.8.X版本的支援
- 修正了yml檔案使用Unicode編碼，而在1.8版本不使用ANSI編碼讀取便會出錯的BUG
- 改善了發送書本的code
- 修復NoClassDefFoundError發生在MTM未安裝時的BUG

#Version 1.5.9:
- 修正了選擇在選項小於4個時會發生錯誤的BUG
- 改善了許多GUI顯示
- 新增了FINISH#(true/false)的對話內容
(true/false為是否完成任務，false得重新對話)
- 對話設定檔案中多了"是否為友好度對話"(true/false)
- 改善指令幫助

#Version 1.5.8:
- 修正編輯器重大BUG
- 任務提要現在改成以List資料方式儲存
- 改善指令防呆
- Config檔案內的物品參數現在可以使用"物品名稱"與"物品敘述"

#Version 1.5.7:
- 新增了 /mq reload 指令
- 修正/mq指令會出現錯誤訊息的BUG

#Version 1.5.6:
- 清理QuestObject內的toTextComponent()方法

#Version 1.5.5:
- 針對MythicMobs做支援
- 新的QuestInitalizer管理連結插件

#Version 1.5:
- 新增了對話系統
- 新增了好感度開啟對話