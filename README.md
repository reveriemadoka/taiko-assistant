# 🥁 Taiko PC Assistant / 太鼓 PC 助手

<p align="center">
  <b>国服街机（虹色版）&amp; Steam《咚咚雷音祭》一体化查分、谱面分析与自适应进步推荐工具</b><br/>
  <i>All-in-one score tracker, TJA chart analyzer, and adaptive practice recommender for Taiko no Tatsujin (China Arcade &amp; Steam Rhythm Festival).</i>
</p>

<p align="center">
  <a href="https://github.com/reveriemadoka/taiko-assistant/releases/latest">
    <img src="https://img.shields.io/github/v/release/reveriemadoka/taiko-assistant?label=Latest%20Release&color=e63950" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0ea5e9" alt="Windows x64" />
  <img src="https://img.shields.io/badge/Steam%20Mod-BepInEx%206%20IL2CPP%20v0.4.0-7c3aed" alt="Steam Mod v0.4.0" />
  <img src="https://img.shields.io/badge/Hot%20Update-Zero%20Data%20Loss-10b981" alt="Zero Data Loss" />
</p>

---

## 🇨🇳 中文介绍

### ✨ 核心功能

- **双端查分与一键同步**
  - **国服街机（虹色版）**：支持通过菌菌（Kinoko）API Key / Sakura Token / 鼓众广场 JSON 一键拉取全曲成绩与 Gugu v2 Rating（B20 + 6 维能力值）。
  - **Steam《咚咚雷音祭》（Rhythm Festival）**：配套开源 BepInEx 6 (IL2CPP) 插件 `TaikoAssistantSync.dll (v0.4.0)`，优先读取真打（街机同款计分）成绩，并在每次打完歌结算瞬间**实时抓取单局真实 `良 / 可 / 不可`（即使未破纪录 PB 也会完整记录）**。
  - **本地 Windows OCR 录分**：支持 `Ctrl+V` 直接粘贴任意结算截图，调用本机系统 OCR 自动识别曲名与判定，离线无隐私上传。
- **地力破圈 & 自适应进步推荐引擎**
  - **3×3 阶梯进步 Bingo 挑战板**：支持 **Bingo 连线模式** 与 **无限自动补位模式** 一键切换，支持「一键同步 Steam 并校验」（达标自动核销、未达标动态降门槛）。
  - **地力破圈 / 推分攻坚双策略**：
    - 旧曲达标毕业 + 近期游玩冷却机制，告别“老歌逼到全良才换歌”；
    - 独立 **破圈越级（★+1 基础力）** 通道：为 ★6~★7 玩家精选温和入门 ★8 基础力好谱，目标宽松（通关即达标），高效拉高上限；
    - **真实初见折扣 + 「可」数预算 + 近 10~20 局波动分析**：按谱面真实物量折算下次减少的「可」数，并根据近期均值 `μ`、波动 `±σ` 与连卡状态自动调节步长，每条推荐均透明展示判定依据。
  - **全曲库大分类 & 一键复制曲名**：合并 1,195+ 首双端曲目与官方大分类配色标签，所有曲名旁均可一键复制，方便直接粘贴进游戏内搜索 Mod。
- **当日游戏记录 & 历史游玩档案**
  - 自动区分每日游玩局数、刷新 PB、王冠升级与练习局，支持按日期日历回溯与全量历史成绩检索。
- **TJA 谱面静态分析器**
  - 拖入本地 `.tja` 谱面即可查看估算定数、五维能力雷达、小节密度曲线与难点小节咚咔切片建议。
- **零数据丢失持久化 & 在线一键热更新**
  - 用户数据与程序彻底分离，固定保存于 `%LOCALAPPDATA%\TaikoAssistant\taiko_assistant.db`，启动自动保留最近 12 份 `.db` 快照，支持整库 JSON 搬家与旧版 `.db` 无损合并导入；
  - 支持页面内 **一键在线检查更新（内置国内加速镜像）** 与 **本地增量补丁 `.zip`（~170 KB）热更新**：自动备份数据库 → 自动更新 Steam Mod → 自动重启生效，彻底告别手动复制粘贴。
- **双视觉主题**：内置「终末地工业（白黄）」与「蓝红潮流」两套主题一键切换。

---

### 🚀 快速开始

