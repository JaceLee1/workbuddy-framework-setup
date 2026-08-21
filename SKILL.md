---
name: workbuddy-framework-setup
description: 为团队新成员或新机器搭建标准化的 WorkBuddy 工作框架（目录骨架 00-99 + 通用总控规则 + 项目权限隔离模板 + 状态页）。当用户说"搭建 WorkBuddy 框架""初始化我的 WorkBuddy 架构""配置统一的工作空间目录规范""给团队建立 WorkBuddy 项目隔离"时使用。This skill should be used when a user wants to bootstrap or standardize their WorkBuddy workspace layout, control rules, or project isolation.
agent_created: true
---

# WorkBuddy 框架搭建

## Overview

本 skill 封装一套经过验证的 WorkBuddy 工作框架，用于在新机器或新成员环境快速落地统一的工作空间结构、总控规则与项目权限隔离规范。框架以"一个 IP / 一个客户 / 一个项目 = 一个独立工作空间"为核心，强调权限隔离、资料不串、目标不散。

## When to use

- 用户说"搭建 WorkBuddy 工作框架""初始化我的 WorkBuddy 架构""配置统一目录规范"。
- 团队新成员入职，需要按统一标准建立 WorkBuddy 工作空间。
- 需要给某个具体业务建立独立项目工作空间与权限隔离规则。
- 用户希望把现有架构复制/分享给同事。

## 安装（给同事）

将整个 `workbuddy-framework-setup` 目录复制到目标机器的用户级 skills 路径：

- macOS / Linux：`~/.workbuddy/skills/workbuddy-framework-setup/`
- Windows：`%USERPROFILE%\.workbuddy\skills\workbuddy-framework-setup\`

复制后无需额外注册，WorkBuddy 启动时会自动识别。详细步骤见 `references/安装与分享说明.md`。

## 搭建流程

执行搭建时，按以下顺序操作，全部为在用户 WorkBuddy 根目录下创建，不触碰任何已有客户资料：

1. **确认根目录**：先只读检查根目录是否已存在同名目录，避免覆盖。默认根目录为 `/Users/<user>/Workbuddy`（macOS）或等效路径。
2. **创建目录骨架**：
   - `00_WorkBuddy系统中控台/`（总控窗口，放 CODEBUDDY.md 与状态页）
   - `01_项目中心/`（各独立项目工作空间）
   - `02_自动化/`
   - `03_工具能力/`（模板、Skill、复用资产）
   - `90_临时任务/`
   - `99_待清理复核/`
3. **写入总控规则**：从 `references/通用CODEBUDDY.md` 复制内容到 `00_WorkBuddy系统中控台/CODEBUDDY.md`，并提示用户把第六节 `{{COMPANY_NAME}}` 与 `{{CLI_PROFILE}}` 替换为自己的主体与飞书 CLI profile。
4. **写入状态页**：从 `references/状态页模板.md` 复制为 `00_WorkBuddy系统中控台/WORKBUDDY_STATUS.md`，填入当前日期与初始状态。
5. **放置隔离模板**：把 `references/项目权限隔离模板.md` 复制到 `03_工具能力/项目权限隔离模板/CODEBUDDY.md`，供后续新建项目复制使用。
6. **创建首个项目（可选）**：若用户已给出项目信息，按隔离模板生成 `01_项目中心/<项目名>/CODEBUDDY.md`，填入项目名称、所属主体、CLI profile、允许系统、允许/禁止数据。
7. **收口报告**：说明创建了哪些目录与文件、原文件是否受影响、还需要用户填哪些占位符。

## 模板清单

- `references/通用CODEBUDDY.md` — 脱敏后的总控规则（第六节为占位符，需用户填写公司名与 CLI profile）
- `references/项目权限隔离模板.md` — 新建项目时复制填写的权限隔离规则模板
- `references/状态页模板.md` — WORKBUDDY_STATUS.md 空壳
- `references/安装与分享说明.md` — 同事安装与分享步骤

## 安全与脱敏

- 本 skill 不含任何客户资料、合同金额、联系方式或飞书凭证。
- 搭建过程只创建空目录与通用规则文件，绝不读取或复制 `~/.lark-cli/` 配置。
- 提醒用户：分享本 skill 时，不要附带自己的项目目录、`.workbuddy/memory/` 或个人资料。
- 涉及飞书 CLI 的写入、删除、发布等高危操作，必须单独向用户确认，不在搭建流程中自动执行。
