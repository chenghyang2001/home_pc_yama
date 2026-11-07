# 家用機 Yama-Desktop 螢幕設定筆記

> 建立日期：2026-08-22（當時是三螢幕）
> **最後更新：2026-11-07 —— 目前是「兩螢幕」配置**
> 主機：Yama-Desktop（Windows 10 Home 19045）
> 顯示核心：Intel(R) HD Graphics 530（Skylake 內顯）+ USB 外接顯示卡
> 相關文件：[remote-desktop-setup-sop.md](remote-desktop-setup-sop.md)

> ℹ️ **檔名沿革**：這份文件原本叫 `three-monitor-setup.md`，因為建立時是三螢幕。
> 2026-11-07 已縮減為兩螢幕，但檔名保留不改 —— `summary-02-sessions/2026-08-22/session8-summary.md`
> 連到這個路徑，改名會讓當日快照的連結斷掉。**以內容為準，不要被檔名誤導。**

---

## 一、螢幕總覽（2026-11-07 現況）

| # | 螢幕 | 尺寸 | 接法 | 目前模式 | 角色 |
| --- | ------ | ------ | ------ | --------- | ------ |
| 1 | **Acer EK271 G** | 27" | Intel HD 530 → **HDMI** | 1920 × 1080 @ 59Hz（橫向） | **主螢幕** |
| 2 | **AOpen 22SA2Q** | 21.5" | **USB 3.0 轉接器** → HDMI | 1920 × 1080 @ 60Hz（橫向） | 副螢幕（USB） |

### 硬體識別碼（保固／報修用）

| 螢幕 | EDID ID | 備註 |
| ------ | --------- | ------ |
| Acer EK271 G | `ACR0DF0` | 序號 `352501F983W01`、2025 年第 25 週 |
| AOpen 22SA2Q | `MAC0100` | 這是**轉接器虛擬顯示器**的 ID，不是面板自己的；原生 1920×1080 |

### 已移除的螢幕（歷史）

| 螢幕 | 原接法 | 狀態 |
| ------ | --------- | ------ |
| MSI MD272XP | HDMI（直立 1080×1920，曾是主螢幕） | **2026-11-07 使用者主動移除** |
| ASUS VS238 | DisplayPort | 已不在線（2011 年機，服役 15 年） |

> ⚠️ 2026-08-22 版文件寫「USB 轉接器上接的是 Acer EK271 G」。
> **現在不是了** —— Acer 已改接 Intel 原生 HDMI 並升為主螢幕，USB 轉接器上換成 AOpen 22SA2Q。

---

## 二、桌面排列

虛擬桌面總範圍：**3840 × 1080**（X 軸從 -1920 到 1920）

```
   X=-1920                    X=0                    X=1920
      +--------------------------+--------------------------+
      |                          |                          |
      |     AOpen 22SA2Q         |     Acer EK271 G         |
      |     1920 x 1080          |     1920 x 1080          |
      |     （USB 外接）          |     （Intel HDMI）        |
      |                          |     ★主螢幕              |
      +--------------------------+--------------------------+
            DISPLAY5                      DISPLAY2
```

- **USB 那台在主螢幕左邊**（X 為負值）。這點很重要：`pc-console` skill 的 WT 版預設
  `wt_side=right`，在這台會找不到目標螢幕，必須設 `wt_side=left`
  （見 `~/workspace/console/machines/Yama-Desktop.conf`）。
- Y 軸不是 0 而是 357 —— 兩台高度相同但 Windows 把 USB 那台垂直置中對齊，屬正常。

---

## 三、USB 轉 HDMI 那台的完整技術細節

這台最容易出問題，單獨記錄。

### 3-1 硬體

