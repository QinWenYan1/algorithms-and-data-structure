# Agent 协作入口（CLAUDE.md）

> **工具读取说明**：本仓库沿用已有的 `CLAUDE.md` 作为唯一根目录协作入口，避免多份入口重复维护规则。Claude Code 会自动读取本文件；切换到其他不会自动加载 `CLAUDE.md` 的 Agent 或模型时，开场需显式读取本文件及下方 `agent/` 资料，并按任务显式读取对应技能的 `SKILL.md`。

## 项目定位

本仓库是面向作者本人的 **数据结构与算法学习笔记库**，围绕 [代码随想录](https://programmercarl.com/) 体系整理中文题解与 C++17 代码模板。仓库不含构建系统或测试框架，全部为 Markdown 文档与嵌入 C++ 代码块。

- **正式成果目录**：[代码随想录题目/](代码随想录题目/README.md)（按章节分目录，每章含 `README.md` 导航与单题 `.md` 笔记）及面向读者的 [README.md](README.md)。
- **协作资料目录**：`agent/`（维护项目现状、当前计划、问题账本与可复用方法；进度与待办不写回根 `README.md`）。

## 开始工作时读取

接手工作、切换模型或压缩上下文后，按以下顺序读取并核对最新现场：

1. [项目状态](agent/STATE.md) — 章节盘点、已确认约定、待确认边界与整体路线
2. [当前计划](agent/PLAN.md) — 本轮目标、任务清单、当前步骤与验证记录
3. [问题账本](agent/AUDIT.md) — 与本轮相关的已核实问题与证据
4. 下方对应任务的技能文件，以及本轮实际要读写的笔记/导航文件

## 技能导航

| 工作场景 | 技能路径 |
| --- | --- |
| 新增、补全或按 6 模块规范整理算法题解笔记 | [algo-note-writing](agent/skills/algo-note-writing/SKILL.md) |
| 确定目标并拆分为可验收阶段与任务清单 | [goal-to-plan](agent/skills/goal-to-plan/SKILL.md) |
| 核查疑似概念/公式/复杂度/代码/导航问题 | [verify-before-fix](agent/skills/verify-before-fix/SKILL.md) |
| 问题登记、排入计划与验收回写闭环 | [audit-to-plan](agent/skills/audit-to-plan/SKILL.md) |
| 在聊天中按实际清单汇报进度条与全阶段表 | [plan-progress](agent/skills/plan-progress/SKILL.md) |

## 协作方式与权限边界

- **先出稿件、后由用户指定落盘（已确认）**：修改或补全正式笔记前，先在聊天中给出稿件，再由用户指定由 Agent 写入还是用户自行写入；未经指定不直接修改 `代码随想录题目/` 下的正式笔记或根 `README.md`。
- **逐题推进（已确认）**：按单题节奏推进，通常由用户先写好代码，Agent 在现有草稿基础上核对代码并生成 6 模块笔记。
- **Git 由用户手动执行（已确认）**：Agent 不主动执行 `git commit` / `git push`。
- **先核对现场再动手**：响应用户“已改好请检查”或续写草稿前，必须重新读取实际文件，保留用户原有有效解释、配图与批注。
- **区分内容来源**：明确区分《代码随想录》原资料、用户代码/理解与 Agent 补充内容；发现已有笔记错误先核查再记入 `agent/AUDIT.md`，经用户排期或授权后再改。
- **历史笔记默认不批量翻新（待确认）**：仅对新笔记与用户点名处理的笔记套用完整 6 模块模板，详见 [STATE.md](agent/STATE.md#已确认的设计与协作约定)。

## 项目专属约定

- **单题文件命名**：`代码随想录题目/{topic}/{prefix}_{number}_{english_name}.md`（`array_vector/` 用 `arr_vec_`，`dynamic_programming/` 用 `dp_`，其余与目录名一致）。
- **新笔记规范**：遵循根 [README.md](README.md) 的 6 模块结构（核心思路、关键点、复杂度分析、易错提醒、可选记忆口诀、详细注释版 C++17 代码）及题头链接格式，完整细则与核查项见 [algo-note-writing](agent/skills/algo-note-writing/SKILL.md)。
- **代码编译验证**：仓库无独立源码与构建配置；如需验证某段 C++17 代码是否存在语法或警告问题，可在临时目录使用 `g++ -std=c++17 -Wall -Wextra` 编译检查，勿将临时文件留存于正式笔记目录。
