```
#玩具国Minecraft建设省
#玩具国生存十三周目
#十三周目
#卷土重来天空城
```

# 十三周目：卷土重来天空城 介绍
## 0 - 原版
 
#### 0 - minecraft_1.12.2.jar

##### 游戏内 command/命令方块
* 死亡掉落：开启 (default)

* 火焰蔓延：开启 (default)

* `/gamerule doDaylightCycle false` 昼夜循环：关闭 - 永夜

* `/time set 96012900` 恒定时间为第4000天的12900

##### 枪械4S店（十三周目）交易项目


#### 001 - forge_14.23.5.2855.jar

##### `scripts/001_mc_new.zs` 炼金术 制作表

```
//==========================================================

    /* 原版 mc 追加合成表 - 炼金术*/


//==========================================================

// 黄金 -> 钻石
recipes.addShaped(<item:minecraft:diamond_block>,
    [[<minecraft:gold_block>, null, <minecraft:gold_block>],
     [null, <minecraft:gold_block>, null],
     [<minecraft:gold_block>, <ic2:mug:3>, <minecraft:gold_block>]]
);

// 钻石 -> 末影水晶
recipes.addShaped(<item:minecraft:end_crystal>,
    [[<minecraft:diamond_block>, null, <minecraft:diamond_block>],
     [null, <minecraft:diamond_block>, null],
     [<minecraft:diamond_block>, <ic2:mug:3>, <minecraft:diamond_block>]]
);

// 末影水晶 -> 下界之星
recipes.addShaped(<item:minecraft:nether_star>,
    [[<minecraft:end_crystal>, null, <minecraft:end_crystal>],
     [null, <minecraft:end_crystal>, null],
     [<minecraft:end_crystal>, <ic2:mug:3>, <minecraft:end_crystal>]]
);

// 下界之星 -> 末地传送门
recipes.addShaped(<item:minecraft:end_portal_frame>,
    [[<minecraft:nether_star>, null, <minecraft:nether_star>],
     [null, <minecraft:nether_star>, null],
     [<minecraft:nether_star>, <ic2:energy_crystal>.withTag({charge: 1000000.0}), <minecraft:nether_star>]]
);

// 末地传送门 -> 下界之星
recipes.addShaped(<item:minecraft:nether_star> * 4,
    [[<minecraft:end_portal_frame>]]
);

// 基岩 -> 末地传送门
recipes.addShaped(<item:minecraft:end_portal_frame> * 4,
    [[<minecraft:bedrock>]]
);
//==========================================================
```

* 合成线路：5^4 金块 = 5^3 钻石块 = 5^2末影水晶 = 5 下届之星 = 末地传送门

* 分解线路：基岩 = 4 末地传送门 = 4^2 下届之星


## 1 - 核心mod

