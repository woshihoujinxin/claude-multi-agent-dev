# 编码项目多智能体开发系统

基于 RALPH 循环的通用编码 Agent 协作框架，在 Claude Code 中运行。

## 两条流程

| | 开发版 | 全流程版 |
|---|---|---|
| 主Agent | `code-master.md` | `code-master-full.md` |
| 阶段 | 产品分析 → 计划 → 前后端开发 → 四维测试 | 计划 → 开发 → 审查 → 构建 → 校验 |
| 子Agent | PM + Planner + FE/BE Dev + Tester×4 | Planner + Dev + Reviewer + Builder + Validator |
| 产出 | 可运行的代码 | 可部署的制品 |

### 开发版：需求 → 代码

```
你提需求 → PM 分析写PRD → Planner 拆任务 → 前后端并行开发 → 四维测试 → 修正循环 → 完成
```

### 全流程版：需求 → 制品

```
你提需求 → Planner 拆任务 → Dev 写代码 → Reviewer 审查 → Builder 构建 → Validator 校验 → 制品就绪
```

---

## 安装

### 1. 复制 Agent 定义到项目

```bash
# 在你的编码项目根目录下
mkdir -p .claude/agents

# 复制所有子 Agent 定义
cp code-agents/code-product-manager.md .claude/agents/
cp code-agents/code-planner.md .claude/agents/
cp code-agents/code-dev-frontend.md .claude/agents/
cp code-agents/code-dev-backend.md .claude/agents/
cp code-agents/code-tester-correctness.md .claude/agents/
cp code-agents/code-tester-quality.md .claude/agents/
cp code-agents/code-tester-robustness.md .claude/agents/
cp code-agents/code-tester-e2e.md .claude/agents/
```

如需全流程版，额外复制：

```bash
cp code-agents/code-reviewer.md .claude/agents/
cp code-agents/build-builder.md .claude/agents/
cp code-agents/artifact-validator.md .claude/agents/
```

### 2. 准备编码规范（可选但推荐）

在 `.claude/skills/` 下创建 `coding-standards/SKILL.md`，定义项目的编码规范：

```bash
mkdir -p .claude/skills/coding-standards
```

`SKILL.md` 中应包含：
- 命名约定（变量、函数、文件）
- 项目结构约定
- 设计模式偏好
- 测试框架

如果不创建此 skill，Agent 会使用通用最佳实践。

### 3. 准备需求文档

创建一个需求文档（如 `requirements.md`），描述你要实现的功能。这是 Planner 的输入。

或者直接向主Agent 描述需求，产品经理（`code-product-manager`）会自动生成 `docs/prd.md`。

---

## 使用

### 启动

在 Claude Code 中，将 `code-master.md` 的内容作为系统提示词，然后对话：

```
我需要你作为编码项目的主Agent，按照 code-master.md 的流程来开发项目。

需求文档：./requirements.md
代码仓库：./
批量大小：1
```

或者直接描述需求：

```
帮我做一个 Todo CLI 工具，支持创建/查询/删除/标记完成任务
```

主Agent 会自动启动产品经理分析需求、生成 PRD，然后进入开发流程。

### 执行流程

启动后主Agent 自动进入以下阶段：

**Phase 0 — 产品需求分析**
- 如果用户提供原始需求描述，启动 `code-product-manager` 编写 PRD
- 支持用户随时追加新需求，PM 追加到需求池

**Phase 1 — 计划**
- Planner 读取需求文档
- 拆分为可独立验证的子任务
- 输出 `dev-plan.md` + `feature-spec.md`
- 搭建项目骨架

**Phase 2 — 逐批开发循环**

每批任务执行：

1. **前后端并行开发**：`code-dev-frontend` + `code-dev-backend` 并行编码
2. **冒烟检查**：验证代码至少能跑，不通过则回到 Step 1
3. **四维测试**：四个 Tester 并行审查（功能/质量/健壮/E2E）
4. **修正循环**（≤3 轮）：Dev 修复 → Tester 重测
5. 全 PASS 后更新 `dev-plan.md`，向用户报告进度

**Phase 3 — 收尾**
- 统计迭代情况
- 输出完成报告
- 进入等待状态，持续接收新需求

---

## 角色体系

| 角色 | 文件 | subagent_type | 适用版本 |
|------|------|---------------|---------|
| 主Agent | `code-master.md` | —（主对话） | 开发版 |
| 主Agent | `code-master-full.md` | —（主对话） | 全流程版 |
| 产品经理 | `code-product-manager.md` | `code-product-manager` | 开发版 |
| Planner | `code-planner.md` | `code-planner` | 共用 |
| 前端开发 | `code-dev-frontend.md` | `code-dev-frontend` | 开发版 |
| 后端开发 | `code-dev-backend.md` | `code-dev-backend` | 开发版 |
| Dev | `code-dev.md` | `code-dev` | 全流程版 |
| 功能测试 | `code-tester-correctness.md` | `code-tester-correctness` | 共用 |
| 质量测试 | `code-tester-quality.md` | `code-tester-quality` | 共用 |
| 健壮测试 | `code-tester-robustness.md` | `code-tester-robustness` | 共用 |
| E2E测试 | `code-tester-e2e.md` | `code-tester-e2e` | 共用 |
| Reviewer | `code-reviewer.md` | `code-reviewer` | 全流程版 |
| Builder | `build-builder.md` | `build-builder` | 全流程版 |
| Validator | `artifact-validator.md` | `artifact-validator` | 全流程版 |

