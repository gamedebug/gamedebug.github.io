---
title: "建造自己的魔兽世界（熊猫人之谜）（五）：卡利姆多"
date: 2026-11-13
slug: "Build-a-MoP-Server-5-Kalimdor"
category: "ACG"
tags:
  - "私服"
  - "魔兽世界"
  - "Docker"
description: "熊猫人服务器卡利姆多的任务修复：黑海岸、灰谷、贫瘠之地（含剃刀沼泽）、石爪山、千针石林。"
---

这是《建造自己的魔兽世界（熊猫人之谜）》系列的第五篇。

这个系列一共五篇，按大地图分篇，篇内按地图区域分章：

1. [选型与部署](/Build-a-MoP-Server/)：服务器选型、部署、配置和客户端设置，以及修复进度和待办
2. [全局修复](/Build-a-MoP-Server-2-Global-Fixes/)：全库任务审计、批量修复，以及影响全服的问题
3. [新手村](/Build-a-MoP-Server-3-Starter-Zones/)：熊猫人、矮人、狼人、德莱尼、侏儒、死亡骑士的新手村任务修复
4. [东部王国](/Build-a-MoP-Server-4-Eastern-Kingdoms/)：东部王国各地图的任务修复
5. **卡利姆多**（本篇）：卡利姆多各地图的任务修复

## 第一章　黑海岸

### 1.1 黑海岸：找不到的幸存者

The Last Wave of Survivors（13518）要找海岸边的 4 个幸存者，实测沿海岸跑了一个来回一个都没看到。原因是 11 月 13 日补刷新点时位置是我估的，放在了奥伯丁废墟里，离任务地图标记差了大约 1000 码。改成把每个幸存者放到对应目标的 `quest_poi` 标记点上（`sql-custom/2026_11_15_38_last_wave_of_survivors_positions.sql`），重启后 4 个都能找到并计数。以后补刷新点一律先看任务标记，不再估位置。

### 1.2 Call Down the Thunder：Boss 不下来

13558 要用码头尽头仪式平台上的 Aetherion Ritual Orb（194145）把元素领主 Aetherion（33041）召下来打。实测没看到 Boss。Aetherion 其实一直在：站在码头外约 70 码、高约 55 码的一处结构上，带着"对玩家免疫"。宝珠被使用时会触发事件 20898，但这个事件在这边和 TDB 4.4.2 里都没有任何脚本，用了宝珠什么也不发生。

补了一个简化版事件（`sql-custom/2026_11_15_42_call_down_the_thunder_aetherion.sql`）：宝珠的 SmartAI 在事件 20898 时通知 Aetherion；Aetherion 解除免疫，飞到宝珠旁边的平台上（落点用 vmap 查过，平台地面约 21 码高），攻击最近的玩家；脱战时恢复免疫飞回原位。战斗技能 Blast of Air（击退）按 TDB 4.4.2 的间隔保留。

第一次实测仍然没反应。gdb 跟踪显示宝珠的 `SmartGameObjectAI::EventInform` 触发了，但 Aetherion 的 `SetData` 没被调用：`SMART_TARGET_CREATURE_GUID` 按 GUID 找生物时，搜索半径取的是发起者的格子激活范围，普通游戏物件这个值是 0，所以从宝珠出发永远找不到。改成 `SMART_TARGET_CLOSEST_CREATURE`（entry 33041，100 码内）。另外，宝珠带"仅任务需要时可交互"标志，"使用宝珠"一旦计数客户端就不让再点，所以重启时趁角色离线把这一项进度清零。

第二次实测：宝珠事件、`SetData`、`SetFly` 都走到了，Aetherion 解除免疫可以打，打完掉落 Aetherion's Essence，任务能完成。但他没有飞到平台上，还停在原来的高处，玩家 20 级可以飞上去打。用户决定能跑通就不再动这一处。

### 1.3 Elune's Fire：Horoo 是绿名

13582 要从 Horoo the Flamekeeper（34385）身上拿 Elune's Torch。火炬是他的任务掉落（[《全局修复》2.4](/Build-a-MoP-Server-2-Global-Fixes/#24-任务物品打不出来378-条缺失的任务掉落) 批量补回的那批里就有），也就是要把他打死。实测 Horoo 是绿名，打不了。

Horoo 的阵营模板是 1924（阵营 1065 "Monster, Zone Force Reaction 1"），对玩家本来是敌对的。但同一位 NPC 给的 The Wildkin's Oath（13583）奖励一个永久光环 Force Reaction 1（61899），把阵营 1065 对玩家强制改成友好，好让枭兽变成盟友。先交了 13583 的玩家，Horoo 就跟着变成友好，任务卡死。TDB 4.4.2 也是这样配置的。

修复（`sql-custom/2026_11_16_01_horoo_hostile_faction.sql`）：Horoo 单独改用普通敌对怪物阵营 14，等级、技能、掉落不变；黑海岸其他用 1924 的只有 Wildkin Spirit，本来就该在立誓后变友好，不动。经同意重启后生效。

### 1.4 Soothing the Elements：图腾放不出来

13580 要在 Jagged Reef 顶上放 Energized Soothing Totem。放图腾的技能 65361 需要施法焦点 1610。TDB 4.4.2 有这个焦点的模板（195059），但没有刷新点，所以 11 月 13 日我补了一个自定义焦点 910101。当时的位置是估的，离任务地图标记（5558, 492）大约 32 码；范围填的是 20，而核心代码会除以 2，实际只有 10 码。站在标记点放不出来。

