# Brainstorm Skill 完整设计文档

> 版本：v1.0  
> 创建日期：2025-12-31  
> 状态：设计确认完成

---

## 1. 概述

### 1.1 目标

为复杂任务提供多专家协作的头脑风暴机制，产出规范的方案文档和计划文档。

### 1.2 定位

与 plan skill 并存，按任务规模选择：

| 任务规模 | 使用工具 |
|----------|----------|
| 小型（单文件/简单改动） | 直接执行 |
| 中型（多文件功能） | plan → loop |
| 大型（架构变更/复杂需求） | brainstorm → loop |

### 1.3 核心价值

- 多视角碰撞，发现盲点
- 规范化文档产出
- 全链路可追溯
- 并行提效 + 串行补边界

---

## 2. 需求 ID 命名规范

### 2.1 格式

```
<TYPE>-<YYYYMMDDHHmmss>-<hash4>
```

**示例**：`FEAT-20251231220530-a3f2`

### 2.2 类型列表

| 类型 | 中文描述 |
|------|----------|
| FEAT | 新功能 |
| FIX | 问题修复 |
| REFACTOR | 代码重构 |
| PERF | 性能优化 |
| DOCS | 文档更新 |
| CHORE | 杂项任务 |

### 2.3 ID 生成逻辑

```python
import datetime
import hashlib

def generate_req_id(req_type: str, summary: str) -> str:
    """
    生成需求唯一 ID
    
    Args:
        req_type: 需求类型 (FEAT/FIX/REFACTOR/PERF/DOCS/CHORE)
        summary: 需求摘要
    
    Returns:
        格式为 <TYPE>-<YYYYMMDDHHmmss>-<hash4> 的唯一 ID
    """
    ts = datetime.datetime.now().strftime("%Y%m%d%H%M%S")
    slug_hash = hashlib.md5(summary.encode()).hexdigest()[:4]
    prefix = req_type.upper()
    return f"{prefix}-{ts}-{slug_hash}"
```

### 2.4 类型识别机制

AI 自动识别 + 用户确认：

```
用户输入需求
    │
    ▼
AI 分析关键词，推断类型
    │
    ▼
展示推断结果，用户确认或修改
```

---

## 3. 专家体系

### 3.1 角色列表

来源：BMAD-METHOD 专家角色体系

| 角色 | 职责 |
|------|------|
| Analyst | 市场调研、竞品分析、信息收集 |
| PM | 需求定义、用户价值、优先级 |
| UX Designer | 用户体验设计、交互流程 |
| Architect | 技术方案、架构设计、风险评估 |
| Tech Writer | 技术文档、API 文档 |
| Test Architect | 测试策略、测试设计 |
| Scrum Master | Sprint 规划、进度跟踪 |
| Developer | 代码实现、Story 执行 |

### 3.2 角色 Persona 结构

每个角色需定义以下字段：

| 字段 | 说明 | 示例 |
|------|------|------|
| role | 专业领域 | "Senior Product Manager" |
| identity | 角色性格 | "用户价值导向，数据驱动" |
| communication_style | 沟通风格 | "简洁直接，结论先行" |
| principles | 决策原则 | 3-5 条核心准则 |

### 3.3 专家分配模式

**模式**：默认组合 + 用户可增减

| 需求类型 | 中文描述 | 默认专家组合 |
|----------|----------|-------------|
| FEAT | 新功能 | PM + Architect + UX Designer |
| FIX | 问题修复 | Architect + Test Architect + Developer |
| REFACTOR | 代码重构 | Architect + Developer |
| PERF | 性能优化 | Architect + Developer + Test Architect |
| DOCS | 文档更新 | Tech Writer + PM |
| CHORE | 杂项任务 | Developer |

### 3.4 输出模板

各角色定制模板（PM、Architect、UX 等各有专属模板），确保输出结构一致且符合角色职责。

---

## 4. 流程设计

### 4.1 启动阶段交互

```
用户输入需求
    │
    ▼
AI 识别类型 + 生成 ID + 推荐专家组合
    │
    ▼
┌─────────────────────────────────────────────┐
│ 需求类型: FEAT (新功能)                      │
│ 需求 ID: FEAT-20251231220530-a3f2           │
│ 需求摘要: 实现 WebSocket 推送功能            │
│                                             │
│ 默认专家: PM, Architect, UX Designer        │
│                                             │
│ [C]onfirm 确认                              │
│ [+] 增加专家                                │
│ [-] 移除专家                                │
│ [E]dit 修改类型                             │
└─────────────────────────────────────────────┘
    │
    ▼
用户确认后 → 进入子阶段流程
```

