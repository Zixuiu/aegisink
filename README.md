# aegisink

个人系统排障库，基于 Aegis `systematic-debugging` 改造而成。

**核心约束：先复述用户意思、确认无误才动手（默认自己确认，不确定才问用户），禁止凭猜测开方子。**

## 文件结构

```
aegisink/
├── SKILL.md                        # 核心排障技能（Intent Check + Isolate → Identify owner → Decide before editing → Prove → Repair and close）
├── README.md                       # 本文件
├── advanced-debugging-governance.md # 连续修不好、停止点有争议、复合根因时才读的升级规则
├── root-cause-tracing.md           # 坏值在调用栈下游好几层时，往上游追源头的方法
├── root-cause-claim-contract.md    # 什么时候才有资格宣布根因（跨 L3、被质疑、修了还有症状时必读）
├── defense-in-depth.md             # 根因修好后，还要不要在第二个边界加校验
└── feedback-loop-construction.md   # 先搭一个能跑的快反馈信号（测试/脚本）
```

## 怎么用

在开始任何排障或修复任务前，先加载 `SKILL.md`，然后严格按里面的 `Intent Check` 执行：

1. 用自己的话复述用户在说什么；意思清楚就直接开始，不必等用户点头。只有对不上原话、有代价高的多种解读、或缺信息时，才停下来问用户。
2. 未确认意图前，不给根因、不给补丁、不说“可能是……”。
3. 确认后进入五步：Isolate → Identify owner → Decide before editing → Prove → Repair and close。

## 配套文件何时读

`SKILL.md` 里写明了触发条件，按需加载即可，不要一开始就把所有文件读完。

## 与 Aegis systematic-debugging 的区别

- 把 `Intent Check` 提到最前面，作为最强约束，并改成「不确定才问」。
- 增加了 `aegisink 补充约束`：意图优先、零猜测、可追溯。
- 删掉了指向 Aegis 其它技能（TDD、ui-ux-governance、anti-entropy-governance 等）的死引用、内部黑话，以及与“禁止等待”冲突的等待策略文档。

## 安装位置

本仓库按 Capy 技能的布局存放：放到 Capy 技能目录的 `aegisink/` 下即可（本机与云电脑共用同一个 drive 目录）。
