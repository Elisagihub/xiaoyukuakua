# 项目总览

## 项目名称
**小雨姐姐夸夸站** (Xiaoyu Praise Station)

## 项目简介
一个可爱的单页 Web 应用，专门用来夸赞"小雨姐姐"。点击按钮随机展示夸赞语，配以粉色系视觉风格和丰富的交互动效。

## 目录结构
```
AICoding/
├── xiaoyu-praise.html     # 主应用（单文件 HTML + CSS + JS）
├── xiaogou.png            # 小雨姐姐头像图片
├── docs/                  # 项目文档
│   ├── project-overview.md   # 本文件 - 项目总览
│   ├── requirements.md       # 需求文档
│   ├── tech-spec.md          # 技术规范
│   └── design-spec.md        # 设计规范
├── dev-journal/           # 开发日志
│   └── YYYY-MM-DD.md         # 每日开发记录
├── CLAUDE_AIcoding.md     # Claude Code 项目指引
└── .claude/               # Claude Code 配置
```

## 技术栈
| 层级 | 技术 |
|------|------|
| 结构 | HTML5 |
| 样式 | CSS3 (animation, flexbox, backdrop-filter) |
| 逻辑 | Vanilla JavaScript (ES6+) |
| 字体 | Google Fonts - ZCOOL KuaiLe |
| 外部依赖 | 无（仅 Google Fonts CDN） |

## 核心功能
- 随机夸赞语展示（28 条，Fisher-Yates 洗牌不重复）
- 双 Canvas 粒子系统（背景飘落 + 点击撒花）
- 夸夸计数器 + 每 10 次彩蛋特效
- 点击按钮/头像/页面空白均可触发
- 虚拟形象展示

## 版本
- 当前版本: v1.0.0
- 创建日期: 2026-06-28
