# 圣诞极光树 · 祝福信笺模板（Christmas Letter Template）

一个开箱即用的单文件圣诞祝福网页：WebGL2 极光、水晶圣诞树、烟花、八音盒音乐，加上**可开关的祝福信笺 + 拍立得合照**。

- 🌐 **在线预览**：https://kevinxie8.github.io/christmas-letter-template/
- 🖱️ **本地双击也能跑**：下载整个仓库后，直接双击 `index.html` 就能离线打开（不依赖服务器）。

![预览](preview.jpg)

## 三种定制方式（按简单程度排序）

### 方式一：改文件顶部配置区（推荐）
用记事本 / VS Code 打开 `index.html`，搜索 **`PAGE_CONFIG`**（就在正文 HTML 结束后的第一个 `<script>` 里），改完保存并刷新页面即可。

| 字段 | 说明 |
|---|---|
| `to` / `from` | 顶部字幕「送给 XX / 来自 XX」；留空 `''` 则不显示对应文字 |
| `title` | 页面中央大标题（默认 `Merry Christmas`，也可写中文） |
| `year` | 粒子年份数字 |
| `theme` | 默认配色：`aurora`（极光冰晶）/ `rose`（玫瑰）/ `gold`（金辉）/ `violet`（紫罗兰） |
| `salutation` | 信笺开头称呼，如 `'亲爱的豆豆：'` |
| `text` | 信笺正文，**数组里每一项是一段**，加几行就是几段 |
| `sign` | 右下角结尾祝福/落款；留空 `''` 不显示 |
| `photo` | 照片路径（如 `'photo.jpg'`）、图片 URL 或 base64；**路径写错会自动回退占位插画，不会裂图** |
| `photoCaption` | 拍立得照片下方的小字 |
| `showLetter` | `true` / `false`：是否默认显示整张信笺 |
| `showPhoto` | `true` / `false`：是否默认显示照片（只隐藏照片，保留文字） |

**放自己的照片**：把照片复制到 `index.html` 同一目录（例如命名为 `photo.jpg`），把配置里的 `photo` 改成 `'photo.jpg'` 保存即可。
> 如果想把照片直接嵌进 `index.html`（只发一个 HTML 文件给别人也能看），也可以把图片转成 base64 data URI 填进 `photo`。

### 方式二：直接拼网址参数（不用改代码，一套模板发给多个人）
所有参数放在网址 `#` 后面，多个参数用 `&` 连接，多段正文用 `|` 分隔：

| 参数 | 作用 | 示例 |
|---|---|---|
| `to` | 「送给谁」 | `#to=小明` |
| `from` | 「来自谁」 | `#from=小红` |
| `msg` | 页面大标题 | `#msg=生日快乐` |
| `theme` | 配色主题 | `#theme=rose` |
| `salutation` | 信笺称呼 | `#salutation=嗨，小明：` |
| `text` | 正文段落（用 `\|` 分段） | `#text=第一段祝福\|第二段祝福` |
| `sign` | 结尾祝福/落款 | `#sign=平安喜乐` |
| `photoUrl` | 照片路径或 URL | `#photoUrl=my.jpg` |
| `caption` | 照片小字 | `#caption=我们的2026` |
| `photo=0` | 默认隐藏照片 | `#photo=0` |
| `letter=0` | 默认隐藏信笺 | `#letter=0` |
| `jump=climax` | 跳过开场动画直接到点亮完成状态 | `#jump=climax` |

**一键示例（点开即看效果）**：
[打开带自定义文案的示例链接](https://kevinxie8.github.io/christmas-letter-template/#to=%E5%B0%8F%E6%98%8E&salutation=%E5%97%A8%EF%BC%8C%E5%B0%8F%E6%98%8E%EF%BC%9A&text=%E7%AC%AC%E4%B8%80%E6%AE%B5%E7%A5%9D%E7%A6%8F%EF%BC%9A%E6%84%BF%E4%BD%A0%E6%96%B0%E5%B9%B4%E4%B8%80%E5%88%87%E9%A1%BA%E5%88%A9%EF%BC%81%7C%E7%AC%AC%E4%BA%8C%E6%AE%B5%E7%A5%9D%E7%A6%8F%EF%BC%9A%E5%81%9A%E8%87%AA%E5%B7%B1%E5%B0%B1%E5%BE%88%E9%97%AA%E8%80%80%E5%95%A6%E3%80%82&sign=%E5%9C%A3%E8%AF%9E%E5%BF%AB%E4%B9%90&theme=rose&jump=climax)

> 提示：切换主题按钮会自动保留这些网址参数；所有文字经过 HTML 转义，直接粘贴特殊符号也安全。

### 方式三：快速隐藏照片或信笺
- 页面打开后点右下角 **「信笺」** 按钮，或按键盘 **`L`**：显示/隐藏整张信笺。
- 信笺卡片右上角 **「隐藏照片 / 显示照片」**：只开关照片，文字保留。
- 信笺卡片右上角 **「收起 ×」**：收起信笺。
- 按 **`H`** 进入纯净影院模式（隐藏四周 HUD 控制栏，信笺与标题保留）。

## 部署到自己的 GitHub Pages（3 分钟）

1. 把这个仓库 **Fork** 一份，或新建一个仓库上传这几个文件（`index.html`、`photo-placeholder.svg`、`README.md`）。
2. 打开仓库 **Settings → Pages**。
3. `Build and deployment` 里 Source 选 **Deploy from a branch**，Branch 选 **`main`** 和 **`/ (root)`**，点 **Save**。
4. 等 1–2 分钟，你的专属链接 `https://你的用户名.github.io/仓库名/` 就生效了。
   - 想先测试改好的页面效果，可在本地双击 `index.html` 打开。

## 页面操作快捷键

| 按键 | 功能 |
|---|---|
| 鼠标点击 / 轻触 | 放烟花（未点亮时点亮圣诞树） |
| 拖拽鼠标 | 旋转视角 |
| `Space` | 暂停 / 继续 |
| `R` | 重播极光开场 |
| `L` | 显示 / 隐藏信笺 |
| `H` | 纯净影院模式开关 |
| `T` | 切换配色主题 |
| `F` | 放一轮大烟花 |
| `M` | 星爆散开 / 聚合 |
| `V` | 音乐开关 |

## 开源说明
原始 3D 极光圣诞树与八音盒引擎来自开源项目 [Hwescon/astral-noel](https://github.com/Hwescon/astral-noel)，本模板在其基础上增加了可配置祝福信笺、照片开关与 URL 参数定制能力。
