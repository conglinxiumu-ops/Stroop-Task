# 🌈 COLOUR CLASH · 颜色命名任务（斯特鲁普）

> 一个用于实验心理学课堂演示的经典认知冲突实验，单文件部署，开箱即用。

---

## 📖 关于本实验

**斯特鲁普任务（Stroop Task）** 由 J. Ridley Stroop 于 1935 年提出，是认知心理学史上被引用次数最多的实验范式之一。实验要求被试说出词语的**油墨颜色**并忽略词义——当词义与颜色不一致时（如用红色写"绿"），被试的反应时显著变慢，这一现象称为 **Stroop 干扰效应**（Stroop Interference Effect）。

Stroop 效应反映了**自动化认知过程**（阅读）对**受控认知过程**（颜色命名）的干扰，与前额叶执行控制功能密切相关。该范式广泛用于执行功能研究、注意抑制评估、临床神经心理测验（如 ADHD、前额叶损伤、老年认知衰退），以及实验心理学基础教学。

本程序以 **"友好卡通 · Friendly Cartoon"** 设计语言构建——奶油暖色背景、糖果色按钮、Fredoka 圆体大字、弹性动画与星级激励——打破传统实验程序的"实验室冷感"，适合课堂演示、儿童或青少年被试，以及方法展示场合。

---

## 🎮 实验设计

### 流程

```
欢迎页（输入被试编号及基本信息）
    ↓
说明页（三条件演示 + 按键图示）
    ↓
Block 1 过渡 → Block 1 · 练习（12 次，有逐次反馈）
    ↓
Block 2 过渡 → Block 2 · 正式测试（60 次，无逐次反馈）
    ↓
结果页（Stroop 效应卡 + RT 条形图 + 分条件明细 + CSV 导出）
```

### 2-Block 设计

| Block | 类型 | 试次 | 每条件 | 反馈 |
|:-----:|:----:|:----:|:------:|:----:|
| **1** | 练习 | 12  | 4 次   | ✅ 有（✓/✗ + 正确答案提示） |
| **2** | 正式 | 60  | 20 次  | ❌ 无（仅按钮 flash 动画） |

> 总计 **72 试次**，预计用时 5–8 分钟。

### 三种实验条件

| 条件 | 示例 | 说明 |
|---|---|---|
| **相容（Congruent）** | "绿"以绿色呈现 | 词义 = 颜色，无干扰 |
| **不相容（Incongruent）** | "绿"以红色呈现 | 词义 ≠ 颜色，产生 Stroop 干扰 |
| **中性（Neutral）** | "●●●"以蓝色呈现 | 无意义符号，基线条件 |

三条件在每个 block 内**等比例平衡**（各 1/3），并在颜色维度上进一步平衡（每种油墨颜色出现次数相等）。

### 刺激参数

| 参数 | 取值 |
|---|---|
| 颜色池 | 红 / 蓝 / 绿 / 黄（4 色） |
| 词语刺激 | 红 / 蓝 / 绿 / 黄（汉字，与 4 种颜色对应） |
| 中性刺激 | ●●● |
| 反应方式 | 点击 4 个彩色按钮 / 键盘 1–4 |
| 最大反应时窗口 | **3000 ms**（超过 = 超时） |
| 试次间隔（ITI） | **400 ms**（空屏） |

### 核心因变量（DV）

| 指标 | 公式 | 解读 |
|---|---|---|
| **Stroop 干扰效应** | RT(Incongruent) − RT(Congruent) | 正值越大 → 干扰越强 |
| **Stroop 促进效应** | RT(Neutral) − RT(Congruent) | 正值 → 相容条件有词义帮助 |
| 准确率 | 正确次数 / 总试次 | 分条件各自计算 |
| 均值 RT | 正确试次的平均反应时 | 排除超时与错误试次 |

**预期模式**：RT(Incongruent) > RT(Neutral) > RT(Congruent)，即：
- **干扰**：不相容 > 中性（词义妨碍颜色命名）
- **促进**：中性 > 相容（词义"帮助"了颜色命名）

### 按键映射

| 颜色 | 汉字 | 键盘键 |
|:----:|:----:|:------:|
| 🔴 红 | 红 | 键 1 |
| 🔵 蓝 | 蓝 | 键 2 |
| 🟢 绿 | 绿 | 键 3 |
| 🟡 黄 | 黄 | 键 4 |

手机 / 平板端直接点击对应颜色的圆形大按钮。

---

## ✨ 功能特性