#### 101 - industrialcraft2(工业2)_2.8.188-ex112.jar
##### `scripts/101_ic2.zs`
```
//==========================================================

    /* ic2 重置合成表*/


//==========================================================

// 反应堆访问接口
recipes.removeShaped(<item:ic2:te:23>);
recipes.addShaped(<item:ic2:te:23>,
    [[<ic2:resource:14>, <ic2:resource:14>, <ic2:resource:14>],
     [<ic2:resource:14>, <minecraft:bedrock>, <ic2:resource:14>],
     [<ic2:resource:14>, <ic2:resource:14>, <ic2:resource:14>]]
);

// 风力动能发生器
recipes.removeShaped(<item:ic2:te:21>);
recipes.addShaped(<item:ic2:te:21>,
    [[<ic2:crafting:29>, <minecraft:end_portal_frame>, <ic2:crafting:29>],
     [<ic2:crafting:29>, <ic2:resource:12>, <ic2:crafting:29>],
     [<ic2:crafting:29>, <ic2:resource:12>, <ic2:crafting:29>]]
);

// 高炉
recipes.removeShaped(<item:ic2:te:50>);
recipes.addShaped(<item:ic2:te:50>,
    [[<ic2:casing:3>, <minecraft:end_portal_frame>, <ic2:casing:3>],
     [<ic2:casing:3>, <ic2:resource:12>, <ic2:casing:3>],
     [<ic2:casing:3>, <ic2:crafting:7>, <ic2:casing:3>]]
);

// 采矿机
recipes.removeShaped(<item:ic2:te:60>);
recipes.addShaped(<item:ic2:te:60>,
    [[<minecraft:bedrock>, <minecraft:chest>, <minecraft:bedrock>],
     [<ic2:crafting:1>, <ic2:resource:12>, <ic2:crafting:1>],
     [null, <ic2:mining_pipe>, null]]
);

// 复制机
recipes.removeShaped(<item:ic2:te:63>);
recipes.addShaped(<item:ic2:te:63>,
    [[<minecraft:bedrock>, <ic2:te:79>, <minecraft:bedrock>],
     [<ic2:te:39>, <ic2:te:39>, <ic2:te:39>], 
     [<minecraft:bedrock>, <ic2:te:79>, <minecraft:bedrock>]]
);

// 创造模式发电机
recipes.removeShaped(<item:ic2:te:86>);
recipes.addShaped(<item:ic2:te:86>,
    [[<minecraft:bedrock>, <minecraft:bedrock>, <minecraft:bedrock>],
     [<minecraft:bedrock>, <minecraft:barrier>, <minecraft:bedrock>],
     [<minecraft:bedrock>, <minecraft:bedrock>, <minecraft:bedrock>]]
);

// 采矿镭射枪
recipes.removeShaped(<item:ic2:mining_laser>);
recipes.addShaped(<item:ic2:mining_laser>,
    [[<ic2:crafting:3>, <ic2:energy_crystal>, <ic2:crafting:3>],
     [<ic2:crafting:2>, <minecraft:end_portal_frame>, <ic2:crafting:2>],
     [<ic2:crafting:3>, <cgm:assault_rifle>, <ic2:crafting:3>]]
);
//==========================================================
```

* 修改了 反应堆访问接口, 风力动能发生器, 高炉, 采矿机, 复制机, 创造模式发电机, 采矿镭射枪 的合成表

##### `config/ic2.ini`
* [145] `uuEnergyFactor = 3.0` (UU机能量消耗：1.0 -> 3.0，为默认的3倍，单位EU/10e-5 B)

* [161] `euPerChunk = 10.0` (区块加载器能量消耗：1 -> 10，为默认的10倍，单位EU/(chunk * tick))

* [196] `steam = 1.2` (蒸汽动能发生提供能量：1 -> 1.2，为默认的1.2倍)

* [268] `volume = 0.25`(默认ic2设备音量：1 -> 0.25，为默认的0.25倍，调小了默认音量)

#### 102 - The_Lost_Cities(失落城市)_2.0.22.jar
* 使用 waterbubbles 生成世界地形

#### ~~103 - Lost_Souls(失落灵魂)_.jar~~
##### `config/lostsouls.cfg`

* [57] `S:messageBuildingCleared=我们安全了，暂时的！`

* [60] `S:messageBuildingHalfway=四个已经死了俩了`

* [63] `S:messageBuildingHaunted=他们来了～～～～～～～～～`

* [66] `S:messageUnsafeBuilding=不许偷鸡！`

* [78] `S:minSpawnDistance=4.0`(8.0 -> 4.0)

* [93][100][107][108][109][114][121][128] `（删除）`

#### 104 - Scape_and_Run:Parasites(寄生虫)_1.9.6.jar
#### 105 - Resident_Evil_8(生化危机)_2.1.jar
##### `scripts/105_Resident_Evil_8.zs` 删除了枪械的合成表
```
//==========================================================

    /* 生化危机 重置合成表*/


//==========================================================

// 移除所有枪械的合成
recipes.removeShaped(<item:rejoymod:gm79>);
recipes.removeShaped(<item:rejoymod:m1897>);
recipes.removeShaped(<item:rejoymod:w870>);
recipes.removeShaped(<item:rejoymod:syg12>);
recipes.removeShaped(<item:rejoymod:m1851>);
recipes.removeShaped(<item:rejoymod:stake>);
recipes.removeShaped(<item:rejoymod:beretta92fs>);

//==========================================================
```

## 2 - 主要mod
### 20 - 玩家增强
#### 201 - Portal_Gun(传送枪)_7.1.0.jar
##### `scripts/201_Portal_Gun.zs` 修改了传送枪的合成表

