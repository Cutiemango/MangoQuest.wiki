今天來教學如何建立一個自定義的任務目標吧！  
(這個部分必須要有點java基礎才能使用唷~)

**1. 將你的插件專案的Build Path加入MangoQuest插件！**  
  
**2. 在你的插件專案中新增一個class並繼承me.Cutiemango.questobjects.CustomQuestObject：**  
  
繼承後將需要被實作的load方法先創建Override。  

```java
package me.Cutiemango.MangoQuestObjectEX;

import me.Cutiemango.MangoQuest.QuestIO;
import me.Cutiemango.MangoQuest.questobjects.CustomQuestObject;

public class MyCustomQuestObject extends CustomQuestObject
{

	@Override
	public boolean load(QuestIO io, String path)
	{
		return true;
	}
	
}

```
  
**3.開始建立你想要的目標！**  
  
這裡以"受到傷害次數"為例，宣告一個int變數儲存玩家需要受到多少次傷害才算完成任務目標。  
順便將Getter與Setter宣告起來。  
  
```java
	private int damageTimes;
	
	public int getTimes()
	{
		return damageTimes;
	}
	
	public void setTimes(int i)
	{
		damageTimes = i;
	}
```

**4.註冊你的監聽器並監測你的任務目標！**  
  
本次示範中，需要的目標為「受到傷害次數」，應監聽的事件便為EntityDamageEvent。  
code如下，如有不懂再找作者吧！  
相信大家模仿起來應該是沒有問題的。  
  
```java
package me.Cutiemango.MangoQuestObjectEX;

import org.bukkit.entity.Entity;
import org.bukkit.entity.Player;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.entity.EntityDamageEvent;
import me.Cutiemango.MangoQuest.QuestUtil;
import me.Cutiemango.MangoQuest.data.QuestObjectProgress;
import me.Cutiemango.MangoQuest.data.QuestPlayerData;
import me.Cutiemango.MangoQuest.data.QuestProgress;

public class QuestListener implements Listener
{
	@EventHandler
	public void onEntityDamage(EntityDamageEvent e)
	{
		Entity victim = e.getEntity();
		if (!(victim instanceof Player))
			return;
		Player p = (Player)victim;
		QuestPlayerData pd = QuestUtil.getData(p);
		for (QuestProgress qp : pd.getProgresses())
		{
			for (QuestObjectProgress qop : qp.getCurrentObjects())
			{
				if (qop.getObject() instanceof MyCustomQuestObject)
				{
					qop.setProgress(qop.getProgress() + 1);
					if (qop.getProgress() >= ((MyCustomQuestObject)qop.getObject()).getTimes())
						qop.finish();
					pd.checkFinished(qp, qop);
				}
			}
		}
	}
}
```

**5.完成後必須在主class(onEnable方法內)註冊你的任務目標！**  
註冊方法為：
  
```java
CustomObjectManager.registerObject(Class<? extends CustomQuestObject> object);
```
  
註冊時須將整個Class<?>進行註冊，在你剛剛創鍵完成的任務目標後面加個.class當作參數即大功告成。  
  
```java
package me.Cutiemango.MangoQuestObjectEX;

import java.util.logging.Level;

import org.bukkit.plugin.java.JavaPlugin;
import me.Cutiemango.MangoQuest.manager.CustomObjectManager;

public class Main extends JavaPlugin
{
	@Override
	public void onEnable()
	{
		CustomObjectManager.registerObject(MyCustomQuestObject.class);
		getLogger().log(Level.INFO, "已經開啟！");
	}
	
	@Override
	public void onDisable()
	{

		getLogger().log(Level.INFO, "已經關閉！");
	}
}
```