# Session 8 — USB 轉 HDMI 第三螢幕故障診斷與永久修復

**日期**：2026-08-22（星期六）
**主機**：Yama-Desktop（Windows 10 Home 19045）
**Session 名稱**：YAMA
**專案目錄**：`%USERPROFILE%\workspace\home_pc_yama`（非 git repo）

> 註：本專案 `summary-02-sessions/` 首次建立。編號 8 依 `~/.claude/projects/C--Users-user-workspace-home-pc-yama/` 底下 8 個 session jsonl 推算，先前 7 個 session 未留 summary。

---

## 完成事項

### 一、Session 資訊卡（rc-info）

- 執行 `rc-info` skill 確認身分：主機 `Yama-Desktop`、session 名稱 `YAMA`、專案目錄非 git repo（branch 顯示 `-`）
- 確認 `/rc`（遠端控制）**無法由 Claude 代打** —— 那是 CLI 內建指令，由終端程式自己攔截，不進模型工具層。同一限制已記載於 `rc-info` 與 `vps-cc` 兩個 skill

### 二、USB 轉 HDMI 第三螢幕「完全沒畫面」故障診斷（本 session 主軸）

使用者回報：USB 轉 HDMI 轉接器插在 USB3 埠、HDMI 接了螢幕，但完全沒訊號。

診斷過程（逐層排除）：

1. **裝置枚舉確認** —— `Get-PnpDevice` 查到 `VID_345F&PID_9132`（MacroSilicon MS9132），掛在 USB 3.0 根集線器 Port #4，直插主機板未經外接 hub，4 個介面（HID / usbaudio / MS USB Display / Mass Storage）Status 全部 OK，**排除硬體與插槽問題**
2. **顯示器端確認** —— `WmiMonitorID` 只列出 2 台（ASUS VS238、MSI MD272XP），第三台不存在
3. **關鍵判斷點** —— 查 `DEVPKEY_Device_Children` 發現三張虛擬顯示卡（`MS\IDDBUS` / `IDDBUS1` / `IDDBUS2`）**底下一個螢幕子裝置都沒有**，證明鏈路未通而非驅動未載入
4. **系統事件記錄佐證** —— `06:57:55` 記錄 MI_03 綁定 `libusb0` 服務完成、`06:58:01` 內建驅動碟（`PROD_MS2160`）掛載完成，確認裝置插入時間點
5. **驅動盤點** —— `pnputil /enum-drivers` 查到 `oem15.inf`(msusbdisplay) / `oem16.inf`(indirectdisplaybus) / `oem17-19.inf`(indirectdisplaydriver0/1/2)，整套驅動齊全
6. **定位根因** —— 已安裝程式清單找到 `USM USB Display v2.0.1.7.3`（`C:\Program Files\USM USB Display\`，2025-10-16 安裝），但 `Get-Process` 查無 `WinUsbDisplay.exe`，且開機自動啟動清單（`Win32_StartupCommand`）沒有它

**根本原因**：`WinUsbDisplay.exe` 這支使用者模式常駐程式沒在跑，且未登記開機自啟。

**修復**：`Start-Process` 啟動（PID 14232）→ 10 秒後 `MS\IDDBUS` 長出 `DISPLAY\MAC0100` 子裝置 → 第三螢幕 Acer EK271 G 上線（初始 1280×720，後為 1920×1080）

### 三、永久修復：開機自動啟動

- 在 `shell:startup` 建立 `USM USB Display.lnk`，指向 `WinUsbDisplay.exe`，工作目錄設為安裝目錄（否則讀不到 `config.ini`），WindowStyle=7（最小化）
- **做過程序層級重啟實測（非完整重開機）**：砍掉執行中程序（PID 14232）→ 用捷徑重新拉起（PID 9048）→ 確認虛擬顯示卡重新接上 `DISPLAY\MAC0100` → 解析度 1920×1080
  - ⚠️ 這驗證的是「捷徑本身能正確拉起程式」，**未涵蓋「Windows 登入時自動觸發捷徑」那一段**。開機自啟仍待下次重開機驗證，見 HANDOFF。

### 四、三螢幕設定筆記與分發

- 用 `dxdiag /whql:off /t` 取得「顯示卡 → Monitor Model → Current Mode → Output Type」完整對應
- 用 `Screen::AllScreens` 取得桌面排列座標
- 用 `WmiMonitorID` / `WmiMonitorBasicDisplayParams` / `WmiMonitorConnectionParams` 取得型號、序號、製造年份、實體尺寸、接法代碼
- 寫成 262 行筆記存本地：`doc/three-monitor-setup.md`，並寄 Gmail 備份（訊息 id `1a026a8d58db15fb`，收件者 <chenghyang2001@gmail.com>）
- 建立長期 memory `yama-desktop-three-monitors.md` 並在 `MEMORY.md` 追加索引一行

---

## 關鍵技術筆記

### 1. `Status = OK` 不等於「功能鏈路通了」

裝置管理員（與 `Get-PnpDevice`）顯示 `Status = OK` 只代表**驅動載入成功**。判斷 Windows 到底認不認得一台螢幕，正確的探針是虛擬顯示卡的 `DEVPKEY_Device_Children` —— 有沒有長出 `DISPLAY\...` 子裝置。本次三張 IDD 全部 `Status = OK` 但 `Children = (無)`，是定位根因的關鍵。

### 2. `libusb0` 綁在顯示裝置上不是異常

看到顯示介面（MI_03）綁 `libusb0` 很容易誤判成「被 Zadig 之類工具改過驅動」。實際上這款產品原廠設計就是把畫面編碼放在使用者模式做、核心端只留通用 USB 管道。

**判斷「異常 vs 設計如此」的方法是看整套是否自洽**：`libyuv.dll`（YUV 壓縮）+ `libVMonitor.dll`（虛擬顯示器管理）+ `idd/` 三個 IDD 驅動同時存在 → 完整原廠架構。

### 3. 出畫面的完整鏈路

```
Windows 桌面 → WinUsbDisplay.exe → libyuv.dll（壓縮）
  → libusb0（USB 傳輸）→ MS Idd Device ×3（虛擬顯示卡）
  → MS9132 轉接器 → HDMI → Acer EK271 G