1. 前往 [Releases 页面](https://github.com/reveriemadoka/taiko-assistant/releases/latest) 下载完整便携版 **`TaikoAssistant-Portable.zip`**（首次安装下载此包；后续小版本直接在软件内点「检查更新」自动拉取约 170 KB 的 `Patch` 补丁即可）。
2. 解压到任意目录，双击 **`TaikoAssistant.exe`**，浏览器会自动打开 `http://127.0.0.1:8000/`。
3. **导入你的成绩**：
   - **Steam 玩家**（需游戏已装 BepInEx 6 IL2CPP）：打开网页「曲库同步 & 数据管理」→ 点 **「自动安装插件到本机 Steam 游戏」**（或手动将 `TaikoAssistantSync.dll` 放入 `游戏目录\BepInEx\plugins\`），启动一次游戏进入选歌界面或打完一首歌，再点主界面 **「一键同步 Steam 并校验」**。
   - **国服街机玩家**：在主界面顶部填入菌菌 `tk_` API 密钥点 **「同步国服成绩」**（密钥仅保存在你本机数据库，不会上传至第三方）。

---

### 🔄 后续如何更新（绝不丢记录）

- **在线一键更新（推荐）**：点击页面右上角 **`检查更新`** → 若发现新版本，点击 **`一键下载热更新并重启`**，等待几秒页面自动刷新即升级完成。
- **离线补丁更新**：在「曲库同步 & 数据管理 → 在线更新 & 热补丁中心」点击 **`导入本地补丁 (.zip)`** 选择 `TaikoAssistant-Patch-vX.Y.Z.zip` 即可。
- 更新前系统会自动创建 `.db` 快照，且支持一键 **`回退上一版补丁`**。

---

## 🇬🇧 English Overview

### ✨ Key Features

- **Unified Arcade & Steam Score Tracking**
  - **China Arcade (Nijiiro)**: One-click sync via Kinoko API / Sakura Token / Hiroba JSON with **Gugu v2 Rating (B20 + 6-axis capability diagnostics)**.
  - **Steam *Taiko no Tatsujin: Rhythm Festival***: Includes a custom BepInEx 6 (IL2CPP) plugin (`TaikoAssistantSync.dll v0.4.0`) that reads **Shinuchi (arcade-style)** scores first and captures **every single play's exact Good / OK / Bad judgments on `SetResults`**—even non-PB practice runs.
  - **Local Windows OCR**: Paste any result screenshot with `Ctrl+V` to parse song title and judgments offline using native Windows OCR.
- **Adaptive Practice & Breakthrough Recommendation Engine**
  - **3×3 Adaptive Bingo Board**: Switch between **Bingo Line Mode** and **Auto-Refill Mode**, with one-click Steam sync verification and dynamic target softening.
  - **Explore & Breakthrough vs. Push Strategies**:
    - Automatic **old-song graduation & 7-day cooldown** so mastered songs rotate out instead of endlessly pushing toward DFC;
    - Dedicated **+1★ Breakthrough Track** curating approachable entry-level higher-star charts (e.g., gentle ★8 fundamentals for ★6–★7 players) with low-pressure Clear targets;
    - **Sightread discount, equivalent-OK (`可`) budget scaled to chart note count, and recent 10–20 play volatility (`μ`, `±σ`, stall detection)** with transparent reasoning on every card.
  - **1,195+ Unified Song Catalog**: Official color-coded genre badges and one-click title copy for pasting directly into in-game search mods.
- **Today & Historical Play Logs**: Daily calendar breakdown, PB/crown-up tracking, and full searchable score archive.
- **Static TJA Chart Analyzer**: Drag-and-drop `.tja` inspection with estimated constant, 5-axis radar, measure density graph, and hotspot pattern breakdown.
- **Zero-Data-Loss Architecture & One-Click Hot Patching**:
  - User data is strictly isolated in `%LOCALAPPDATA%\TaikoAssistant\taiko_assistant.db` with automatic rolling snapshots, full JSON export/import, and legacy `.db` merge import;
  - Built-in **online hot-patch updater** (GitHub Releases with automatic mirror failover) and **offline ~170 KB `.zip` patch import** that backs up your DB, auto-updates the Steam Mod DLL, and restarts seamlessly with rollback protection.

---

### 🚀 Quick Start

1. Download **`TaikoAssistant-Portable.zip`** from the [latest Release](https://github.com/reveriemadoka/taiko-assistant/releases/latest) and extract it anywhere.
2. Double-click **`TaikoAssistant.exe`** — your browser will open `http://127.0.0.1:8000/`.
3. For **Steam Rhythm Festival** (with BepInEx 6 IL2CPP), open **Catalog Sync & Data Management** and click **Auto-Install Steam Plugin** (or copy `TaikoAssistantSync.dll` into `BepInEx\plugins\`). Launch the game once, then click **One-Click Steam Sync & Verify** on the dashboard.
4. For future releases, simply click **Check for Updates** in the top-right corner to hot-patch and restart in seconds without losing any history.

---

### 🔒 Privacy & Disclaimer

- All scores, play logs, Bingo boards, and API keys are stored **strictly locally** on your own PC (`%LOCALAPPDATA%\TaikoAssistant\`).
- This is an unofficial fan-made utility and is not affiliated with Bandai Namco Entertainment.
