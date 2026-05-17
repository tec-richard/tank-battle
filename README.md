# 坦克大战 Battle City

> 一个用纯 HTML5 Canvas + JavaScript 写的经典坦克大战游戏,无任何外部依赖,单文件即可运行。

![game](https://img.shields.io/badge/HTML5-Canvas-orange) ![lang](https://img.shields.io/badge/lang-JavaScript-yellow) ![license](https://img.shields.io/badge/license-MIT-blue)

## 在线试玩

直接在浏览器中打开 `index.html` 即可,或者部署到 GitHub Pages 后访问。

## 特性

- 5 个关卡,地图各有特色(砖墙、钢墙、草丛、水域、冰面)
- 4 种敌方坦克: 基础型(灰)、快速型(绿)、火力型(蓝)、装甲型(红)
- 玩家出生护盾、出生闪烁动画
- 同屏多敌人 AI、自动生成
- 基地保护机制(基地被打中即失败)
- 关卡递进难度: 敌人种类、数量、出生频率随关卡上升
- 计分系统、剩余生命、剩余敌人 HUD

## 操作

| 操作 | 按键 |
| --- | --- |
| 上 | `W` 或 `↑` |
| 下 | `S` 或 `↓` |
| 左 | `A` 或 `←` |
| 右 | `D` 或 `→` |
| 射击 | `空格` |
| 暂停/继续 | `P` |

## 运行

```bash
# 1. 克隆仓库
git clone <repo-url>
cd <repo-name>

# 2. 直接用浏览器打开
open index.html      # macOS
# 或
xdg-open index.html  # Linux
# 或
start index.html     # Windows
```

也可以使用任意静态 HTTP 服务:

```bash
python3 -m http.server 8080
# 然后打开 http://localhost:8080
```

## 部署到 GitHub Pages

1. 仓库 → **Settings** → **Pages**
2. **Source** 选择 `Deploy from a branch`,分支选 `main`,目录选 `/ (root)`
3. 保存后稍等几分钟即可通过 `https://<user>.github.io/<repo>/` 访问

## 游戏元素

| 元素 | 说明 |
| --- | --- |
| 砖墙 | 可被普通子弹打掉一格 |
| 钢墙 | 普通子弹无法摧毁,需升级火力 |
| 草丛 | 可穿越,会遮挡视觉 |
| 水域 | 阻挡坦克,不阻挡子弹 |
| 冰面 | 滑行(预留扩展) |
| 基地 | 中央底部,被击毁则游戏失败 |

## 敌人类型

| 类型 | 颜色 | 特点 | 分值 |
| --- | --- | --- | --- |
| 基础 | 灰 | 普通速度与火力 | 100 |
| 快速 | 绿 | 速度极快 | 200 |
| 火力 | 蓝 | 子弹快,双发 | 300 |
| 装甲 | 红 | 4 点血量 | 400 |

## 目录结构

```
.
├── index.html       # 全部游戏代码 (HTML / CSS / JS)
├── README.md
└── LICENSE
```

## 许可

MIT License — 详见 [LICENSE](LICENSE) 文件。