- **零依赖**：单个 `stroop.html` 文件，无外部资源、无网络请求，双击即可运行
- **被试基本信息**：欢迎页可填写编号、性别、年龄、利手、教育程度，**所有字段均可选**，留空直接进入实验
- **三条件 + 颜色双平衡**：相容 / 不相容 / 中性各 1/3 试次，4 种油墨颜色在每条件内等比出现
- **练习阶段即时反馈**：✓ 棒极了 / ✗ 应该按「X」/ ⏰ 太慢啦——反馈卡覆盖在刺激卡片上，0 遮挡（用透明覆盖层实现）
- **正式阶段最小干扰**：仅有按钮 flash 动画（点击时的弹跳缩放），无文字反馈，不影响反应时节律
- **超时进度条**：试次开始后顶部显示从绿→红的倒计时进度条，3000ms 后自动记录超时
- **弹性卡片动画**：每次刺激出现时，刺激卡片有 80ms 的弹性缩放（spring curve），增强节奏感
- **星级评定**：正确率 ≥ 90% → ⭐⭐⭐；≥ 75% → ⭐⭐；其余 → ⭐；带弹性入场动画
- **🔊 音效合成**：练习阶段正确 → 双音上行；错误 → 下行音；block 完成 → 四音琶音；Web Audio API 合成，按 `M` 静音
- **Stroop 效应可视化**：结果页大字显示干扰量（ms）+ 三条件 RT 彩色条形图（绿/蓝/红）
- **CSV 导出**：一键导出完整数据（UTF-8 含 BOM），含主试次表、分条件汇总、Stroop 效应量、元数据
- **响应式布局**：960px / 640px 双断点，手机上按钮保持足够大（min-width: 76px）
- **Friendly Cartoon 风格**：Fredoka 圆体 + Quicksand 正文 + 糖果四色 + 漂浮彩球 + 圆角一切

---

## 📊 数据格式

点击结果页的 **"📥 导出 CSV"** 按钮，将下载一个 UTF-8（含 BOM）的 CSV 文件，文件名格式：

```
STROOP_<participant_id>_<YYYYMMDD>_<HHMMSS>.csv
```

CSV 包含 **4 个区段**：

### 1️⃣ 主试次表

| 字段 | 说明 |
|:-----|:-----|
| `participant_id` | 被试编号 |
| `block_id` | Block 编号（1–2） |
| `block_type` | `practice` / `test` |
| `trial_in_block` | Block 内试次编号（1-based） |
| `trial_global` | 全局试次编号（1–72） |
| `word` | 呈现的词语（汉字或 ●●●） |
| `ink_color_id` | 油墨颜色 id（red / blue / green / yellow） |
| `ink_color_name` | 油墨颜色汉字（红 / 蓝 / 绿 / 黄） |
| `word_color_id` | 词义对应颜色 id（中性条件为空） |
| `condition` | `congruent` / `incongruent` / `neutral` |
| `correct_color_id` | 正确答案颜色 id |
| `response_color_id` | 被试实际按的颜色 id（超时时为空） |
| `outcome` | `correct` / `error` / `timeout` |
| `is_correct` | 1 = 正确，0 = 错误/超时 |
| `rt_ms` | 反应时（ms，从刺激出现到按键）；超时时为空 |
| `stim_onset_unix_ms` | 刺激出现的 UNIX 毫秒时间戳 |
| `response_unix_ms` | 按键的 UNIX 毫秒时间戳；超时时为空 |
| `t_ms_since_start` | 距实验开始的毫秒数 |

### 2️⃣ 分条件汇总（正式测试）

每个条件的试次数、正确数、错误数、超时数、正确率、正确试次均值 RT。

### 3️⃣ Stroop 效应量

`stroop_effect_ms`（干扰：RT_incong − RT_cong）、`facilitation_ms`（促进：RT_neut − RT_cong）、三条件均值 RT。

### 4️⃣ 元数据

被试 ID 及基本信息、实验参数（MAX_RT、ITI、颜色池）、起止时间戳、用户代理、屏幕尺寸。

---

## 📁 文件结构

```
.
├── stroop_README.md
└── stroop.html    # 全部代码：HTML + CSS + JavaScript，约 1,794 行，含详细中文注释
```

---

## 🚀 快速开始

### 方式 1：本地直接打开

下载 `stroop.html`，双击在浏览器中运行。

### 方式 2：本地服务器（推荐）

```bash
python3 -m http.server 8000
# 或
npx serve
```

然后访问 `http://localhost:8000/stroop.html`。

### 方式 3：免费在线部署

