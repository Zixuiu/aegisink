---
name: aegisink
description: "先复述用户意思、确认无误才动手（默认自行确认，不确定才问用户）；禁止凭猜测开方子的系统排障库（基于 Aegis systematic-debugging 改造）"
---

# aegisink — 系统排障库

## 核心原则

**多验证，少去猜。** 不确定就先检查、先运行、先读证据；不要凭直觉或模式匹配猜测根因，不要在未验证的前提下下修复决定。验证成本低于误判成本，优先验证再行动。

**优先级声明：** 本技能是通用方法论。当它和用户的显式规则（例如「禁止任何等待」「默认别反复问我」）冲突时，以用户规则为准。

---

## Intent Check（执行前必读）—— aegisink 最强约束

在读任何错误、做任何推断或改动前，必须：

1. **先把用户说的现象复述一遍。** 用自己的话在心里（或回复里带一句）把用户描述的现象或错误复述清楚，确认自己没有读错，再开始读报错、做推断或动手。
2. **不确定才问，能确定就别打扰。** 默认自行确认意图并继续推进，不要为了流程礼貌反复向用户确认。只有在这几种情况下才停下来问用户：复述和用户原话/证据对不上；有多种合理解读且不同解读会导致代价高或不可逆的改动；缺现场信息或权限，自己拿不到。
3. **禁止凭猜测开方子。** 未确认意图前，禁止给出根因、补丁或“可能是……”的结论。

确认意图后，再按下面五步执行，每步产出证据后才能进入下一步：

| 步骤 | 必须先产出的证据 | 才能进入下一步 |
|------|----------------|--------------|
| **Step 1 Isolate** | 复现步骤 + 实际看到的现象（不是猜测） | 与自己复述的意图一致（不确定时问用户） |
| **Step 2 Identify owner** | 错误值/坏行为的源头在哪个文件、哪个函数 | 说明为什么是 canonical owner，不是 fallback |
| **Step 3 Decide before editing** | Change Necessity 结论（code-change / docs-only / no-change / needs-clarification） | 用户或 plan 批准后才改代码 |
| **Step 4 Prove** | 最小复现或验证的结果 | 证据充分才给出修复建议 |
| **Step 5 Repair and close** | 在 canonical owner 处的最小修复 + 验证 | 症状未消失或转移时重开因果模型 |

若任一步骤证据不足，优先问用户补充现场，禁止基于“可能是……”给出修复建议。

---

# Execute

Bug, failure, or unexpected behavior:

1. **Isolate** — read error, reproduce, inspect the diff, and drill upward through diagnostic layers:
   L1 symptom → L2 logic → L3 system → L4 architecture → L5 cross-system
   contract → L6 platform → L7 spec gap. Layers are observation altitudes,
   not one causal chain; the causal shape at the stop altitude is classified
   explicitly before any root claim. Stop only when causal proof accounts for
   the recurrence generator.
2. **Identify owner** — compare working behavior, trace the bad value, locate the
   canonical owner, and treat duplicate owners as a finding.
3. **Decide before editing** — before fixing, run Patch-Shape Triage and Ripple
   Signal Triage when shared logic, contracts, fallbacks, adapters,
   producer/consumer seams, or source-of-truth boundaries are involved. Surface
   Change Necessity for any new source-code path or non-trivial source edit.
   Run Minimality Check for a new branch, fallback, adapter, owner, or
   compatibility path, and Pre-Edit Complexity Check for an overloaded owner or
   complexity growth.
4. **Prove** — test one hypothesis with the smallest reproduction or
   verification. Three failed fixes means stop and question architecture.
5. **Repair and close** — fix minimally at the canonical owner, verify in
   proportion to risk, review architecture, and close both repair and
   retirement tracks. If a symptom remains or shifts, reopen the causal model;
   do not assume it is a separate defect.

## Core invariant

Find root cause and fix the bug class at its canonical owner. A minimal fix is
not the smallest textual diff; it is the smallest sufficient owner-level repair.
Apply the same causal-sufficiency standard to every bug. Trace relevant
influences and justify exclusions; resolve repair-changing unknowns before
retaining a solution. Experiments may precede closure. Evidence gaps, not
apparent size or risk, determine investigation depth.

## Quick bug lane

For an evidenced local, reproducible, single-owner bug with no patch-shape
signal, keep the readback compact: `Symptom`, `Reproduction`, `Root Cause`,
`Change Necessity`, `Fix Boundary`, and `Verification`. This reduces readback,
not the causal coverage or evidence standard.

Quick bug lane must surface Change Necessity before source edits. One sentence
may cover the user-visible need, no-change/non-code option, why code must
change, minimum boundary, and an explicit decision token such as
`Decision: code-change`. If shared logic, a contract, fallback, duplicate
owner, consumer patch, or cross-module behavior appears, leave this lane.

## Diagnose before repair

### 禁止凭猜测开方子

任何根因结论必须对应一条可复现的证据；若证据不足，优先问用户补充现场，禁止基于“可能是……”给出修复建议。

1. Read the complete error/stack and record inputs, environment, versions, and
   success criteria. Reproduce the user's failed outcome on the correct object,
   through final delivery; successful parsing or green internal checks may hide
   the failure. Verify the repaired behavior and a relevant neighboring case,
   not a hardcoded example. Read-only diagnosis does not authorize repair.
2. Reproduce consistently. If unstable, read
   `feedback-loop-construction.md` **only when evidence shows intermittent or
   timing-dependent reproduction** and build a bounded loop. Shrink the repro
   to load-bearing elements as the test input, never the fix scope: still drill
   upward; test at the correct seam.
