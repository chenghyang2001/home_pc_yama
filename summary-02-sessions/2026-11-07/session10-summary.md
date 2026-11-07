# Session 10：USB 轉 HDMI 第二次故障修復 + Claude 控制台上機

> 日期：2026-11-07
> 主機：Yama-Desktop（Windows 10 Home 19045）
> 相關 commit：`b331c3e`（home_pc_yama）、`184192d`（console）

---

## 一、完成事項

### A. USB 轉 HDMI 沒輸出 → 完全修復

1. **判定不是 driver 問題**：`Get-PnpDevice` 查到 6 個 `VID_345F`（MS9132 轉接器）介面全部 `Status=OK`，驅動 `oem15~19.inf` 都在，但三張虛擬顯示卡的 `DEVPKEY_Device_Children` 全是空的 → 鏈路沒通，不是驅動沒裝。
2. **找到根因**：使用者模式常駐程式 `WinUsbDisplay.exe` 沒在跑。啟動後（PID 4952）`MS\IDDBUS\1&79F5D87&0&01` 立刻長出 `DISPLAY\MAC0100\2&2233d1ec&0&UID256`，畫面出現。
3. **發現這是第二次復發**：2026-08-22 建立的開機自啟捷徑 `USM USB Display.lnk` 已從 `shell:startup` 消失（只剩 `ClaudeDictation.lnk`）。已用 WScript.Shell COM 重建，工作目錄設為安裝目錄。
4. **解析度從 1280×720 拉到 1920×1080**：查證 USB 上的螢幕是 **AOpen 22SA2Q**（21.5"，原生 1080p），`dxdiag` 回報的 Native Mode 1280×720 不可信。用 Python ctypes `EnumDisplaySettingsW` 列舉出 12 個模式（含 1920×1080/32bit），整個 DEVMODE 丟給 `ChangeDisplaySettingsExW` + `CDS_UPDATEREGISTRY`，回傳 0 成功。

### B. 發現螢幕配置已與文件不符

| 項目 | 文件（2026-08-22） | 實機（2026-11-07） |
| --- | --- | --- |
| 螢幕數 | 3 台 | **2 台** |
| 主螢幕 | MSI MD272XP（HDMI，直立 1080×1920） | **Acer EK271 G**（HDMI，1920×1080） |
| DisplayPort | ASUS VS238 | **已不在線** |
| USB 轉接器上 | Acer EK271 G | **AOpen 22SA2Q** |
| USB 螢幕位置 | 主螢幕左邊 X=-1920 | 同（X=-1920, Y=357） |

MSI 由使用者主動移除，已向使用者確認「兩台是正確的」。

### C. Claude 控制台（WT 版 + tmux 版）安裝上機

依使用者轉寄的安裝提示詞執行 9 步：

- 步驟 1-3：git 2.50.1 / claude 2.1.319 / wt.exe 皆在；tmux.exe 已存在且 `msys2.ini` 的 `MSYS2_PATH_TYPE=inherit` 已生效 → **跳過 MSYS2 安裝**；dotfiles 與 .claude 皆 up to date；console repo 已 clone。
- 步驟 4：新建 `machines/Yama-Desktop.conf` 並 push（commit `184192d`）。
- 步驟 5：兩版乾跑通過。
- 步驟 6：pywinauto 0.6.9。
- 步驟 7：桌面 + 開始功能表各建兩個捷徑成功；**自動釘選工作列兩次皆失敗**。
- 步驟 8：WT 版開在目標螢幕（非主螢幕），三格全部 `bypass permissions on`。第 1 格原本卡在資料夾信任提示，**依使用者指示用 pywinauto 代按 Yes**（`set_focus()` → `{DOWN}` → `{ENTER}`，並在送鍵前驗證前景視窗 handle 相符才動作）。
- 步驟 9：已完成。向使用者回報短指令 `/cw`（WT）、`/ct`（tmux），後接 `s` 狀態、`x` 關、`a` 接回、`d` 乾跑；並提醒打不出來時重開 Claude Code 一次。

### D. 文件與記憶同步更新

- `doc/three-monitor-setup.md` 改寫為兩螢幕現況（119 新增 / 53 刪除）。**刻意不改檔名** —— `summary-02-sessions/2026-08-22/session8-summary.md` 連到這個路徑，改名會斷連結，已在文件開頭加「檔名沿革」說明。
- 記憶 `yama-desktop-three-monitors.md`、`windows-display-enum-pitfall.md` 各更新一次（改既有檔，不新增重複），MEMORY.md 索引兩行同步。

---

## 二、關鍵技術筆記

### 1. `wt_side=left` —— 副螢幕在主螢幕左邊

WT 版第一次乾跑報「找不到主螢幕 right 側的螢幕」。讀 `wt-window.ps1` 的 `FindTargetMonitor()` 發現它對 `right` 要求 `m.X > primary.X`，而這台的 USB 螢幕在 **X=-1920（負值，左側）**。設定檔補 `wt_side=left` 後正確抓到 `-1280,357,1280,720`。

> tmux 版會對 `wt_side` 噴「未知欄位」警告，WT 版會對 `monitor` 靜默忽略 —— 兩版共用同一個 conf，這是設計上的已知噪音，`user.conf` 也是同樣組合。

### 2. 🪤 裝置名稱反斜線被 heredoc 吃掉（本 session 新坑）

`\\.\DISPLAY5` 經 bash heredoc 傳進 Python 後變成 `\.\DISPLAY5`，`EnumDisplaySettingsW` 一律回 **0 筆模式且不報錯**。症狀與既有的 `EnumDisplayDevices` 坑幾乎一樣，極易誤判成「虛擬顯示器不支援模式列舉」。

