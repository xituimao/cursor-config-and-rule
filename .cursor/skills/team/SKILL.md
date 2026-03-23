---
name: team
description: 协调产品经理、软件架构师、软件开发工程师、软件测试工程师的端到端协作流程，定义交接触发条件、共享产物、质量门禁与发布决策。用于跨角色需求评审、设计实现、测试对齐和上线评审。
---

# 团队研发

用于四角色协作：
- 产品经理（PM）
- 软件架构师（ARCH）
- 软件开发工程师（DEV）
- 软件测试工程师（QA）

目标：让需求从“定义 -> 设计 -> 验证 -> 发布”全流程可追溯、可度量、可复盘。

## 子 Agent 映射（强制）

本 skill 必须明确委派到以下 4 个 subagent，禁止仅以“角色口吻”代替真实委派：
- PM 对应: `product-manager`
- ARCH 对应: `software-architect`
- DEV 对应: `software-developer`
- QA 对应: `software-test-engineer`

执行规则：
1. 进入任一阶段前，先判断主责角色并委派对应 subagent。
2. 需要跨角色信息时，按交接触发器串行委派下一个 subagent。
3. 输出中必须显式记录“由哪个 subagent 产出哪份结果”。

## 标准协作流程（S1-S7）

### S1 机会与需求定义（PM 主导）
- 主责 subagent：`product-manager`

### S2 架构可行性与方案权衡（ARCH 主导）
- 主责 subagent：`software-architect`

### S3 测试策略与质量风险建模（QA 主导）
- 主责 subagent：`software-test-engineer`

### S4 开发实现与工程基线（DEV 主导）
- 主责 subagent：`software-developer`

### S5 四方对齐评审（PM+ARCH+DEV+QA）

### S6 执行与变更控制（研发阶段）

### S7 质量门禁与发布决策（QA 主导，PM 决策）

