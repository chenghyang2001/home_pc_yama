# Session 11：Yama-Desktop 套用 Windows Terminal 共用設定

- **日期**：2026-12-15
- **機器**：Yama-Desktop（Windows 10 家用版 19045）
- **專案**：`~/workspace/home_pc_yama`
- **起因**：使用者 2026-12-15 從 infotec-PC 寄 Gmail 交辦，要在這台套用 `wt-settings` repo 的 WT 共用設定（infotec-PC 與 HP1 已套用並實測通過）

---

## 完成事項

### 1. 套用 wt-settings 共用設定（主線）

- `~/workspace/wt-settings` 確認已在 `8f41165`（「修復 wt-sync 套用後 WSL profile 消失：改為合併保留本機 WSL profile」），工作樹乾淨
- 跑 `apply.sh --dry-run` 做完整結構比對（不只看截斷的 diff，另用 Python 比對 actions / keybindings / profiles / defaults / 頂層鍵）
- 確認後跑 `apply.sh` 正式套用，產生備份 `settings.json.bak-20261215-053733`
- 套用後新增的項目：`alt+z` → TogglePaneZoom、PowerShell Core profile `{574e775e-...}`、`profiles.defaults.scrollbarState: always`、cmd profile commandline 改指向 `claude-update-check.ps1`、WSL 替身 `{913b06c2-...}`
- 本機原本就有、不需變更：`firstWindowPreference: persistedLayoutAndContent`、`alt+n` / `alt+p`、`alt+shift+z`、`defaultProfile`

### 2. 處理 dry-run 發現的差異（依交接單停下詢問使用者）

- 本機有 repo 沒有的 4 組分頁顏色快捷鍵 `ctrl+alt+1~4`（`User.SetTabColor.LightYellow/LightBlue/LightGreen/Pink`，skill `wt-tab-color` 用的）
- 依信中規定「本機有 repo 沒有的快捷鍵或 profile 要先回報、不要直接覆蓋」，子代理停在步驟 3 回報差異表
- 使用者選擇 **A（直接套用）**，理由：`wt-tab-color` v2 是冪等設計（缺哪個補哪個），下次用到會自動把 5 色補回來；且本機原本就只有 4/5 不完整（缺 red）

### 3. 修掉本機獨有的 Ubuntu profile 重複問題（HP1 / infotec 沒遇到）

- 套用後實測確認下拉選單出現 **2 個 Ubuntu**：Canonical Store 殘留 profile `{51855cb2-8cce-5362-8f54-464b92b32386}`（source `CanonicalGroupLimited.Ubuntu_79rhkp1fndgsc`，套件版本 2604.1.75.0）＋ apply.sh 補進的 fragment 替身 `{913b06c2-...}`
- 本機實際只有 1 個 WSL distro（`wsl -l -v` → `Ubuntu  Stopped  2`）
- 把 `{51855cb2-...}` 設為 `hidden: true`（去重前另備份 `settings.json.bak-ubuntu-dedup-20261215-053925`），重開視窗實拍確認下拉選單只剩 1 個 Ubuntu

### 4. 實測驗證（全數通過）

| 驗證項 | 結果 | 證據 |
| --- | --- | --- |
| 自動更新檢查 | 通過 | 新視窗顯示 `2.1.347 (Claude Code)` → `Checking for updates to latest version…` → `✓ Claude Code is up to date (2.1.347)` → 回到 `C:\Users\user\workspace>` |
| stamp 檔 | 由「不存在」→「存在」 | `%LOCALAPPDATA%\claude-update-check.stamp`，mtime `2026-12-15 05:38:12.835`；腳本只在 `claude update` 結束碼 0 才寫檔 |
| WT 設定錯誤彈窗 | 無 | 截圖無 infobar／彈窗；apply.sh 與 `json.load` 皆驗證 JSON 合法 |
| Alt+N 切窗格 | 可用 | 分割後游標在右窗格，按 Alt+N 後移到左窗格（前後對照截圖） |
| Ubuntu 數量 | 1 個 | 下拉選單實拍：Git Bash / Windows PowerShell / 命令提示字元 / Ubuntu ×1 |
| 10 分鐘防重複檢查 | 有效（順帶驗證） | 第 2、3 個分頁顯示 `[claude-update-check] 2 / 6 分鐘前已檢查過更新，略過` |

