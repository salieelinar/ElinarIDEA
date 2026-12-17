# 多种配方怎样同时加工

2026-12-16 · GTNH 2.9.2 和附加模组源码调研 · 延续 [分区输入与装配线防串配方](partitioned-input.md)

**判断标准**　A 要跑很多轮，B 只要一轮。需要分别看 B 能否在 A 的第一轮结束前开工、短配方能否提前交货、空出来的位置能否马上接 C，以及 A 的剩余订单会不会占满所有位置。

| 机器或机制 | 一轮能处理不同配方 | 进度和完成方式 | 可借鉴的部分 |
|---|---|---|---|
| GT 通用多方块 | 通常一条 | 本轮结束再选下一条 | 现有单配方并行、超频、保护 |
| GTNL 大型装配线 | 可以，多个输入空间分摊总并行 | 各自算成本，整批一起完成 | 按槽收集任务，共享功率预算 |
| GTNL 化工复合体、极限压缩装置等无线机型 | 无线模式可多次选方 | 基类将各次时间相加、合并输出 | 一次开工接受多条加工请求 |
| GTNL 大明科技 | 无线模式可跨配方池 | 多次查找，整批统一设为 1 tick | 快速合并短任务 |
| TST 瓶中混沌 | 不同加工组可以独立运行 | 每组独立进度、交付与重试 | 与分区思路最接近 |
| TST 多执行核心机器 | 空闲核心可分别查找配方 | 各核心独立计时，完成后交主机汇总 | 空闲位置再次接单 |
| GTNH 太空泵、123 科技 T4 太空泵 | 有多个配方位置 | 各位置单算并行，统一输出 | 区分可同时加工几种和每种能做几份 |

## 1. 为什么普通机器容易让 B 一直等