```
//==========================================================

    /* 传送枪 重置合成表*/


//==========================================================

// 传送枪
recipes.removeShaped(<item:portalgun:item_portalgun>);
recipes.addShaped(<item:portalgun:item_portalgun>,
    [[<minecraft:bedrock>, <ic2:te:2>, <minecraft:bedrock>],
     [<portalgun:item_miniature_black_hole>, <ic2:mining_laser:26>, <portalgun:item_miniature_black_hole>],
     [<minecraft:bedrock>, <ic2:te:2>, <minecraft:bedrock>]]
);

//==========================================================
```

#### 202 - MrCrayfish'sGun(枪械模组)_0.15.3.jar
* 取消了所有枪械、子弹的合成

* 基础枪械和所有子弹需要通过战利品袋开出，详细概率参见下一节 `#### 203 - LootBags(史诗垃圾袋)_2.5.8.5.jar`


##### `scripts/202_MrCrayfish_sGun.zs` 增加了高阶枪械的合成表
```
//==========================================================

    /* 枪械模组 重置合成表*/


//==========================================================

// 删除 枪械工作台 的合成
recipes.removeShaped(<item:cgm:workbench>);

// 添加 来福枪 的合成
recipes.addShaped(<item:cgm:rifle>,
    [[<minecraft:poisonous_potato>, <minecraft:poisonous_potato>, <minecraft:poisonous_potato>], 
     [<minecraft:beetroot>, <cgm:handgun>, <minecraft:beetroot>],
     [<minecraft:melon>, <minecraft:bedrock>, <minecraft:melon>]]
);

// 添加 榴弹发射器 的合成
recipes.addShaped(<cgm:grenade_launcher>,
    [[<deadlyworld:infested_minecraft_dirt:2>, <deadlyworld:infested_minecraft_dirt:2>, <deadlyworld:infested_minecraft_dirt:2>],
     [<minecraft:fish:3>, <cgm:shotgun>, <minecraft:fish:3>],
     [<minecraft:bedrock>, <minecraft:fish:3>, <minecraft:bedrock>]]
);

// 添加 火箭筒 的合成
recipes.addShaped(<cgm:bazooka>,
    [[<minecraft:glowstone>, <minecraft:glowstone>, <minecraft:glowstone>],
     [<minecraft:nether_wart>, <cgm:assault_rifle>, <minecraft:nether_wart>],
     [<minecraft:bedrock>, <minecraft:nether_wart>, <minecraft:bedrock>]]
);

// 添加 机关枪 的合成
recipes.addShaped(<cgm:chain_gun>,
    [[<minecraft:dye:3>, <minecraft:dye:3>, <minecraft:dye:3>],
     [<minecraft:sponge>, <cgm:machine_pistol>, <minecraft:sponge>],
     [<minecraft:bedrock>, <minecraft:sponge>, <minecraft:bedrock>]]
);

//==========================================================
```

##### `config/cgm.cfg`

* [66] `D:"Head Shot Damage Multiplier"=2` 将爆头的伤害改为了2倍

##### `config/cgm/guns`

