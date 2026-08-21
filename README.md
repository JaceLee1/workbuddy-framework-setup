# WorkBuddy 工作框架搭建模板

一套经过验证的 WorkBuddy 工作框架，用于在新机器或新成员环境快速落地**统一的工作空间结构、总控规则与项目权限隔离规范**。

核心理念：**一个 IP / 一个客户 / 一个项目 = 一个独立工作空间**，强调权限隔离、资料不串、目标不散。

## 这个仓库是什么

这是一个 WorkBuddy **Skill**（技能），安装后只需说一句话，就能自动帮你把工作目录搭成标准骨架，并写入总控规则与项目隔离模板。

> 注意：本仓库为**脱敏通用版**。所有公司名、CLI profile、项目名均为占位符（`{{...}}`），使用前请按自己的情况替换。仓库内不含任何客户资料、合同金额、联系方式或飞书凭证。

## 目录结构

```
workbuddy-framework-setup/
├── SKILL.md                       # 技能主文件：搭建流程与触发词
└── references/
    ├── 通用CODEBUDDY.md           # 脱敏总控规则（第六节为占位符）
    ├── 项目权限隔离模板.md        # 新建项目时复制填写的权限隔离规则
    ├── 状态页模板.md              # WORKBUDDY_STATUS.md 空壳
    └── 安装与分享说明.md          # 同事安装与分享步骤
```

## 骨架预览

搭建后你的 WorkBuddy 根目录会是：

```
Workbuddy/
├── 00_WorkBuddy系统中控台/   # 总控窗口：CODEBUDDY.md + WORKBUDDY_STATUS.md
├── 01_项目中心/              # 每个 IP / 客户 / 项目一个独立目录
├── 02_自动化/                # 自动化任务
├── 03_工具能力/              # 模板、Skill、复用资产
├── 90_临时任务/              # 一次性、未归类任务
└── 99_待清理复核/            # 待确认删除/归档的目录
```

## 安装方法

详见 [`references/安装与分享说明.md`](references/安装与分享说明.md)。简述：

1. 把整个 `workbuddy-framework-setup` 目录放到用户级 skills 路径：
   - macOS / Linux：`~/.workbuddy/skills/workbuddy-framework-setup/`
   - Windows：`%USERPROFILE%\.workbuddy\skills\workbuddy-framework-setup\`
2. 重启或新建一个 WorkBuddy 对话。
3. 说出任意一句触发语即可：
   - “搭建 WorkBuddy 工作框架”
   - “初始化我的 WorkBuddy 架构”
   - “给我配置统一的工作空间目录规范”

## 权限与安全

- 搭建过程只创建空目录与通用规则文件，**绝不读取或复制** `~/.lark-cli/` 等凭证配置。
- 飞书 CLI 的写入、删除、公开发布等高危操作，必须你本人逐次确认，Skill 不会自动执行。
- 分享本 Skill 时，请勿附带你自己的项目目录或个人记忆。

## License

MIT —— 可自由使用、修改和再分发。
