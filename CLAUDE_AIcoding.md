# CLAUDE.md — 小雨姐姐夸夸站

本文件为 Claude Code 在此仓库工作时提供项目指引。

## 项目简介

**小雨姐姐夸夸站** — 一个可爱的单页 Web 应用，用于夸赞"小雨姐姐"。点击按钮随机展示夸赞语，配合粉色系视觉、Canvas 粒子特效和丰富动效。

- 技术栈：单文件 HTML5 + CSS3 + Vanilla JS (ES6+)
- 外部依赖：仅 Google Fonts (ZCOOL KuaiLe)
- 主文件：[xiaoyu-praise.html](xiaoyu-praise.html)
- 头像图片：[xiaogou.png](xiaogou.png)

## 开发规范（必读）

开始任何开发任务前，先阅读以下标准文件：
- 需求文档：[docs/requirements.md](docs/requirements.md) — 功能需求清单及实现状态
- 技术规范：[docs/tech-spec.md](docs/tech-spec.md) — 架构、分层、动画规范、JS 模块划分
- 设计规范：[docs/design-spec.md](docs/design-spec.md) — 配色表、字体、间距、阴影、动画参数
- 项目总览：[docs/project-overview.md](docs/project-overview.md) — 目录结构、技术栈、版本

## 开发日志

每次开发结束后，在 [dev-journal/](dev-journal/) 目录下创建或更新当日日志文件，格式 `YYYY-MM-DD.md`。

日志应包含：
- 已完成事项（checkbox 格式）
- 技术要点/决策记录
- 待办事项

示例：[dev-journal/2026-06-28.md](dev-journal/2026-06-28.md)

## 工作流程

1. 阅读 `docs/` 中相关规范文件，理解现有架构
2. 分步实施，每步确认无误后再继续
3. 修改代码后更新对应的 docs 文档保持同步
4. 在 `dev-journal/` 记录当日完成事项
5. 提交前展示变更摘要，不自动 commit/push

## 代码风格约束

- HTML/CSS/JS 均在单文件中内嵌，不引入外部框架
- CSS 动画使用 `transform` + `opacity`（GPU 加速）
- JavaScript 使用 ES6+ 语法，IIFE 作用域
- Canvas 动画注意 RAF 生命周期管理，避免泄漏
- 移动端优先，新功能必须适配 320px 宽度

## 权限

`.claude/settings.local.json` 配置了以下权限：
- WebSearch
- pip3 install
- python3 执行
- Git 日志查询

如需新增权限，通过 `/permissions` 命令管理。
