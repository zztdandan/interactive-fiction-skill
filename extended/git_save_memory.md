# Git 分支存档与因果记忆机制（P1/P2 按需加载）

> 本规范定义基于 Git 的**多档位隔离、因果事件账本与对话分叉自动回切**机制。适用于具备本地 `git` 执行能力的宿主环境；无 `git` 环境时静默降级为原 `extended/storage_runtime.md` 路径，不中断叙事。

---

## 一、核心架构：`main` 为只读世界底稿，`save/*` 为独立记忆舱

将每部小说的数据目录（`{存储根}/{小说名}/`）初始化为独立 Git 仓库，彻底实现**静态设定共享**与**多存档完全隔离**：

| 分支 / 区域 | 定位与内容 | 约束铁律 |
|---|---|---|
| **`main` 分支** | 静态世界基准：`worldbuilding/`、`characters/` 原著底稿、`novel.json`、初始 `meta/novel_runtime.json`、`.gitignore`、`AGENTS.md` | **严禁在 `main` 上直接游玩或提交剧情**。仅在修订世界观、规则书或新增通用设定时更新 `main`。 |
| **`save/{路线}-{档名}` 分支** | 独立存档记忆舱：独享各自的 `meta/novel_runtime.json`、`meta/novel_assist.json`、`meta/scene_memory.json`、`exports/` | 每条分支即一个完整平行世界；日常游玩默认在当前分支推进，互不串档。 |
| **`.worktrees/{档名}`（可选）** | `git worktree add` 检出的独立目录 | 仅在需要**多窗口并行对比或同时双开多档**时按需创建；默认加入 `.gitignore`，常规游玩优先直接 `git checkout` 切分支。 |

### 动静分离原则（确保 `git merge main` 零冲突）
- 在 `save/*` 分支游玩期间，**不直接覆写** `worldbuilding/` 与 `characters/*/memory.md` 原著底稿；
- 本档内产生的动态认知、人物态度变化、现场状态统一记录在 `meta/` 下；
- 未来若在 `main` 修订了世界观或 `difficulty_and_mechanics.md`，任意旧档可直接 `git merge main` 无痛同步，不丢失本档进度。

### 仓库初始化约定
```bash
git init -b main
git config core.quotepath false   # 防止中文文件名与分支名在日志中转义乱码
```
`.gitignore` 至少忽略：`.worktrees/`、`meta/*.bak`、`*.tmp`、`__pycache__/`。

---

## 二、档内补充记忆：`meta/scene_memory.json`

为弥补 `novel_runtime.json`（偏前向账本与 200 字 `prv`）和 `git log`（偏纵向历史）的盲区，每条存档分支在 `meta/` 下维护一份轻量 `scene_memory.json`，专管**当前横截面现场**与**知情隔离**：

```json
{
  "scene_exit": {
    "last_turn": 14,
    "time_slot": "第16日 · 暴雨后半夜",
    "stop_hook": "上一轮悬停的具体动作或未答台词",
    "present_actors": [
      {"name": "主角名", "pos": "卧房桌边", "state": "物理状态/持物/情绪克制"},
      {"name": "角色A", "pos": "床尾三尺", "state": "受限状态/伤势/姿态"}
    ],
    "immediate_pressure": "当前最紧迫的未决压力"
  },
  "actors_knowledge": {
    "主角名": {
      "knows": ["事实1（渠道：亲见/口述）"],
      "suspects": ["怀疑项"],
      "misbelieves": ["误信项"]
    },
    "角色A": {
      "knows": ["..."],
      "suspects": ["..."],
      "recent_stance": "对主角当前真实姿态及成因"
    }
  },
  "evidence_items": [
    {"item": "物件名", "holder": "归属人/位置", "status": "完好/已验/已消耗/已销毁"}
  ]
}
```

---

## 三、每轮锚点尾缀与「对话切分支自动回切」协议

### 1. 每轮 Git 锚点尾缀（正式剧情轮必附）
每次**正式剧情推进轮**完成 `git commit` 后，在整轮回复的最末尾（`💡` 提示行之后，空 1 行；不计入正文字数与小说导出），附加一行极简 Git 锚点尾缀：

```text
🧬 存档点：{当前分支名} @ {7位短hash}
```

- **示例**：`🧬 存档点：save/穿越-阿梨线试玩1 @ a3f9c21`
- **豁免**：纯指令轮（查进度/看关系/弹出角色卡等）、非剧情阶段（启动页/蒸馏/角色创建）及无 Git 环境不输出该尾缀。