* `assault_rifle.json`
```
{
  "General": {
    "Max Ammo": 30,
    "Reload Speed": 30,
    "Projectile Count": 1,
    "Always Spread": false,
    "Spread": 0.0
  },
  "Projectile": {
    "Damage": 20.0,
    "Damage Falloff": false,
    "Gravity": false,
    "Ticks Before Removed": 10,
    "Reduce Damage If Not Zoomed": false,
    "Size": 0.2,
    "Speed": 10.0
  }
}
```
* `bazooka.json`
```
{
  "General": {
    "Max Ammo": 1,
    "Reload Speed": 1,
    "Projectile Count": 1,
    "Always Spread": false,
    "Spread": 0.0
  },
  "Projectile": {
    "Damage": 200.0,
    "Damage Falloff": false,
    "Gravity": false,
    "Ticks Before Removed": 100,
    "Reduce Damage If Not Zoomed": false,
    "Size": 0.2,
    "Speed": 2.0
  }
}
```
* `chain_gun.json`
```
{
  "General": {
    "Max Ammo": 150,
    "Reload Speed": 150,
    "Projectile Count": 1,
    "Always Spread": true,
    "Spread": 3.0
  },
  "Projectile": {
    "Damage": 4.0,
    "Damage Falloff": false,
    "Gravity": false,
    "Ticks Before Removed": 10,
    "Reduce Damage If Not Zoomed": false,
    "Size": 0.2,
    "Speed": 10.0
  }
}
```
* `grenade_launcher.json`
```
{
  "General": {
    "Max Ammo": 1,
    "Reload Speed": 1,
    "Projectile Count": 1,
    "Always Spread": false,
    "Spread": 0.0
  },
  "Projectile": {
    "Damage": 70.0,
    "Damage Falloff": false,
    "Gravity": true,
    "Ticks Before Removed": 50,
    "Reduce Damage If Not Zoomed": false,
    "Size": 0.2,
    "Speed": 1.0
  }
}
```
* `handgun.json`
```
{
  "General": {
    "Max Ammo": 6,
    "Reload Speed": 6,
    "Projectile Count": 1,
    "Always Spread": false,
    "Spread": 0.0
  },
  "Projectile": {
    "Damage": 12.0,
    "Damage Falloff": true,
    "Gravity": false,
    "Ticks Before Removed": 10,
    "Reduce Damage If Not Zoomed": false,
    "Size": 0.2,
    "Speed": 10.0
  }
}
```
* `machine_pistol.json`
```
{
  "General": {
    "Max Ammo": 50,
    "Reload Speed": 50,
    "Projectile Count": 1,
    "Always Spread": false,
    "Spread": 4.0
  },
  "Projectile": {
    "Damage": 4.0,
    "Damage Falloff": false,
    "Gravity": false,
    "Ticks Before Removed": 10,
    "Reduce Damage If Not Zoomed": false,
    "Size": 0.2,
    "Speed": 10.0
  }
}
```
* `rifle.json`
```
{
  "General": {
    "Max Ammo": 10,
    "Reload Speed": 10,
    "Projectile Count": 1,
    "Always Spread": false,
    "Spread": 0.0
  },
  "Projectile": {
    "Damage": 30.0,
    "Damage Falloff": false,
    "Gravity": true,
    "Ticks Before Removed": 10,
    "Reduce Damage If Not Zoomed": true,
    "Size": 0.0625,
    "Speed": 15.0
  }
}
```
* `shotgun.json`
```
{
  "General": {
    "Max Ammo": 10,
    "Reload Speed": 1,
    "Projectile Count": 5,
    "Always Spread": true,
    "Spread": 8.0
  },
  "Projectile": {
    "Damage": 18.0,
    "Damage Falloff": true,
    "Gravity": false,
    "Ticks Before Removed": 3,
    "Reduce Damage If Not Zoomed": false,
    "Size": 1.0,
    "Speed": 10.0
  }
}
```
修改枪械伤害如下：

|枪械名称|子弹数|装弹数|伤害|
|---|---|---|---|
|步枪|30|30|20|
|火箭筒|1|1|200|
|机关枪|150|150|4|
|榴弹发射器|1|1|70|
|手枪|6|6|12|
|冲锋枪|50|50|4|
|狙击枪|10|10|30|
|霰弹枪|10|1|18|