| 項目 | 內容 |
| ------ | ------ |
| 轉接器晶片 | **MacroSilicon MS9132**（USB 3.0 → HDMI） |
| USB ID | `VID_345F` / `PID_9132`，序號 `2019BA7160B0` |
| 插的位置 | USB 3.0 根集線器 **Port #4**（直插主機板，未經外接 hub） |
| 隨附軟體 | **USM USB Display v2.0.1.7.3**（發行者 MS = MacroSilicon） |
| 安裝路徑 | `C:\Program Files\USM USB Display\` |
| 安裝日期 | 2025-10-16 |
| 目前接的螢幕 | **AOpen 22SA2Q**（21.5"，原生 1920×1080） |

### 3-2 這個轉接器在系統中的四個介面

一顆晶片會枚舉出 4 個 USB 介面，各自綁不同驅動：

| 介面 | 裝置 | 綁定服務 | 用途 |
| ------ | ------ | --------- | ------ |
| MI_00 | USB 輸入裝置（HID） | `HidUsb` | 廠商控制通道 |
| MI_01 | USB2.0 Speaker | `usbaudio` | **HDMI 音訊輸出** |
| MI_03 | **MS USB Display** | **`libusb0`** | **影像資料通道** |
| MI_04 | USB Mass Storage | `USBSTOR` | 內建的驅動安裝碟 |

> ⚠ **重點**：MI_03 綁的是 `libusb0`（通用 USB 使用者模式驅動），**這是原廠設計，不是被 Zadig 之類的工具換掉了**。
> 這款產品刻意把畫面編碼放在使用者模式程式做，核心端只留一條通用 USB 管道。
> 判斷依據：`libyuv.dll`（YUV 壓縮）＋ `libVMonitor.dll`（虛擬顯示器管理）＋ `idd/` 三個驅動同時存在，整套是自洽的原廠架構。

### 3-3 出畫面的完整鏈路

```
Windows 桌面畫面
   ↓  WinUsbDisplay.exe          ← 使用者模式常駐程式（關鍵，缺這個就沒畫面）
   ↓  libyuv.dll                 ← 畫面壓縮成 YUV
   ↓  libusb0.dll / libusb0 服務  ← 走 USB 傳輸
   ↓  MS Idd Device × 3          ← 虛擬顯示卡（indirectdisplaydriver0/1/2.inf）
   ↓  USB 線 → MS9132 轉接器 → HDMI
   ↓  AOpen 22SA2Q
```

已安裝的驅動（`pnputil /enum-drivers`）：

| INF | 原始名稱 | 作用 |
| ----- | --------- | ------ |
| `oem15.inf` | `msusbdisplay.inf` | USB 端顯示驅動 v1.0.0.2 |
| `oem16.inf` | `indirectdisplaybus.inf` | 虛擬顯示器匯流排 |
| `oem17/18/19.inf` | `indirectdisplaydriver0/1/2.inf` | 三張虛擬顯示卡（最多支援 3 個 USB 螢幕） |

### 3-4 ★ 故障案例：接上去但完全沒畫面（已發生兩次）

**症狀**：轉接器插在 USB3 埠、螢幕接了 HDMI，但螢幕完全沒訊號，Windows 顯示設定裡也看不到這台螢幕。

**根本原因（兩次都一樣）**：**`WinUsbDisplay.exe` 這支常駐程式沒有在跑**。

| 次數 | 日期 | 當時的開機自啟捷徑狀態 |
| ---- | ------ | ------ |
| 第 1 次 | 2026-08-22 | 從來沒建立過 |
| 第 2 次 | **2026-11-07** | **曾經建立過，但捷徑整個消失了** |

> 🔁 **這是會復發的故障**。第 2 次發生時，`shell:startup` 裡只剩 `ClaudeDictation.lnk`，
> 2026-08-22 建的 `USM USB Display.lnk` 不見了（推測被清理工具／防毒／Windows 更新清掉）。
> **所以「已做永久修復」不等於一勞永逸，排查時一定要重新確認捷徑還在。**

**關鍵診斷證據（故障時）**：

```
三張虛擬顯示卡都在、Status 都是 OK，但底下一個螢幕子裝置都沒有：
  MS\IDDBUS\...  -> Children = (無)
  MS\IDDBUS1\... -> Children = (無)
  MS\IDDBUS2\... -> Children = (無)
