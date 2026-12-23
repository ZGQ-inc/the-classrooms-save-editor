# The Classrooms 存档编辑器 (The Classrooms Save Editor)

本项目是一个基于 Web 的纯静态 GUI 存档编辑器，专为恐怖探索游戏 *The Classrooms* 设计。  
全面适配游戏 **Update 0.10.3.965**（`0100300965`），采用 **前置档案槽位选择器 + 三大独立模式卡片 + 档案与解锁中心**，支持从零一键创建初始化存档、直接导出 `.reg` 写入主存档、多档案多槽位、全新 Custom Mode（挑战配置 / 对局记录 / 局内存档）、6 格快捷栏与换装试衣间。

![preview](https://the-classrooms.zgqinc.gq/preview.png)

---

## 📍 存档路径与互相覆盖机制（已按 0.10.3 代码实测）

游戏**并没有**把实时存档迁移到 `AppData\LocalLow`。当前三个路径的真实职责如下：

| 优先级 / 角色 | 路径 | 实际情况与覆盖机制 |
| :--- | :--- | :--- |
| **① 真正主存档（最稳推荐）** | `HKEY_CURRENT_USER\Software\Xefier Games and Hillcrest Games\The Classrooms` | 游戏运行时真正读写的主存档仍在 **Windows 注册表 (`PlayerPrefs` / `SafePlayerPrefsPersistence`)**，**包含全部存档**（含仅限本地的 `Custom Mode Runs` 与 `Custom Run <id>`）。用编辑器导出 **`.reg` 并双击导入**后立即生效，并在下次保存时同步回云端。 |
| **② Steam 云存档镜像** | `C:\Program Files (x86)\Steam\userdata\<你的SteamID32>\2099110\remote` | 纯文本 JSON 镜像，**不含 `Custom Mode Runs` 与 `Custom Run <id>`**。游戏启动时仅当 Steam `remotecache.vdf` 记录的云端时间戳发生变化且本地未改，才会拉取覆盖注册表；直接覆盖文件但 Steam 未更新时间戳时（尤其关闭云存档时）会被判定为 `unchanged` 而忽略。 |
| **③ 本地自动备份（非实时存档）** | `%USERPROFILE%\AppData\LocalLow\Xefier Games and Hillcrest Games\The Classrooms` | 根目录**没有实时存档**；`SaveBackups\<存档名>\*.json` 是带外层包装（`Save/Created/Kind/Size/GameVersion/Data`）的每日备份快照。直接改它游戏**不会读取**，仅在游戏内 **Settings → Game → Save Backups → Restore** 手动还原时，才会覆盖注册表并替换云端。 |

> **启动同步判定（`_SteamCloudSync` 比对 `Local` 与 `Cloud` 时间戳）**：
> 1. **只改云端 (`remotecache.vdf` 的 `time` 变化)** → `remote` 覆盖注册表；
> 2. **只改注册表（或双击导入 `.reg` 且云端未变）** → 保留注册表，下次保存上传覆盖云端；
> 3. **两边都改了** → 弹出冲突选择窗（`SteamCloudConflict`）；
> 4. **本地为空或损坏** → 云端覆盖本地。

---

## 🌟 功能列表

### 1. 前置存档槽位选择 & 一键创建模式存档
* 顶部常驻 **档案槽位 (`Slot 1~5+`)** 与 **剧情存档 (`Save 1~5`)** 下拉选择器，无需先导入文件即可定位目标槽位（自动映射为 `Auto Save` / `Auto Save (Save N) (Slot M)` / `Non Linear (Slot M)` / `Non Linear Custom (Slot M)`）。
* 支持 **「✨ 新建/编辑槽位」** 从零工作；任意模式在当前槽位尚未创建时，提供 **一键创建 `0.10.3.965` 初始化存档**（包括 `Story`、`Descent`、`Custom Mode Profiles`、`Custom Mode Runs` 与旧版 `Non Linear Custom`）。

### 2. 三大独立模式卡片 + 档案与解锁中心
* **基础属性 / 关卡磁带 / 物品栏** 共享同步的 **3 张模式卡片**（`Story` / `Descent` / `Custom`），下方仅展开当前选中模式的全宽面板。
* **Custom Mode 全链路编辑**：
  * `Custom Mode Profiles`：挑战配置 CRUD、默认模式/顺序/循环/生命/`rev`、单挑战 `.json` 导入导出、**1~20 关序列编辑器**及活跃 Run 锁定提示。
  * `Custom Mode Runs`：对局记录编辑（关卡索引、`Seed`、`Deaths`、`consoleUsed` 重置）及删除对局解锁挑战。
  * `Custom Run <id>` / 旧版 `Non Linear Custom*`：完整编辑局内属性、区域次数、物品栏与快捷栏。
* **档案与选项 (`Profile & Settings`)**：
  * `Player Profile`：`Custom Mode Unlock`、`Custom Character Unlock`、`Story Levels Reached`（9 节开关）、`Items Obtained`（一键记录仅包含**已实装可获取**物品，自动排除未实装/已替换/展示/机关/活动物品）、`Save Slot Name N` 档案重命名。
  * `Settings`（注册表 `Settings_h649772672`）：导入含 `Settings` 的 `.reg` 或 JSON 后，可编辑 `Use Custom Character`（与 `Custom Character Unlock` 联动的说明已内置）、`Custom Mode`、`AutoRestartOnDeath`、`RegenerateOnDeath`、`Profanity`、`Gore`、`Seasonal Decorations`、`Hide Room Code`、`Share Gameplay Data`、`FOV`、`Camera Bob` 等选项，导出时完整保留原画质/音频/麦克风字段与值类型。
* **Custom Mode 全链路编辑**：
  * `Custom Mode Profiles`：挑战配置 CRUD、默认模式/顺序/循环/生命/`rev`、默认环境参数 `defaults.p`（`levelSize`/`fogThickness`/`MaxEntities`/`EntitySpawnDelay`/`propGravity`/`season`/`fireAlarms`/`stallDoors`）、单挑战 `.json` 导入导出、**1~20 关序列编辑器**及活跃 Run 锁定提示。
* **换装系统**：8 槽位更衣室、13 套 0.10.3 官方模板（含新版 `Wendy` / `Serenity` / `Tina`）、152 件实装服饰 + 7 件 `NotDone` 未实装开关、Steam 内购标签与全服饰一键入包。

### 3. 物品栏、官方物品过滤与 6 格快捷栏
* **对照官方 `Custom Mode Inventory` / `Custom Mode Item Categories` 的智能物品选择器**：
  * 添加/替换 `Collectables` 时提供官方 7 大分类胶囊：**照明 / 工具 / 干扰 / 防护 / 口香糖 / 货币 / 剧情道具**。
  * **默认隐藏未实装与非当前模式条目**（可通过 **`显示未实装/已隐藏 (N)`** 开关随时展开并查看状态徽章与原因）：
    * `Collectables`：隐藏 5 个未实装/占位（`FloppyDisk_Basic`、`Compass`、`Last Item`、`Gumball_Black`、`Gumball_Red`）、10 个展示书（`Book1~10`）、7 个场景机关/非背包物（`Balloon`/`StinkBalloon`/`WhoopeeCushion`/`BrokenGlass`/`Leech`/`Fungus`/`NecroEgg`）；`Custom` 模式下同时隐藏 `ArcadeToken`。
    * `Keys`：默认仅显示 5 把有效钥匙（`Key_Elevator`、`Key_Janitor`、`Key_Common`、`Key_Uncommon`、`Key_Rare`），隐藏 13 把已被替代的彩色钥匙、2 把未实装钥匙（`Key_Epic`/`Key_Legendary`）及 2 把限定模式钥匙（`Key_Van`/`Key_Elevator_Hunt`）。
    * `Keycards`：`Story`/`Custom` 默认仅显示 `Keycard_01~03`（隐藏 19 张 Descent 电梯卡）；`Descent` 模式下显示全部 22 张。
  * 标注游戏内真实携带上限（如 `Key_ScrewDriver`、`8Ball`、`Vector Mapping Unit`、`Canine Death Whistle`、`Handsaw_Rusty` 等正常上限 `1`，`Puzzle_Piece` 上限 `176`），仍允许按需编辑至最大堆叠。
* `Item Hotbar`（6 格）：点击从当前背包指派/互换/清空，删除或替换物品时自动清理/同步引用。
* 严格固定槽位：`Collectables` **15 格**、`Keys` **15 格**、`Keycards` **24 格**（越界旧槽位提示并保留数据不丢失），`Apparel` 自适应 **6 列**。
* 数据已同步至 `0.10.3.965`（含 `Fresh Drip Jacket`、`Key_Elevator_Hunt`、`ArcadeToken`/`GlassMarbles` 上限 `999`、`Apparel_HazMat` 隐藏 `Face`/`Wrist`、`Maid Dress` `itemDefId: 2`）。

### 4. 完整导入 / 导出（JSON & `.reg`）
* 支持直接拖拽文件/文件夹导入；自动跳过 `Settings` 与 `SaveBackups` 包装文件并提示原因。
* **`.reg` 双向完整支持**：已验证 Unity PlayerPrefs 键名哈希（DJB2-XOR 32-bit 与注册表 9/9 精确一致），**「🗂 导出 .reg（直写注册表）」** 可一次性导出 `Auto Save*`、`Non Linear*`、`Custom Mode Profiles`、`Custom Mode Runs`、`Custom Run <id>`、`Character Presets`、`Player Profile` 与 `Settings` 全部键值；也支持从 `.reg` 完整导回编辑。
* 支持 **「💾 导出 JSON」** 批量导出全部文件，以及每个面板独立的 **「💾 导出当前」**。

> **建议操作流程**：关闭游戏 → 先备份原存档 → 如需直改注册表主存档（推荐），点击 **「🗂 导出 .reg（直写注册表）」** 并双击导入；如使用 `remote\` 纯文本 JSON，请确保 Steam 重新识别更新后的云端时间戳，否则直接用 `.reg` 最稳。