#### 203 - LootBags(史诗垃圾袋)_2.5.8.5.jar
##### 重写了 `Lootbags_BagConfig.cfg`
```
$CONFIGVERSION:CONFIGVER257
$STARTBAG:lootbag_Common:0
    $ISSECRET:false
    $BAGTEXTCOLOR:$WHITE
    $BAGTEXTUNOPENED:$AQUA:笑死，掉落了一袋垃圾
    $BAGTEXTOPENED:都说了这是一袋垃圾
    $BAGTEXTSHIFT:$DROPCHANCES
    $BAGVALUE:1:1
    $PASSIVESPAWNWEIGHT:0
    $PLAYERSPAWNWEIGHT:0
    $MOBSPAWNWEIGHT:200
    $BOSSSPAWNWEIGHT:1000
    $USEGENERALLOOTSOURCES:false
    $MAXIMUMITEMS:5
    $MINIMUMITEMS:5
    $MAXIMUMGENERALLOOTWEIGHT:-1
    $MINIMUMGENERALLOOTWEIGHT:-1
    $PREVENTITEMREPEATS:none
    $EXCLUDEENTITIES:false
    $STARTWHITELIST
        minecraft:experience_bottle:0:8:16:25
        minecraft:cooked_beef:0:16:32:25
        ic2:mug:3:1:4:25
        minecraft:gold_block:0:1:2:10
        minecraft:torch:0:16:32:10
        minecraft:diamond_block:0:1:2:2
    $ENDWHITELIST
    $STARTBLACKLIST
    $ENDBLACKLIST
$ENDBAG:lootbag_Common
$STARTBAG:lootbag_Uncommon:1
    $ISSECRET:false
    $BAGTEXTCOLOR:$GREEN
    $BAGTEXTUNOPENED:$AQUA:消灭感染，一次一包垃圾
    $BAGTEXTOPENED:也有可能这垃圾袋里装了两发子弹
    $BAGTEXTSHIFT:$DROPCHANCES
    $BAGVALUE:4:4
    $PASSIVESPAWNWEIGHT:0
    $PLAYERSPAWNWEIGHT:0
    $MOBSPAWNWEIGHT:100
    $BOSSSPAWNWEIGHT:500
    $USEGENERALLOOTSOURCES:false
    $MAXIMUMITEMS:5
    $MINIMUMITEMS:5
    $MAXIMUMGENERALLOOTWEIGHT:40
    $MINIMUMGENERALLOOTWEIGHT:-1
    $PREVENTITEMREPEATS:none
    $EXCLUDEENTITIES:false
    $STARTWHITELIST
        minecraft:experience_bottle:0:16:64:50
        cgm:basic_ammo:0:16:64:25
        cgm:advanced_ammo:0:8:32:25
        cgm:shell:0:16:64:25
        minecraft:gold_block:0:2:4:10
        minecraft:diamond_block:0:1:2:10
        minecraft:torch:0:32:64:10
        cgm:missile:0:1:4:2
        cgm:grenade:0:1:4:2
        cgm:stun_grenade:0:1:4:2
    $ENDWHITELIST
    $STARTBLACKLIST
    $ENDBLACKLIST
$ENDBAG:lootbag_Uncommon
$STARTBAG:lootbag_Rare:2
    $ISSECRET:false
    $BAGTEXTCOLOR:$BLUE
    $BAGTEXTUNOPENED:$AQUA:谁说垃圾袋里不能遗弃两把枪的？
    $BAGTEXTOPENED:单抽大法好，入教保平安
    $BAGTEXTSHIFT:$DROPCHANCES
    $BAGVALUE:16:16
    $PASSIVESPAWNWEIGHT:0
    $PLAYERSPAWNWEIGHT:0
    $MOBSPAWNWEIGHT:50
    $BOSSSPAWNWEIGHT:250
    $USEGENERALLOOTSOURCES:false
    $MAXIMUMITEMS:5
    $MINIMUMITEMS:5
    $MAXIMUMGENERALLOOTWEIGHT:30
    $MINIMUMGENERALLOOTWEIGHT:-1
    $PREVENTITEMREPEATS:none
    $EXCLUDEENTITIES:false
    $STARTWHITELIST
        minecraft:experience_bottle:0:64:64:50
        minecraft:gold_block:0:4:16:25
        minecraft:diamond_block:0:2:4:25
        minecraft:torch:0:64:64:25
        cgm:handgun:0:1:1:10:"{AmmoCount: 60}"
        cgm:shotgun:0:1:1:2
        cgm:assault_rifle:0:1:1:2
        cgm:machine_pistol:0:1:1:2
    $ENDWHITELIST
    $STARTBLACKLIST
    $ENDBLACKLIST
$ENDBAG:lootbag_Rare
$STARTBAG:lootbag_Epic:3
    $ISSECRET:false
    $BAGTEXTCOLOR:$LIGHT_PURPLE
    $BAGTEXTUNOPENED:$AQUA:您的好友「史诗垃圾袋」已上线
    $BAGTEXTOPENED:所以「史诗垃圾袋」到底是干垃圾还是湿垃圾
    $BAGTEXTSHIFT:$DROPCHANCES
    $BAGVALUE:64:64
    $PASSIVESPAWNWEIGHT:0
    $PLAYERSPAWNWEIGHT:0
    $BOSSSPAWNWEIGHT:20
    $MOBSPAWNWEIGHT:100
    $USEGENERALLOOTSOURCES:false
    $MAXIMUMITEMS:5
    $MINIMUMITEMS:5
    $MAXIMUMGENERALLOOTWEIGHT:20
    $MINIMUMGENERALLOOTWEIGHT:-1
    $PREVENTITEMREPEATS:none
    $EXCLUDEENTITIES:false
    $STARTWHITELIST
        ic2:crafting:24:16:32:50
        ic2:crafting:24:32:64:25
        minecraft:golden_apple:0:1:4:25
        minecraft:end_portal_frame:0:1:1:10
        cgm:scope:0:1:1:10
        cgm:scope:1:1:1:10
        cgm:scope:2:1:1:10
        cgm:silencer:0:1:1:10
        minecraft:golden_apple:1:1:4:2
        minecraft:nether_star:0:1:1:2
    $ENDWHITELIST
    $STARTBLACKLIST
    $ENDBLACKLIST
$ENDBAG:lootbag_Epic
$STARTBAG:lootbag_Legendary:4
    $ISSECRET:false
    $BAGTEXTCOLOR:$GOLD
    $BAGTEXTUNOPENED:$AQUA:恭喜您，获得了传奇废料包
    $BAGTEXTOPENED:跟我念：传～奇～废～料～包～
    $BAGTEXTSHIFT:$DROPCHANCES
    $BAGVALUE:256:256
    $PASSIVESPAWNWEIGHT:0
    $PLAYERSPAWNWEIGHT:0
    $MOBSPAWNWEIGHT:10
    $BOSSSPAWNWEIGHT:50
    $USEGENERALLOOTSOURCES:false
    $MAXIMUMITEMS:5
    $MINIMUMITEMS:5
    $MAXIMUMGENERALLOOTWEIGHT:10
    $MINIMUMGENERALLOOTWEIGHT:-1
    $PREVENTITEMREPEATS:none
    $EXCLUDEENTITIES:false
    $STARTWHITELIST
        minecraft:end_portal_frame:0:1:2:25
        levelhearts:heart_container:0:1:1:10
        minecraft:nether_star:0:1:1:10
        minecraft:bedrock:0:1:1:2
    $ENDWHITELIST
    $STARTBLACKLIST
    $ENDBLACKLIST
$ENDBAG:lootbag_Legendary
```