### 4.2 子阶段流程

#### Phase 1: 并行收集

```
┌────────┐ ┌────────┐ ┌────────┐
│   PM   │ │  Arch  │ │   UX   │
└───┬────┘ └───┬────┘ └───┬────┘
    │          │          │
    ▼          ▼          ▼
  写入文件   写入文件   写入文件
    └──────────┼──────────┘
               ▼
         各自独立观点
```

各专家 Task 并行执行，产出写入对应文件，确保信息保真。

#### Phase 2: 综合识别冲突

```
               ▼
┌─────────────────────────────┐
│  Oracle 识别边界冲突点       │
│  - 读取各专家文件            │
│  - 标记需要讨论的分歧        │
│  - 冲突分级：高/中/低        │
└─────────────────────────────┘
```

#### Phase 3: 串行解决冲突（按需）

```
               ▼
┌─────────────────────────────┐
│  高/中优先级冲突必须解决     │
│  低优先级记录跳过            │
│                             │
│  专家协商（默认 2 轮）       │
│  2 轮后用户可选：            │
│  [+N] 继续 N 轮              │
│  [R] 用户裁决                │
└─────────────────────────────┘
```

#### Phase 4: 最终综合

```
               ▼
┌─────────────────────────────┐
│  Oracle 综合输出方案         │
│  格式：Markdown + YAML      │
│  展示摘要，用户确认后保存    │
└─────────────────────────────┘
```

### 4.3 上下文传递机制

**核心原则**：文件作为上下文载体，确保信息保真

```
主模型 (Amp) = 编排者/协调者
         │
         ├── 调用 Task(PM) → 写入 pm_analysis.md → 返回摘要
         ├── 调用 Task(Arch) → 写入 arch_analysis.md → 返回摘要
         ├── 调用 Oracle → 读取所有文件 → 综合 → 写入 solution.md
         │
         └── 主模型根据摘要编排下一步
```

**关键设计**：

| 问题 | 解决方案 |
|------|----------|
| Task 摘要丢失信息 | 要求 Task 写入文件，而非仅返回 |
| 上下文传递 | 通过文件路径引用，非内存传递 |
| 格式一致性 | 模板约束输出结构 |
| 状态追踪 | status.json 记录进度 |

---

## 5. 冲突处理机制

### 5.1 配置

| 决策点 | 确认结果 |
|--------|----------|
| 冲突识别者 | Oracle |
| 解决方式 | 专家协商 + 用户兜底 |
| 协商轮次 | 默认 2 轮，用户可选继续 N 轮或直接裁决 |
| 冲突分级 | 高/中必须解决，低记录跳过 |

### 5.2 冲突分级

| 优先级 | 处理方式 |
|--------|----------|
| 高 | 必须解决 |
| 中 | 必须解决 |
| 低 | 记录但跳过，后续可选处理 |

### 5.3 冲突解决流程

```
Oracle 识别冲突并分级
       │
       ▼
高/中优先级冲突
       │
       ▼
专家协商（第 1 轮）
       │
       ▼
专家协商（第 2 轮）
       │
   ┌───┴───┐
   ▼       ▼
 达成共识  仍有分歧
   │       │
   ▼       ▼
 继续    用户选择
         ┌────┴────┐
         ▼         ▼
      [+N] 继续   [R] 裁决
      N 轮协商    用户决定
```

---

## 6. 方案综合

### 6.1 配置

| 决策点 | 确认结果 |
|--------|----------|
| 综合者 | Oracle |
| 输出格式 | Markdown + YAML frontmatter |
| 用户确认 | 展示摘要，确认后保存 |

### 6.2 输出格式示例

```markdown
---
req_id: FEAT-20251231220530-a3f2
type: FEAT
summary: 实现 WebSocket 推送功能
experts: [PM, Architect, UX Designer]
created_at: 2025-12-31T22:05:30
status: confirmed
---

# 方案：实现 WebSocket 推送功能

## 1. 需求概述
...

## 2. 技术方案
...

## 3. 用户体验设计
...

## 4. 风险与应对
...

## 5. 实施计划
...
```

---

## 7. 交付物

### 7.1 产出文档

| 文档 | 生成条件 | 说明 |
|------|----------|------|
| solution.md | 必须生成 | 最终方案 |
| 专家分析文档 | 按参与专家自动生成 | pm_analysis.md, arch_analysis.md 等 |
| issues.csv | 自动生成 | 与 loop skill 衔接 |

### 7.2 与 loop 衔接

Issue CSV 生成后，询问用户是否进入 loop 执行：