3. Inspect recent changes and compare a working example. Code is evidence; if
   authority, glossary, code, and tests disagree, say which one you are
   treating as the source of truth instead of silently redefining a term.
4. Instrument component boundaries, then trace the bad value toward its source.
   Read `root-cause-tracing.md` **only when the observed bad value is several
   calls or components downstream from its origin**.
   For task distortion, follow source → understanding → expression → execution
   → delivery to the first evidenced change in meaning. This identifies where
   divergence is observed, not a proven root; reuse sufficient current evidence.
5. State one hypothesis and falsify it with one-variable evidence. Do not stack
   speculative fixes. End each loop with `Goal | DeeperCause | Evidence |
   Risk/Unknown | Decision`.

### Canonical-owner and patch-shape gate

Before editing, continue upward unless evidence proves the local site is the
canonical owner when the candidate is any of these signals:

- keyword, phrase, regex, negation-word list, or sample-text exception;
- local guard, extra conditional, `try`/`catch`, early return, or one-off branch;
- fallback, adapter, compatibility branch, prompt branch, or legacy path expansion;
- consumer/caller/readiness/presentation-layer patch;
- downstream logic re-parses raw text or re-infers action/state while typed intent, normalized state, contract, or another source-of-truth exists;
- artifact/download/export/readback/cache patch without producer/owner proof.

```text
PatchShape:
CanonicalOwner:
UpwardDrillSignal:
Decision: fix owner | continue investigation | escalate
```

A locally green test does not erase triage; a renamed carrier is not a new direction.

When a repair may reinterpret or retire existing semantics, responsibility,
contract, or relationship, name the behavior to preserve, the highest-risk
counterexample, and the material unknown. For each known explicit anchor or
upstream/downstream reference, state its role and disposition: preserve, rebind
to the canonical owner, retire with reason, or reject because of conflict.
Leave unresolved relationships unknown; do not re-infer them downstream.

If the diagnosis crosses L3, a patch-shape signal fires, a user disputes the
root claim, a prior fix leaves a symptom, compound/root topology is plausible,
two or more anchored manifestations of one incident exist, reproduction
conditions diverge across occurrences, or an upstream
producer/config/default/contract/spec remains unexcluded, read
`root-cause-claim-contract.md` **before claiming a root cause**.

### Change Necessity

This decision is behavior-triggered, not prompt-triggered. It applies to any new
source-code path. Before that path or a non-trivial source edit, expose the
`Change Necessity` decision (`no-change | docs/config-only | code-change |
needs-clarification`).

### Minimality and owner fit

For any proposed branch, fallback, adapter, compatibility path, or new owner,
run `Minimality Check` with verdict `sufficient repair | local patch | needs
first-principles review`, and retire invalid responsibility: a `local patch`
needs a retention reason and retirement trigger.

Before editing an overloaded or mixed-purpose owner, complete
`Pre-Edit Complexity Check` and `Pre-Edit Owner-Fit Decision`.
Do not add `new-responsibility` in place by default. If the safer boundary
changes the approved shape, update the plan/spec first.

## Repair and proportional verification

Repair each evidenced cause needed for the scoped outcome at its responsible
owner; do not force independent causes into one owner or bundle “while here” work.

Verification must match the risk:

- local single-owner repair: original reproduction plus focused regression;
- shared/contract/cross-module repair: canonical owner plus affected consumers
  and compatibility boundary;
- fallback/owner retirement: main-path, lingering-reference, negative, and
  boundary checks;
- timing/concurrency repair: verify under representative load, not a single
  lucky run;
- invalid state crossing several trusted boundaries: read `defense-in-depth.md`
  **only after the root repair is known and evidence shows a second independent
  validation boundary is required**.

Read `advanced-debugging-governance.md` **before another fix** for failed /
persistent / divergent repair or three failures; for an unclear or disputed
stop; or a plausible compound root.

## Closure

Always report:

- **Repair** — cause, owner, smallest change, compatibility, verification.
- **Retirement** — invalid responsibility status, carrier/capability
  disposition, retention reason/trigger, removal check.

Confirm the reproduction, same-pattern handling, authority, complexity, and
retirement. Prefix debug logs (e.g. `[DEBUG-a4f2]`) and confirm one-grep removal
before close. State your confidence as evidence, not a letter grade.

---

## 真实例子（Quick bug lane）

云电脑 Linux 编译报错：`error[E0308]: mismatched types ... expected (), found &mut Command`。

- **Symptom**：`cargo build --release` 在 `camoufox-replay` 上挂掉，日志尾行 `BUILD_RC=101`。
- **Reproduction**：用同一份构建脚本重跑，报错稳定复现。
- **Root Cause**：`src/platform/cgroup.rs:77` 的 `unsafe { command.pre_exec(...) }` 少了分号，成了块尾表达式。
- **Change Necessity**：`code-change`，一行补分号。
- **Fix Boundary**：只改真正在编译的那份源码（构建树 `/root/.capy/work/fastink-perf/rust`），不要去改别处的同名文件。
- **Verification**：重编通过，`BUILD_RC=0`，产出 18.7MB 二进制。

这一单的教训：症状是「类型不匹配」，但真正的坑是「之前那次修复改在了另一份源码上，而且文件是 CRLF，`sed` 的 `$` 锚点没匹配上」——所以 Verify 要验「改的是不是被编译的那份文件」，而不是只看改没改。

---

## aegisink 补充约束（个人库专用）

1. **意图优先**：任何任务开始前，先把「我理解你的需求是……」落到心里或一句话交代；意思明确直接进 Step 1，不明确才问用户。
2. **零猜测**：不得出现“可能是”“大概”“应该是”这类未经证实的推断作为修复依据。
3. **可追溯**：每一步修改必须对应一条已确认的现象或错误证据。