> 注：全流程版使用 `code-dev.md`（通用开发），开发版使用 `code-dev-frontend.md` + `code-dev-backend.md`（前后端分离）。

---

## 四维质量闸门

```
开发完成
   │
   ├── 功能正确性：对照 feature-spec.md 验收标准逐条 PASS/FAIL
   ├── 代码质量：审查命名、设计模式、复杂度、重复代码
   ├── 健壮性：审查空值、边界、异常处理、安全
   └── 端到端：验证完整用户流程和系统集成
   │
   ▼
 全PASS → ✅ 完成
 有FAIL → Dev 修正 → 重测 → ≤3轮 → 问题升级
```

### 测试维度说明

| 维度 | 职责 | 测试方式 |
|------|------|----------|
| **功能正确性** | 验证功能是否按规格实现 | 静态分析代码逻辑 |
| **代码质量** | 审查代码可读性和设计 | 静态代码审查 |
| **健壮性** | 验证边界条件和安全性 | 静态分析 + 边界场景检查 |
| **端到端** | 验证完整用户流程 | 实际执行 CLI/API 测试 |

---

## 项目文件体系

运行时会在代码仓库中生成：

| 文件 | 作用 | 谁写 |
|------|------|------|
| `docs/prd.md` | 产品需求文档（需求池） | 产品经理 |
| `docs/dev-plan.md` | 任务状态追踪 | Planner 创建，主Agent 更新 |
| `docs/feature-spec.md` | 每个任务的验收标准 | Planner |
| `docs/lessons-learned.md` | 跨任务经验积累 | Dev（修正后更新） |
| `docs/main-log.md` | 全流程日志 + checkpoint | 主Agent |
| `docs/upgrade-issue-*.md` | 问题升级需求文档 | 主Agent（3轮修复失败时） |
| `tests/reports/` | 测试报告目录 | Tester×4 |

---

## 核心机制

### 上下文隔离
- 主Agent 不读子Agent产出内容，只看 `PASS/FAIL` 判定行
- 子Agent 每次必读文件从头读，不假设外部状态
- 子Agent 输出极简（PASS 时只返回一行）

### Resume 机制
- 修正循环 **resume 同一个 Agent**（保留开发上下文）
- 跨任务 **新建 Agent**（旧上下文是噪音）

### 经验积累
- `lessons-learned.md` 是跨任务知识传递的唯一通道
- Dev 在修正后更新，遵循三条抽象原则

### 问题升级
- 3 轮自动修复仍未通过时，自动触发升级流程
- PM 评估需求是否需要调整 → Planner 拆解升级任务 → 加入开发队列

### 上下文压缩
- 每 N 批后自动 checkpoint 到 `main-log.md`
- 支持会话中断后从 checkpoint 恢复

---

## 演示

`demo-todo-cli.md` 是一个完整的演练脚本，可直接复制到 Claude Code 中逐段执行，体验多Agent 协作开发 Todo CLI 工具的全流程。

---

## 示例

```
用户：用 Python 实现一个 Todo API，支持创建/查询/删除/标记完成

主Agent 调度：
  Phase 0: PM 分析需求 → docs/prd.md

  Phase 1: Planner 拆分 →
    TASK01 数据模型 + 存储层
    TASK02 创建 + 查询 API
    TASK03 删除 + 标记完成 API
    TASK04 错误处理 + 参数验证

  Phase 2: 逐批开发 →
    TASK01: FE Dev + BE Dev → 冒烟检查 → 四维测试 → ✅ PASS (1轮)
    TASK02: FE Dev + BE Dev → 功能FAIL → 修正 → 重测 → ✅ PASS (2轮)
    TASK03: FE Dev + BE Dev → 四维测试 → ✅ PASS (1轮)
    TASK04: BE Dev → 质量FAIL → 修正×2 → ✅ PASS (3轮)

  Phase 3: 收尾 → 4/4 完成，平均 1.75 轮
```

---

## 自定义

### 调整测试维度

编辑对应 Tester 文件的检查维度表。例如增加性能测试：在 `.claude/agents/` 下新增 `code-tester-performance.md`，并在主Agent 的 Phase 2 Step 2 中增加第 5 个 Tester。

### 适配不同技术栈

1. 创建 `.claude/skills/coding-standards/SKILL.md`，写入实际规范
2. 四个 Tester 的检查项会自动引用该 skill

主Agent（`code-master.md`）在任何场景下不需要修改——它是纯编排层。

---

## 与幻灯片版本的关系

本套提示词从 `agents/` 目录的幻灯片版本泛化而来：

| 维度 | 幻灯片版本 | 编码版本 |
|------|----------|---------|
| 输入 | PPT素材 | 需求文档 |
| 规格文件 | page-design-guide.md | feature-spec.md |
| 产出 | index.html section | 代码文件（多个） |
| 测试维度 | 布局/美观/动画 | 功能/质量/健壮/E2E |
| 编排逻辑 | 完全一致 | 完全一致 |

---

## 支持项目

如果这个项目对你有帮助，欢迎请我喝杯茶 ☕

<p align="center">
  <img src="pay.png" width="260" alt="微信收款码">
</p>
