# StepDeck · 逐步点击式演讲幻灯片

[English](README.md) · **中文**

## 🚀 一句话上手

仓库地址：**https://github.com/PNmiracle/StepDeck**

把下面这段 Prompt 复制给任意 AI Agent（Claude Code、Claude、Codex、ChatGPT 等），它会读取这个 skill、帮你安装好，然后一步步教你使用：

```text
请阅读这个仓库：https://github.com/PNmiracle/StepDeck
（如果你打不开链接，我会把 SKILL.md 和 README.zh-CN.md 发给你。）

1. 先完整阅读 SKILL.md 和 README.zh-CN.md，理解 StepDeck（interactive-step-slides）这个 skill 能做什么。
2. 帮我在你当前的环境里安装这个 skill：
   - Claude Code：复制到 ~/.claude/skills/interactive-step-slides/
   - Codex：复制到 ~/.codex/skills/interactive-step-slides/（或项目里的 .agents/skills/）
   - 如果你不能直接安装（比如网页版聊天），就把 SKILL.md 作为本次对话的规范来遵循；
     如果是 ChatGPT，再告诉我怎么用 gpt/custom-gpt-instructions.md 建一个自定义 GPT。
   安装完成后告诉我装在哪里、怎么确认已生效。
3. 然后一步步教我使用，每一步做完等我确认再继续：
   ① 问我要演讲材料（PPT / PDF / 讲义 / 论文）、讲哪部分、时长、观众已经知道什么；
   ② 帮我选一个最简单的运行例子；
   ③ 生成第一版逐步点击的 HTML 演示（带彩色箭头和逐字稿）；
   ④ 教我怎么检查（→ 推进、P 看讲稿、F 开关箭头）和怎么提修改意见；
   ⑤ 教我发布到 GitHub Pages，以及正式演讲时怎么开观众窗口。
请用中文和我交流。
```


StepDeck 是一个 AI skill（内部名 `interactive-step-slides`），**Claude 和 GPT 都能用**。它可以把 PPT、讲义、论文章节变成**点一下走一步**的 HTML 演示，特别适合推导多、公式多的技术报告和证明类演讲。

| 能用在哪 | 方式 |
|---|---|
| Claude Code / claude.ai | 作为 skill 安装（`SKILL.md`） |
| OpenAI Codex（CLI / IDE / ChatGPT 桌面版） | 作为 skill 安装（同一个 `SKILL.md`，遵循开放的 agent skills 标准） |
| ChatGPT 网页版 | 建一个自定义 GPT（`gpt/custom-gpt-instructions.md` + 知识库文件） |

- 每点一次，页面上只出现一步；
- 彩色箭头标出新公式里每一项是从哪来的；
- 演讲者视图里有逐字稿，跟着点击同步滚动，公式都写好了怎么念。

做出来的演示就是一个 HTML 文件，用浏览器打开就能讲，不需要安装别的软件。

**在线示例**（打开后按 **P** 看演讲者视图，按 **→** 推进）
- 长证明演讲：<https://pnmiracle.github.io/ece723-distributed-estimation/converse-slides.html>
- 论文汇报：<https://pnmiracle.github.io/cas746-frank-wolfe/>

---

## 一、有哪些功能

### 页面上（观众看到的）
| 功能 | 说明 |
|---|---|
| 逐步显示 | 每次点击出现一个新元素，最新的推导行会高亮 |
| 彩色箭头 | 新公式里的每一项，用同色的框和连线指回它在前面公式里的来源；公式下方的小标签说明做了什么变换（如"÷ d""代入 (202)"）；互相抵消的项会被划掉 |
| 右侧公式卡片 | 列出本页用到的前面的结果，当前这一步用到的会发光 |
| 当前目标框 | 显示这一页要证明什么，证明到了就变成"✓ reached" |
| 逐行注释 | 当前行自动展开：从哪来、符号含义、白话解释、逐步推导、为什么重要 |
| 动画配图 | 曲线自己画出来、柱子生长、点移动合并，全部跟着点击走 |
| 证明路线条 | 一排小标签，如 (197) → (198) → … → (220)，标出已完成的部分和当前位置 |
| 页脚桥接 | "← 从哪来 … 下一步 →"，帮观众跟上节奏 |
| 荧光笔标记 | 关键短语在出现时会被划上黄色高亮 |

### 演讲者用的
| 功能 | 说明 |
|---|---|
| 逐字稿（按 P） | 页面缩到左边，右边是这一页的完整讲稿，按"进入本页 / Click 1 / Click 2…"分段，当前这段会高亮并自动居中 |
| 公式读法 | 讲稿里每个公式都配一行蓝色的 **Read:**，写明怎么念出来 |
| 过渡句 | 每页讲稿末尾有一句话，引出下一页要回答的问题 |
| 观众窗口 | 再开一个只显示幻灯片的窗口，投到大屏上，两个窗口自动同步 |
| 跳转 | G 打开章节和页面菜单，1–9 跳到第 n 章，点进度条也能跳 |
| 可调宽度 | 拖动讲稿面板左边的分隔条，调整幻灯片和讲稿的比例 |