直接上传到 [Vercel](https://vercel.com) / [Netlify](https://netlify.com) / GitHub Pages 即可。

---

## 🛠️ 自定义与二次开发

所有可调参数集中在 `<script>` 顶部的 `CONFIG` 对象。用任意文本编辑器打开 `stroop.html`：

### 修改颜色池

定位到 `CONFIG.COLORS`：

```javascript
CONFIG.COLORS = [
  { name: '红', id: 'red',    hex: '#FF5E7A', key: '1', shadowHex: '#CC1A3A' },
  { name: '蓝', id: 'blue',   hex: '#3DAAFF', key: '2', shadowHex: '#0072CC' },
  { name: '绿', id: 'green',  hex: '#38C47A', key: '3', shadowHex: '#159A52' },
  { name: '黄', id: 'yellow', hex: '#FFC800', key: '4', shadowHex: '#B38A00' },
];
```

可添加或减少颜色（如只用红/绿两色，或增加紫色）。改完后需同步修改 HTML 中的 `.resp-btn` 数量和 CSS 中对应的颜色变量，以及结果页按钮的 `data-color` 属性。

### 修改试次数量

定位到 `CONFIG.BLOCKS`：

```javascript
CONFIG.BLOCKS = [
  { id: 1, type: 'practice', trialsPerCondition: 4,  label: '练习' },
  { id: 2, type: 'test',     trialsPerCondition: 20, label: '正式' },
];
```

`trialsPerCondition` 控制每条件的试次数（必须能被颜色数整除，即为 4 的整数倍）。设为 5 → 每 block 60 试次；设为 6 → 72 试次。

### 修改时间参数

```javascript
CONFIG.MAX_RT_MS:  3000,  // 最大反应时（超出记为 timeout）
CONFIG.FEEDBACK_MS: 800,  // 练习阶段反馈持续时长
CONFIG.ITI_MS:      400,  // 试次间隔（空屏时长）
```

### 修改中性刺激

```javascript
CONFIG.NEUTRAL_STIM: '●●●',
```

可改为 `'XXXX'`、`'####'`、`'○○○'` 等无意义字符串。若使用汉字要注意不引入新颜色概念。

### 关闭中性条件

在 `generateTrials()` 函数中，删去"中性"循环块，并调整 `trialsPerCondition` 使总试次合理。同时在 `computeConditionStats` 和结果渲染中更新相关逻辑。

### 修改主题颜色 / 风格

定位到 `:root` CSS 变量：

```css
:root {
  --bg:           #FFF8EC;   /* 整体背景（奶油色） */
  --paper:        #FFFFFF;   /* 卡片背景 */
  --accent:       #FF6BAE;   /* 主强调色（粉紫） */
  --red:          #FF5E7A;   /* 红色刺激和按钮 */
  --blue:         #3DAAFF;   /* 蓝色刺激和按钮 */
  --green:        #38C47A;   /* 绿色刺激和按钮 */
  --yellow:       #FFC800;   /* 黄色刺激和按钮 */
  --font-display: 'Fredoka', 'Noto Sans SC', sans-serif;
  --font-body:    'Quicksand', 'Noto Sans SC', sans-serif;
}
```

> ⚠️ 如果更改颜色，请确保刺激颜色（`hex`）与按钮 CSS 变量（`--red` 等）保持一致，否则被试可能无法正确匹配词语颜色和按钮。

---

## 🖥️ 浏览器兼容性

支持所有现代浏览器（Chrome / Firefox / Safari / Edge 最近 2 年版本）。不支持 IE。

推荐分辨率：≥ 1024×768（按钮需要足够空间排列）。640px 以下自动切换单列布局，按钮稍微紧凑但仍可点击。

---

## 📚 参考文献

Stroop, J. R. (1935). Studies of interference in serial verbal reactions. *Journal of Experimental Psychology, 18*(6), 643–662. <https://doi.org/10.1037/h0054651>

MacLeod, C. M. (1991). Half a century of research on the Stroop effect: An integrative review. *Psychological Bulletin, 109*(2), 163–203. <https://doi.org/10.1037/0033-2909.109.2.163>

Milham, M. P., Banich, M. T., & Barad, V. (2003). Competition for priority in processing increases prefrontal cortex's involvement in top-down control: An event-related fMRI study of the Stroop task. *Cognitive Brain Research, 17*(2), 212–222.

---

## 🤝 Skill与其他实验项目

本项目的设计与文档结构运用到  [psychology-experiment-builder](https://github.com/conglinxiumu-ops/psychology-experiment-builder) Skill 。其他心理学实验项目陆续更新中，可在 [conglinxiumu-ops](https://github.com/conglinxiumu-ops/) Github仓库中查询下载。

---

## 📄 许可证

本项目采用 **MIT License** 开源，您可以自由地使用、修改和分发，无论是用于教学演示还是学术研究。

---

<div align="center">

**🌈 COLOUR CLASH**

*Made for the curious minds of Experimental Psychology.*

</div>
