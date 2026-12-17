# 终极机器的分区输入与装配线防串配方

2026-12-16 · 根据 [GTNH #27702](https://github.com/GTNewHorizons/GT-New-Horizons-Modpack/issues/27702)、[原始流程图](https://github.com/user-attachments/assets/17e8c36f-f3f1-4181-adf0-e8cc839cc2f1) 和后续分区说明整理。仅研究，未实现。

**总成的位置或标注确定工艺，样板声明确定要做的产物，该样板空间里的实物决定能做多少份。** 各分区可以同时加工。线材轧机总成仅在自己的配方池内查找，装配线总成只考虑装配线工艺。终极机器可以统一调度这些分区，无须让一份订单经过全机所有工艺。

## 为什么同一个装配线分区也会做错

在 GTNH 2.9.2 中，[量子输入总线的配方](https://github.com/GTNewHorizons/GT5-Unofficial/blob/5.09.54.277/src/main/java/tectech/loader/recipe/ResearchStationAssemblyLine.java#L3022-L3091) 和[量子输出总线的配方](https://github.com/GTNewHorizons/GT5-Unofficial/blob/5.09.54.277/src/main/java/tectech/loader/recipe/ResearchStationAssemblyLine.java#L3112-L3181) 在 UEV、UIV、UMV、UXV 四档各有一对相同的加工输入。每一档的物品、分槽、数量和流体逐项相同，研究物品及产物不同。还有一对星门框架部件，[分裂起源时代](https://github.com/GTNewHorizons/NewHorizonsCoreMod/blob/2.9.106/src/main/java/com/dreammaster/gthandler/recipes/AssemblingLineRecipes.java#L659-L674) 和[彩虹竞赛时代](https://github.com/GTNewHorizons/NewHorizonsCoreMod/blob/2.9.106/src/main/java/com/dreammaster/gthandler/recipes/AssemblingLineRecipes.java#L759-L774) 的五格长杆和三路流体完全相同，研究条件和电压不同。

[原版装配线](https://github.com/GTNewHorizons/GT5-Unofficial/blob/5.09.54.277/src/main/java/gregtech/common/tileentities/machines/multi/MTEAssemblyLine.java#L218-L370) 把数据棒和数据访问仓给出的候选汇总，遇到第一条满足条件的配方就结束选择。若两条都可用，单靠验料无法判断 AE 此次请求的是哪一个。即使一次只有一个样板槽供料，仍可能选错产物。反过来，即使产物选对，跨样板空间拼料也可能扣错订单。这两个问题要分别处理。

## 按图执行一次订单

| 图中步骤 | 本次订单的处理 |
|---|---|
| ① 收料 | AE 将材料送入这张样板对应的 PatternSlot。按输入总成的位置或标注确定该槽所属分区。原提案的普通总成仍走旧路径，保留热锭代写冷锭的玩法。 |
| ② 产物 | 从同一槽的样板详情读取 getCondensedAEOutputs()。只在本分区内找能交付目标的配方。装配线可用 [findALRecipeByOutput](https://github.com/GTNewHorizons/GT5-Unofficial/blob/5.09.54.277/src/main/java/gregtech/api/util/AssemblyLineUtils.java#L26-L62) 缩小范围，另行核对机器允许执行的配方与研究条件。 |
| ③ 验料 | 对同产物的候选，普通工艺按种类和数量无序匹配，支持矿辞替代。装配线用 getAEInputs() 保留编码顺序，物品、流体分别按位核对。零消耗条件也须符合。 |
| ④ 并行 | 通过匹配后，将同种消耗需求汇总，按本槽实有量除以每份需求向下取整，取最小值，再应用功率、输出保护和批处理限制。重复材料不能重复计入可用库存。 |
| ⑤ 机器 | 检查结构、功率、输出空间。失败则报告或等待，不能因另一条配方当下可跑就更换产物。 |
| ⑥ 扣料 | 从检查到扣料都固定同一张样板、同一配方和同一材料空间。只从这个槽扣除本次并行需要的材料，按真实配方结算产物。 |
| ⑦ 调度 | 处理下一个有任务的槽，或等待总成通知。单次合成不跨槽，不限制其他槽同时执行各自的任务。 |

**失败分支必须区分。** 查不到目标、验料后仍有歧义、种类或槽位不符时，报告该槽错误，不启动、不扣料、不回退到按输入选方。目标与材料正确但凑不出一份时，本槽等待。不能从另一个槽借料。普通总成走旧路径是在流程入口做出的选择。

## 两个分区的实测统计

按 [公开导出](https://dacurse.github.io/gtnh-recipe-browser/) 的每个 GT 工艺类别分别建表。装配线按物品与流体各自的槽号排序，再比较标识和数量。线材轧机按材料种类及数量汇总。

| 版本及分区 | 配方记录 | 不同必出产物 | 仅按产物就唯一的记录 | 加工输入完全相同却产物不同的组数 | 目标与完整材料一起查后仍有歧义的记录 |
|---|---:|---:|---:|---:|---:|
| 2.9.2 装配线 | 512 | 509 | 506 | 5 | 0 |
| 2.9.0 装配线 | 494 | 493 | 492 | 1 | 0 |
| 2.9.2 线材轧机 | 1,359 | 653 | 22 | 0 | 0 |
| 2.9.0 线材轧机 | 1,359 | 653 | 22 | 0 | 0 |

装配线的 509 种产物中有 3 种各对应两条路线，因此即使按产物查，也必须保留候选列表并验料。线材轧机则常见同一产物有多个材料来源，2.9.2 在该区内按产物查平均剩 2.182 条，最多 9 条。可以先使用各分区自己的小列表，在确有必要时再加材料索引。缓存只优化查找，不能跳过当前槽的实际验料和授权检查。

[分区统计 CSV](data/product_first_partitioned_100_types.csv) 含两个版本各 100 类。每条具有必出产物的记录发起一次查询，用导出顺序中的第一个必出产物作目标。所有候选严格限定在原类别。最少见材料指在该产物候选里出现配方数最少的一种输入。装配线的 5 对冲突已与 2.9.2 注册源码核对。导出可能省略材料或 NBT，矿辞替代未完整展开，不能由此推断线上冲突总数或每秒实际吞吐。

## 最直接的验收办法

在同一装配线分区同时提供同档量子输入、输出总线的研究数据，交换数据棒顺序并交替下单。每次应只生产 AE 指定的那一种。再让两张样板同时到料，故意使其中一槽缺一份材料，另一槽有余量。缺料槽须等待，另一槽只扣自己的料。最后只保留另一种总线的研究数据，目标未获授权的订单应被拦下，不能产出另一种总线。