说明如下

* 修改了各奖励包的说明

* 奖励包出现概率

|物品名称| 出现概率|
|---|---|
|普通| 20%|
|不寻常| 10%|
|稀有| 5%|
|史诗| 2%|
|传奇| 1%|



* 普通

|物品名称| 数量 | 权重|
|---|---|---|
|经验之瓶| 8 ~ 16 |25|
|烤牛肉| 16 ~ 32 |25|
|咖啡| 1 ~ 4 |25|
|金块| 1 ~ 2 |10|
|火把| 16 ~ 32 |10|
|钻石块| 1 ~ 2 |2|

* 不寻常

|物品名称| 数量 | 权重|
|---|---|---|
|经验之瓶| 16 ~ 64 |50|
|基础子弹| 16 ~ 64 |25|
|高级子弹| 8 ~ 32 |25|
|霰弹子弹| 16 ~ 64 |25|
|金块| 2 ~ 4 |10|
|钻石块| 1 ~ 2 |10|
|火把| 32 ~ 64 |10|
|导弹| 1 ~ 4 |2|
|手榴弹| 1 ~ 4 |2|
|闪光弹| 1 ~ 4 |2|

* 稀有

|物品名称| 数量 | 权重|
|---|---|---|
|经验之瓶| 64 ~ 64 |50|
|金块| 4 ~ 16 |25|
|钻石块| 2 ~ 4 |25|
|火把| 64 ~ 64 |25|
|一次性手枪| 1 ~ 1 |10|
|霰弹枪| 1 ~ 1 |2|
|突击步枪| 1 ~ 1 |2|
|轻型冲锋枪| 1 ~ 1 |2|

* 史诗

|物品名称| 数量 | 权重|
|---|---|---|
|废料包| 16 ~ 32 |50|
|废料包| 32 ~ 64 |25|
|金苹果| 1 ~ 4 |25|
|末地传送门| 1 ~ 1 |10|
|瞄准镜（小）| 1 ~ 1 |10|
|瞄准镜（中）| 1 ~ 1 |10|
|瞄准镜（大）| 1 ~ 1 |10|
|消音器| 1 ~ 1 |10|
|附魔金苹果| 1 ~ 4 |2|
|下界之星| 1 ~ 1 |2|

