# hey👋-buddy🥚🐣🐔

> Claude Code 宠物管理器 —— 自由挑选、一键切换、安全备份

![npm](https://img.shields.io/badge/npm-@hope666/hey--buddy-cb3837?logo=npm)
![License](https://img.shields.io/badge/license-Apache--2.0-16a34a)
![Node](https://img.shields.io/badge/node-%E2%89%A520-339933?logo=node.js)
![Target](https://img.shields.io/badge/target-Claude__Code__buddy-7c3aed)
![i18n](https://img.shields.io/badge/i18n-%E4%B8%AD%E6%96%87%20%7C%20English-f59e0b)

---

## 🚀 三秒上手

确保你已经装好了 [Node.js](https://nodejs.org/)（≥ 20）和 [Claude Code](https://docs.anthropic.com/en/docs/claude-code)，然后打开终端：

```bash
npm install -g @hope666/hey-buddy   # 安装
hey                                  # 启动，就这么简单
```

> 没装 Node？去 [nodejs.org](https://nodejs.org/) 下一个合适的 LTS 版本就行，装完重开终端即可。

---

## ❓这是什么？

在新版Claude Code中引入了新的宠物系统，输入 **/buddy** 即可获得自己的宠物

每个人的 buddy 都不一样：不同的物种、不同的稀有度、不同的眼睛和帽子。但 Claude Code 默认只给你随机分配一只，想换？没门。

**hey-buddy 就是来解决这个问题的。**

它让你可以：

- 浏览你账号下所有 **90 种** buddy 组合
- 按稀有度、物种自由筛选
- 一键切换到你喜欢的那只
- 随时保存和恢复，不怕丢

```
╭──────────────────────────────────────────────────╮
│  hey-buddy                                       │
│  Current: Pickle                                 │
│  Skeleton: Legendary Dragon · ✦ · crown · shiny  │
│  Profiles: 5 · Claude Backups: 3                 │
╰──────────────────────────────────────────────────╯
```

---

## 🥚宠物图鉴

每个 buddy 由以下属性组合而成：

### 🌈稀有度 × 5

| 稀有度 | 概率 | 基础属性 |
|:---:|:---:|:---:|
| ★ Common | 60% | 5 |
| ★★ Uncommon | 25% | 15 |
| ★★★ Rare | 10% | 25 |
| ★★★★ Epic | 4% | 35 |
| ★★★★★ Legendary | 1% | 50 |

### 物种 × 18

<table>
  <tr>
    <td align="center">Duck🦆</td>
    <td align="center">Goose🦢</td>
    <td align="center">Blob🫧</td>
    <td align="center">Cat🐱</td>
    <td align="center">Dragon🐉</td>
    <td align="center">Octopus🐙</td>
  </tr>
  <tr>
    <td align="center">Owl🦉</td>
    <td align="center">Penguin🐧</td>
    <td align="center">Turtle🐢</td>
    <td align="center">Snail🐌</td>
    <td align="center">Ghost👻</td>
    <td align="center">Axolotl🦎</td>
  </tr>
  <tr>
    <td align="center">Capybara🍊</td>
    <td align="center">Cactus🌵</td>
    <td align="center">Robot🤖</td>
    <td align="center">Rabbit🐰</td>
    <td align="center">Mushroom🍄</td>
    <td align="center">Chonk🐷</td>
  </tr>
</table>


### 💅外观特征

| 类型 | 可能的值 |
|:---:|:---|
| 眼睛 | `·`  `✦`  `×`  `◉`  `@`  `°` |
| 帽子 | 无、皇冠、高帽、螺旋桨帽、光环、巫师帽、毛线帽、小鸭帽 |
| 闪光 | 1% 概率出现 ✨ |

### ⚔️战斗属性 × 5

每只宠物都有独立的五维属性值：

```
DEBUGGING ████████████████████░░░░ 82
PATIENCE  ██████████░░░░░░░░░░░░░░ 41
CHAOS     ████████████████████████ 99
WISDOM    ██████████████░░░░░░░░░░ 57
SNARK     ████████░░░░░░░░░░░░░░░░ 33
```

> 5 稀有度 × 18 物种 = **90 种** 宠物组合，每种都有独特的外观和属性。

---

## 🫀核心功能

### 👀宠物图鉴浏览

生成你账号专属的完整图鉴，按稀有度和物种自由筛选，找到你最想要的那只。

### 🏆一键切换

选好宠物后直接应用到 Claude Code，下次打开就能看到新伙伴。

### 🧩随机 Reroll

不想挑？直接摇一只随机的。可以指定稀有度和物种范围，不满意就继续摇。

### 🪎存档管理

把喜欢的宠物保存成存档，随时在多个宠物之间来回切换。

### 🔐安全备份

每次切换前自动备份当前状态。出了任何问题，一键回滚，绝不丢档。

### 🧐切换后校验

应用宠物后会立即回读 Claude Code 的实际状态做二次校验。如果结果不一致，自动回滚——确保你看到的就是你选的。

### 🀄️双语支持

内置中文和英文界面，在设置中一键切换。

---

## 🔧安装

```bash
npm install -g @hope666/hey-buddy
```

安装后输入：

```bash
hey
```

即可进入交互界面。

---

## 使用方式

### 🤓交互模式（推荐）

```bash
hey
```

进入菜单式界面，所有操作都有引导：

```
? 选择操作
❯ 管理现有和已保存的 buddy
  找一个新 buddy
  恢复 Claude 备份
  备份与维护
  设置
  退出
```

### 🧑‍💻命令模式

```bash
hey status                          # 查看当前宠物状态
hey status --json                   # JSON 格式输出

hey profiles                        # 查看所有存档
hey profiles --json

hey catalog                         # 查看完整图鉴
hey catalog --rarity legendary      # 只看传说级
hey catalog --species dragon        # 只看龙
hey catalog --refresh               # 重新生成图鉴

hey restore <backupId>              # 恢复指定备份
```

---

## 💻使用示例

### ✌️我想挑一只传说级的龙

```
hey → 找一个新 buddy → 浏览图鉴 → 稀有度: Legendary → 物种: Dragon → 保存并应用
```

### 💰我想随便来一只试试

```
hey → 找一个新 buddy → 随机 Reroll → 不满意就继续摇 → 满意了就保存
```

### 🫪我想切回之前的宠物

```
hey → 管理现有 buddy → 已保存的 buddy → 选择存档 → 应用
```

### 😠切完发现不对，想回滚

```
hey → 恢复 Claude 备份 → 选择备份 → 确认恢复
```

---

## 💼工作原理

```
┌─────────────────────────────────────────────┐
│                  hey-buddy                  │
│                                             │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│   │  图鉴浏览 │  │  存档管理  │  │  备份恢复 │  │
│   └────┬─────┘  └────┬─────┘  └────┬─────┘  │
│        │             │             │        │
│   ┌────▼─────────────▼─────────────▼─────┐  │
│   │           核心计算引擎                 │  │
│   │  FNV-1a 哈希 → Mulberry32 伪随机       │  │
│   │  与 Claude Code 官方算法完全一致        │  │
│   └────────────────┬─────────────────────┘  │
│                    │                        │
└────────────────────┼────────────────────────┘
                     │  读取 / 写入 / 备份 / 校验
                     ▼
          ┌─────────────────────┐
          │    Claude Code CLI  │
          │   (本机安装的实例)    │
          └─────────────────────┘
```

**关键设计：**

- hey-buddy 的宠物计算算法与 Claude Code 官方逻辑**完全一致**
- 同一个账号 + 同一个编号 = 一定算出同一只宠物
- 每次写入前自动备份，写入后回读校验
- 校验不通过自动回滚，不会留下脏状态

---

## 🈚️🛜本地数据

所有数据存储在 `~/.hey-buddy/` 目录下：

```
~/.hey-buddy/
├── profiles.json          # 宠物存档
├── state.json             # 运行状态（语言、活跃存档等）
├── catalog.json           # 图鉴缓存
└── backups/claude/        # Claude Code 备份快照
```

纯本地存储，不联网，不同步，不上传。

---

## 环境要求

- Node.js ≥ 20
- 已安装 Claude Code CLI（`claude` 命令可用）

---

## 协议

[Apache-2.0](LICENSE)
