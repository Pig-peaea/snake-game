# 🐍 贪吃蛇 (Snake Game)

一个用纯 HTML/CSS/JavaScript 编写的经典贪吃蛇游戏。

## 🎮 玩法

- 使用**方向键** 或 **WASD** 控制蛇的移动
- 吃到红色食物可以增加分数和蛇的长度
- 撞到墙壁或自己的身体游戏结束
- 速度会随着分数提高而逐渐加快

## 🎯 特性

- 🎨 精美的视觉效果（渐变蛇身、发光食物）
- 📱 支持移动端触摸滑动和方向键按钮
- 🏆 本地最高分记录（localStorage）
- ⏯️ 暂停/继续功能
- 🔊 简易音效反馈
- ⌨️ 键盘快捷键：空格开始，P 暂停

## 🚀 快速开始

直接用浏览器打开 `index.html` 即可开始游戏。

或者使用任意本地服务器：

```bash
# Python 3
python -m http.server 8000

# Node.js (需要安装 http-server)
npx http-server
```

然后在浏览器中打开 `http://localhost:8000`。

## 📁 文件结构

```
snake-game/
├── index.html   # 游戏主文件（包含 HTML/CSS/JS）
└── README.md    # 项目说明
```

## 🛠 技术栈

- 纯 HTML5 Canvas
- 原生 JavaScript (ES6+)
- CSS3 动画与渐变

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
