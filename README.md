# aegisink

个人系统排障库，基于 Aegis `systematic-debugging` 改造而成。

**核心约束：先复述用户意思、确认无误才动手（默认自己确认，不确定才问用户），禁止凭猜测开方子。**

## 文件结构

```
aegisink/
├── SKILL.md   # 核心排障技能（Intent Check + Isolate → Identify owner → Decide before editing → Prove → Repair and close）
└── README.md  # 本文件
```

## 怎么用

在开始任何排障或修复任务前，先加载 `SKILL.md`，然后严格按里面的 `Intent Check` 执行：

1. 用自己的话复述用户在说什么；意思清楚就直接开始，不必等用户点头。只有对不上原话、有代价高的多种解读、或缺信息时，才停下来问用户。
2. 未确认意图前，不给根因、不给补丁、不说“可能是……”。
3. 确认后进入五步：Isolate → Identify owner → Decide before editing → Prove → Repair and close。

## 与 Aegis systematic-debugging 的区别

- 把 `Intent Check` 提到最前面，作为最强约束。
- 增加了 `aegisink 补充约束`：意图优先、零猜测、可追溯。
- 其余步骤与 Aegis `systematic-debugging` 保持一致，可直接沿用 Aegis 的配套文件（`advanced-debugging-governance.md`、`root-cause-claim-contract.md` 等）。

## 注意

这是你自己的库，放在 `/root/workspace/aegisink/`，平台升级不会覆盖。如需引用 Aegis 原版的配套参考文件，它们在 `/root/.dsh/profiles/web/node_modules/@ganyuan_ran/aegis/skills/systematic-debugging/`。