### 2. 对话切分支自动感知与回切（Auto-Fork）
当用户在对话界面中**编辑历史消息、回溯重选或分叉对话**时，AI 在每轮正式推进**开工前**必须执行以下自动校准流程：

1. **提取锚点**：读取对话历史中**紧邻上一条助手剧情回复**末尾的 `🧬 存档点：{expected_branch} @ {expected_hash}`。
2. **比对当前工作区**：执行 `git branch --show-current` 与 `git rev-parse --short HEAD`。
3. **分流处理**：
   - **情况 A（正常延续）**：当前分支非 `main` 且 `HEAD == {expected_hash}` → 直接继续本轮。
   - **情况 B（检测到对话回溯/切分支：`HEAD != {expected_hash}`）**：
     1. 校验目标提交存在：`git cat-file -e {expected_hash}^{commit}`；
     2. 若工作区有未提交改动，先保护现场：`git stash push -u -m "auto-stash-before-fork"`；
     3. **不覆盖原分支**，直接从 `{expected_hash}` 派生新平行分支：
        `git checkout -b {expected_branch}-fork-{expected_hash} {expected_hash}`
        （若分支名已存在，依次追加 `-2`、`-3`）；
     4. 从回切后的工作区重新读取 `novel.py brief`、`meta/scene_memory.json` 与 `git log -n 5`；
     5. 在本轮状态条上方输出一行轻量提示：`🌿 已检测到对话分支切换，自动回切至 {expected_hash} 并派生分支：{新分支名}`，随后无缝衔接续写。
   - **情况 C（当前位于 `main` 分支）**：禁止直接推进，先切回已有 `save/*` 分支或按路线/档名创建新分支 `git checkout -b save/{路线}-{档名} main`。

---

## 四、每轮开工与收尾触发节奏

### 1. 开工（读取记忆）
1. 完成上述分支与锚点校验（必要时自动回切分叉）；
2. 读取三件轻量上下文：
   - `python3 {技能目录}/scripts/novel.py brief --root {存储根} --novel {小说名}`（若有脚本）；
   - `meta/scene_memory.json`（现场退出态 + 在场人物知情表 + 物件状态）；
   - `git log -n 5 --format="%h %s%n%b"`（近 5 轮因果链）；
3. 若本轮需要回溯更早期的数值/关系成因，按需执行 `git log --grep="{关键词}"` 或 `git log -p -n 3 meta/novel_runtime.json`。

### 2. 收尾（何时触发 Commit）
- **纯查询 / 系统指令 / 闲聊讨论轮**：**不 commit**。
- **正式剧情推进轮（选 A/B/C/D/E 或自由行动推进了正文）**：**每轮自动 commit 一次**，与 `novel.py record` 合并在同一收尾步骤中完成：
  1. 先执行 `novel.py record` 并更新 `meta/scene_memory.json`；
  2. 执行 `git add meta/ && git commit -m "..."`（必要时包含本档导出/正文缓冲）；
  3. 取新生成的 7 位短 hash（`git rev-parse --short HEAD`），填入本轮回复末尾的 `🧬 存档点：{branch} @ {hash}`。

### 3. 结构化 Commit Message 规范（轻重分级）

| 轮次级别 | 触发条件 | Commit 格式 |
|---|---|---|
| **常规推进 (`turn:`)** | 日常对话、连续推进、小幅状态变化 | 标题：`turn: [T{轮}\|第{日}日\|第{章}章] {行动摘要}`<br>正文：1–2 行写清本轮因果与数值/物品变化 |
| **关键节点 (`milestone:`)** | 场景切换、关键抉择、数值剧变/触阈值、重要线索揭露、里程碑事件 | 标题：`milestone: [T{轮}\|第{日}日\|第{章}章] {关键事件名}`<br>正文固定四段：<br>`因：{触发条件与前情}`<br>`果：{直接结果与局势改变}`<br>`变：{数值/关系/物品变动及具体原因}`<br>`知：{各角色知情与误信变化}` |

- **手动「存档」或跨章**：在当前 commit 补打轻量 Tag（如 `git tag -a "save-{档名}-ch{章}" -m "{书签}"`），便于快速定位书签。
- **「撤回 / 回退」**：直接 `git reset --hard HEAD~1`（`git reflog` 天然充当重做栈，支持恢复）。
- **「查看存档 / 因果回顾」**：
  - 列出所有档位：`git branch --list "save/*"`
  - 查看本档大事件编年史：`git log --grep="^milestone:" --oneline`
  - 对比两档差异：`git diff save/{档1}..save/{档2} -- meta/novel_runtime.json`
