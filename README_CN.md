# Claude Code Smart Skill

> 智能任务执行器 - 自动评估复杂度、拆分任务、并行执行、汇总结果；降低长上下文带来的认知负担。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Compatible-blue.svg)](https://claude.ai/code)

[English](README.md)

## 为什么需要 Smart Skill？

在 Claude Code 中处理复杂任务时，长上下文会导致：
- **理解偏差** - 重要细节在冗长对话中丢失
- **信息污染** - 无关上下文影响决策
- **认知过载** - 信息量过大难以处理

Smart Skill 通过以下方式解决这些问题：
- **任务拆分** - 将复杂任务拆分为独立子任务，每个子任务拥有干净的上下文
- **并行执行** - 提高执行效率
- **结构化规划** - 确保不遗漏任何细节

## 功能特性

- **自动复杂度评估** - 从 5 个维度评估任务复杂度（范围、依赖、不确定性、测试、风险）
- **智能任务拆分** - 将复杂任务拆分为 2-5 个可管理的子任务
- **并行执行** - 最多 5 个子任务并发执行
- **进度持久化** - 随时使用 `/smart resume` 恢复中断的任务
- **共享上下文** - 在所有子任务间保持一致性
- **冲突检测** - 在汇总阶段识别并解决冲突
- **预览模式** - 使用 `--dry-run` 只看规划不执行

## 安装

### 快速安装

将 `smart.md` 复制到 Claude Code 命令目录：

**macOS / Linux:**
```bash
mkdir -p ~/.claude/commands
curl -o ~/.claude/commands/smart.md https://raw.githubusercontent.com/hanfengchui/claude-code-smart-skill/main/smart.md
```

**Windows (PowerShell):**
```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\commands"
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/hanfengchui/claude-code-smart-skill/main/smart.md" -OutFile "$env:USERPROFILE\.claude\commands\smart.md"
```

### 手动安装

1. 从本仓库下载 `smart.md`
2. 复制到 `~/.claude/commands/`（macOS/Linux）或 `%USERPROFILE%\.claude\commands\`（Windows）
3. 重启 Claude Code 或开始新会话

## 快速开始

```bash
# 自动评估复杂度并执行（推荐）
/smart 实现带 JWT 的用户认证功能

# 只预览规划，不执行
/smart --dry-run 重构支付模块

# 强制简单模式，适合小任务
/smart simple 修复 README 中的拼写错误

# 强制复杂模式，适合大型重构
/smart complex 重建整个 API 层

# 查看任务历史
/smart list

# 恢复中断的任务
/smart resume "用户认证"

# 清理旧任务（>30天）
/smart clean
```

## 命令参考

| 命令 | 说明 |
|------|------|
| `/smart <任务>` | 自动评估复杂度并执行 |
| `/smart --dry-run <任务>` | 只规划不执行 |
| `/smart --name "名称" <任务>` | 使用自定义任务名称执行 |
| `/smart simple <任务>` | 强制简单模式（不拆分） |
| `/smart complex <任务>` | 强制复杂模式（必须拆分） |
| `/smart list` | 查看任务历史 |
| `/smart resume <名称>` | 恢复中断的任务 |
| `/smart clean` | 清理 30 天前的任务 |
| `/smart help` | 显示帮助 |

## 工作原理

### Phase 0：复杂度评估

从 5 个维度评估任务复杂度：

| 维度 | 低 | 中 | 高 |
|------|-----|--------|------|
| 变更范围 | 1-2 个文件 | 3-5 个文件 | 6+ 个文件 |
| 依赖影响 | 无 | 1 个模块 | 多个模块 |
| 不确定性 | 需求清晰 | 部分未知 | 大量未知 |
| 测试影响 | 无变更 | 部分更新 | 大量变更 |
| 风险级别 | 最小 | 中等 | 显著 |

**复杂度判定：**
- **低**（≤1 个高）：直接执行
- **中**（2-3 个高）：拆分为 2-3 个子任务
- **高**（≥4 个高）：拆分为 4-5 个子任务

### Phase 1：深度规划

对于中/高复杂度任务：
1. 创建详细执行计划
2. 生成共享上下文文档
3. 拆分为独立子任务
4. 映射任务间依赖关系

### Phase 2：并行执行

- 根据依赖图调度任务
- 最多 5 个子任务并行运行
- 每个子任务接收共享上下文
- 失败时自动重试（最多 2 次）
- 每个任务 30 分钟超时

### Phase 3：结果汇总

- 收集所有子任务结果
- 检测冲突（同一文件被修改、接口不一致）
- 生成综合摘要报告
- 遇到冲突时提示用户决策

## 目录结构

任务数据持久化在 `.claude/smart-tasks/`：

```
.claude/smart-tasks/
└─ 2026-01-30_用户认证/
   ├─ plan.md              # 规划文档
   ├─ shared-context.md    # 所有任务的共享上下文
   ├─ progress.json        # 进度状态（用于恢复）
   ├─ tasks/
   │  ├─ task-1.md         # 子任务 1 结果
   │  ├─ task-2.md         # 子任务 2 结果
   │  └─ ...
   └─ summary.md           # 最终摘要报告
```

## 可选依赖

Smart Skill 可独立运行，但与以下 MCP 工具集成可增强功能：

| 工具 | 用途 | 降级方案 |
|------|---------|----------|
| `sequential-thinking` | 结构化分析 | 手动分析模板 |
| `shrimp-task-manager` | 任务持久化 | 内存中跟踪 |

## 使用示例

### 示例 1：简单 Bug 修复

```bash
/smart simple 修复 UserService.java 中的空指针异常
```

输出：
```
/smart 复杂度评估
- 任务: 修复空指针异常
- 复杂度: 低
- 直接执行，不拆分...

[直接修复 bug]
```

### 示例 2：功能实现

```bash
/smart 实现工单提醒功能，支持邮件和短信通知
```

输出：
```
/smart 复杂度评估
- 任务: 工单提醒功能
- 复杂度: 中
- 评估要点:
  - 变更范围: 中（4 个文件）
  - 依赖影响: 中（通知模块）
  - 不确定性: 低
  - 测试影响: 中
  - 风险级别: 低

/smart 规划
- 子任务 1: 创建提醒数据模型和仓储
- 子任务 2: 实现通知服务集成
- 子任务 3: 添加 API 端点和调度

[并行执行子任务]

/smart 摘要
- 状态: 完成
- 修改文件: 4
- 新增测试: 8
```

### 示例 3：预览模式

```bash
/smart --dry-run 重构认证模块使用 OAuth2
```

输出：
```
/smart 复杂度评估
- 任务: OAuth2 认证重构
- 复杂度: 高

/smart 规划预览（dry-run）
- 子任务 1: 添加 OAuth2 依赖和配置
- 子任务 2: 实现 OAuth2 提供者集成
- 子任务 3: 迁移现有认证端点
- 子任务 4: 更新前端认证流程
- 子任务 5: 添加集成测试

[不执行 - 仅预览]
```

## 常见问题

### Q: 为什么 Smart Skill 找不到我的文件？

Smart Skill 通过查找 `.git`、`package.json`、`pom.xml` 等标记自动检测项目根目录。如果检测失败：
1. 检查启动时的项目检测输出
2. 在运行 `/smart` 前切换到项目根目录

### Q: 可以自定义复杂度阈值吗？

目前阈值是固定的。未来版本可能会添加自定义阈值功能。

### Q: 如何取消正在运行的任务？

按 `Ctrl+C` 中断。使用 `/smart list` 和 `/smart resume` 稍后继续。

### Q: 子任务失败会怎样？

Smart Skill 会自动重试最多 2 次。如果仍然失败，会暂停并询问你的决定。

## 贡献

欢迎贡献！请：

1. Fork 本仓库
2. 创建功能分支（`git checkout -b feature/amazing-feature`）
3. 提交更改（`git commit -m 'Add amazing feature'`）
4. 推送到分支（`git push origin feature/amazing-feature`）
5. 开启 Pull Request

## 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件。

## 致谢

- 为 Anthropic 的 [Claude Code](https://claude.ai/code) 构建
- 灵感来自任务管理最佳实践和并行执行模式

## 相关项目

- [Claude Code](https://claude.ai/code) - AI 编程助手
- [shrimp-task-manager](https://github.com/shrimp-cloud/shrimp-task-manager) - MCP 任务管理工具
