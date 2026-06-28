# 技术规范 — 小雨姐姐夸夸站

## 1. 架构概述

单文件 HTML 应用，所有 CSS/JS 内嵌。无构建工具，直接浏览器打开。

## 2. 文件结构（HTML 内部）

### Canvas 分层（z-index 堆叠）
```
z=0   #particlesCanvas  背景粒子层（爱心/星星/花朵持续飘落）
z=1   .card             主内容卡片层（毛玻璃）
z=10  #confettiCanvas   撒花特效层（点击时触发）
```

### DOM 结构
```
body
├── <canvas id="particlesCanvas">   背景粒子
├── <canvas id="confettiCanvas">    撒花特效
├── <main class="card">
│   ├── <h1>                       标题
│   ├── <p>                        副标题
│   ├── <div class="avatar-wrap">  头像区
│   │   ├── <span>                 👑 皇冠
│   │   └── <img>                  用户图片
│   ├── <div class="praise-box">   夸赞语区
│   │   └── <p>                    当前夸赞语
│   ├── <button>                   夸夸按钮
│   └── <p class="counter">        计数器
└── <footer>                       底部文字
```

## 3. CSS 规范

### 动画类型及用途
| 动画名 | 用途 | 缓动函数 | 时长 |
|--------|------|----------|------|
| `cardEntry` | 页面入场 | cubic-bezier(0.34,1.56,0.64,1) | 0.8s |
| `avatarPulse` | 头像光晕呼吸 | ease-in-out | 3s 循环 |
| `crownBounce` | 皇冠弹跳 | ease-in-out | 1.5s 循环 |
| `textBounce` | 夸赞语弹入 | cubic-bezier | 0.55s |
| `textSpin` | 夸赞语翻转 | ease-out | 0.5s |
| `textZoom` | 夸赞语缩放 | cubic-bezier | 0.45s |
| `countBump` | 计数器跳动 | ease-out | 0.4s |
| `toastPop` | 彩蛋提示 | ease-out | 2.5s |

### 响应式断点
| 断点 | 目标 |
|------|------|
| 320px+ | 基础手机 |
| 360px- | 小屏优化（padding/尺寸缩小） |
| 768px+ | 平板/桌面（卡片加大） |

## 4. JavaScript 规范

### 模块划分（IIFE 作用域）

```
1. 数据层
   - praises[]           夸赞语库（28 条常量）
   - count               计数器状态
   - queue               洗牌队列

2. 夸赞语逻辑
   - shuffle()           Fisher-Yates 洗牌
   - nextPraise()        获取下一条（避免连续重复）

3. 背景粒子系统
   - particles[]         粒子数组
   - createParticle()    粒子工厂
   - drawParticles()     requestAnimationFrame 循环

4. 撒花特效系统
   - confettiParticles[] 特效粒子数组
   - spawnConfetti()     粒子生成（普通/彩蛋两种规模）
   - drawConfetti()      requestAnimationFrame（自动停止）

5. 交互动效
   - animateText()       随机选择 3 种动画之一
   - handlePraise()      主事件处理函数

6. 初始化
   - init()              resize + 粒子初始化 + 启动循环
```

### 彩蛋触发条件
```js
if (count % 10 === 0) {
  triggerConfetti(true);   // 大规模爱心爆炸
  showEasterEggToast();    // Toast 提示
}
```

### 事件监听
- `click` on `#praiseBtn` → handlePraise()
- `click` on `#avatarImg` → handlePraise()
- `click` on `document` (排除按钮和卡片内) → handlePraise()
- `touchend` on `#praiseBtn` → handlePraise()（移动端防双击缩放）
- `resize` on `window` → 重新计算 Canvas 尺寸

## 5. 性能考虑
- Canvas 粒子数量限制：背景 45 个、普通撒花 40 个、彩蛋 120 个
- 撒花动画自动停止（粒子生命值归零后取消 RAF）
- 所有动画使用 CSS transform（GPU 加速）
- 无 requestAnimationFrame 泄漏（撒花停止时清除）

## 6. 外部依赖
| 依赖 | 用途 | 加载方式 |
|------|------|----------|
| Google Fonts ZCOOL KuaiLe | 圆体字体 | `<link>` CDN |

无其他外部依赖。