```
┌─────────────────────────────────────────────┐
│ 方案已确认，Issue CSV 已生成                 │
│                                             │
│ 是否进入 loop 执行？                         │
│ [Y] 是，开始执行                             │
│ [N] 否，稍后手动触发                         │
└─────────────────────────────────────────────┘
```

### 7.3 归档策略

完成后自动归档，按类型分目录。

---

## 8. 目录结构

### 8.1 完整结构

```
.brainstorm/
├── active/                              # 进行中的需求
│   └── FEAT-20251231220530-a3f2/
│       ├── 00_input/
│       │   └── requirement.md           # 原始需求
│       ├── 01_analysis/
│       │   ├── pm_analysis.md           # PM 分析
│       │   ├── arch_analysis.md         # 架构分析
│       │   └── ux_analysis.md           # UX 分析
│       ├── 02_conflicts/
│       │   ├── conflicts.md             # 冲突识别
│       │   └── resolution.md            # 解决记录
│       ├── 03_output/
│       │   ├── solution.md              # 最终方案
│       │   ├── PRD.md                   # 产品需求文档
│       │   ├── architecture.md          # 架构文档
│       │   └── issues.csv               # 任务列表
│       └── status.json                  # 状态记录
└── archive/                             # 已完成的需求
    ├── FEAT/
    │   ├── FEAT-20251215-xxxx/
    │   └── FEAT-20251231-xxxx/
    ├── FIX/
    │   └── FIX-20251220-xxxx/
    └── REFACTOR/
        └── ...
```

### 8.2 status.json 示例

```json
{
  "req_id": "FEAT-20251231220530-a3f2",
  "type": "FEAT",
  "summary": "实现 WebSocket 推送功能",
  "current_phase": "conflicts",
  "experts": ["PM", "Architect", "UX Designer"],
  "completed_steps": ["input", "analysis"],
  "pending_conflicts": [
    {"priority": "高", "description": "实时性 vs 性能"},
    {"priority": "中", "description": "推送频率限制"}
  ],
  "created_at": "2025-12-31T22:05:30",
  "updated_at": "2025-12-31T22:15:00"
}
```

---

## 9. 触发与命令

### 9.1 触发方式

- `/brainstorm <需求描述>` - 命令触发
- 自然语言明确调用：「启动头脑风暴」「调用 brainstorm」「开始 brainstorm」

不自动触发，需用户明确意图。

### 9.2 子命令

| 命令 | 说明 |
|------|------|
| `/brainstorm <需求描述>` | 启动新的头脑风暴 |
| `/brainstorm list` | 列出历史记录 |
| `/brainstorm show <ID>` | 查看指定记录详情 |
| `/brainstorm resume <ID>` | 恢复中断的记录 |

---

## 10. 中断恢复

### 10.1 机制

支持断点续跑，通过 `status.json` 记录进度。

### 10.2 恢复流程

```
用户: /brainstorm resume FEAT-20251231220530-a3f2
    │
    ▼
读取 status.json
    │
    ▼
┌─────────────────────────────────────────────┐
│ 恢复需求: FEAT-20251231220530-a3f2          │
│ 当前阶段: 冲突解决                           │
│ 已完成: 输入、分析                           │
│ 待处理冲突: 2 个                             │
│                                             │
│ [C]ontinue 继续                             │
│ [R]estart 重新开始                          │
└─────────────────────────────────────────────┘
```

---

## 11. 与现有 Skill 关系

| Skill | 定位 | 使用场景 |
|-------|------|----------|
| brainstorm | 多专家协作规划 | 大型/复杂任务 |
| plan | 单代理快速规划 | 中型任务 |
| loop | 执行循环 | brainstorm/plan 产出后的实施 |
| oracle | 综合/裁决 | brainstorm 内部调用 |

### 11.1 流程关系图

```
复杂任务 ──► brainstorm ──► issues.csv ──► loop ──► 交付
                │
                └── solution.md, PRD.md, architecture.md

中型任务 ──► plan ──► issues.csv ──► loop ──► 交付

小型任务 ──► 直接执行 ──► 交付
```

---

## 12. 附录

### 12.1 设计原则

1. **文档规范是基础设施**：没有规范的文档结构，多 Agent 协作无法可靠进行
2. **文件作为上下文载体**：避免 Task 摘要丢失信息
3. **并行提效 + 串行补边界**：兼顾效率和质量
4. **用户控制权**：关键节点保留用户确认

### 12.2 参考来源

- BMAD-METHOD：专家角色体系、Persona 结构
- Amp 内置机制：Task、Oracle、Skill

---

**文档结束**