* 传奇

|物品名称| 数量 | 权重|
|---|---|---|
|末地传送门| 1 ~ 2 |25|
|心之容器| 1 ~ 1 |10|
|下界之星| 1 ~ 1 |10|
|基岩| 1 ~ 1 |2|


##### `lootbags.cfg`

* [31] `B:"Disable Opener Recipe"=true` (false -> true) 禁止打开后的合成带合成

* [34] `B:"Disable Recycler Recipe"=true` (false -> true) 禁止合成袋回收（mod自带，非ic2的回收）

* [37] `B:"Disable Storage Recipe"=true` (false -> true) 禁止使用合成袋的储存

* [40] `B:"Limit bag drop to one bag per death"=true` (false -> true) 限制每次只能掉落个合成袋

* 
### 21 - 玩家削弱
#### 211 - levelhearts(等级血量)_2.4.0.jar
##### `config/levelhearts.cfg`

* [26] `I:"Default Health"=6` (20 -> 6) 默认血上限 6 点

* [40-48]
```
        I:"Level Ramp" <
            5
            10
            15
            20
            25
            30
            35
         >
```
5级/10级/15级/20级/25级/30级/35级会增加 2 点血上限

* [61] `I:"Maximum Health"=60` (-1 -> 60)最大血上限 60 点

* [74] `I:"Punish Health"=2` (-1 -> 2)死亡会减少 2 点血上限

##### `scripts/211_levelhearts.zs` 取消了 心之容器碎片 和 心之容器 的一般合成

```
//==========================================================

    /* 等级血量 重置合成表*/


//==========================================================

// 重置了心的合成
recipes.removeShaped(<item:levelhearts:heart_piece>);
recipes.removeShaped(<item:levelhearts:heart_container>);

recipes.addShaped(<item:levelhearts:heart_container>,
    [[<levelhearts:heart_piece>,<levelhearts:heart_piece>], 
     [<levelhearts:heart_piece>,<levelhearts:heart_piece>]]
);

//==========================================================
```
#### ~~212 - HungerOverhaul(饥饿改革)_1.3.3.jenkins148.jar~~
#### ~~213 - SpiceOfLife(食物限制)_1.3.12.jar~~
### 22 - 世界增强
#### 221 - deadlyworld(致命世界)_1.1.1.jar
#### 222 - HardcoreDarkness(真实黑夜)_2.0.jar
#### 223 - RealisticTorches(真实火把)_2.1.1.jar

### 23 - 怪物增强
#### 231 - InfernalMobs(精英怪)_Aug_20_2021.jar
* [45] `B:EntityWitch=true` (false -> true) 默认女巫为精英怪

* [48] `B:EntityZombieVillager=true` (false -> true) 默认僵尸村民为精英怪

* [70] `D:EntitySkeleton=10.0` (20 -> 10) 小白血量调整为10点

* [73] `D:EntityWitch=50.0` (26 -> 50) 女巫血量调整到50点

* [76] `D:EntityZombieVillager=100.0` (20 -> 100) 僵尸村民血量调整到 100 点

* 关闭了堡垒（受伤减半），隐身，重力，忍者，重生，腐蚀，冲刺，粘性，复仇的属性

```
[89] B:"MM_Bulwark enabled"=false
[91] B:"MM_Cloaking enabled"=false
[97] B:"MM_Gravity enabled"=false
[99] B:"MM_Ninja enabled"=false
[102] B:"MM_Regen enabled"=false
[103] B:"MM_Rust enabled"=false
[105] B:"MM_Sprint enabled"=false
[106] B:"MM_Sticky enabled"=false
[108] B:"MM_Vengeance enabled"=false
```


* [114-116]
```
    S:droppedItemIDsElite=lootbags:itemlootbag:2-1-1
    S:droppedItemIDsInfernal=lootbags:itemlootbag:4-1-1
    S:droppedItemIDsUltra=lootbags:itemlootbag:3-1-1
``` 

修改了掉落物

1. 稀有精英怪：1-3个稀有奖励袋
2. 强化精英怪：1-3个史诗奖励袋
3. 地狱精英怪：1-3个传奇奖励袋

* [117] `I:eliteRarity=10`

