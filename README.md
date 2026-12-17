# ElinarIDEA

收集 Elinar 尚未在游戏里实现的构想。三个离线网页原型可以用来编写样板、拆看终局机器的结构，或在多方块机器上试装舱室。

**[下载三个 Demo 和设计文档](https://github.com/salieelinar/ElinarIDEA/archive/refs/heads/main.zip)** · 解压后双击各目录里的 `index.html`，无需安装游戏或搭建服务器。

| [终极样板总成](demos/ultimate-pattern/) | [视界魔方](demos/horizon-cube/) | [全息投影仪](demos/hatch-projector/) |
| --- | --- | --- |
| [![终极样板总成示例布局](demos/ultimate-pattern/preview.png)](demos/ultimate-pattern/) | [![视界魔方右前上角剖面](demos/horizon-cube/preview.png)](demos/horizon-cube/) | [![亚稳态黑洞遏制场第 17 层](demos/hatch-projector/preview.png)](demos/hatch-projector/) |
| 点「示例布局」试用 128 个页签，或在空格中编写第一张样板。 | 点「整机剖面」切开外壳，查看磁悬支座和十三道磁环。 | 剖开亚稳态黑洞遏制场试装舱室，或切换到真空冷冻机的六面投影。 |
| [HTML 源文件](demos/ultimate-pattern/index.html) · [操作说明](demos/ultimate-pattern/README.md) | [HTML 源文件](demos/horizon-cube/index.html) · [终局机器设定](demos/horizon-cube/README.md) | [HTML 源文件](demos/hatch-projector/index.html) · [操作说明](demos/hatch-projector/README.md) |

## 机器怎样知道该生产什么？

如果两张装配线配方用料完全相同，一张生产输入总线，另一张生产输出总线，单靠材料就无法判断订单的目标。视界魔方的设计从样板读取目标产物，再到指定工艺分区里找配方，最后核对这一槽的材料与研究条件。

| 研究笔记 | 关注的问题 |
| --- | --- |
| [分区输入与装配线防串配方](research/partitioned-input.md) | 如何选对产物，避免从相邻样板槽扣料？ |
| [多配方并行与调度](research/scheduling.md) | 长任务运行期间，短任务怎样先完成、先出货？ |
| [产物反查的早期对照实验](research/product-first.md) | 按产物和材料筛选，候选配方还剩多少？ |

研究数据来自 GTNH 2.9.0 和 2.9.2 的配方样本。网页演示界面和结构，未接入 AE 网络或游戏中的加工逻辑。