### 快捷键
| 按键 | 作用 |
|---|---|
| → / 空格 / 点击 | 下一步 |
| ← / 右键 | 上一步 |
| P | 演讲者视图 |
| G | 章节 / 页面菜单 |
| F | 开关箭头 |
| A | 展开全部注释 |
| N | 简短提示 |
| Home / End | 第一页 / 最后一页 |

---

## 二、完整工作流

```
安装 skill → 准备材料 → 提需求生成初稿 → 检查 → 逐页修改 → 发布到 GitHub Pages → 正式演讲
```

### 第 1 步：安装（Claude 或 GPT 任选）

**A. Claude**
- **Claude Code**：把整个文件夹复制到 `~/.claude/skills/interactive-step-slides/`，或者项目里的 `.claude/skills/`。
- **claude.ai**：把文件夹（里面有 `SKILL.md`）打成 zip，在设置里作为自定义 skill 上传。

**B. OpenAI Codex（CLI、IDE 插件、ChatGPT 桌面版）**
`SKILL.md` 用的是开放的 agent skills 格式，Codex 可以直接读。
- 个人使用：复制到 `~/.codex/skills/interactive-step-slides/`
- 放进某个项目：复制到项目里的 `.agents/skills/interactive-step-slides/`
- 重启 Codex，用 `$interactive-step-slides` 调用，或者直接描述任务让它自动匹配。
- 不同版本的路径可能有调整，以 OpenAI 官方文档为准。

**C. ChatGPT 网页版（自定义 GPT）**
1. ChatGPT → Explore GPTs → Create，新建一个 GPT，名字填 StepDeck。
2. 把 `gpt/custom-gpt-instructions.md` 里分隔线以下的内容粘贴到 **Instructions**。
3. 在 **Knowledge** 里上传 `SKILL.md` 和 `template/index.html`。
4. 在 Capabilities 里打开 **Code Interpreter**，这样它能直接生成可下载的 HTML 文件。
5. 保存后就能用。

### 第 2 步：准备材料
把要讲的内容交给 AI，越完整越好：
- 原始材料：PPT、PDF、讲义、论文
- 讲哪一部分，比如"Section III，公式 (150)–(230)"
- 演讲时长，比如 40 分钟
- **上一次课或上一位讲者的内容**（有逐字稿最好）。这样 AI 能区分哪些结论只需要引用、哪些要重新推导。

### 第 3 步：提需求，生成初稿
示例：
> 用 StepDeck（interactive-step-slides），把这篇论文的 Section III 做成逐步点击的演示，带彩色箭头和逐字稿。时长 40 分钟，先用最简单的伯努利例子讲直觉，再进推导。

建议在需求里写清楚：
- 用什么**运行例子**（越简单越好，比如一枚硬币）
- 讲稿用什么语言、风格偏口语还是偏正式
- 是否需要 Q&A 备用页

想自己动手的话，也可以从 `template/index.html` 开始，替换里面的两页示例和数据。

### 第 4 步：检查初稿
1. 用 Chrome 打开 HTML 文件，按 **→** 从头到尾点一遍。
2. 按 **P** 看讲稿，确认每段讲稿跟页面上出现的内容对得上。
3. 看箭头是否指对了来源，公式是否渲染正常。

### 第 5 步：逐页修改
直接截图或描述哪一页哪里不清楚，比如：
- "第 7 页把例子的具体数字写在页面上"
- "这段讲稿再简洁一点，多用比喻"
- "这一步推导看不懂，拆成两步"

每次修改后，让 AI 检查一遍每页讲稿段数和点击数是否一致。

### 第 6 步：发布到 GitHub Pages
这样就能得到一个在线链接，手机、电脑都能打开，方便分享和预览。

1. **建仓库**：在 GitHub 新建一个仓库，比如 `my-talk`，选 Public。
2. **上传文件**：把演示文件上传进去。
   - 命名为 `index.html`，链接最短：`https://<用户名>.github.io/my-talk/`
   - 也可以保留原名，比如 `converse-slides.html`，链接就是 `https://<用户名>.github.io/my-talk/converse-slides.html`
   - 网页上传：仓库页面 → Add file → Upload files → Commit changes
   - 命令行上传：
     ```bash
     git clone https://github.com/<用户名>/my-talk
     cd my-talk
     cp ~/Downloads/deck.html index.html
     git add index.html
     git commit -m "Add talk deck"
     git push
     ```