修复（`sql-custom/2026_11_16_02_jagged_reef_focus_position.sql`）：焦点移到标记点和坡顶之间（5552, 478, 24），范围改成实际 30 码，模型改用其他焦点物件的 1407。经同意重启后生效，等游戏里验证。这是第二个因为估位置出错的任务（另一个是 [1.1](#11-黑海岸找不到的幸存者)）。

实测图腾放出来了，两波元素之后仪式完成，任务计数。

### 1.5 Leave No Tracks：接任务窗口里只有"完成任务"

13892 的 NPC 打开后是任务窗口，但按钮是"完成任务"，点了没反应。gdb 跟踪显示，一点 NPC，服务器就直接发了交任务的 `SendQuestGiverRequestItems`，玩家点按钮后发来的是 `CMSG_QUESTGIVER_CHOOSE_REWARD`，而这个任务根本没接。

原因在 `Player::SendPreparedQuest`：NPC 身上只有一个可接任务时服务器会直接打开它，条件里有 `|| quest->HasFlag(QUEST_FLAGS_AUTOCOMPLETE)`，任务带 0x10000 标志就打开交任务窗口而不是接任务窗口。这个写法来自 TrinityCore 早年的代码，当时 `IsAutoComplete()` 也看这个标志；SkyFire 后来把 `IsAutoComplete()` 改成只看 Method 0（接了就算完成），注释也写明 0x10000 只管完成后的远程交任务提示，但这几处没跟着改。库里带这个标志的普通任务有 380 个。同样的写法还在 `HandleQuestgiverQueryQuestOpcode`（从任务列表里点任务）和组队共享任务里。

修复（`patches/2026_11_16_02_quest_autocomplete_flag_details.patch`）：三处都只在 `IsAutoComplete()` 时直接发交任务窗口，其余发接任务窗口。任务数据没动，完成后的远程交任务提示不受影响。编译后经同意重启上线，等游戏里验证。

实测可以正常接任务了。

### 1.6 Consumed：湖底的东西点不了

13881 要调查熊喝水的湖。湖底能看到 Devouring Artifact（195057），但它是类型 5 的纯装饰物件，本来就不能点。这一项目标在这边是 DUMMY 类型（`quest_objective` type 10，对象 0）；TDB 4.4.2 的 `quest_objectives` 里它是"进入区域触发器 5449"，5449 就在湖底那件物品旁边，半径 12 码。这边进入区域触发器后靠 `areatrigger_involvedrelation` 找关联任务、给 DUMMY 目标记完成，可这张表里没有 13881。

顺着查了全库：TDB 4.4.2 里靠区域触发器完成、这边也有 DUMMY 目标的现存任务 87 个，缺关联的 52 个。补了 49 条（`sql-custom/2026_11_16_03_restore_areatrigger_quest_links.sql`）；另外 3 条的触发器已经关联了别的任务（171、4200、4201），这张表一个触发器只能对应一个任务，保留原样。14482 和 28732 在参考库里各有两个触发器，这边只有一个 DUMMY 目标，两个都关联上，进任意一个算完成，和客户端显示的目标一致。用 `reload areatrigger_involvedrelation` 热加载，没有重启。

### 1.7 The Seeds of Life：三颗种子只有一颗能拿

13882 要收集大地、海洋、天空三颗种子。查下来只有海洋种子有来源（19 个 Glittering Shell 宝箱，位置和任务标记一致）。另外两颗：

- **大地种子（46354）：** 任务标记就是站在交任务处旁边的 Onu（33072）。他有一个对话选项"Ancient Onu, where may I find a Seed of the Earth?"，回答是从头上摘一颗橡果给你，但这个选项的 `OptionNpcflag` 是 0，被服务器隐藏了，也没有给物品的脚本。
- **天空种子（46355）：** 任务标记覆盖的是 Darkshore Wisp（34306，对玩家友好）活动的区域；创建种子的法术 65125 叫 "Capturing"，但没有任何东西会施放它。

两颗种子在 TDB 4.4.2 里同样没有实现。修复（`sql-custom/2026_11_16_04_seeds_of_life_earth_sky.sql`）：Onu 的选项改为可见，选了给大地种子；小精灵加点击，点了由玩家自己施放 65125 得到天空种子，小精灵随后消失、2 分钟重刷，刷出时放参考库里的闪光效果。都只在接了任务、包里还没有这颗种子时生效。经同意重启后生效，等游戏里验证。

同一次还确认了 The Bear's Blessing（13544）的 Ancient Bear Statue 有刷出来，位置和参考库一致，只是离任务标记约 26 码、施法范围 5 码。

### 1.8 Cleansing the Afflicted：灵魂是友方

13545 要先对 Blackwood Hold 的熊怪用 Blessed Herb Bundle（44889），再杀掉出现的 Spirit of Corruption（33000）7 只。灵魂能刷出来，但任务不计数。法术 62092 的召唤没问题；问题在灵魂的模板：阵营 35（友方）、1 级，玩家打不了它，也就拿不到击杀。TDB 4.4.2 里它是阵营 14（敌对）。

修复（`sql-custom/2026_11_16_07_spirit_of_corruption_hostile.sql`）：阵营改成 14，等级改成和 Blackwood Furbolg（33084）一样的 17–18。热加载 `creature_template`，没有重启。已经刷出来的友方灵魂不会变，之后新召唤的才是敌对的。已在游戏里确认能计数。

### 1.9 In Defense of Darkshore：Orseus 的选项看不见

13885 原本要找 Orseus（34392）借一只角鹰兽，从空中保护鹿、熊和夜刃豹各 8 只。空中场景从来没实现过，11 月 13 日的处理是跳过场景：选他的对话选项"Orseus, Kathrena sent me to borrow one of your Hippogryphs."直接给全部 24 个计数（见 [《全局修复》1.12](/Build-a-MoP-Server-2-Global-Fixes/#112-批次八侏儒黑海岸狼人新手区)）。但在游戏里和他说话只有一段文字，没有这个选项。

原因和 [1.7](#17-the-seeds-of-life三颗种子只有一颗能拿) 的 Onu 一样：选项的 `OptionType` 和 `OptionNpcflag` 都是 0，服务器只显示 `OptionNpcflag` 和 NPC 标志有交集的选项，所以它永远不出现，SmartAI 也就等不到玩家选择。修复（`sql-custom/2026_11_16_08_orseus_gossip_visible.sql`）：改成 1 / 1，热加载 `gossip_menu_option`，没有重启。已在游戏里确认，任务完成。

顺便查了全库"有 SmartAI 等玩家选、选项却被隐藏"的情况：除了旅店老板的重复选项，只剩 Grek（纳格兰）、暗月马戏团传送法师和一个游戏物体的对话，都不在现在的路线上，暂不处理。

### 1.10 The Devourer of Darkshore：树苗用不了

13891 要在 Grove of the Ancients 南边浅湖的岸边用 Lifebringer Sapling（46370），召出湖底 Devouring Artifact 的守护者 Yoth'al the Devourer（34331）并打死它。树苗的法术 65207 要求附近有施法焦点 1608，然后发送事件 21674。三块都缺：焦点物体 Consumed Watering Hole（195028）没有模板也没有刷新点（TDB 4.4.2 只有模板），事件 21674 没有脚本，Yoth'al 没有刷新点，模板还是友方阵营 35、1 级、没有 AI。

修复（`sql-custom/2026_11_16_09_devourer_of_darkshore.sql`）：

- 焦点模板照参考库补上（`data1` 改成 60，这个核心的施法范围是 `data1 / 2`，即 30 码），刷在湖心水面 (4809, 106, 48.9)，正好在 Devouring Artifact 上方，位置检查通过。
- 事件 21674 在湖心召唤 Yoth'al，5 分钟后消失。
- Yoth'al 改成敌对（16）、19 级，加上参考库里的三个技能（暗影箭、暗影新星、精神鞭笞），出现后直接攻击召唤者。
- 树苗只在任务未完成、80 码内没有 Yoth'al 时能用，避免连用叠出好几个。

新加了物体模板，经同意重启后生效。已在游戏里确认，任务完成。

### 1.11 The Titans' Terminal：哪里都 "Requires %"

13918 要在 Remtravel 挖掘点附近的海滩上用 Buried Artifact Detector（46388）找 5 个 Ancient Device Fragment（46702），右键合成 Ancient Slotted Device。探测器在哪里用都提示 "Requires %"：法术 65300 Ping for Artifact 要求施法焦点 1612，焦点物体 Remtravel Excavation Beach（195085）没有模板也没有刷新点，客户端连它的名字都查不到，于是只剩一个 `%`。

后面的环节也是空的：海滩上有 90 个看不见的 Buried Treasure Bunny（34356），没有任何脚本；掉碎片的 Buried Debris（195055，掉落表 27251）一个刷新点都没有。DBC 里能看出原版的连法（65300 → 65305 Artifact Pings Back → 65306 Summon Buried Treasure Pile），但参考库里同样没有实现。

修复（`sql-custom/2026_11_16_10_titans_terminal.sql`）：

- 焦点模板照参考库补上（`data1` 140，即 70 码），在海滩上刷 10 个，位置用贪心算法选出，盖住全部 90 个 Bunny。
- 65300 的作用范围（20 码）限定到 Bunny；被扫到的 Bunny 在原地冒出一堆 Buried Debris，60 秒后消失，同一个 Bunny 2 分钟内只冒一次。土堆本身只有接了任务的人看得见。
- 经同意重启后生效。

测试时土堆能冒，但开出来只有灰色垃圾。原因是碎片设成了"只有任务需要时才掉"（`-100`），而服务器判断"任务需要"只看任务目标和任务的来源物品，碎片两样都不是（目标是合成后的装置）。第二个修复（`sql-custom/2026_11_16_11_titans_terminal_fragment_source.sql`）：碎片改成 100% 掉落（参考库也是 100%），热加载；同时把碎片登记为任务来源物品，需要 5 个，这一项要改任务表，热加载 `quest_template` 会删掉所有任务对象，有人在线时不安全，等下次重启生效。已在游戏里确认：碎片进背包，合成后任务完成。

## 第二章　灰谷

### 2.1 Of Their Own Design：桌上的野火瓶拿不到

13595 在 Bathran's Haunt，由 Bathran 的灵魂发布：去对面被遗忘者草药师的桌子上拿一瓶 Bottle of Wildfire（44967），扔到东北边 Bathran 的遗体上把它烧掉。玩家反馈 NPC 让去烧东西，但没给道具。

这个瓶子本来就不是 NPC 给的，而是要从草药师桌上的 Potion of Wildfire（194202，刷新点 76676，旁边还有一团装饰火焰 194203）里拾取。物体在，任务也把 44967 登记成了来源物品，问题出在拾取：这个箱子的拾取表编号（`data1`）是 0，`gameobject_loot_template` 里也没有对应的行，点开什么都没有，这个物品在整个库里没有任何来源。核心在拾取表编号为 0 时不做任何兜底。扔瓶子那一段（法术 62506 只能对 Bathran's Corpse 33183 施放，遗体被打中给施法者计数）是好的。

修复（`sql-custom/2026_11_22_01_of_their_own_design_wildfire_loot.sql`）：照 TDB 4.4.2 把 `data1` 设成 26865，并加一行拾取：26865 → 44967，任务需要时 100% 掉落（`-100`）。物体模板不能热加载，0 人在线时直接重启生效。还没在游戏里验证。


### 2.2 Bathed in Light：药剂在哪里用都 "Requires %s"

13642 由 Orendil Broadleaf 发布：把 Unbathed Concoction（45065）带到西边的 Lake Falathim，在 Elune 的月光下"沐浴"，变成 Bathed Concoction（45066）。药剂一用就提示 "Requires %s"，和黑海岸的 [1.11](#111-the-titans-terminal哪里都-requires-) 是同一类问题：法术 62981 要求附近有施法焦点 1600，可库里没有任何物体模板带这个焦点，客户端连焦点的名字都查不到，只剩一个占位符。

湖边那道看得见的月光（Light of Elune，194651）是好的，但它只是装饰物体，不是施法焦点。TDB 4.4.2 有焦点模板（194343 Light of Elune Spell Focus，服务器端隐形物体），但同样没有刷新点。

修复（`sql-custom/2026_11_22_02_bathed_in_light_spell_focus.sql`）：照参考库补上模板，刷在那道月光的正中（3073.65, 616.10, 6.46），位置检查通过。这个核心的施法焦点范围是 `data1 / 2`，即 4 码，所以要站进月光里用药剂。新加了物体模板，经同意重启后生效。还没在游戏里验证。

### 2.3 Respect for the Fallen：塔下的锤子拿不到

13626 要从两具遗体上取回遗物：塔顶 Delgren the Purifier（33347）身上的祈祷书（45043），塔下 Feero Ironhand（33348）身上的圣锤（45042）。这个任务在[《全局修复》1.13](/Build-a-MoP-Server-2-Global-Fixes/#113-批次九119-级任务物品的人工清单)里修过：两具遗体都加了右键点击，点击者对遗体施放 62839 / 62837。书由 SAI 直接放进背包；锤子则是遗体被 62837 打中后，再对玩家施放 DBC 里现成的 62838 Create Feero's Holy Hammer。

实测书能拿到，锤子拿不到：鼠标指针会变成拾取，点了没有任何反应。两具遗体的模板、点击法术、条件、光效光环都一样，唯一的差别是最后一步：书是脚本直接加物品，锤子是让遗体施放 62838。我先按这个差别改了（`sql-custom/2026_11_22_03_respect_for_the_fallen_hammer.sql`：锤子改成由 SAI 直接把 45042 放进背包，热加载），但实测还是拿不到，说明点击那一步就没成功。

真正的差别在环境：点击时由玩家自己施放 62837 / 62839，走普通施法检查，而这两个法术都带 `SPELL_ATTR0_CANT_USED_IN_COMBAT`（战斗中不能使用，DBC 原样）。Delgren 在塔顶，周围没有怪；Feero 倒在塔下，身边有 20 个敌对的 Horde Invader（33334），走过去就会进入战斗，这时点遗体会被服务器拒绝。这是原版设计，不算坏，所以没有去掉这个限制：清掉附近的敌人、脱离战斗再点。上面那个 SAI 改动和原来的做法效果相同，保留。还没在游戏里验证。

### 2.4 Astranaar's Burning!：看不到起火

13849 由阿斯特兰纳的 Sentinel Thenysil（4079）发布：给一个水桶（46094），把镇上 15 处火扑灭。接了任务以后镇上一处火都没有，水桶也没有目标。

一开始怀疑是相位问题，但这些火其实不靠相位：45 个火焰点（Astranaar's Burning! Fire Bunny，34123）都在 0 相位，全在 Astranaar（区域 415）里，跟参考库一样。它们身上挂着两道光环：52855 是火焰光效，64573 "Astranaar's Burning!: Invisibility" 是 7 号隐身。原版的做法是接任务的玩家在镇上带着 64572 "Astranaar's Burning!: See Invisibility 01"（7 号隐身侦测），这样只有做任务的人能看到火。DBC 里这个法术是现成的，但 SFDB 和 TDB 4.4.2 都没有让玩家获得它的地方（`spell_area`、SAI、脚本都没有），所以火对所有人都是隐身的，水桶自然也选不到目标。

修复（`sql-custom/2026_11_22_04_astranaars_burning_see_fires.sql`）：

- `spell_area` 加一行：在区域 415、任务 13849 进行中（状态掩码 8，只在未完成时）自动加上 64572；火扑够 15 处后光环自动消失。
- 火焰点原来的 SAI（[《全局修复》1.7](/Build-a-MoP-Server-2-Global-Fixes/#17-批次三任务物品的标记法术没人接) 加的：被 64558 水桶打中给施法者计数）后面接一步：0.5 秒后消失，120 秒后重刷。原来扑过的火还亮着，还能反复计数；现在扑灭的火会熄掉，跟原版一样每处火只算一次。备份 `backup/fire_bunny_34123_sai_20261122.tsv`。

`spell_area` 不能热加载（会留下悬空指针，见[《新手村》Trolling for Information](/Build-a-MoP-Server-3-Starter-Zones/#24489-trolling-for-information偷听不到巨魔说话)），经同意重启后生效（当时 Vanhelsing 在线）。还没在游戏里验证。

### 2.5 A Trip to the Moonwell：泪滴在月亮井里用不了

13919 由 Pelturas Whitemoon（3894）发布：把 Elune's Tear（46389）带到雷霆峰东南脚下的 Moonwell of Purity，在井水里洗净，再回去找他交任务。玩家站在月亮井里使用泪滴，用不了。

和 [2.2](#22-bathed-in-light药剂在哪里用都-requires-s) 是同一类问题：泪滴施放的 65514 Cleanse Elune's Tear（效果是直接完成任务 13919）要求附近有施法焦点 1614，可库里没有任何物体模板带这个焦点。井边看得见的两个 Moonwell 物体（177277 / 177278）是焦点 883，是另一种月亮井。TDB 4.4.2 有焦点模板（195109 Moonwell of Purity Spell Focus，服务器端隐形物体），但同样没有刷新点。

修复（`sql-custom/2026_11_22_05_trip_to_the_moonwell_spell_focus.sql`）：照参考库补上模板，刷在两个 Moonwell 物体的正中（2904.26, -1399.6, 207.0），也是任务地图标记的位置，位置检查通过。焦点范围是 `data1 / 2`，即 4 码，所以要站进井里用。新加了物体模板，经同意重启后生效（当时 Vanhelsing 在线，就站在井里）。还没在游戏里验证。

### 2.6 He Who Would Be Forgiven：雷恩斯伍德塔里找不到交任务的人

13921 让玩家回 Raynewood Tower 找 Avrus Illwhisper（34335）交任务，他也是下一个任务 13922 In the Hands of the Perverse 的发布人。玩家站在任务标记的位置（离他的刷新点不到 5 码），什么都没有。

和 [2.4](#24-astranaars-burning看不到起火) 一样，不是相位问题，是任务隐身：Avrus 的刷新点在（和 TDB 4.4.2 一致，位置检查通过），但他身上挂着 65316 "In the Hands of the Perverse: Quest Invisibility 1"（7 号隐身），玩家需要 65315 "… See Invisibility Quest 1"（7 号侦测）才看得到，库里没有任何地方给这个光环。

往下查还有一处断档：13922 交完以后，下一个任务 13924 All's Well 由 Avrus the Redeemed（34358）发布，但这个 NPC 在 SFDB 和 TDB 里都没有刷新点。DBC 里这一套法术是成对设计的：被救赎后的 Avrus 用 8 号隐身（65317），玩家用 65314 "See Invisibility Quest 2"（8 号侦测）看他；交 13922 的时候玩家的侦测从 7 号换成 8 号，原来的 Avrus 消失，被救赎的 Avrus 出现在同一个位置。负责切换的 65318 / 65319 只是空的哑法术，没有脚本。

修复：

- `sql-custom/2026_11_22_06_raynewood_avrus_see_invisibility.sql`：`spell_area` 让玩家在 Raynewood Tower（区域 4705，塔周围 60 码都是这个区域）从接 13921 起、到交完 13922 为止自动带 65315。
- `sql-custom/2026_11_22_07_avrus_the_redeemed.sql`：在原 Avrus 的位置刷一个 Avrus the Redeemed（guid 9100437，模板光环 65317）；`spell_area` 从交完 13922 起、到交完 13924 为止给 65314。不用脚本，只靠这两条区域光环完成切换。

两次都经同意重启（当时 Vanhelsing 在线）。还有一个核心问题：交任务时核心不会重新计算区域光环（只有接任务、换子区域和登录时才算），所以交完 13922 那一刻，原来的 Avrus 不会马上消失，被救赎的也不会马上出现，要走出塔区再回来，或者重新登录。已经在 `Player::RewardQuest` 里加了重新计算（交任务后调用 `UpdateZoneDependentAuras` / `UpdateAreaDependentAuras`），2026-11-26 和三矮人任务（[《全局修复》2.17](/Build-a-MoP-Server-2-Global-Fixes/#217-看不见的-npc-和用不了的任务物品全库审计4049-级)）一起编译上线。都还没在游戏里验证。

### 2.7 Recover the Fallen：Laughing Sister 的遗体点不了

13928 要从雷恩斯伍德一带收回 10 具 Laughing Sister 的遗体（物品 46543）。这个物品原来没有任何来源，[《全局修复》1.14](/Build-a-MoP-Server-2-Global-Fixes/#114-批次十2029-级) 里给遗体（34426，17 具，和 TDB 4.4.2 的位置、数量一样）加了右键点击：有这个任务时点遗体，SAI 把遗体放进背包，遗体消失，2 分钟后重刷。TDB 里这具遗体既没有点击，也没有脚本和拾取，两个库都没有现成做法。

实测鼠标放上去什么反应都没有。和能点的 [2.3](#23-respect-for-the-fallen塔下的锤子拿不到) 里 Delgren、Feero 的遗体相比，任务标记、点击设置、假死光环都一样，只有几个标志位不同：`unit_flags` 多了 0x8000，`type_flags` 多了 0x400 和 0x1000000（这个核心里都是没有命名的未知位）。照能点的那两具改过来以后就能点了，第一具遗体顺利进了背包。所以原因就在这三位里，具体是哪一位没再细分。

点了以后又发现一个问题：点击法术 82781 Recover the Fallen: Loot FX 原本设成由点击者施放，而这个法术的目标是施法者自己，结果遗体身上的效果光环加到了玩家身上，而且是永久的，角色跳跃时像在水里上浮。给物品的那一步本来就由 SAI 完成，所以把点击改成由遗体对自己施放。

修复（`sql-custom/2026_11_22_12_recover_the_fallen_clickable.sql`）：遗体模板的 `unit_flags` 改成 537133824、`type_flags` 改成 128，经同意重启生效（备份 `backup/laughing_sister_34426_flags_20261122.tsv`）；点击的 `cast_flags` 从 1 改成 0，热加载 `npc_spellclick_spells`。已经点过的角色身上那个光环要手动去掉。

### 2.8 In the Hands of the Perverse：萨特不掉月光石

13922 由 Avrus Illwhisper 发布，要 5 块 Fallen Moonstone（5508）。玩家打了地图标记那一片的怪，一块都没掉。

月光石唯一的来源是 Shadethicket Oracle（3931）的掉落表（任务掉落 100%），而这个怪在 SFDB 和 TDB 4.4.2 里都没有刷新点。任务地图标记圈的是 Satyrnaar，那里刷的是 Felmusk 萨特（Satyr、Rogue、Felsworn、Shadowstalker，共 17 只），任务名说的"堕落者"也是他们。这几种萨特身上已经挂着同一带另外两个任务的物品，这一处只是漏了。

修复（`sql-custom/2026_11_22_13_hands_of_the_perverse_moonstones.sql`）：给这四种萨特加 100% 的任务掉落，和 11 月 17 日起所有任务物品掉落一律 100% 的设定一致。我一开始照[《全局修复》1.8](/Build-a-MoP-Server-2-Global-Fixes/#18-批次四119-级的掉落表模式-a) 那套旧规则给了 50%，实测有的萨特不掉，才发现用错了规则，改回 100%。用同样的条件全库只读复查了一遍，没有别的漏网。掉落表热加载，不用重启。

### 2.9 Three Friends of the Forest：Bolyun's Camp 的三个人看不见

13976 要去 Bolyun's Camp（区域 4716）找 Bolyun（3698）交任务，他也是 13982 In a Bind 的发布人。营地里有三个被锁着的人：Bolyun、猎人训练师 Alenndaar Lapidaar（8308）、皮革商人 Harlown Darkweave（6731），就是任务名里的"三个朋友"。三个人身上都挂着 65709 "Bolyun's Camp: Invisibility 01"（7 号隐身）和锁链效果，而配套的 65714 "Bolyun's Camp: See Invisibility 01" 没有任何来源，SFDB 和 TDB 4.4.2 都是这样。和 [2.4](#24-astranaars-burning看不到起火)、[2.6](#26-he-who-would-be-forgiven雷恩斯伍德塔里找不到交任务的人) 是同一类问题。

[《全局修复》2.15](/Build-a-MoP-Server-2-Global-Fixes/#215-看不见的-npc-和用不了的任务物品全库审计2039-级) 的全库审计漏掉了这一处：灰谷别的地方有一个任务给的 7 号侦测（Cloak of Cenarius），审计只要求"同一个大区"就算能看见，判得太宽了。按"有同名配对的侦测法术，但它没有任何来源"重新筛了一遍，联盟能接的任务里还有一处：Thunder Peak 的 Sabina Pilgrim（13877 / 13886 的交付人），见 [2.11](#211-go-with-the-flow--vortexthunder-peak-的-sabina-看不见)。

修复（`sql-custom/2026_11_22_14_bolyuns_camp_see_invisibility.sql`）：`spell_area` 让玩家在 Bolyun's Camp 从接 13976 起一直带着 65714。三个人被救出来以后还留在营地当训练师和商人，所以不设结束。经同意重启（当时 Vanhelsing 在线）。还没在游戏里验证。

### 2.10 In a Bind：Kaliva 根本不存在

13982 由 Bolyun 发布：杀掉 Kaliva（34602），拿到她的心脏（46774），才能解开三个人身上的锁链。Kaliva 的掉落表是好的（心脏 100%），但她在 SFDB 和 TDB 4.4.2 里都没有刷新点，模板也是占位（1 级、友好）。11 月 13 日的批次里看到过这一处，当时跳过了。

修复（`sql-custom/2026_11_22_15_in_a_bind_kaliva.sql`）：在任务地图标记的目标点（2389, 623，营地往坡下约 45 码）刷一个常驻的 Kaliva，2 分钟重刷；阵营照 TDB 设成 90（敌对），等级按任务等级 26，战斗技能用 TDB 的 Vile Beam 和 Sinful Beam。位置检查通过。原版里她可能是接任务时才冒出来的（任务文本说"这是个陷阱"），这里用常驻刷新，多人做也不会互相卡住。模板备份 `backup/kaliva_34602_template_20261122.tsv`。经同意重启。还没在游戏里验证。

### 2.11 Go With The Flow / Vortex：Thunder Peak 的 Sabina 看不见

Thunder Peak（区域 4690）的 Sabina Pilgrim（34283）是 13877 Go With The Flow 和 13886 Vortex 的交付人。她身上挂着 65097 "Thunder Peak: Invisibility - Alliance"（7 号隐身），配套的 65098 "Thunder Peak: See Invisibility - Alliance" 没有任何来源，和 [2.9](#29-three-friends-of-the-forestbolyuns-camp-的三个人看不见) 一样。这是改了审计条件之后找出来的，玩家还没走到这里。

修复（`sql-custom/2026_11_22_16_thunder_peak_sabina_see_invisibility.sql`）：`spell_area` 让玩家在 Thunder Peak 接了这两个任务中的任意一个后就带上 65098，不设结束。和 2.10 同一次重启生效。还没在游戏里验证。

### 2.12 The Goblin Braintrust：Sploder 卡在伐木机半空中

13979 要拿 Chief Bombgineer Sploder（34591）的头（46768，掉落表 100%，没问题）。玩家看到他卡在大伐木机的半空中，打死以后也捡不了。

他的刷新坐标（2306.64, -960.69, 107.76）和 TDB 4.4.2 完全一样，但在这个客户端里，这个点离脚下最近的碰撞面（伐木机 93.4 码高的那层）还有 14 码，正好浮在两层平台之间。旁边的技师站在 98 和 117 码高的平台上，都是好的。人够不到他，尸体也在拾取距离之外。

修复（`sql-custom/2026_11_22_17_goblin_braintrust_sploder_ground.sql`）：把他挪到西边 7 码的地面上，挨着一个站在地上的技师，位置检查通过。备份 `backup/sploder_178222_20261122.tsv`。经同意重启生效。还没在游戏里验证。

### 2.13 Closure is Only Natural：用树枝对着恶魔之门不计数

13766 要用 Gnarl's Bough（45545）关掉 Demon Fall Canyon 的 10 扇恶魔之门。计数挂在 Demon Gate Master Bunny（33767）身上，28 扇门（194493）每扇底下都有一只。

树枝放出来的法术是 63578。它是对地面点施放的，目标类型是 `TARGET_UNIT_DEST_AREA_ENTRY`：点周围 5 码内某种指定的生物。可"指定哪种生物"要靠 `conditions` 表来写，这里是空的，所以法术什么都打不中。Bunny 自己也没有任何脚本，就算打中了也不会给计数。SFDB 和 TDB 4.4.2 里两样都没有。

修复（`sql-custom/2026_11_22_18_closure_is_only_natural.sql`）：
- 加一条条件，让 63578 只打 33767。
- 给 Bunny 加 SmartAI：被 63578 打中就给施法者一次计数，然后这扇门和 Bunny 一起消失，2 分钟后重刷。

条件和脚本已经热加载，Bunny 的 AIName 经同意重启后生效。游戏里实测通过（2026-11-22）：在背包里右键树枝，对着门放，计数正常。任务追踪列表里的物品按钮点了只响错误音，这是客户端本地拒绝的，原因还没查清，记在第一篇的[还没解决的问题](/Build-a-MoP-Server/#还没解决的问题)里。

### 2.14 Explosives Shredding：伐木机点不了

13698（Sentinel Luciel Starwhisper，17287）要偷一台 Warsong Shredder，压掉 8 桶 Horde Explosives（194482），然后把伐木机开回来交。这一整套在 SFDB 和 TDB 4.4.2 里都是空的：
- 伐木机（33706，载具 377）没有点击上车的数据，也没有载具技能。
- 炸药桶上了锁（锁 1826），要一件 Warsong Shredder Blade（45465）才能开，而这件东西拿不到。
- 计算"已归还"的 Shredder Return Kill Credit Bunny（33709）没有刷新点。

客户端里相关的法术都在：63517 控制载具，63520 Warsong Shredder Blade（对地面选点的范围技能，激活物件，附带伤害）。

修复（`sql-custom/2026_11_22_19_explosives_shredding.sql`）：
- 点伐木机就施放 63517 上车，只在任务未完成时可以点；载具第一个技能是 63520。
- 加条件，63520 只激活炸药桶。桶被伐木机激活时，给伐木机的驾驶者计一次，桶消失，2 分钟后重刷。这个核心的 SmartAI 没法给"物件类"的任务目标计数，所以把目标 264303 改成生物类，计数挂在新建的 910004 "Horde Explosives Kill Credit" 上，目标文字不变。
- 在 Luciel 旁边刷一个 33709。伐木机开到 12 码内，就给驾驶者计"已归还"，伐木机消失。

改了任务目标类型以后，客户端缓存了旧的定义，计数一直显示 0；小退或者删掉 `Cache` 文件夹就正常了（服务器那边其实一直在计）。还车计数点一开始也没反应：这个核心会把触发器类生物（`flags_extra` 128）强制设成被动，而只有主动的生物才会感知附近的单位，所以又让它在 AI 初始化时改成主动（`sql-custom/2026_11_22_20_explosives_shredding_return.sql`）。

备份 `backup/explosives_shredding_templates_20261122.tsv`、`backup/explosives_shredding_objective_20261122.tsv`、`backup/horde_explosives_194482_template_20261122.tsv`。经同意重启。游戏里实测通过（2026-11-22）：上车、砸桶、还车全部正常，任务完成。

### 2.15 King of the Foulweald：插旗的地方没有施法焦点

联盟版 13989（Bloodtooth Banner 46777，法术 65740）和部落版 6621（Senani's Banner 16972，法术 20737）都要把旗子插在 Foulweald Totem Mound 上，守住旗子，打败 Chief Murgut。旗子的法术 20737 要求施法焦点 1063 "Foulweald Totem Mound"。TDB 4.4.2 有这个模板（178206），但没有刷新点（服务器专用的焦点，抓包抓不到）；我们库里连模板都没有。库里另有两条 `data0` = 1063 的记录（223972 / 300131），没有名字，是熊猫人时期不相关的东西，没动。

插旗以后的事件（6721：几波熊怪，最后是 Chief Murgut，Murgut's Totem 100% 掉落）是完整的。它的刷怪点围成一圈，在 (2200–2261, -1524 – -1578)，正好是任务地图标记的位置 (2233, -1551)。

修复（`sql-custom/2026_11_22_21_king_of_the_foulweald_mound.sql`）：照 TDB 补上模板，把焦点放在那一圈的正中间（2231, -1551, 93.2，灰谷地图约 56.4, 63.5），生效范围 15 码（TDB 是 7 码）。位置检查通过。经同意重启。游戏里实测通过（2026-11-22，联盟版 13989）：插旗，熊怪来了几波，打死 Murgut，任务完成。

### 2.16 收尾核查：几条接不到的支线

灰谷能接的任务都做完以后，又核查了一遍：列出没交过的灰谷任务，去掉部落任务（数据里很多没标阵营，要看发布人的阵营）和声望奖励包。剩下的逐个看了一遍，真正坏掉的有四处（`sql-custom/2026_11_22_22_ashenvale_leftovers.sql`，SFDB 和 TDB 4.4.2 里都没有这些数据）：

- **13868 Corrupting Influence? 这条线接不到**（后面接 Worgen Wisdom → A Not-So-Charmed Life → Go With The Flow）。开头的 Troll Charm（46128）没有任何怪掉落。任务文本说它是从熊怪尸体里掉出来的，Vear Darksnout 在 13876 里也说，这些护符是 Zoram'gar 的巨魔送给 Thistlefur 部落的。所以改成所有 Thistlefur 熊怪都掉，100%。接过任务以后就不会再掉了（`LootItem::AllowedForPlayer` 会检查任务状态）。
- **26443 Diabolical Plans 几乎碰不到。** 开头的物品（23777）只有 2% 的掉率，改成 100%。
- **13985 Clear the Shrine → 13987 The Last Stand 缺三种 NPC。** 救出来的 Bolyun（34599，发布人）、Big Baobob（34604，交付人）、Demonic Invader（34609，要杀 30 个）都没有刷新点，34599 还是 1 级的占位模板。Bolyun 刷在营地里被锁着的那个旁边，模板照着他改。Baobob 刷在任务地图的交付点，加了 `IMMUNE_TO_NPC`，免得这棵 40 级的古树自己把入侵者打光。入侵者沿任务标记的那一圈刷 12 个，30 秒重刷。
- **13880 Hot Lava 的物品没有效果。** Gift of the Earth（65115）只是一个对附近物件的空 dummy，没有脚本，37 个 Lava Fissure（195002）永远填不上。岩浆缝的锁 1835 是"物品 0"，把锁去掉以后，带着任务右键点岩浆缝就算填上（走 `GameObject::Use` 原生的物件计数）。

另外几个看起来没做的任务，查下来都是好的：
- The Bomb 给的 13981 They Set Them Up The Bomb!：任务发布物件的旗标和 TDB 一样，核心会在创建时去掉"条件交互"标记。
- Thunder Peak 的 13884 Put Out The Fire 和 13886 Vortex：Vortex 已经有"接任务即完成"的脚本。
- 13876 Too Far Gone：Dal Bloodclaw 的掉落是 100%。

这几个任务的人都在，也都是友好的，只是玩家没走到。位置检查通过。备份 `backup/ashenvale_leftovers_20261122.tsv`。已生效，没有逐个在游戏里验证。

### 2.17 The Last Stand：入侵者太少，杀一圈就要干等；交任务的古树有两棵

玩家报告（2026-12-07）：13987 要杀 30 个 Demonic Invader，周围一圈只有 12 个，杀完就只能等刷新。交任务的 Big Baobob 有两棵叠在一起，长得一样，只有一棵能交任务。

两处都是 [2.16](#216-收尾核查几条接不到的支线) 补数据时留下的：
- 入侵者是我们自己补的（TDB 里也没有），当时只放了 12 个、30 秒刷新。这个核心算生物刷新时还要加上尸体停留的 60 秒（拾取后 30 秒），所以实际要 60–90 秒才回来。
- TDB 原本在交付点刷了一棵 34608 Big Baobob。它没有任何任务，只有一段闲聊对话（菜单 10532）。我们补的带任务的 34604 刷在了同一个位置。

修复：
- 入侵者在原来那圈（半径约 50 码）外面再加两圈，半径约 75 码和 100 码，每圈 12 个，**一共 36 个**，全部 5 秒刷新。位置用寻路网格取高度，每个点都确认能从中间走过去；用 poscheck 和 vmapcheck 查过（有三个点头顶有模型或埋进坡里，挪了位置）。`sql-custom/2026_12_07_02_last_stand_invaders.sql`、`2026_12_07_03_last_stand_invaders_ring3.sql`，生成脚本 `tools/gen_invaders_13987.py`。
- 删掉没有任务的那棵 34608（刷新点 178277），只留 34604。`sql-custom/2026_12_07_04_baobob_duplicate.sql`，备份 `backup/baobob_34608_spawn_20261207.tsv`。
- 同一天 13928 Recover the Fallen 的尸体刷新也改成了 5 秒，见[《全局修复》2.25](/Build-a-MoP-Server-2-Global-Fixes/#225-任务物品刷新太慢地上的任务物品统一-5-秒刷新) 末尾的补充。
- 已重启生效（2026-12-07），待游戏里验证。

## 第三章　贫瘠之地

这一章是玩家（狼人猎人）在南贫瘠之地做联盟任务时报告或查出来的问题，3.8 是北贫瘠之地棘齿城的一个任务，3.9 是南贫瘠之地的副本剃刀沼泽。九节都已在游戏里实测通过。

### 3.1 Running the Gauntlet / Breaking the Siege：刷新点翻倍

**任务：** Honor's Stand 一带的两个联盟任务：24862 Running the Gauntlet（杀 8 个 Hunter Hill Scout，37170）、24863 Breaking the Siege（捡 10 个 Stonetalon Supplies 箱子，物体 202136）。

**情况：** 不是坏的，但刷得太少：侦察兵 32 个分在三片区域，箱子全地图正好 10 个（任务就要 10 个），都是 120 秒刷新，做任务大部分时间在等刷新。

**修法（用户决定）：** 两种都翻倍：侦察兵 32 → 64，箱子 10 → 20。每个原有点旁边 6–10 码加一个，高度用导航网格按旁边那个的高度去贴（废墟里的楼板也能贴准），poscheck 检查；箱子另外用 vmapcheck 往上探，确认没有桌面或楼板压着。新工具 `tools/double_spawns.py`。文件 `sql-custom/2026_11_27_12_barrens_gauntlet_siege_double.sql`，备份 `backup/barrens_scouts_supplies_20261127.tsv`。已重启生效，游戏里实测通过（两个任务都做完了）。

### 3.2 Silencing Rageroar：Karga Rageroar 打不了

**任务：** 24956 Silencing Rageroar（Tolliver Houndstooth 给），要杀 4 个 Rageroar Lieutenant，再从 Karga Rageroar（38663）身上拿 Rageroar's Helm。

**情况：** 玩家（猎人）报告 Karga 无法攻击。SFDB 的脚本是这样设计的：Karga 和旁边的 Hexmaster Bastoon（38826）一开始都免疫、不能打；有敌对单位走到 Bastoon **5 码**以内，他才说话并开打；Bastoon 死的时候给 **40 码**内的 Karga 发信号，Karga 才变成可以攻击。问题有两个：远程职业站在 30 多码外，两个人都显示不能打，游戏里没有任何提示要贴到 5 码；猎人把 Bastoon 风筝出 40 码以外打死，Karga 收不到信号，就一直免疫（要等 Bastoon 5 分钟后刷新才能重来）。

**修法：** 唤醒距离 5 → 20 码（差不多是正常的仇恨距离，走上营地就会触发）；Bastoon 发给 Karga 的所有信号距离 40 → 200 码（全地图只有一个 Karga）。打法和难度没改。文件 `sql-custom/2026_11_28_01_silencing_rageroar.sql`，备份 `backup/silencing_rageroar_sai_20261128.tsv`。已热加载（`reload smart_scripts`），营地那一格地图卸载、重新加载后生效，不用重启。游戏里实测通过（Karga 能打了，头盔也拿到了）。

### 3.3 Lifting the Siege：一半投石车是隐形的

**任务：** 24948 Lifting the Siege（Thomas Paxton 给），用 Paxton's Torch 烧 3 个 Rageroar Catapult（38818）和 1 个 Rageroar Blade Thrower（38820）。

**情况：** 火炬的脚本只认 15 码内的投石车、25 码内的刀刃投掷器，范围内没有目标就扔到自己身上，不计数。这部分是正常的。真正的 bug 是这两种器械的模板里，第一个模型是隐形的标记模型 328，第二个才是真模型（11686 / 20024）。我们的核心每次刷新随机挑一个，所以大约一半刷成隐形，看不见也找不到。TrinityCore 里 328 的概率是 0。

**修法：** 模板只留真模型。文件 `sql-custom/2026_11_28_02_lifting_the_siege_models.sql`，备份 `backup/lifting_the_siege_models_20261128.tsv`。已重启生效，游戏里实测通过。

### 3.4 A Line in the Dirt：点了旗子不计数

**任务：** 25045 A Line in the Dirt（联盟，General Hawthorne 给）：在 Fields of Blood 占领一个中立山头（点灰旗），再顶住部落的反攻。两个目标：Capture Point Kill Credit Alliance（39029）和 Capture Point Defend Credit Alliance（39030）。

**情况：** 三个山头上的 Field Banner（201743/201781/201810）点了之后会施放 Flag Capture（70263/70365/70506），这个法术只有一个脚本效果，SFDB 和 TDB 都没有处理。所以旗子消失了，但什么也不发生。原本应该接着施放 Validation（73301/73328/73329，给占领计数并引来反攻）和 Alliance Defense Credit（73310），这条链也没有任何数据。

**修法（最小恢复，只做联盟版）：**
- 旗子加物体 SAI：有任务的玩家点旗，直接给占领计数，然后通知这个山头的标记兔子 Fields of Blood Capture Point Bunny（37669，每个山头一只，正好在旗子位置）。
- 兔子按刷新点单独写 SAI：第一波召唤 3 个 Horde Field Defender（37659，32 级），在旗子周围 18 码，高度按地图文件贴地；20 秒后第二波再来 2 个。每死一个计一次，5 个都死了，给 60 码内的玩家防守计数，然后复位。开始后 180 秒也会自动复位，防止玩家死了以后这个山头卡住。召唤出来的怪 180 秒后自己消失。
- Horde Field Defender 加 SAI：被召唤出来就攻击最近的玩家，死的时候通知兔子。它原本唯一的固定刷新点离每个山头都有 150 码以上，不受影响。

部落版 24546 没有改。文件 `sql-custom/2026_11_28_03_a_line_in_the_dirt.sql`，备份 `backup/a_line_in_the_dirt_20261128.tsv`。已重启生效，游戏里实测通过（占领和防守都计数）。

### 3.5 Clap 'Em In Irons：逃兵不能对话，手铐提示 "You can't do that yet"

**任务：** 25057 Clap 'Em In Irons（联盟，General Hawthorne 给）：去 Taurajo 废墟跟 Taurajo Looter 对话、逮捕他们，用 Northwatch Manacles 制服 5 个受伤的逃兵（计数目标 Arrested Taurajo Looter Credit，39050）。

**情况：** Taurajo Looter（37743，24 个刷新点）阵营是 1077，对联盟友好，但没有对话标志、对话菜单，也没有 AI，所以不能对话也不能打。手铐的法术 73387 是一个没有处理的空效果，而且要求目标处于 35% 血以下的状态（aura state 13）。逃兵永远是满血，所以客户端一直提示 "You can't do that yet"。TDB 里也只有对话标志，没有菜单和逮捕脚本。

**修法：**
- 给逃兵加对话菜单（自定义 9100007），选项 "You're under arrest!"，只有接了任务才显示。
- 选了以后逃兵翻脸（阵营改成 7 中立，这样附近的部落 Barrens Guard 不会插手），喊一句话，然后攻击玩家。
- 打到 35% 以下用手铐：计一次，他投降，2 秒后消失（120 秒后重生）。脱战会恢复成友好。
- 实测发现攻击力高的角色会直接秒杀逃兵，来不及用手铐。所以逮捕时再给他加一条“不死血线”（SAI 设置 10% 血量无敌），血量最多掉到 10%，只能用手铐制服。
- 战斗技能和闲聊台词照搬 TDB。

文件 `sql-custom/2026_11_28_04_clap_em_in_irons.sql`，备份 `backup/clap_em_in_irons_20261128.tsv`。已重启生效，游戏里实测通过。

### 3.6 ...And Bury the Rest：矿洞里的炸药点不了

**任务：** 25183 ...And Bury the Rest（联盟，General Twinbraid 给）：进 Frazzlecraz Motherlode 矿洞，给 6 堆 Frazzlecraz Explosives 装上引信（计数目标 Frazzlecraz Explosive Kill Credit，39315），然后到矿洞口按 Big Nasty Plunger 交任务。

**情况：** 炸药堆（物体 202596）在数据库里是"门"类型（type 0，默认打开，没有锁），还带"不消失"标志，没有任何脚本。客户端不会让人点门，而且整个库里也没有任何东西会给 39315 计数（没有对应法术，SFDB 和 TDB 都一样）。它的施法条文字是 "Arming"，说明原本应该是一个能点、有读条的物体。另外每个位置都叠了两到三份一模一样的刷新点（共 40 个），一堆炸药可以重复点三次。

**修法：**
- 炸药改成可交互物体（goober），照着同样显示 "Arming" 的 Detonator Charge（197344）用锁 1691，有读条；只有任务进行中才能点。
- 点完计一次，炸药堆消失，120 秒后重生。
- 原来"门"用的几个字段清零（不然会被当成自定义动画和施法）。
- 删掉 23 个叠在一起的重复刷新点，保留 17 堆。

文件 `sql-custom/2026_12_01_01_and_bury_the_rest.sql`，备份 `backup/and_bury_the_rest_20261201.tsv`。已重启生效，游戏里实测通过（炸药能点、计数正常、任务完成）。

### 3.7 Bael'dun 堡垒三条任务线接不到

**任务：** General Twinbraid 一带的联盟任务里，有三条线发生在 Bael'dun 堡垒爆炸之后：
- 25120 Marley's Final Flight → 25151 He Needs Ale! → 25175 The Bad News：坐 Marley 的飞行器去堡垒，飞机坠毁，Marley 重伤，要从堡垒里找一杯 Ol' Barkerstout 给他。
- 25153 Bael'dun Rescue：从废墟里救出 10 个幸存者。
- 25163 Who Did This? → 25174 Twinbraid Needs to Know → 25182 Kill 'em All!：在堡垒里找到破坏者的尸体，回去报告，然后去杀地精矿工。

**情况：** 堡垒门口的坠机 Marley（39188）、Bael'dun Survivor（39218）、Wounded Bael'dun Officer（39220），以及堡垒里的地精尸体 Weezil Slipshadow（38152），一个刷新点都没有。SFDB 和 TDB 都没有，原版里它们属于爆炸后的相位。Marley 的飞行也没有脚本；酒桶（202567）是"门"类型，打不开；被困的幸存者连 NPC 都没有。所以这三条线一个都接不到。11-13 全库审计时，Marley 线前两个任务还因为"交不了"被禁用了。

**修法（剧情动画省略，只保留能做的部分）：**
- 解除 25120/25151 的禁用。
- 崖顶的 Marley Twinbraid（39155）加了对话选项 "I'm ready. Let's fly!"，只有接了任务才显示。选了以后计数，Marley 喊一句，玩家被传送到堡垒门口的坠机点。
- 堡垒门口放坠机的 Marley（躺着）、幸存者、受伤军官（跪着）；这几个 NPC 原来是 1 级，改成 34–35 级。
- 堡垒里放酒桶（改成有任务才能打开的箱子，100% 给 Mug of Ol' Barkerstout）和 Weezil 的尸体。
- 新建 15 个 Trapped Bael'dun Survivor（自定义 910005），散在堡垒各层，躺在地上。接了任务才有对话选项 "Hold on, I'll get you out of here!"，选了计一次，他道谢后消失，60 秒后重生。
- 任务说明里提到的 Emergency Fire Valves（灭火阀门）和火焰没有恢复，因为堡垒里本来就没有火焰伤害。
- 原版爆炸后的堡垒在单独的相位（法术 73592 "Quest Phase - Bael'dun is Burning"，相位 170）里，但 SFDB 和 TDB 都没有这个相位的废墟、火焰物体，客户端也没有对应的地形替换。所以堡垒看起来还是完好的，和任务说明里的废墟对不上；这一点决定不补。
- 所有位置都用地形、碰撞和寻路工具检查过，从入口都能走到。

文件 `sql-custom/2026_12_01_02_baeldun_keep.sql`，备份 `backup/baeldun_keep_20261201.tsv`。已重启生效，游戏里实测通过（三条线全部完成）。

### 3.8 Gazlowe's Fortune：大树下找不到宝箱（北贫瘠之地）

**任务：** 14050 Gazlowe's Fortune（Gazlowe 给，棘齿城）：按头骨上的地图，到棘齿城南边俯瞰海湾的崖顶大树下，挖出 Gazlowe 的宝箱（Gazlowe's Treasure Chest，46833）。

**情况：** 挖掘点是一个叫 Curious Pirate Landmark 的物体（195206，施法条显示 "Digging"）。我们库里它的掉落表 ID 是 0，掉落表 27289 是空的，世界里也没有刷新点。所以找到大树也没东西可挖，宝箱整个游戏里都拿不到。

**修法：** 照 TDB 补齐：模板掉落表设成 27289，掉落表里放宝箱（有任务才掉，100%），在 TDB 的位置 (-1161.7, -3605.0, 93.6) 刷一个挖掘点。

文件 `sql-custom/2026_12_01_03_gazlowes_fortune.sql`，备份 `backup/gazlowes_fortune_20261201.tsv`。已重启生效，游戏里实测通过。

### 3.9 剃刀沼泽：交任务的人不在副本里，结界打不开

**任务：** 剃刀沼泽（Razorfen Kraul，南贫瘠之地的 5 人副本）的一组任务：26908 Feeling Thorny（副本外的 Mahka 给，交给副本门口的 Auld Stonespire），以及在副本里由 Auld Stonespire 接、交的 26901 Going, Going, Guano!、26906 Agamaggan、26907 Take Them Down!，和 Spirit of Agamaggan 的 26905 Agamaggan's Charge。

**情况一：任务说交任务的人就在副本门口，进去却没有。** 门口这组 5 个 NPC（Auld Stonespire 44402、Earthward Totem 44401、Spirit of Agamaggan 44415，以及两个不可见的辅助 NPC 53488）的坐标是副本里的，地图编号却写成了 1（卡利姆多野外），不是副本的 47。TrinityCore 4.4.2 的数据里也是同样的错。所以这几个 NPC 被刷到了卡利姆多野外某个没人去的角落，副本里一个都没有。

修法：地图改成 47。第一次只改了地图，重启后还是没出来，因为副本里的刷新点还要带上"普通难度"的标记（spawnMask 2，MoP 里普通 5 人本的难度编号是 1，对应第 2 位）。原来写的是 1（野外用的），核心只在日志里报一条警告，NPC 不会刷出来。两个一起改了，又重启一次，NPC 出现了。

**情况二：门口的两个守卫杀了，结界不消失。** 结界后面是 Take Them Down! 要杀的 Agathelos the Raging。按副本脚本，两个 Death's Head Ward Keeper（4625）死时各通知副本一次，数到 2 就打开结界。但守卫的智能脚本带着"只在普通难度生效"的标记，而核心判断难度时把编号算错了一位，普通 5 人本里这段脚本根本没加载。这是全服性质的问题，影响大约 650 种副本 NPC，写在[《全局修复》2.28](/Build-a-MoP-Server-2-Global-Fixes/#228-副本里一半的脚本按错了难度在跑)。顺带把剃刀沼泽的副本脚本改成会保存"死了几个守卫"，以前服务器一重启计数就归零，结界就再也打不开了。

玩家当时那个副本里，两个守卫已经死了但没计上数，所以重启时清掉了他们的复活记录，让他们重新出现，再杀一次。

文件 `sql-custom/2026_12_10_01_rfk_auld_stonespire_map.sql`，备份 `backup/rfk_wrong_map_20261210.tsv`；C++ 改动见《全局修复》2.28。已重启生效，游戏里实测通过：交了 Feeling Thorny，结界打开，Agathelos 也打掉了。

## 第四章　石爪山

这一章是玩家（狼人猎人）在石爪山做联盟任务时报告的问题。石爪山大地图变迁后的区域原本几乎没有刷怪，11 月 26 日已经按 TDB 批量补过刷新点（见[《全局修复》2.20](/Build-a-MoP-Server-2-Global-Fixes/#220-补刷新点凄凉之地费伍德森林安戈洛环形山石爪山)），这里是补完以后实际玩下来还坏着的地方。十节都已在游戏里实测通过。

### 4.1 The Only Way Down is in a Body Bag：炮点不了，指挥官从天上掉下来

**任务：** 25614 The Only Way Down is in a Body Bag（Kalen Trueshot 给），杀 8 个 Warsong Wing Commander（40942）。原版玩法是用 Gnombus 的狙击炮把天上的风骑打下来，兽人跳伞落地后再打死。

**情况：** Kalen 旁边的狙击炮（32254）点不了。指挥官在玩家走近时会从天上往下掉，有的掉到接近地面就悬停，打不到。
- 狙击炮是载具（Vehicle 299），但没有点击上车的设置，也没有任何炮击技能。TrinityCore 4.4.2 一样，客户端数据里也找不到原版用的技能。
- 50 个指挥官是 11 月 26 日按 TDB 批量补石爪山时加进来的（guid 9207809–9207858），刷在离地 10–178 码（中位 108 码）的空中，附加数据带"飞行"动画层（AnimTier 3），但模板本身不能飞（InhabitType 3），风骑（34833）一个刷新点都没有。客户端看到它们被激活后受重力往下掉，服务器却仍认为它们在空中原位，两边对不上，所以有的悬在地面附近打不到。

**修法（用户决定，替代方案）：** 不重建炮的玩法。把 50 个指挥官挪到正下方的地面（导航网格高度，坡上 4 个用地形高度，poscheck 全部通过），去掉飞行动画层。任务变成在山谷里打 8 个地面上的指挥官（25–26 级）。

文件 `sql-custom/2026_11_27_10_wing_commanders_on_ground.sql`，备份 `backup/wing_commanders_40942_20261127.tsv`。已重启生效，游戏里实测通过。

### 4.2 Don't Look Them in the Eyes：兽人脚下的矿石捡不起来

**任务：** 25642 Don't Look Them in the Eyes，在 Windshear Mine 从 Krom'gar 兽人手里抢 10 份 Azure Iron Ore（55174）。

**情况：** 每个兽人脚下有一块矿石，兽人能打死，矿石点不了。脚下那块其实是一个只做样子的 NPC（40995 Azure Iron Ore，不可选中）。真正能捡的是物体 203132（打开即得，100% 掉落），它没有刷新点（TDB 也没有）：原版由 Krom'gar Peon（40904）一进入战斗就把矿石扔向玩家，76565 Throw Iron Ore → 投射物 76566 落地时召出 203132。我们的兽人没有任何脚本，所以矿石从来不会出现。

**修法：** 照 TrinityCore 4.4.2 给 40904 加"进入战斗时对攻击者施放 76565"。TDB 的第二条（76576 Clear Summoned Ore，清理兽人周围的矿石物体）没加，因为近战时可能把刚扔出来的矿石也清掉；召出来的矿石到时间会自己消失。

文件 `sql-custom/2026_11_27_11_dont_look_them_in_the_eyes.sql`。已重启生效，游戏里实测通过。

### 4.3 They Put the Assass in... Never Mind：矿洞里只有一个刺客

**任务：** 25806 They Put the Assass in... Never Mind（Lieutenant Paulson 给），在 Windshear Mine 里戴上红外护目镜（56014），杀 12 个潜行的 Krom'gar Assassin（41291）。

**情况：** 整个世界只有 1 个刺客刷新点（在矿洞入口附近），2 分钟复活一次，杀 12 个要干等二十多分钟。TrinityCore 4.4.2 也只有这同一个点，没法照抄。护目镜本身没问题（使用后获得大范围潜行侦测）。另外刺客没有战斗脚本，只会普通攻击。

**修法：** 沿整条矿道（入口到深处、上下几层）在 15 个 Frightened Miner 旁边约 4 码处各加 1 个刺客，加上原来那个共 16 个，复活时间仍是 2 分钟。位置用 vmapcheck 取洞内地面高度，poscheck 全部通过。顺带照 TDB 补上刺客的脚本：影袭、剔骨，复活或脱战后重新潜行。

文件 `sql-custom/2026_12_02_01_assassin_in_never_mind.sql`，备份 `backup/assassin_in_never_mind_20261202.tsv`。已重启生效，游戏里实测通过。

### 4.4 Grundig Darkcloud, Chieftain of the Grimtotem：交任务的酋长是红名

**任务：** 25846 Grundig Darkcloud, Chieftain of the Grimtotem（Force Commander Valen 给），把 Alliance Weapon Crates 送到 Grimtotem Post，交给酋长 Grundig Darkcloud（11858）。

**情况：** Grundig 头上没有交任务的标记，整个营地的牛头人全是红名。营地里的 Grimtotem（包括 Grundig）用的阵营模板是 2266：对所有玩家敌对，而且 Grimtotem 没有声望条，没法靠刷声望变友好。原版是靠一个"强制友好"光环（77521 Force Reaction: Grimtotem Friendly），客户端里有这个法术，但我们的数据库和 TrinityCore 4.4.2 都没有任何地方给玩家挂上它。结果任务交不了，Grundig 后面的 Grimtotem Supremacy、Downfall、Dances with Grimtotem 也全部接不到。

**修法：** 联盟角色接了 25846 以后（含已完成、已交），只要在石爪山范围内就自动获得这个光环，营地变友好。剧情上，链尾的 25851 说"联盟可以在我们的领地自由通行"，所以之后一直保持友好。光环只在石爪山生效：千针石林那些 Grimtotem，以及联盟任务 27323 要杀的另一个 Grundig，仍然是敌对的。

文件 `sql-custom/2026_12_02_02_grimtotem_post_friendly.sql`。已重启生效，游戏里实测通过。

### 4.5 Grimtotem Supremacy：武器箱扔出去不计数，牛头人和部落兵面对面不打

**任务：** 25847 Grimtotem Supremacy（Grundig Darkcloud 给），在 Greatwood Vale 把 Alliance Weapon Crate（56069）扔给正在和部落交战的 Grimtotem，武装 12 个。

**情况：** 箱子能扔，任务不计数。谷里的 Grimtotem 和 Krom'gar Marauder 面对面站着，并没有在打。
- 箱子的法术（77526 Throw Alliance Weapon Crate）只是一个空效果，要有脚本接住才有作用，但我们的数据库和 TrinityCore 4.4.2 都没有这段脚本，扔出去什么都不会发生。客户端里有配套的 77527 Renewed Fervor!（被武装的牛头人变大、伤害提高），可见原版是"扔中 → 牛头人变强 → 计数"。
- 双方是按交战的样子成对摆放的（约 80 个 Grimtotem 在 6 码内有一个部落兵对手），阵营也互相敌对，但没有让它们开打的脚本。核心里 NPC 之间的主动攻击只在有单位移动时才会检查，原地刷新的两边永远不会自己打起来。

**修法（用户选：让它们真打起来）：**
- 不在战斗时，Grimtotem 每隔几秒去打 8 码内最近的部落兵。
- 只有 NPC 互打时，任何一方被对面打到 50% 血以下，就加回 40% 的血，所以这场仗一直打下去，谁也不会死。一旦玩家（或宠物）打了其中一个，它就不再回血，可以正常杀死。这样部落兵仍然可以当 26067 Jin'Zil's Blessing 的击杀目标。
- 箱子只对正在战斗的 Grimtotem 有效，扔的人要有 25847 这个任务。扔中后计 1 次，牛头人获得 Renewed Fervor；已经被武装过的牛头人不会重复计数。

"有没有玩家参与"本来想用核心的 `UNIT_STATE_ATTACK_PLAYER` 判断，查下来它只在 PvP 时设置，用不了，所以改用 SmartAI 的阶段：只被 NPC 打时在阶段 1（会回血），受到其他来源的伤害就进阶段 2（不回血），脱战复位。

文件 `sql-custom/2026_12_02_03_grimtotem_supremacy.sql`，备份 `backup/grimtotem_supremacy_20261202.tsv`。已重启生效，游戏里实测通过。

### 4.6 Downfall：杀了 Vol'tar 任务不计数

**任务：** 25848 Downfall（Grundig Darkcloud 给），到 Camp Aparaje 废墟杀掉部落的四个将军，拿回 Insignia of the Horde General（56080）。

**情况：** 废墟里只有 General Vol'tar 一个将军，杀掉后什么都没发生，任务不计数。
- 徽记只能从 Horde General's Chest（203281）里拿到（100% 掉落），但这个箱子没有刷新点。客户端里有召唤它的法术（77530 Drop Horde General's Chest），可是没有任何东西会施放这个法术。
- 任务文本里的四个将军（Vol'tar、Salaman、Vaurajo，以及 mag'har 的 Glubgok）只有 Vol'tar 有刷新点。Vaurajo 和 Glubgok 连模板都不完整（等级 0、阵营是友好）。TrinityCore 4.4.2 也一样。
- 原版具体怎么出场查不到（Wowhead 的评论抓不下来），只能按任务文本重建。

**修法（用户选：依次出场）：**
- 杀死 Vol'tar 后，Salaman 从旁边冲出来攻击玩家；杀了 Salaman 出 Vaurajo，再出 Glubgok。
- 每个将军脱战 2 分钟后消失，之后要从 Vol'tar 重新开始。
- 杀死 Glubgok 后，尸体旁会掉出 Horde General's Chest，打开就能拿到徽记。
- 补全了 Vaurajo 和 Glubgok 的模板（30 级、Krom'gar 阵营，伤害按 Vol'tar），四个将军都照 TDB 加上了战斗技能。

第一版的箱子掉出来了但点不了：当时是用 SmartAI 的"召唤物件"直接召出箱子，而核心会把这样召出来的物件挂在召唤者（Glubgok）名下，客户端不让玩家使用属于别人的物件（跟别人的鱼漂点不了是一个道理）。改成 Glubgok 死的时候施放原版法术 77530，它是"无主召唤"（`SUMMON_OBJECT_WILD`），箱子不属于任何人；被打开拿完东西后，核心会自动删掉法术召唤出来的物件，不会越堆越多。死掉的 NPC 也能放出这个法术，因为它是触发施法。以后要放给玩家点的物件，都不能用 SmartAI 从生物身上召唤。

文件 `sql-custom/2026_12_02_04_downfall_generals.sql`、`sql-custom/2026_12_02_05_downfall_chest_wild.sql`，备份 `backup/downfall_generals_20261202.tsv`。已重启生效，游戏里实测通过。

### 4.7 Save the Children!：角鹰兽召出来骑不上，德鲁伊救不了

**任务：** 25889 Save the Children!（Master Thal'darah 给，在 Thal'darah Overlook），用 Thal'darah's Hippogryph Whistle（56168）召唤角鹰兽，到山谷底的 Thal'darah Grove 救 5 个 Helpless Young Druid（41528），送回山顶的角鹰兽驿站。

**情况：** 德鲁伊看得到，哨子也能用，召出一只角鹰兽，然后什么都做不了，任务不计数。

客户端法术数据里整套玩法其实都在：
- 哨子 77631 以"载具"方式召出角鹰兽 41529，并让玩家施放 77630 Thal'darah Hippogryph Commander 坐上驾驶位。
- 77628 Rescue Young Druid：对 5 码内最近的德鲁伊施放，是一个"脚本效果"，参数是 43671 Ride Vehicle（让德鲁伊上载具）。
- 77629 Drop Off Young Druid：要求附近有法术焦点 1669；效果一是脚本效果，效果二给载具的主人记 1 个 41528。

但服务器这边缺了三样，TrinityCore 4.4.2 也一样缺：
- 41529 没有载具编号，也没有技能栏，召出来只是个空壳，玩家骑不上去。
- 77628、77629 的脚本效果，核心里没有处理。
- 焦点 1669 对应的物体 203308 Thal'darah Hippogryph Station，我们库里连模板都没有；TDB 有模板，但没有刷新点。

**修法：**
- 41529 设成载具 826，技能栏 1 是 77628 接人，2 是 77629 放人。原版用的载具编号查不到，826 是从 `Vehicle.dbc` 里挑的：没有被别的生物用过、属于 Cataclysm 那一段编号、一个驾驶位（挂点 21）加一个后座。
- C++（`scripts/Spells/spell_quest.cpp`）写了三个法术脚本：
  - 77628：后座空着才能用；被选中的德鲁伊去掉蜷缩恐惧的动作，坐上后座。
  - 77629：后座有德鲁伊才能用；德鲁伊下来，4 秒后消失（2 分钟后在林地原地刷新），计数由法术自己的效果二给。所以一趟只能带一个，要来回 5 趟。
  - 77630：玩家坐上后，给角鹰兽加飞行（52211 Flight，飞行速度 +280%）；玩家下来时，后座的德鲁伊下来消失，角鹰兽也消失。
- 77628 加目标条件，只能选 41528。
- 补上物体模板 203308（法术焦点 1669，半径 20 码），刷在驿站的飞行管理员 Teloren 那里（2147.1, 1535.2, 341.3）。

上了载具的角鹰兽由玩家控制时，核心会把它的 AI 换成"被附身"的 AI，SmartAI 脚本不会运行，所以这几步只能写成 C++ 法术脚本。

**第一版能骑、能接人，但飞不起来。** 原因是飞行加得太早：77630 的光环一挂上就加了 52211，可玩家真正接管载具要等上车事件执行完，晚几百毫秒。在那之前，"可以飞"只会作为普通 NPC 的移动广播发出去；核心只有在单位已经由玩家控制时，才会把 `SMSG_MOVE_SET_CAN_FLY` 发给控制它的客户端。所以驾驶者的客户端从来没收到过。改成玩家接管后再加：每 300 毫秒检查一次，最多等 6 秒。以后给玩家操控的载具加飞行、加速度这类效果，都要等接管之后。

文件 `sql-custom/2026_12_04_01_save_the_children_hippogryph.sql`，补丁脚本 `tools/patch_save_the_children.py`、`tools/patch_save_the_children_fly.py`，备份 `backup/spell_quest.cpp.bak-20261204-stc`、`backup/spell_quest.cpp.bak-20261204-stc-v1`、`backup/save_the_children_41529_20261204.tsv`，回滚镜像 `skyfire548:pre-stc-20261204`。已重启生效，游戏里确认能飞、能载人，任务正常计数。

### 4.8 Schemin' That Sabotage：油泵控制器用了没反应，油泵埋在地下

**任务：** 25878 Schemin' That Sabotage（Scout Mistress Yvonia 给），用 Goblin Pump Controller（56140）炸掉 4 个 Goblin Oil Pump（41475）。

**情况：** 对着油泵使用控制器，什么都不发生。
- 控制器的法术 77585 Pump Overload 选的是"附近指定生物"，要靠条件表告诉它找哪种生物。我们库里没有这条条件，法术找不到目标。
- 油泵本身也没有被击中后的脚本。

TrinityCore 4.4.2 这两样都有。

**修法：** 照 TDB 补上：
- 77585 只能以 Oil Pump 为目标。
- 油泵被击中后先放两次爆炸效果（77586、77587），约 6 秒后炸开，击退附近的人（77588），给使用者记 1 个，然后消失，2 分钟后重新出现。

**补充：** 能炸了以后，玩家发现有些油泵一半埋在地下。11 个油泵的刷新点和 TDB 完全一样，平时用的 `poscheck` 只报了 2 个有问题：它取的是最近的地形网格点（约 4.2 码一个），在坡上会估低。新写了 `tools/terrain_interp.py`，按核心自己的算法（V9/V8 网格三角形插值）精确算地面高度，结果 11 个里有 7 个比地面低 0.3–1.9 码，附近也没有可以站的模型。把这 7 个的高度改成了地面高度。

文件 `sql-custom/2026_12_04_02_schemin_that_sabotage.sql`、`sql-custom/2026_12_04_03_oil_pumps_on_ground.sql`，备份 `backup/schemin_that_sabotage_41475_20261204.tsv`、`backup/oil_pump_41475_z_20261204.tsv`。已重启生效，游戏里确认能炸、能计数，绕湖飞了一圈，油泵都在地面上。

### 4.9 Arcane Legacy：扔出 Highborne Prison 不计数

**任务：** 25766 Arcane Legacy（Arcanist Valdurian 给），到 Ruins of Eldre'thar 用 Highborne Prison（55972）束缚 5 个 Highborne 灵魂（Bound Highborne Spirit，41232）。

**情况：** 扔了不计数。

原版玩法（warcraft.wiki.gg）：把监牢扔向废墟里的 Highborne，它会死掉，变成被束缚的灵魂（计数）或暴怒的灵魂（敌对，会主动攻击）。法术链是：77306 投出，77307 在落点召出陷阱物体 203217，陷阱再放 77303（秒杀加一个脚本效果）。
- 这个脚本效果核心里没有处理，TrinityCore 4.4.2 也没有。
- 两种灵魂的模板都是 1 级、中立的占位数据。它们本来就是召出来的，没有刷新点也正常。

**修法：**
- C++（`spell_stonetalon_highborne_prison`，挂在 77307）：不再召出陷阱物体，因为它的法术后面什么都没接，放出来结果说不准。改成在落点 6 码内找最近的、活着的 Highborne（Charlatan 34931、Sorcerer 34932、Citizen 34938、Lass 34945），由玩家击杀：
  - 一半几率变成被束缚的灵魂：出现 8 秒，说一句话，计 1。
  - 另一半变成暴怒的灵魂，攻击玩家。
  - 原版几率查不到，一半对一半是我定的，玩下来觉得合适，保留。
- 暴怒的灵魂 41231：26–27 级、敌对，照 TDB 加精神鞭笞。
- 被束缚的灵魂 41232：26 级，出现时随机说一句话（台词取自 warcraft.wiki.gg）。

文件 `sql-custom/2026_12_04_04_arcane_legacy.sql`，补丁脚本 `tools/patch_arcane_legacy.py`，备份 `backup/spell_quest.cpp.bak-20261204-arcane`、`backup/arcane_legacy_41231_41232_20261204.tsv`，回滚镜像 `skyfire548:pre-arcane-20261204`。已重启生效，游戏里确认两种灵魂都会出现，被束缚的灵魂会计数，任务完成。

### 4.10 Rumble in the Lumber... Mill：找不到 Warlord Roktrog，没有钥匙

**任务：** 25669 Rumble in the Lumber... Mill（Huntress Illiona 给，她关在 Krom'gar 锯木厂的笼子 203171 里），杀掉 Warlord Roktrog（41063），用他身上的 Huntress Illiona's Cage Key（55213）放出 Illiona。

**情况：** 到处找不到掉钥匙的怪。
- Roktrog 的模板是 1 级、中立的占位数据，没有刷新点，也没有掉落。
- 所以钥匙从任何地方都拿不到。钥匙本身没问题：它的开锁法术 76762 正好对应笼子的锁 1885。
- 笼子没有脚本，就算打开了也不会计数。

TrinityCore 4.4.2 只有 Roktrog 的战斗脚本，同样没有刷新点、掉落和计数。

**修法（重建）：**
- Roktrog 改成 27 级（和任务同级），属于 Krom'gar 阵营，照 TDB 加冲锋、战斗怒吼、旋风斩。钥匙 100% 掉落（任务物品）。
- 在锯木厂建筑里、笼子西边 8 码的地板上刷 1 个，面朝笼子，2 分钟复活。地板高度用 vmapcheck 取，poscheck 通过。原版位置查不到，这个位置是我定的。
- 笼子加脚本：用钥匙打开时，给开笼的人记"Huntress Illiona Freed"，3 秒后 Illiona 消失，2 分钟后重新出现在笼子里。

**第一版笼子打开了但不计数**，是我写错了：物体的 SmartAI 类型名要写 `SmartGameObjectAI`，我写成了生物用的 `SmartAI`。核心找不到叫这个名字的物体 AI，就换成了空 AI，脚本根本没加载。库里另外 146 个物体脚本都写对了。

文件 `sql-custom/2026_12_04_05_rumble_in_the_lumber_mill.sql`，备份 `backup/rumble_lumber_mill_20261204.tsv`。已重启生效，游戏里确认：杀 Roktrog 拿钥匙、开笼计数，任务完成。

## 第五章　千针石林

这一章是玩家（狼人德鲁伊）在千针石林做任务时报告的问题。两节都已在游戏里实测通过。

### 5.1 Freezing the Pipes：两根管子冻完就显示完成，NPC 却不收

**任务：** 28047 Freezing the Pipes（Brivelthwerp 给，沉没的挖掘场），用 I-Scream Cryocannon（62912）把洞里的四根管子冻住。

**情况：** 冻完第二根，任务日志就显示"完成"，回去 Brivelthwerp 却交不了；后来找到第三根能计数，第四根打了不计数。

- 服务器这边一直要求四根都冻上才算完成，查角色的任务进度只有前两根。客户端提前显示"完成"只是显示问题，不影响判断。
- 冷冻炮（法术 88452）的做法是：在身前 15 码处取一个点，找这个点 15 码范围内的管子感应点（47423–47426，每根管子 2–3 个，上下排开）。第四根的感应点卡在洞穴两层地面之间，视线判定被地面挡住，怎么打都不计数。第三根的感应点也在地面以下，只是有的站位能打到。
- 冻第三、四根时客户端显示 2/1：一炮同时打中同一根管子上的两个感应点，客户端把两条"+1"都加上了。服务器只记一次，不影响交任务。

**修法：** 让这个法术忽略视线（`disables` 加 88452，标记 64），和[《新手村》矮人章节里的灭火任务](/Build-a-MoP-Server-3-Starter-Zones/#26078-extinguish-the-fires大部分火点扑不灭)做法一样。热加载，没有重启。

文件 `sql-custom/2026_12_10_02_freezing_the_pipes_los.sql`。游戏里实测通过：第四根计数，任务交掉了。

### 5.2 We All Scream for Ice Cream... and then Die!：水里的尸体点不了

**任务：** 28051 We All Scream for Ice Cream... and then Die!（同样是 Brivelthwerp 给）：潜到水里，把拖船的钩子挂到 10 具员工尸体（Dead Employee，47446）上。

**情况：** 尸体漂在水里，点了没有反应。这些尸体既没有点击配置，也没有任何脚本，TDB 4.4.2 里一样没有。客户端里有现成的法术 88478 "Hook Dead Employee"，就是挂钩子用的。

**修法：**
- 尸体加上点击：接了任务、还没完成时可以点，点了玩家对尸体放 88478。
- 尸体被这个法术打中就给点的人记一具，1.5 秒后消失（算是被拉走了）。原版是尸体被慢慢拖回岸边，那段动画没做。
- 刷新时间按用户要求从 2 分钟改成 10 秒。实际刷新还要加上尸体停留时间，见[《全局修复》2.25](/Build-a-MoP-Server-2-Global-Fixes/#225-任务物品刷新太慢地上的任务物品统一-5-秒刷新) 末尾的说明。
- 吸取了上一节的教训，先查了尸体有没有叠在一起：25 具两两相距都超过 8 码，不会一次点击记两次。

文件 `sql-custom/2026_12_10_03_ice_cream_dead_employees.sql`，备份 `backup/ice_cream_pipes_20261210.tsv`。NPC 模板改了点击标记，重启后生效。游戏里实测通过，任务交掉了。