### 5. 子代理誤觸控制台視窗事故與復原

- 子代理測 Alt+N 時用 `SetForegroundWindow` 提升測試視窗，但 Windows 會擋背景行程的這個呼叫，**送按鍵前沒有驗證焦點**，導致 `Alt+Shift+D` 被送進使用者的控制台視窗（HWND 721836），在①控制台分頁多開一個 cmd 窗格
- 影響：只多一個窗格，Claude Code session 全程未中斷（期間仍正常顯示 `Waiting for 1 background agent to finish`）
- 復原：定位該窗格行程（PID 11884，啟動 05:40:53 與分割時間吻合）並關閉，再點擊殘留的「process exited」窗格、**用視窗標題確認焦點確實在 cmd 窗格而非 Claude 窗格**才送 Ctrl+D。視窗標題回到 `? YAMA`，截圖確認①控制台回復單一滿版窗格
- 後續改用「置頂 + 滑鼠點擊 + 送鍵前比對 `GetForegroundWindow()`，不符就中止」，重測 Alt+N 成功、無再誤觸
- 只關測試視窗（PID 8376 / 6848 / 13944，05:38~05:44 啟動），使用者原有的 PID 7956 / 2656 / 11480（05:19 啟動）完整保留；Claude Code session PID 2656 存活

---

## 關鍵技術筆記

### WT 設定合併的機制

`apply.sh`（8f41165 起）是**以 repo 版 settings.json 為底**做合併，本機獨有的設定除了 WSL profile 之外都會被覆蓋。這代表：

- 任何「只在某一台有」的 keybinding / profile，每次 `/wt-sync` 都會被蓋掉
- 想要跨機器保留，唯一正解是**把它加進 repo**，而不是在本機改完就算
- WSL profile 之所以能保留，是因為 apply.sh 特別處理：讀 `Fragments\Microsoft.WSL` 裡的 guid 補成替身

### 模擬按鍵前必須驗證前景視窗（本 session 踩到）

全域鐵律已有「模擬鍵盤打字前先切英文輸入模式」，這次補上一條同源的坑：**`SetForegroundWindow` 從背景行程呼叫會被 Windows 靜默擋下**，回傳失敗但不會拋錯。沒有在送鍵前比對 `GetForegroundWindow()` 就直接送 `Alt+Shift+D`，按鍵會落到當時真正的前景視窗（本次是使用者的 Claude Code 控制台）。

正確做法：置頂 → 滑鼠點擊 → **比對 `GetForegroundWindow()` 的 HWND，不符就中止**，才送鍵。

### 這台的 Canonical Ubuntu 殘留

`{51855cb2-8cce-5362-8f54-464b92b32386}` 是 Microsoft Store 版 Ubuntu 套件自動產生的 profile，HP1 / infotec-PC 沒有，所以那兩台套用後不會重複。Yama-Desktop 需要額外把它 `hidden: true`。

---

## 產出檔案

| 檔案 | 說明 |
| --- | --- |
| `%LOCALAPPDATA%\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json` | 已套用 repo 合併版 + Ubuntu 去重 |
| `…\LocalState\settings.json.bak-20261215-053733` | 套用前自動備份 |
| `…\LocalState\settings.json.bak-ubuntu-dedup-20261215-053925` | Ubuntu 去重前備份 |
| `%LOCALAPPDATA%\claude-update-check.stamp` | 更新檢查時間戳（05:38:12 首次建立） |
| `summary-02-sessions/2026-12-15/session11-summary.md` | 本檔 |

### 實測截圖（已從 `%TEMP%\claude_wt_shot\` 搬進版控，避免清理後滅失）

存放於 `summary-02-sessions/2026-12-15/assets/`：