GT5U 的 [doCheckRecipe](https://github.com/GTNewHorizons/GT5-Unofficial/blob/5.09.54.277/src/main/java/gregtech/api/metatileentity/implementations/MTEMultiBlockBase.java#L1191-L1234) 遍历输入总成，遇到首个成功的样板空间就返回。[runMachine](https://github.com/GTNewHorizons/GT5-Unofficial/blob/5.09.54.277/src/main/java/gregtech/api/metatileentity/implementations/MTEMultiBlockBase.java#L836-L897) 在本轮结束后重新发起检查。若每次检查时 A 排在前面、仍然有材料且条件满足，就可能连续多轮选中 A。换顺序、缺料或其他限制都可能改变结果。机器不必预先知道 AE 的整笔订单就会出现这种现象。

这包含两个可独立解决的问题。轮询能解决 A 连续占用的问题，但只有一套进度时，B 仍须等当前轮结束。多套进度允许提前开工，若所有位置都继续分给 A，B 也可能长期等待。

## 2. GTNL 的三种做法

**大型装配线。** 先[收集有料的样板空间及常规输入](https://github.com/GTNotLeisure/GT-Not-Leisure/blob/73cf3c3ebefdbb0e21cef9efeb92326538789535/src/main/java/com/science/gtnl/common/machine/multiblock/GrandAssemblyLine.java#L269-L316)，再[逐个匹配，每个空间最多选一条](https://github.com/GTNotLeisure/GT-Not-Leisure/blob/73cf3c3ebefdbb0e21cef9efeb92326538789535/src/main/java/com/science/gtnl/common/machine/multiblock/GrandAssemblyLine.java#L345-L457)。选中一条后从剩余总并行里扣除本条的份数。后面的空间仍可参与同批。第一个空间如果用光总并行，后面就要等。配方以无序方式匹配，冲突时有[额外编程电路的分配逻辑](https://github.com/GTNotLeisure/GT-Not-Leisure/blob/73cf3c3ebefdbb0e21cef9efeb92326538789535/src/main/java/com/science/gtnl/common/recipe/gtnl/GrandAssemblyLineSpecialRecipes.java#L73-L98)。终极机器应保留 [#27702 流程图](https://github.com/user-attachments/assets/17e8c36f-f3f1-4181-adf0-e8cc839cc2f1) 中的产物约束、装配线顺序和不跨槽扣料。

大型装配线的 RecipeTask 只在本次选方期间存在。[汇总结算](https://github.com/GTNotLeisure/GT-Not-Leisure/blob/73cf3c3ebefdbb0e21cef9efeb92326538789535/src/main/java/com/science/gtnl/common/machine/multiblock/GrandAssemblyLine.java#L543-L571) 后只有一个总时长和一份输出。无线模式按[总能量除以总功率](https://github.com/GTNotLeisure/GT-Not-Leisure/blob/73cf3c3ebefdbb0e21cef9efeb92326538789535/src/main/java/com/science/gtnl/common/machine/multiblock/GrandAssemblyLineOverclockTool.java#L167-L196)求加权时长，有线模式再按可用功率和整数取整调整。举例，若最终两条任务的总功率一样，时长分别是 100 和 10 tick，无线结算为 55 tick，两者一起交付。这里的数字是按公式举例。

**无线多方块基类。** [化工复合体](https://github.com/GTNotLeisure/GT-Not-Leisure/blob/73cf3c3ebefdbb0e21cef9efeb92326538789535/src/main/java/com/science/gtnl/common/machine/multiblock/wireless/ChemicalComplex.java#L36-L46)、[极限压缩装置](https://github.com/GTNotLeisure/GT-Not-Leisure/blob/73cf3c3ebefdbb0e21cef9efeb92326538789535/src/main/java/com/science/gtnl/common/machine/multiblock/wireless/ExtremeCompressor.java#L45-L55) 使用[无线基类](https://github.com/GTNotLeisure/GT-Not-Leisure/blob/73cf3c3ebefdbb0e21cef9efeb92326538789535/src/main/java/com/science/gtnl/common/machine/multiMachineBase/WirelessEnergyMultiMachineBase.java#L149-L210)。它在一次开工检查里多次选方，沿用一份剩余并行额度，合并物品与流体输出，累加加工时间。若两次各为 100 和 10 tick，这条路径就是 110 tick。子类可覆盖。循环上限并不保证处理同样数量的不同配方。

**大明科技。** 通过[模式和电路选择配方池](https://github.com/GTNotLeisure/GT-Not-Leisure/blob/73cf3c3ebefdbb0e21cef9efeb92326538789535/src/main/java/com/science/gtnl/common/machine/multiblock/wireless/NineIndustrialMultiMachine.java#L224-L244)，无线模式下[反复检查并合并输出，最后设置 1 tick](https://github.com/GTNotLeisure/GT-Not-Leisure/blob/73cf3c3ebefdbb0e21cef9efeb92326538789535/src/main/java/com/science/gtnl/common/machine/multiblock/wireless/NineIndustrialMultiMachine.java#L320-L393)。这是一个适合研究大量短任务的例子。普通有线模式有另一条路径。批处理还会修改输出数量，不能据此估算正常配方的产能。

## 3. 最接近分区需求的两种 TST 机制

**瓶中混沌。** [标准结构](https://github.com/Nxer/Twist-Space-Technology-Mod/blob/0.8.6/src/main/java/com/Nxer/TwistSpaceTechnology/common/modularizedMachine/bottledChaos/BottledChaosStandardStructure.java#L130-L138) 的加工组上限为 [15](https://github.com/Nxer/Twist-Space-Technology-Mod/blob/0.8.6/src/main/java/com/Nxer/TwistSpaceTechnology/common/modularizedMachine/bottledChaos/BottledChaosMachineBase.java#L124-L134)，[原型结构](https://github.com/Nxer/Twist-Space-Technology-Mod/blob/0.8.6/src/main/java/com/Nxer/TwistSpaceTechnology/common/modularizedMachine/bottledChaos/BottledChaosPrototypeStructure.java#L119-L127) 上限为 5，实际凭证仓数量受并行控制器等级限制。每组持有一份[加工状态](https://github.com/Nxer/Twist-Space-Technology-Mod/blob/0.8.6/src/main/java/com/Nxer/TwistSpaceTechnology/common/modularizedMachine/bottledChaos/processing/BottledChaosThread.java#L69-L85)，保存路线凭证、耗时、功耗、并行和结果。主机能在其他组仍忙时[检查空闲组](https://github.com/Nxer/Twist-Space-Technology-Mod/blob/0.8.6/src/main/java/com/Nxer/TwistSpaceTechnology/common/modularizedMachine/bottledChaos/BottledChaosMachineBase.java#L868-L902)，并在[每 tick 运行逻辑](https://github.com/Nxer/Twist-Space-Technology-Mod/blob/0.8.6/src/main/java/com/Nxer/TwistSpaceTechnology/common/modularizedMachine/bottledChaos/BottledChaosMachineBase.java#L1555-L1651) 里汇总本 tick 需要的功率、推进各组、分别交货。在普通路径下，有组完成就可以再次检查新任务，另有每 20 tick 检查和开机检查。集中供电另有轮次规则。

它使用路线凭证和加工组专属输入，还支持共享输入。相同凭证共享一组输入时有[互斥规则](https://github.com/Nxer/Twist-Space-Technology-Mod/blob/0.8.6/src/main/java/com/Nxer/TwistSpaceTechnology/common/modularizedMachine/bottledChaos/BottledChaosMachineBase.java#L780-L807)。输出受阻会保留成品并延迟重试，未解决的堵塞还可能阻止其他组的新任务搜索。终极机器可以采用独立任务状态，按样板槽隔离消耗品，并让输出受阻的任务只暂停自身。本机 TST 配置的无线固定时间为 5 秒。15 组和这套时长仅说明调度可行，不能作为每秒千种配方的性能证据。

**多执行核心。** [大型中子振荡器](https://github.com/Nxer/Twist-Space-Technology-Mod/blob/0.8.6/src/main/java/com/Nxer/TwistSpaceTechnology/common/modularizedMachine/MM_LargeNeutronOscillator.java#L50-L57)、[超维度物质等离子锻炉原型机 MK-II](https://github.com/Nxer/Twist-Space-Technology-Mod/blob/0.8.6/src/main/java/com/Nxer/TwistSpaceTechnology/common/modularizedMachine/MM_DimensionallyTranscendentMatterPlasmaForgePrototypeMK2.java#L65-L72)、[不可视之触原型机 MK-II](https://github.com/Nxer/Twist-Space-Technology-Mod/blob/0.8.6/src/main/java/com/Nxer/TwistSpaceTechnology/common/modularizedMachine/MM_IndistinctTentaclePrototypeMK2.java#L80-L87) 使用多核心框架。主机[给空闲核心分别查找配方](https://github.com/Nxer/Twist-Space-Technology-Mod/blob/0.8.6/src/main/java/com/Nxer/TwistSpaceTechnology/common/modularizedMachine/ModularizedMachineLogic/MultiExecutionCoreMachineBase.java#L767-L879)，核心[自行计时并在完成时通知主机继续接单](https://github.com/Nxer/Twist-Space-Technology-Mod/blob/0.8.6/src/main/java/com/Nxer/TwistSpaceTechnology/common/modularizedMachine/modularHatches/ExecutionCores/ExecutionCoreBase.java#L139-L182)。成品先合入主机输出，回到 AE 的时间还取决于主机输出周期。不可视之触 MK-II 只用完美核心的调度路径，[整机模式决定配方池](https://github.com/Nxer/Twist-Space-Technology-Mod/blob/0.8.6/src/main/java/com/Nxer/TwistSpaceTechnology/common/modularizedMachine/MM_IndistinctTentaclePrototypeMK2.java#L253-L270)。多个核心也可能重复选中同一条热门配方。

这里的“线程”或“核心”指由游戏 tick 推进的独立任务状态，不要求给每条配方创建 Java 线程。

## 4. 整合包中已有的双重并行指标

GTNH 的[太空泵 T3](https://github.com/GTNewHorizons/GT5-Unofficial/blob/5.09.54.277/src/main/java/gtnhintergalactic/tile/multi/elevatormodules/TileEntityModulePump.java#L581-L596) 将 4 种配方与每种 64 并行分开设置。[123 科技 T4](https://github.com/CallmeSHaobe/123Technology/blob/e1cb6fe2efc9073cf8539aea705cdc493bd6e56f/src/main/java/com/newmaa/othtech/machine/OTETileEntityModulePumpT4.java#L101-L114) 分别为 5 和 123,123。它们都为每个位置单独计算本次份数，再[统一交付](https://github.com/CallmeSHaobe/123Technology/blob/e1cb6fe2efc9073cf8539aea705cdc493bd6e56f/src/main/java/com/newmaa/othtech/machine/OTETileEntityModulePumpT4.java#L223-L281)。适合参考控制面板的两个独立数值。这是专用流体生产，不能直接用来证明通用 GT 配方吞吐。

## 5. 给终极机器的建议与验收

1. **分区先定工艺。** 输入总成的位置或标注选择配方池。AE 推料只唤醒对应样板槽。按声明产物和本槽材料选方，保留原图的失败分支。
2. **第一轮先让各个等待的槽得到机会。** 先给每个可执行槽分一份或一小批，再按剩余功率补并行。用可轮转的起点，别每次都从第一格开始。其他槽都空闲时允许 A 吃满余量。有新任务到来时，可限制 A 下一轮的份额。
3. **分开管理不同配方的进度与单个配方的并行数。** 长任务独立计时，短任务完成后可以提前出货，释放的位置可以接新单。把同一 tick 到期的结果集中提交，保留每笔任务的归属和未交付数量。
4. **避免每次重新扫描和复制。** GTNL 的[样板查找](https://github.com/GTNotLeisure/GT-Not-Leisure/blob/73cf3c3ebefdbb0e21cef9efeb92326538789535/src/main/java/com/science/gtnl/common/machine/multiMachineBase/MultiMachineBase.java#L1175-L1200) 每次从迭代器起点查找。GTNLLib 1.1.11 的 MathUtils.mergeArray 在两个非空数组合并时先复制旧数组，再追加新内容。假定一批 1,000 条任务、每条追加一个独立输出，反复合并要复制 499,500 个旧元素引用。考虑维护待处理槽队列、可增长结果列表，最后一次性提交。这是复杂度推算，未做耗时测试。

**验收场景**　先给 A 足够跑一百轮的材料，每轮 100 tick。等它开工后再送一份 10 tick 的 B。先在有空闲执行位置和功率的条件下确认 B 可以在 A 第一轮结束前交货，且 B 的位置能立刻接 C。再将执行位置缩到一个，验证 B 至迟能在 A 下一轮抢占资源前获得机会。最后把两条配方换成同档量子输入与输出总线，交叉上料，验证没有混料和错产物。

**核对范围**　研究对应本机 GTNH 2.9.2 中的 GT5U 5.09.54.277、GTNL 开发包 73cf3c3e、GTNLLib 1.1.11、TST 0.8.6、OTHTechnology 2.2.1.4。查阅了对应源文件，并从本地 JAR 复核了大型装配线、无线基类、瓶中混沌和 T4 太空泵等关键逻辑或常量。123 科技源码为本地 e1cb6fe 快照。未启动游戏，未测 TPS 或产能。