- **解法**：`B = chr(92)` 組字串 → `B+B+"."+B+"DISPLAY5"`，完全避開跳脫層。
- **驗證法**：先拿主螢幕 `DISPLAY2` 當對照組。它有 **423 個模式**；連它都回 0 就是字串錯了，不是螢幕問題。

### 3. `dxdiag` 的 Native Mode 對 USB 虛擬顯示器不可信

`dxdiag` 對 MS Idd Device 回報 `Native Mode: 1280x720(p)`，但實際列舉有 1920×1080。這是虛擬顯示卡的偏好模式，不是面板 EDID 的真值。**查型號可信 dxdiag，查原生解析度不行。**

### 4. PowerShell 在這台對 P/Invoke 不友善

兩次嘗試用 `Add-Type` 做 DEVMODE P/Invoke 都失敗（第一次 `[short]` TypeNotFound、第二次 here-string 經 stdin 無輸出）。**改用 Python ctypes 一次成功**，與既有「P/Invoke 當最後手段」的記憶一致。

### 5. 自動釘選工作列在 Win10 19045 失敗（未解）

兩次失敗原因完全相同：腳本在右鍵前檢查前景視窗，期望是開始功能表，實得 `class='Windows.UI.Core.CoreComponentInputSource'`, `標題='CoreInput'`，為安全中止（exit 3）。判定為**環境不相容而非偶發**，兩次後停止重試 —— 修腳本屬程式碼變更要走三 agent 鐵律，為兩次右鍵不划算。

---

## 三、產出檔案

| 檔案 | 動作 | 說明 |
| --- | --- | --- |
| `doc/three-monitor-setup.md` | 修改 | 改寫為兩螢幕現況（+119/-53），commit `b331c3e` |
| `~/workspace/console/machines/Yama-Desktop.conf` | 新增 | 三格設定 + `wt_side=left`，commit `184192d` |
| `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\USM USB Display.lnk` | 重建 | USB 螢幕開機自啟（＝ `shell:startup`） |
| `~\Desktop\Claude 控制台（WT）.lnk` | 新增 | 桌面捷徑 |
| `~\Desktop\Claude 控制台（tmux）.lnk` | 新增 | 桌面捷徑 |
| 開始功能表 × 2 | 新增 | 同上兩個捷徑 |
| `memory/yama-desktop-three-monitors.md` | 更新 | 改為兩螢幕 + 捷徑會復發性消失 |
| `memory/windows-display-enum-pitfall.md` | 更新 | 加反斜線坑 + ctypes 可用解法 |
| `memory/MEMORY.md` | 更新 | 兩行索引同步 |

> 📍 **memory 檔的版控落地**：上表三個 memory 檔位於 `~/.claude/projects/C--Users-user-workspace-home-pc-yama/memory/`，屬 **`~/.claude` repo**（非 home_pc_yama repo），已於本次收工 Phase 4 一併 commit + push，因此跨機器 `git pull` 後會同步到其他 PC。文件頭列的兩個 commit 只涵蓋 home_pc_yama 與 console 兩個 repo。

**本次建立的三個 Remote Control**：`Yama-Desktop-WT-控制台`、`Yama-Desktop-WT-ubuntu`、`Yama-Desktop-WT-AutoRead`

---

## HANDOFF（下次 session 優先處理）

### 立即行動

- [ ] **手動釘選兩個控制台捷徑到工作列**：開始功能表搜尋「Claude 控制台（WT）」→ 右鍵 → 釘選到工作列；再對「Claude 控制台（tmux）」重複一次。自動釘選已確認在這台不可用。
- [ ] **驗證 `/cw` 與 `/ct` 短指令可用**：若打不出來，重開 Claude Code 一次（`~/.claude` 已是最新，不是 pull 問題）。
- [ ] **重開機後回頭驗一次 USB 螢幕**：確認開機自啟捷徑真的把 `WinUsbDisplay.exe` 拉起來，且解析度維持 1920×1080 沒掉回 720p。

### 進行中（需接續）

- **tmux 版控制台尚未實際開過**。只做到乾跑通過（wpanes 在 login shell 可用）。第一次開 `/ct` 時若三格跳資料夾信任提示，照 WT 版的處理方式按 Yes 即可 —— 不過三個目錄本 session 都已信任過，預期不會再跳。
- **自動釘選工作列是未解問題**。若之後要修，方向是放寬 `pin-common.ps1` / `pin-taskbar.py` 對開始功能表前景視窗 class 的判斷（需接受 `Windows.UI.Core.CoreComponentInputSource`）。屬 `.ps1`/`.py` 變更 → 必須走 code-writer → code-qa → code-reviewer 三 agent 鐵律。

### 注意事項

- **USB 螢幕沒畫面是會復發的故障**（已兩次）。排查順序固定：① `Get-Process WinUsbDisplay` ② 確認 `shell:startup` 捷徑還在 ③ 看虛擬顯示卡 `DEVPKEY_Device_Children` 有沒有 `DISPLAY\MAC0100`。`Get-PnpDevice` 全 `OK` **不代表有畫面**。
- **重啟 `WinUsbDisplay.exe` 後解析度會掉回 1280×720**，要手動或用 ctypes 改回 1920×1080。
- **文件檔名 `three-monitor-setup.md` 描述的是兩螢幕**，不要被檔名誤導，也不要擅自改名（會斷 session8 summary 的連結）。
- **這台的副螢幕在主螢幕左邊（X 負值）**。任何「丟視窗到副螢幕」的工具都要注意方向。
- 本 session 開始時的環境提醒仍未處理：NotebookLM auth 已 706 小時待更新（`bash ~/.claude/scripts/nlm-login.sh`）、候選記憶累積 1614 條（`/memory-review`）、本專案缺 `.claudeignore`。
