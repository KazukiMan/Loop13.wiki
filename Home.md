```
#玩具国Minecraft建设省
#玩具国生存十三周目
#十三周目
#卷土重来天空城
```

# 十三周目：卷土重来天空城 介绍
## 0 - 原版
 
#### 0 - minecraft_1.12.2.jar

* 死亡掉落：开启 (default)

* 火焰蔓延：开启 (default)

* 死亡掉落：开启 (default)

* `/gamerule doDaylightCycle false` 昼夜循环：关闭 - 永夜

* `/time set 96012900` 恒定时间为第4000天的12900

#### 001 - forge_.jar

* 涉及多 mod 的调整

* 枪械4S店 交易列表

* 炼金术 交换列表


## 1 - 核心mod

#### 101 - industrialcraft2(工业2)_2.8.188-ex112.jar

* 修改了如下合成表

##### `scripts/re`
##### `file_name = ic2.ini`
* [145] `uuEnergyFactor = 3.0` (UU机能量消耗：1.0 -> 3.0，为默认的3倍，单位EU/10e-5 B)

* [161] `euPerChunk = 10.0` (区块加载器能量消耗：1 -> 10，为默认的10倍，单位EU/(chunk * tick))

* [196] `steam = 1.2` (蒸汽动能发生提供能量：1 -> 1.2，为默认的1.2倍)

* [268] `volume = 0.25`(默认ic2设备音量：1 -> 0.25，为默认的0.25倍，调小了默认音量)

#### 102 - The_Lost_Cities(失落城市)_2.0.22.jar

* 使用 waterbubbles 生成世界地形

* 修改箱子战利品如下

#### ~~103 - Lost_Souls(失落灵魂)_.jar~~
##### `file_name = lostsouls.cfg`

* [57] `S:messageBuildingCleared=我们安全了，暂时的！`

* [60] `S:messageBuildingHalfway=四个已经死了俩了`

* [63] `S:messageBuildingHaunted=他们来了～～～～～～～～～`

* [66] `S:messageUnsafeBuilding=不许偷鸡！`

* [78] `S:minSpawnDistance=4.0`(8.0 -> 4.0)

* [93][100][107][108][109][114][121][128] `（删除）`

#### 104 - Scape_and_Run:Parasites(寄生虫)_1.9.6.jar

#### 105 - Resident_Evil_8(生化危机)_2.1.jar

* 取消了生化危机中所有枪械和子弹的合成

## 2 - 主要mod
### 20 - 玩家增强
#### 201 - Portal_Gun(传送枪)_7.1.0.jar

* 修改了传送枪的合成表如下

#### 202 - MrCrayfish'sGun(枪械模组)_0.15.3.jar

* 取消了所有枪械、子弹的合成

#### 203 - LootBags(史诗垃圾袋)_2.5.8.5.jar

##### `Lootbags_BagConfig.cfg`

* [5] `$BAGTEXTUNOPENED:$AQUA:笑死，掉落了一袋垃圾`

* [6] `$BAGTEXTOPENED:都说了这是一袋垃圾`

* [27] `$BAGTEXTUNOPENED:$AQUA:消灭感染，一次一包垃圾`
    
* [28] `$BAGTEXTOPENED:也有可能这垃圾袋里装了两发子弹`

* [49] `$BAGTEXTUNOPENED:$AQUA:谁说垃圾袋里不能遗弃两把枪的？`

* [50] `$BAGTEXTOPENED:单抽大法好，入教保平安`

* [71] `$BAGTEXTUNOPENED:$AQUA:您的好友「史诗垃圾袋」已上线`

* [72] `$BAGTEXTOPENED:所以「史诗垃圾袋」到底是干垃圾还是湿垃圾`

* [112-381] `（删除）`

* 掉落物 普通：
罕见：各种子弹、手榴弹
稀有：各种枪械
史诗：钻石、心之容器
传奇：废料、基岩

##### `lootbags.cfg`

* [31] `B:"Disable Opener Recipe"=true` (false -> true) 

* [34] `B:"Disable Recycler Recipe"=true` (false -> true) 

* [37] `B:"Disable Storage Recipe"=true` (false -> true) 

* [40] `B:"Limit bag drop to one bag per death"=true` (false -> true) 

### 21 - 玩家削弱
#### 211 - levelhearts(等级血量)_2.4.0.jar

* level heart 血量如下

* 死亡血量消失

#### ~~212 - HungerOverhaul(饥饿改革)_1.3.3.jenkins148.jar~~
#### ~~213 - SpiceOfLife(食物限制)_1.3.12.jar~~
### 22 - 世界增强
#### 221 - deadlyworld(致命世界)_1.1.1.jar
#### 222 - HardcoreDarkness(真实黑夜)_2.0.jar
#### 223 - RealisticTorches(真实火把)_2.1.1.jar
### 23 - 怪物增强
#### 231 - InfernalMobs(精英怪)_Aug_20_2021.jar
#### 232 - ZombieAwareness(僵尸意志)_1.11.16.jar
#### 233 - MonsterSwarm(怪物增强)_2.0.1.jar


## 3 - 常用保留mod
#### 301 - JourneyMap(旅行地图)_5.7.1.jar
#### 302 - Hwyla(物品信息显示)_1.8.26-B41.jar
#### 303 - JEI(合成表)_4.16.1.302.jar
#### 304 - Waystones(传送石碑)_4.1.0.jar

* 传送石碑的合成表修改如下

* 传送石作为新手装备，点击就送

* `config`

#### 305 - TrashSlot(垃圾桶)_8.4.10.jar
#### ~~306 - Backpacked(背包)_.jar~~
#### ~~307 - BuildingGadgets(建筑小帮手)_.jar~~
#### 308 - gravestone(墓碑mod)_1.10.3.jar
#### 316 - Traveler'sBackpack(旅行背包)_1.0.35.jar

## 4 - 构建辅助mod
#### 401 - Worldedit(世界编辑器)_6.1.10.jar
#### 402 - CraftTweaker2(自定义模组)_4.1.20.682.jar

* 所有合成表的添加删除均放到 mod 修改内容

* 跨 mod 的合成表添加删除放在 001 - forge 的修改中

#### 403 - EditMobDrops(自定义掉落)_1.4.1.jar
#### 404 - CustomSkinLoader(皮肤插件)_14.14.jar
#### ~~405 - FTBQuests(任务系统)_.jar~~
#### 406 - CustomNPCs(NPC模组)_05Jul20.jar

## 5 - 前置mod
#### 501 - iChunUtil(201前置)_7.2.2.jar
#### 502 - Obfuscate(202前置)_0.4.2.jar
#### 503 - applecore(212/213前置)_3.4.0.jar
#### 504 - coroutil(232前置)_1.2.37.jar
#### 501 - NotEnoughItems(NEI)_.jar



## 9 - 单机mod
#### ~~901 - HideArmor(隐藏装甲)_.jar~~
#### ~~902 - NBTTool(NBT标签显示器)_.jar~~
#### 903 - CocoaInput(输入法修复)_3.1.5.jar.disable