* [118] `I:infernoRarity=2`

* [122] `I:ultraRarity=2`

修改了精英怪生成概率，每10只怪物生成一次精英怪，每2只精英管生成1只极强精英怪，每2只极强精英怪生成1只地狱精英怪


#### 232 - ZombieAwareness(僵尸意志)_1.11.16.jar
#### 233 - MonsterSwarm(怪物增强)_2.0.1.jar
##### `config.monsterswarm.cfg`

* [20] `S:"Swarm Overworld Surface"=ALWAYS` 总是允许怪物破坏地表上的方块

## 3 - 常用保留mod
#### 301 - JourneyMap(旅行地图)_5.7.1.jar
#### 302 - Hwyla(物品信息显示)_1.8.26-B41.jar
#### 303 - JEI(合成表)_4.16.1.302.jar
#### 304 - Waystones(传送石碑)_4.1.0.jar
##### `scripts/304_Waystones.zs` 修改传送石、传送石碑合成表
```
//==========================================================

    /* 传送石碑 重置合成表*/


//==========================================================

// 传送石碑
recipes.removeShaped(<item:waystones:waystone>);
recipes.addShaped(<item:waystones:waystone>,
    [[<minecraft:grass>, <waystones:warp_stone>],
     [<minecraft:obsidian>, <ic2:plate:9>]]
);

// 传送石
recipes.removeShaped(<item:waystones:warp_stone>);
recipes.addShaped(<item:waystones:warp_stone>,
    [[<minecraft:redstone>, <minecraft:ender_pearl>],
     [<minecraft:emerald>, <ic2:dust:5>]]
);
//==========================================================
```
##### `config/Waystones.cfg`

* [28] `B:"Create JourneyMap Waypoint"=true` (false -> true)传送石碑会建新的导航点

* [34] `B:"Allow Global Waystones for Everyone"=true` (false -> true)共享石碑导航点

* [37] `I:"Blocks per XP Level"=0` (500 -> 0)传送需要经验修正至0点

* [43] `I:"Dimensional Warp XP Cost"=0` (3 -> 0)warp 传送经验修正至0点

* [52] `B:"Global Waystones Cost XP"=false` (true -> false)跨维度传送需要经验修正至0点

* [66] `I:"Maximum XP Cost"=0` (3 -> 0)最大需要经验修正到0点

* [84] `I:"Teleport Button Cooldown"=1` (300 -> 1)传送冷却修正到1秒

* [101] `I:"Warp Stone Cooldown"=1` (300 -> 1)warp冷却修正到1秒

* [109] `I:"Warp Stone Use Time"=8` (32 -> 8)

* [112] `B:"Waystone Costs XP"=false` (true -> false)传送石碑改为不需要经验


#### 305 - TrashSlot(垃圾桶)_8.4.10.jar
#### ~~306 - Backpacked(背包)_.jar~~
#### ~~307 - BuildingGadgets(建筑小帮手)_.jar~~
#### 308 - gravestone(墓碑mod)_1.10.3.jar
#### 316 - Traveler'sBackpack(旅行背包)_1.0.35.jar
## 4 - 构建辅助mod
#### 401 - Worldedit(世界编辑器)_6.1.10.jar
#### 402 - CraftTweaker2(自定义模组)_4.1.20.682.jar
* 所有合成表的添加删除均放到 mod 修改内容

* 跨 mod 的合成表和基于原版的合成表修改放在 001 - forge 的修改中

#### 403 - EditMobDrops(自定义掉落)_1.4.1.jar
#### 404 - CustomSkinLoader(皮肤插件)_14.14.jar
#### ~~405 - FTBQuests(任务系统)_.jar~~
#### 406 - CustomNPCs(NPC模组)_05Jul20.jar
## 5 - 前置mod
#### 501 - iChunUtil(201前置)_7.2.2.jar
#### 502 - Obfuscate(202前置)_0.4.2.jar
#### 503 - applecore(212/213前置)_3.4.0.jar
#### 504 - coroutil(232前置)_1.2.37.jar
## 9 - 单机mod
#### ~~901 - HideArmor(隐藏装甲)_.jar~~
#### ~~902 - NBTTool(NBT标签显示器)_.jar~~
#### 903 - CocoaInput(输入法修复)_3.1.5.jar.disable