| 截圖 | 對應驗證項 | 判讀結論 |
| --- | --- | --- |
| `test_window.png` | 自動更新檢查 | 新視窗依序顯示 `2.1.347 (Claude Code)` → `Checking for updates to latest version…` → `✓ Claude Code is up to date (2.1.347)` → 回到 `C:\Users\user\workspace>`；無錯誤 infobar |
| `dropdown.png` | Ubuntu 去重後 | 下拉選單為 Git Bash / Windows PowerShell / 命令提示字元 / Ubuntu ×1 / Settings / Command palette / About —— Ubuntu 只有 1 個 |
| `pane_before.png` | Alt+N 前置狀態 | 分割前的單一窗格基準畫面 |
| `p1_after_split.png` | Alt+N 測試（前） | 分割後黃色游標在**右**窗格 |
| `p2_after_altn.png` | Alt+N 測試（後） | 按 Alt+N 後游標移到**左**窗格 → 切窗格有效 |
| `restored.png` | 誤觸事故復原 | ①控制台分頁回復成單一滿版窗格，視窗標題回到 `? YAMA` |
| `after_fix.png` | Ubuntu 去重後重開 | 套用 `hidden: true` 後重開視窗的整體畫面 |
| `fullscreen.png` | 整體狀態 | 套用後的完整桌面／視窗狀態 |

---

## HANDOFF（下次 session 優先處理）

### 立即行動

按優先順序（第 1 項會阻塞其他 session 的 `git pull` 與 `/end-session`，先解）：

- [ ] **① 解 `~/.claude` 的 git 衝突**：`projects/C--Users-USER-workspace-console/memory/MEMORY.md` 卡在 `UU`（未解決衝突），導致 `git pull` 失敗。另有 `memory/_candidates.md` 已 staged、`tvbox-adb-serials.md` 未追蹤。依 `/end-session` 的規則，`_candidates.md` 衝突要以**遠端版本為準**再補本機獨有條目，絕不整份採用本機版本。
- [ ] **② 把 Ubuntu 去重寫進 repo**：`wt-settings/settings.json` 裡 `{51855cb2-8cce-5362-8f54-464b92b32386}` 目前是 `hidden: false`，下次在 Yama-Desktop 跑 `/wt-sync` 會復活、下拉選單又變 2 個 Ubuntu。改成 `hidden: true` 前**必須先確認 HP1 / infotec-PC 的 Ubuntu 不是用這個 guid**（若是，那兩台的 Ubuntu 會被藏掉）。確認方式：在那兩台查 settings.json 的 WSL profile guid。
- [ ] **③ 把「送鍵前比對 `GetForegroundWindow()`」併入全域模擬按鍵規則**：目前這條教訓只寫在本 summary 與 learnings，沒進常駐規則檔。應併入 `~/.claude/instructions/` 中與「模擬鍵盤打字前先切英文輸入模式」（`ime_en.py`）同一段，或寫進 `win-desktop-auto` skill，否則別的 session 的子代理還會重犯同樣錯誤。

### 可做可不做

- **把 `ctrl+alt+1~4` 分頁顏色鍵補進 wt-settings repo**：目前靠 `wt-tab-color` skill 冪等補回（缺哪個補哪個），但每次 `/wt-sync` 後到下次用 skill 之前會失效。不補也能用。

### 進行中（需接續）

- 無。WT 設定套用與實測已全部完成，本機狀態穩定。

### 注意事項

- **`apply.sh` 以 repo 為底覆蓋**：本機獨有設定（WSL profile 以外）每次 sync 都會被蓋掉，要保留就得進 repo。
- **模擬按鍵前一定要驗證前景視窗**：`SetForegroundWindow` 從背景行程呼叫會被 Windows 靜默擋下。沒驗證就送鍵 → 按鍵會落到真正的前景視窗。本 session 因此誤把 `Alt+Shift+D` 送進 Claude Code 控制台。正確順序：置頂 → 點擊 → 比對 `GetForegroundWindow()` → 不符中止 → 才送鍵。
- **測試用的 WT 視窗要能和使用者的控制台視窗區分**：靠 PID 啟動時間判斷（使用者的控制台 05:19 啟動，測試視窗 05:38 之後）。關視窗前務必確認 PID。
- **`apply.sh` 的孤兒檢查提示** `Azure Cloud Shell（Azure CLI 未安裝，profile 可能無作用）` 是既有狀態、非本次造成，實測下拉選單不會出現，不影響使用。
- 截圖存在 `%TEMP%\claude_wt_shot\`，重開機或清理會消失，需要留存要自己搬走。