```

### 4. 開機自啟為何選啟動資料夾而非工作排程器

這支程式必須跑在**互動式桌面 session**（要抓桌面畫面編碼傳輸），工作排程器預設的 Session 0 服務環境抓不到畫面。啟動資料夾天生在使用者登入後的桌面 session 執行。附帶好處是可逆性高 —— 刪捷徑即停用，不碰登錄檔或排程器。

### 5. ★ 踩坑：`EnumDisplayDevices` P/Invoke 在 PowerShell 靜默失敗

想把 `\\.\DISPLAY1/2/5` 對應到實體螢幕型號，用 `Add-Type` 定義 `DISPLAY_DEVICE` struct + `[ref]` 傳遞呼叫 `EnumDisplayDevices`：**struct size 算對了（840 bytes），但 API 一律回傳 false，不拋任何例外**。試過修正 `Marshal.SizeOf` 寫法仍無效。

**替代方案：`dxdiag /whql:off /t out.txt`** —— 它的 Display Devices 區塊直接把顯示卡、Monitor Model、Current Mode、Output Type 串在一起，比 P/Invoke 省事可靠。

這個坑的惡性在於**它不報錯**，只是安靜地什麼都不輸出，很容易誤以為是自己迴圈邏輯寫錯而反覆修改。

### 6. Bash heredoc 在長內容（200+ 行）下不可靠

用 `cat > file <<'EOF'` 寫 262 行含大量引號的 Markdown，bash 報 `unexpected EOF while looking for matching '`。改用 Write 工具一次成功。**長文件（尤其含多種引號的技術文件）直接用 Write，不要跟 heredoc 跳脫搏鬥。**

### 7. 三螢幕硬體現況