```

> 💡 **診斷心法**：裝置管理員顯示 `Status = OK` 只代表**驅動載入成功**，不代表**功能鏈路通了**。
> 判斷 Windows 到底認不認得這台螢幕，要看虛擬顯示卡有沒有長出 `DISPLAY\...` 子裝置（`DEVPKEY_Device_Children`）。
> 同理，`Get-PnpDevice` 查到 6 個 `VID_345F` 介面全部 `OK`，也**不代表有畫面**。

**修復後的正常狀態**：

```
MS\IDDBUS\1&79F5D87&0&01 -> DISPLAY\MAC0100\2&2233d1ec&0&UID256   ← 接上了
MS\IDDBUS1\...           -> (無)   ← 備用，未使用，正常
MS\IDDBUS2\...           -> (無)   ← 備用，未使用，正常
```

### 3-5 永久修復：開機自動啟動

在**啟動資料夾**建立捷徑（`shell:startup`）：

```
%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\USM USB Display.lnk
  目標     : C:\Program Files\USM USB Display\WinUsbDisplay.exe
  工作目錄 : C:\Program Files\USM USB Display    ← 必須設，否則讀不到 config.ini
  視窗樣式 : 最小化（開機時不彈視窗擋畫面）
```

用 PowerShell 一行重建（捷徑再次消失時直接貼這段）：

```powershell
$s = (New-Object -ComObject WScript.Shell).CreateShortcut("$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup\USM USB Display.lnk")
$s.TargetPath = 'C:\Program Files\USM USB Display\WinUsbDisplay.exe'
$s.WorkingDirectory = 'C:\Program Files\USM USB Display'
$s.WindowStyle = 7
$s.Save()
```

**為什麼選啟動資料夾，而不是工作排程器或登錄檔 Run 鍵**：

這支程式必須跑在**互動式桌面 session** 裡（它要抓桌面畫面來編碼傳輸），工作排程器預設的 Session 0 服務環境抓不到畫面。啟動資料夾天生就在使用者登入後的桌面 session 執行，是這類「螢幕鏡射／擷取」程式最不容易出錯的位置。

另一個好處是**可逆性**：想停用直接去 `shell:startup` 刪掉捷徑就好，不用碰登錄檔或排程器。

---

## 四、故障排除

### USB 螢幕沒畫面時，照這個順序查

1. **先確認程式有沒有在跑**（九成是這個問題）

   ```powershell
   Get-Process WinUsbDisplay -EA SilentlyContinue
   ```

   沒有的話直接啟動：

   ```powershell
   Start-Process "C:\Program Files\USM USB Display\WinUsbDisplay.exe" -WorkingDirectory "C:\Program Files\USM USB Display"
   ```

   **啟動後順手確認 `shell:startup` 的捷徑還在**（見 3-4，這個捷徑會自己消失）。

2. **確認 USB 裝置有被抓到**

   ```powershell
   Get-PnpDevice -PresentOnly | Where-Object { $_.InstanceId -like '*345F*' } | Select-Object Status, Class, FriendlyName
   ```

   應該看到 6 筆（Composite + MI_00/01/03/04 + HID 子裝置）。完全沒有 → 是 USB 線／埠／轉接器本身的問題。

3. **確認虛擬顯示卡有接上螢幕**（最關鍵的判斷點）

   ```powershell
   'MS\IDDBUS\1&79F5D87&0&01','MS\IDDBUS1\1&79F5D87&0&02','MS\IDDBUS2\1&79F5D87&0&03' | ForEach-Object {
     $c = (Get-PnpDeviceProperty -InstanceId $_ -KeyName 'DEVPKEY_Device_Children' -EA SilentlyContinue).Data
     "$_ -> $(if ($c) { $c -join ',' } else { '(無)' })"
   }
   ```

   - 有一筆出現 `DISPLAY\MAC0100\...` → Windows 已認得螢幕，**問題在 HDMI 線或螢幕輸入源**
   - 三筆全是 `(無)` → 回到第 1 步，程式沒跑

4. **確認螢幕清單**

   ```powershell
   Get-CimInstance -Namespace root\wmi -ClassName WmiMonitorID | ForEach-Object {
     $n = ($_.UserFriendlyName | Where-Object { $_ -ne 0 } | ForEach-Object { [char]$_ }) -join ''
     "$n  <- $($_.InstanceName)"
   }
   ```

   正常應該列出兩台：`EK271 G`（`ACR0DF0`，原生 HDMI）／`22SA2Q`（`MAC0100`，USB）

5. **程式的錯誤記錄**（回報原廠技術支援用）

   ```
   %APPDATA%\WinUsbDisplay\WinUsbDisplay.log
   ```

   也可以執行 `C:\Program Files\USM USB Display\logpath.Bat` 直接開啟。

### ★ 解析度卡在 1280×720 時

**每次重新啟動 `WinUsbDisplay.exe` 後都可能發生。**

原因：虛擬顯示卡回報的「偏好模式」就是 1280×720，而且 `dxdiag` 的 **Native Mode 也會跟著顯示 1280×720**
—— 這**不是**螢幕真實原生解析度（AOpen 22SA2Q 原生是 1920×1080），不要被 dxdiag 誤導。

**手動改**：設定 → 系統 → 顯示器 → 選 USB 那台 → 顯示器解析度 → **1920 × 1080**

**程式化改**（2026-11-07 實測可用）：用 Python ctypes 呼叫 `ChangeDisplaySettingsExW`，
先 `EnumDisplaySettingsW` 列舉出 `1920×1080 / 32bit` 的 DEVMODE，再整個丟回去套用，
`CDS_UPDATEREGISTRY`（0x01）會一併寫進登錄檔。回傳 0 = 成功。

> 🪤 **踩坑（2026-11-07）**：裝置名稱 `\\.\DISPLAY5` 經過 bash heredoc 傳進 Python 時
> **會被吃掉一個反斜線**，變成 `\.\DISPLAY5`，於是 `EnumDisplaySettingsW` 一律回 0 筆、
> 且**不報任何錯**——和 `EnumDisplayDevices` 那個坑的症狀幾乎一樣，很容易誤判成 API 不支援。
> **解法**：用 `B = chr(92)` 組字串（`B+B+"."+B+"DISPLAY5"`），完全避開跳脫層。
> **驗證法**：先拿主螢幕 `DISPLAY2` 當對照組，它有 400+ 個模式；如果連它都回 0，那就是字串錯了，不是螢幕的問題。

---

## 五、診斷指令速查

| 目的 | 指令 |
| ------ | ------ |
| 螢幕排列座標／主螢幕 | `Add-Type -AssemblyName System.Windows.Forms; [System.Windows.Forms.Screen]::AllScreens` |
| 螢幕型號／序號／製造年份 | `Get-CimInstance -Namespace root\wmi -ClassName WmiMonitorID` |
| 螢幕實體尺寸 | `Get-CimInstance -Namespace root\wmi -ClassName WmiMonitorBasicDisplayParams` |
| 接法（HDMI/DP/USB） | `Get-CimInstance -Namespace root\wmi -ClassName WmiMonitorConnectionParams` |
| 顯示卡目前輸出模式 | `Get-CimInstance Win32_VideoController` |
| **螢幕↔輸出埠完整對應**（最好用） | `dxdiag /whql:off /t out.txt` 後看 Display Devices 區塊 |
| 裝置綁定的驅動服務 | `Get-PnpDeviceProperty -InstanceId <id> -KeyName 'DEVPKEY_Device_Service'` |
| 已安裝的 OEM 驅動 | `pnputil /enum-drivers` |

`VideoOutputTechnology` 代碼對照：`4`=DVI、`5`=HDMI、`10`=DisplayPort External、`11`=DisplayPort Embedded、`16`=Indirect Wired

> 踩坑筆記：想用 `EnumDisplayDevices` 這支 Win32 API 把 `\\.\DISPLAY2/5` 對應到實體型號，
> 在 PowerShell 裡用 `Add-Type` + `[ref]` 傳 struct 會靜默失敗（回傳 false，不報錯）。
> **`dxdiag /t` 是更省事可靠的替代方案**，它的 Display Devices 區塊直接把
> 「顯示卡 → Monitor Model → Current Mode → Output Type」串在一起。
> 但 **Native Mode 欄位對 USB 虛擬顯示器不可信**（見四之「解析度卡在 1280×720」）。

---

## 六、已知限制與注意事項

1. **USB 螢幕不適合播影片或遊戲**
   畫面要經過 CPU 壓縮（libyuv）再走 USB 傳輸，會掉幀、有延遲。拿來放文件、監控視窗、聊天視窗最合適。

2. **Intel HD 530 目前只用一個原生輸出**
   Acer EK271 G 走 HDMI。DisplayPort 空著（原本接 ASUS VS238，已移除），要加第三台可直接插。

3. **三張虛擬顯示卡只用了一張**
   `indirectdisplaydriver1/2` 是備用的，理論上可以再接兩台 USB 螢幕，但 CPU 壓縮負擔會疊加。

4. **開機自啟捷徑會自己消失** → 見 3-4，這是已復發兩次的問題，排查時必查。

5. **USB 螢幕在主螢幕左邊（X 負值）**
   任何「把視窗丟到副螢幕」的工具都要注意方向。`pc-console` skill 需設 `wt_side=left`。

---

## 七、變更紀錄

| 日期 | 變更 |
| ------ | ------ |
| 2026-08-22 | 建立文件。當時三螢幕：MSI MD272XP（HDMI，直立，主）／ASUS VS238（DP）／Acer EK271 G（USB）。修復第 1 次「USB 無畫面」並建立開機自啟捷徑。 |
| 2026-11-07 | 縮減為兩螢幕：MSI MD272XP 由使用者移除、ASUS VS238 已不在線；Acer EK271 G 改接 Intel 原生 HDMI 並升為主螢幕；USB 轉接器改接 AOpen 22SA2Q。修復第 2 次「USB 無畫面」（開機自啟捷徑消失）並重建捷徑；USB 螢幕解析度由 1280×720 改為 1920×1080。 |

---

## 附錄：第 1 次診斷的完整時間軸（2026-08-22）

| 時間 | 事件 |
| ------ | ------ |
| 06:57:55 | 轉接器插入，MI_03 綁定 `libusb0` 服務完成（系統事件記錄） |
| 06:58:01 | 內建驅動碟（`PROD_MS2160`）掛載完成 |
| ~07:05 | 開始診斷：確認裝置存在但虛擬顯示卡無子裝置 |
| 07:12:12 | 啟動 `WinUsbDisplay.exe`（PID 14232）→ **第三螢幕上線**（初始 1280×720） |
| 07:17:42 | 建立開機自啟捷徑 |
| ~07:19 | 端對端實測：砍程序 → 捷徑重啟（PID 9048）→ 螢幕恢復 1920×1080 |

## 附錄：第 2 次診斷的時間軸（2026-11-07）

| 時間 | 事件 |
| ------ | ------ |
| ~14:16 | 回報 USB 轉 HDMI 沒輸出，懷疑驅動沒裝好 |
| ~14:17 | 確認**不是驅動問題**：6 個 `VID_345F` 介面全部 `Status=OK`，但三張虛擬顯示卡子裝置皆空 |
| 14:17:43 | 啟動 `WinUsbDisplay.exe`（PID 4952）→ `DISPLAY\MAC0100` 掛上，畫面出現（1280×720） |
| ~14:18 | 發現 `shell:startup` 的捷徑已消失 → 重建 |
| ~14:19 | dxdiag 確認 USB 上的螢幕已換成 AOpen 22SA2Q；MSI／ASUS 皆不在線 |
| ~14:31 | 用 ctypes `ChangeDisplaySettingsExW` 將 USB 螢幕改為 1920×1080（回傳 0 成功） |
