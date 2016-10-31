大家好，我是插件作者。
本次要來為大家介紹如何設定MangoQuest的任務，設定上可能有些複雜，
所以有不懂的地方歡迎到巴哈私信h7a4n1k，以獲得更多幫助。


    任務列表:
      Quest001:
**Test**
        任務名稱: 測試任務
        任務提要: 只是測試用的而已。
        任務NPC: -1
        任務需求:
            Level: 5
            Item:
                  '1':
                    類別: DIAMOND_SWORD
                    數量: 1
        不符合任務需求訊息: '&c你並沒有達到符合的任務條件。'
        可重複執行: true
        重複執行時間: 10000
        任務觸發事件:
        - TRIGGER_ON_TAKE SEND_TITLE &b成功接受任務了。
        - TRIGGER_STAGE_START 2 SEND_SUBTITLE &6第二階段開始。
        - TRIGGER_STAGE_FINISH 1 SEND_MESSAGE &b恭喜你完成一個階段了。
        - TRIGGER_STAGE_FINISH 1 COMMAND say <player>
        - TRIGGER_ON_QUIT SEND_MESSAGE &c你憑甚麼給我放棄任務！
        任務內容:
            '1':
                  '1':
                    任務種類: KILL_MOB
                    自訂怪物ID: Test001
                    數量: 5
            '2':
                  '1':
                    任務種類: TALK_TO_NPC
                    目標NPC: 1
        任務獎勵:
            物品:
                  '1':
                    類別: DIAMOND
                    數量: 1
            金錢: 50
            經驗值: 100
            友好度:
                  '0': 20