| 螢幕 | 尺寸 | 接法 | 模式 | 製造 |
| ------ | ------ | ------ | ------ | ------ |
| MSI MD272XP | 27" | Intel HD 530 → HDMI | 1080×1920（直立）★主 | 2025 W25 |
| ASUS VS238 | 23.1" | Intel HD 530 → DisplayPort | 1920×1080 | **2011 W32** |
| Acer EK271 G | 27" | USB 3.0 → HDMI | 1920×1080 | 2025 W25 |

虛擬桌面 4920×1920，排列（左→右）：Acer(USB) → MSI(直立,主) → ASUS

---

## 產出檔案

| 檔案 | 行數/大小 | 說明 |
| ------ | ---------- | ------ |
| `%USERPROFILE%\workspace\home_pc_yama\doc\three-monitor-setup.md` | 262 行 / 11.7 KB | 三螢幕完整設定筆記＋故障排除 SOP＋診斷指令速查 |
| `~/.claude/projects/C--Users-user-workspace-home-pc-yama/memory/yama-desktop-three-monitors.md` | 新增 | 長期記憶：USB 螢幕沒畫面先查 WinUsbDisplay.exe |
| `~/.claude/projects/C--Users-user-workspace-home-pc-yama/memory/MEMORY.md` | +1 行 | 記憶索引新增一列 |
| `%APPDATA%\...\Startup\USM USB Display.lnk` | 新增 | 開機自啟捷徑（系統設定，非 repo 檔案） |
| Gmail 訊息 `1a026a8d58db15fb` | — | 筆記全文寄至 <chenghyang2001@gmail.com> |
| 本檔 `summary-02-sessions/2026-08-22/session8-summary.md` | — | 本 session summary |

---

## 環境問題（本 session 開始時 hook 回報，未處理）

1. **Auth 缺漏**
   - Google Docs MCP：缺 token（需跑 Python OAuth flow，localhost callback）
   - Google Calendar：缺 token（需 `~/.calendar-mcp/gcp-oauth.keys.json` + localhost:8765 callback）
   - NotebookLM：本機 auth 比 VPS 新，需 `bash ~/.claude/scripts/sync-nlm-auth.sh` 同步
2. **用量告警**：本週累計 504.1 MB，約週配額 183%，已越過 🔴 門檻
3. **memory 候選累積**：`_candidates.md` 已 123 條（門檻 50），建議跑 `/memory-review`

---

## HANDOFF（下次 session 優先處理）

### 立即行動

- [ ] **驗證開機自啟真的生效** —— 下次重開機後確認 Acer EK271 G 有自動亮起。本 session 只做了「砍程序→捷徑重啟」的模擬測試，**沒有實際經過一次完整重開機驗證**。若沒亮，先查 `shell:startup` 捷徑是否被防毒/清理工具清掉。
- [ ] **跑 `/memory-review`** —— `_candidates.md` 已累積 123 條，遠超門檻 50。
- [ ] **處理用量** —— 本週已達週配額約 183%，考慮縮減 session 長度或改用較省的模式。

### 進行中（需接續）

- 目前沒有中途未完成的工作。三螢幕診斷、修復、筆記、Gmail、memory 全部收尾完成。
- `~/.claude` repo 有其他專案（AutoRead-GoogleBook）的未追蹤 memory 檔案（5 個 `project_*` / `reference_*` / `user_*`），本 session 收工時會一併 commit，非本 session 產出。

### 注意事項

- **本專案目錄 `home_pc_yama` 不是 git repo**，`git init` 從未執行。本 session 的 `doc/` 與 `summary-02-sessions/` 都只存在本機磁碟，沒有版控保護。若要保護這些筆記，需先 `git init` + `gh repo create`。
- **`~/.claude/context/learnings.md` 已達 494 KB**，遠超 `end-session` skill 規範的「≤ 500 行」。這是既有技術債，非本 session 造成，但下次做記憶整理時值得一併處理。
- `/rc` 與 `/clear` 都是 CLI 內建指令，**Claude 無法代打**，需使用者自己在輸入框輸入。
- ASUS VS238 已 15 年機齡（2011 年製），是三台螢幕中最可能先故障的，接在 DisplayPort 上，壞了直接換。