3. **打开 Pages**：仓库 → Settings → Pages → Build and deployment → Source 选 **Deploy from a branch** → Branch 选 **main**、文件夹选 **/(root)** → Save。
4. **等一两分钟**，刷新 Settings → Pages，页面顶部会显示网址。
5. **以后更新**：改完文件再 push 一次，一两分钟后自动更新。浏览器里按 Cmd+Shift+R（Windows 用 Ctrl+Shift+R）强制刷新。

还可以把逐字稿导出成单独的页面（比如 `script.html`），放进同一个仓库，打印出来排练。

### 第 7 步：正式演讲
1. 用 Chrome 打开**本地的** HTML 文件（GitHub Pages 上的版本用来分享和预览）。
2. 按 **P** 进入演讲者视图，点 **Audience window** 打开观众窗口，把它拖到投影屏幕上并全屏。
3. 在演讲者窗口里按 → 推进，观众窗口会跟着走。
4. 被提问时，按 **G** 跳到对应的 Q&A 备用页。

---

## 三、注意事项

### 准备阶段
- **讲稿段数必须等于点击数 + 1**（"进入本页"加上每次点击各一段）。只要对不上，后面的讲稿就会整体错一拍。每次修改后都要检查。
- **每次点击只讲一个想法**。一步塞太多，页面和讲稿都会乱。
- **箭头的来源要写明确**。不写的话引擎会按字母猜，经常指错。每行 2–5 个箭头最合适，再多就拆行。
- **插入或删除页面后**，按页码编号的数据（公式读法 `READ`、步骤 `STEPS`）要整体平移，否则读法会跑到别的页上。
- HTML 里的 TeX 不要直接写 `<` 或 `>`，要写 `\lt`、`\gt`，否则后面的内容会坏掉。

### 演讲阶段
- **MathJax 需要联网**，没网的话公式显示不出来。演讲前在现场电脑上完整点一遍。
- **观众窗口要用本地文件打开**。在线预览器（比如 artifact 页面）通常会拦截弹出的第二个窗口。
- 第一次在投影设备上用时，先确认观众窗口是全屏的。

### 写讲稿
- 从**最简单的特例**讲起，带具体数字，把例子一直留在屏幕上。
- 关键步骤用**生活化比喻**：限速 vs 一辆车、粗定位 vs 细定位、白送的礼物、预算、拔河、四面墙。
- 推导页不要把长公式整串念完。先说这一步在做什么，再给一个例子里的数字。
- 讲稿里不要出现某个具体同学或老师的名字，用"Section IV""上一节"这类说法。

### 发布到 GitHub Pages
- 仓库要是 **Public**（免费账号的私有仓库不能开 Pages）。
- 页面更新有一两分钟延迟。看不到改动时，先强制刷新。
- 在线版本适合分享，正式演讲还是用本地文件，网络不好时更稳。

### 用 GPT 时
- 自定义 GPT 的 Instructions 有字数上限，所以完整规范放在 Knowledge 文件 `SKILL.md` 里，指令里只写要点。
- 生成的文件很长，如果被截断，让它"继续输出剩余部分"，或者让它用 Code Interpreter 直接生成文件下载。

---

## 四、核心原理（给想改引擎的人）

### 箭头怎么标
| 写法 | 含义 |
|---|---|
| `\class{tX}{…}` | 在 TeX 里给一项打上字母 X |
| `data-srcs="X:197;;Y:^1;;Z:-"` | X 来自 (197)，Y 来自上一行，Z 是新出现的项（只画框，不画箭头） |
| `data-moves="X:÷ d"` | 标签上写的变换 |
| `data-cancel="tX"` | 在上一行里划掉 X |
| `data-from="96-102::作用"` | 允许右侧卡片 96-102 作为箭头起点 |

16 种固定颜色，一个字母一种颜色。同一个量在整条推导里保持同一个字母。

### 讲稿怎么写
```js
SCRIPT[i] = {
  s: ["进入本页说的话", "Click 1 … »公式的读法«", …],  // 长度 = 点击数 + 1
  n: "过渡句：下一页回答什么问题",
  b: ["← from 上一步", "next → 下一步"]               // 页脚
}
```
`»…«` 里的文字会显示成 **Read:** 行。`SHILITE[i]` 里列出要重读的短语。

完整规范见 `SKILL.md`。

---

## 文件

| 文件 | 内容 |
|---|---|
| `SKILL.md` | 完整的 skill：功能、标记、引擎组件、图形做法、踩坑、模板（Claude 和 Codex 通用） |
| `template/index.html` | 可直接运行的最小模板（两页示例） |
| `gpt/custom-gpt-instructions.md` | 自定义 GPT 的指令（粘贴到 ChatGPT 的 Instructions） |
| `README.zh-CN.md` | 中文说明（本文件） |
| `README.md` | 英文说明 |
