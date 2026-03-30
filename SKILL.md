---
name: sequential-thinking
license: MIT
description:
  结构化链式思考工具，用于复杂问题的分步推理、假设验证、分支探索和动态修正。
  触发场景：面对复杂架构决策、多步调试推理、方案对比分析、不确定需求的拆解、需要回溯修正的规划任务。
  当问题需要多步深度思考而非单次直觉回答时使用。
metadata:
  version: "0.2.0"
  source: "https://github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking"
---

# Sequential Thinking Skill

结构化、可回溯的链式思考方法论。通过 MCP Tool `sequentialthinking` 执行，每一步思考都有编号、可修正、可分支。

## 何时触发

- **复杂问题拆解**：问题无法一步得出结论，需要分步推理
- **方案对比**：多个候选方案需要逐一分析优劣
- **架构决策**：选型涉及 trade-off，需要列出假设并逐一验证
- **调试推理**：多步因果链排查，需要回溯修正错误假设
- **需求拆解**：模糊需求需要逐步澄清边界和约束
- **不确定场景**：信息不完整，需要在思考过程中动态调整方向

## 前置条件

需要已配置 Sequential Thinking MCP Server。在 `claude_desktop_config.json` 或 `settings.json` 中添加：

```json
{
  "mcpServers": {
    "sequential-thinking": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]
    }
  }
}
```

## 核心工具

使用 MCP Tool `sequentialthinking`，参数说明：

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `thought` | string | Y | 当前思考步骤的内容 |
| `nextThoughtNeeded` | boolean | Y | 是否需要继续思考 |
| `thoughtNumber` | integer | Y | 当前步骤编号（从 1 开始） |
| `totalThoughts` | integer | Y | 预估总步骤数（可动态调整） |
| `isRevision` | boolean | N | 是否在修正之前的思考 |
| `revisesThought` | integer | N | 修正的是哪一步（配合 isRevision） |
| `branchFromThought` | integer | N | 从哪一步开始分支 |
| `branchId` | string | N | 分支标识符 |
| `needsMoreThoughts` | boolean | N | 到达预估终点但需要更多步骤 |

## 方法论

### 第一步：定义问题和预估

1. 明确问题的边界和成功标准
2. 给出初始 `totalThoughts` 预估（可后续调整）
3. 开始第一步分析

### 第二步：链式推理

每一步思考应该：
- 基于前一步的结论推进，或指出前一步的漏洞
- 过滤无关信息，聚焦当前步骤的核心问题
- 当发现方向错误时，使用 `isRevision` + `revisesThought` 回溯修正

### 第三步：假设生成与验证

- 在推理到一定阶段后，生成解决方案假设
- 用后续步骤验证假设是否成立
- 验证失败则修正假设或分支探索

### 第四步：分支探索（可选）

- 使用 `branchFromThought` + `branchId` 探索替代路径
- 适合方案对比、多解法并行探索
- 每个分支有独立的 `branchId`，不会混淆

### 第五步：收敛结论

- 当假设经过验证且满意时，设置 `nextThoughtNeeded: false`
- 在最后一步给出明确的最终答案
- 不要过早结束——只有真正满意时才收尾

## 使用模式

### 模式一：线性推理

最常用的模式，一步步推进分析：

```
Step 1: 理解问题 → nextThoughtNeeded: true
Step 2: 列出约束条件 → nextThoughtNeeded: true
Step 3: 生成假设 → nextThoughtNeeded: true
Step 4: 验证假设 → nextThoughtNeeded: true
Step 5: 得出结论 → nextThoughtNeeded: false
```

### 模式二：回溯修正

发现之前的推理有误时修正：

```
Step 1: 初始分析 → nextThoughtNeeded: true
Step 2: 发现 Step 1 有遗漏 → isRevision: true, revisesThought: 1, nextThoughtNeeded: true
Step 3: 基于修正后重新推理 → nextThoughtNeeded: true
Step 4: 得出结论 → nextThoughtNeeded: false
```

### 模式三：分支探索

并行探索多条路径：

```
Step 1: 列出方案 A 和 B → nextThoughtNeeded: true
Step 2: 分析方案 A → nextThoughtNeeded: true
Step 3: 分析方案 B → branchFromThought: 1, branchId: "plan-b", nextThoughtNeeded: true
Step 4: 对比得出结论 → nextThoughtNeeded: false
```

## 输出格式

每次调用返回 JSON：

```json
{
  "thoughtNumber": 3,
  "totalThoughts": 5,
  "nextThoughtNeeded": true,
  "branches": ["plan-b"],
  "thoughtHistoryLength": 3
}
```

- `thoughtNumber` / `totalThoughts`：当前进度
- `nextThoughtNeeded`：是否继续
- `branches`：已创建的分支列表
- `thoughtHistoryLength`：累计思考步骤数

## 关键原则

1. **动态调整**：`totalThoughts` 不是死的，随时可以往上加或往下减
2. **勇于修正**：发现错误假设立刻用 `isRevision` 标记修正，不要将错就错
3. **敢于分支**：不确定哪条路对就开分支，两条都走走看
4. **不过早结束**：只有真正对结论有信心时才设 `nextThoughtNeeded: false`
5. **过滤噪音**：每一步只关注和当前推理相关的内容，忽略无关信息
