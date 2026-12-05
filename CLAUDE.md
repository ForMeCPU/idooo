# CLAUDE.md

本文件是本仓库的开发规约，所有改动（人或 AI）都要遵守。分两部分：
一、开发流程（本项目规定）；二、编码准则（Karpathy 风格，原文保留）。
两者冲突时，以第一部分为准。

## 一、开发流程：先设计规格，再代码，审查通过再提交

除下文所列琐碎改动外，任何改动按以下顺序进行，不得跳步。
“用户”指仓库所有者；作者与审查者意见不一致时，交用户裁决。

1. **设计与规格**
   - 设计与规格文档放在 `docs/specs/`，每个功能或模块一个 Markdown 文件。
   - 动代码前先读相关规格。代码必须符合现有设计和规格。
   - 如果要做的改动规格里没有、或与规格不一致：先修改或新建规格，
     写清楚目标、范围、接口/行为、验收标准，经用户确认后再写代码。
   - 规格与代码不一致时，不要自行选择一方，先向用户说明并确认。
2. **代码**
   - 只实现规格里写到的内容，遵守下面的编码准则。
   - 按规格的验收标准写测试或验证步骤，并确认通过。
3. **独立审查**
   - 由与作者不同的审查者进行（例如另开一个只读的审查子代理，或 `/code-review`），
     只给它规格和 diff，不给作者的结论。
   - 审查内容：是否符合规格、是否符合编码准则、是否有缺陷、是否有超出需求的改动。
   - 有问题就修改，修改后重新审查，直到通过。
4. **提交**
   - 审查通过是 commit 的前提，但不代表可以自动提交。提交信息说明改了什么、对应哪个规格。
   - 推送、开 PR、合并前须征得用户同意。

琐碎改动（错别字、注释、格式）可以不写规格，审查只看 diff；除此之外任何步骤都不能以“琐碎”为由跳过。

## 二、编码准则（Karpathy 风格）

来源：[forrestchang/andrej-karpathy-skills](https://github.com/forrestchang/andrej-karpathy-skills)（MIT License；本节按 MIT 许可使用，不受本仓库 Apache-2.0 许可约束），
基于 [Andrej Karpathy 对 LLM 编码问题的观察](https://x.com/karpathy/status/2015883857489522876)。以下为原文（仅标题降一级）。

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

### 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

### 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

### 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

### 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.
