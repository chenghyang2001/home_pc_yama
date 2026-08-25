# 家用機 Yama-Desktop 三螢幕設定筆記

> 建立日期：2026-08-22
> 主機：Yama-Desktop（Windows 10 Home 19045）
> 顯示核心：Intel(R) HD Graphics 530（Skylake 內顯）+ USB 外接顯示卡
> 相關文件：[remote-desktop-setup-sop.md](remote-desktop-setup-sop.md)

---

## 一、三螢幕總覽

| # | 螢幕 | 尺寸 | 接法 | 目前模式 | 角色 |
| --- | ------ | ------ | ------ | --------- | ------ |
| 1 | **MSI MD272XP** | 27"（60×33 cm） | Intel HD 530 → **HDMI** | **1080 × 1920 @ 59Hz（直立）** | **主螢幕** |
| 2 | **ASUS VS238** | 23.1"（51×29 cm） | Intel HD 530 → **DisplayPort** | 1920 × 1080 @ 60Hz（橫向） | 副螢幕 |
| 3 | **Acer EK271 G** | 27"（60×33 cm） | **USB 3.0 轉接器** → HDMI | 1920 × 1080 @ 60Hz（橫向） | 副螢幕（USB） |

### 硬體識別碼（保固／報修用）

| 螢幕 | EDID ID | 序號 | 製造 |
| ------ | --------- | ------ | ------ |
| MSI MD272XP | `MSI50B1` | `PB1HJ95600145` | 2025 年第 25 週 |
| ASUS VS238 | `ACI23FA` | `B8LMTF048344` | 2011 年第 32 週 |
| Acer EK271 G | `MAC0100` | `352501F983W01` | 2025 年第 25 週 |

> 註：ASUS VS238 是 2011 年的機器，已服役 15 年，是三台裡最舊的一台。

---

## 二、桌面排列

虛擬桌面總範圍：**4920 × 1920**（X 軸從 -1920 到 3000）

```
   X=-1920            X=0        X=1080              X=3000
      +------------------+---------+------------------+
      |                  |  MSI    |                  |
      |   Acer EK271 G   |  MD272XP|   ASUS VS238     |
      |   1920 x 1080    |  直立   |   1920 x 1080    |
      |   （USB 外接）    | 1080 x  |  （DisplayPort） |
      |                  |  1920   |                  |
      |                  | ★主螢幕 |                  |
      +------------------+---------+------------------+
        DISPLAY5           DISPLAY1      DISPLAY2
```

- 中間的 **MSI MD272XP 是直立擺放**（旋轉 90 度），適合看長文件／程式碼／對話紀錄
- 左邊是 USB 外接的 Acer，右邊是最老的 ASUS
- 只有中間那台高度是 1920，所以虛擬桌面高度被撐到 1920

---

## 三、USB 轉 HDMI 那台（Acer EK271 G）的完整技術細節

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
   ↓  Acer EK271 G
```

已安裝的驅動（`pnputil /enum-drivers`）：

| INF | 原始名稱 | 作用 |
| ----- | --------- | ------ |
| `oem15.inf` | `msusbdisplay.inf` | USB 端顯示驅動 v1.0.0.2 |
| `oem16.inf` | `indirectdisplaybus.inf` | 虛擬顯示器匯流排 |
| `oem17/18/19.inf` | `indirectdisplaydriver0/1/2.inf` | 三張虛擬顯示卡（最多支援 3 個 USB 螢幕） |

### 3-4 ★ 曾發生的故障：接上去但完全沒畫面

**發生時間**：2026-08-22 早上

**症狀**：轉接器插在 USB3 埠、螢幕接了 HDMI，但螢幕完全沒訊號，Windows 顯示設定裡也看不到第三台螢幕。

**根本原因**：**`WinUsbDisplay.exe` 這支常駐程式沒有在跑**，而且它**沒有被登記在開機自動啟動清單裡**，所以每次重開機後都不會自己起來。

**當時的關鍵診斷證據**：

```
三張虛擬顯示卡都在、Status 都是 OK，但底下一個螢幕子裝置都沒有：
  MS\IDDBUS\...  -> Children = (無)
  MS\IDDBUS1\... -> Children = (無)
  MS\IDDBUS2\... -> Children = (無)
```

> 💡 **診斷心法**：裝置管理員顯示 `Status = OK` 只代表**驅動載入成功**，不代表**功能鏈路通了**。
> 判斷 Windows 到底認不認得這台螢幕，要看虛擬顯示卡有沒有長出 `DISPLAY\...` 子裝置（`DEVPKEY_Device_Children`）。

**修復後的正常狀態**：

```
MS\IDDBUS\1&79F5D87&0&01 -> DISPLAY\MAC0100\2&2233d1ec&0&UID256   ← 接上了
MS\IDDBUS1\...           -> (無)   ← 備用，未使用，正常
MS\IDDBUS2\...           -> (無)   ← 備用，未使用，正常
```

### 3-5 ★ 已做的永久修復：開機自動啟動

在**啟動資料夾**建立捷徑（`shell:startup`）：

```
%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\USM USB Display.lnk
  目標     : C:\Program Files\USM USB Display\WinUsbDisplay.exe
  工作目錄 : C:\Program Files\USM USB Display    ← 必須設，否則讀不到 config.ini
  視窗樣式 : 最小化（開機時不彈視窗擋畫面）
```

**為什麼選啟動資料夾，而不是工作排程器或登錄檔 Run 鍵**：

這支程式必須跑在**互動式桌面 session** 裡（它要抓桌面畫面來編碼傳輸），工作排程器預設的 Session 0 服務環境抓不到畫面。啟動資料夾天生就在使用者登入後的桌面 session 執行，是這類「螢幕鏡射／擷取」程式最不容易出錯的位置。

另一個好處是**可逆性**：想停用直接去 `shell:startup` 刪掉捷徑就好，不用碰登錄檔或排程器。

**已做過端對端實測**：砍掉執行中的程序 → 用捷徑重新拉起 → 確認虛擬顯示卡重新接上 `DISPLAY\MAC0100` → 螢幕恢復 1920×1080。

---

## 四、故障排除

### 第三台螢幕（Acer）沒畫面時，照這個順序查

1. **先確認程式有沒有在跑**（九成是這個問題）

   ```powershell
   Get-Process WinUsbDisplay -EA SilentlyContinue
   ```

   沒有的話直接啟動：

   ```powershell
   Start-Process "C:\Program Files\USM USB Display\WinUsbDisplay.exe" -WorkingDirectory "C:\Program Files\USM USB Display"
   ```

2. **確認 USB 裝置有被抓到**

   ```powershell
   Get-PnpDevice -PresentOnly | Where-Object { $_.InstanceId -like '*345F*' } | Select-Object Status, Class, FriendlyName
   ```

   應該看到 5 筆（Composite + MI_00/01/03/04）。完全沒有 → 是 USB 線／埠／轉接器本身的問題。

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
     ($_.UserFriendlyName | Where-Object { $_ -ne 0 } | ForEach-Object { [char]$_ }) -join ''
   }
   ```

   正常應該列出三台：`ASUS VS238` / `MSI MD272XP` / `EK271 G`

5. **程式的錯誤記錄**（回報原廠技術支援用）

   ```
   %APPDATA%\WinUsbDisplay\WinUsbDisplay.log
   ```

   也可以執行 `C:\Program Files\USM USB Display\logpath.Bat` 直接開啟。

### 解析度不對時

USB 螢幕開起來預設可能是 **1280 × 720**（虛擬顯示卡回報的偏好模式就是 720p，不是螢幕真實原生解析度）。

到「設定 → 系統 → 顯示器 → 選第 3 號螢幕 → 顯示器解析度」改成 **1920 × 1080** 即可。重啟 `WinUsbDisplay.exe` 後通常會自己記住。

---

## 五、診斷指令速查

| 目的 | 指令 |
| ------ | ------ |
| 三螢幕排列座標／主螢幕 | `Add-Type -AssemblyName System.Windows.Forms; [System.Windows.Forms.Screen]::AllScreens` |
| 螢幕型號／序號／製造年份 | `Get-CimInstance -Namespace root\wmi -ClassName WmiMonitorID` |
| 螢幕實體尺寸 | `Get-CimInstance -Namespace root\wmi -ClassName WmiMonitorBasicDisplayParams` |
| 接法（HDMI/DP/USB） | `Get-CimInstance -Namespace root\wmi -ClassName WmiMonitorConnectionParams` |
| 顯示卡目前輸出模式 | `Get-CimInstance Win32_VideoController` |
| **螢幕↔輸出埠完整對應**（最好用） | `dxdiag /whql:off /t out.txt` 後看 Display Devices 區塊 |
| 裝置綁定的驅動服務 | `Get-PnpDeviceProperty -InstanceId <id> -KeyName 'DEVPKEY_Device_Service'` |
| 已安裝的 OEM 驅動 | `pnputil /enum-drivers` |

`VideoOutputTechnology` 代碼對照：`4`=DVI、`5`=HDMI、`10`=DisplayPort External、`11`=DisplayPort Embedded、`16`=Indirect Wired

> 踩坑筆記：想用 `EnumDisplayDevices` 這支 Win32 API 把 `\\.\DISPLAY1/2/5` 對應到實體型號，在 PowerShell 裡用 `Add-Type` + `[ref]` 傳 struct 會靜默失敗（回傳 false，不報錯）。
> **`dxdiag /t` 是更省事可靠的替代方案**，它的 Display Devices 區塊直接把「顯示卡 → Monitor Model → Current Mode → Output Type」串在一起。

---

## 六、已知限制與注意事項

1. **USB 螢幕不適合播影片或遊戲**
   畫面要經過 CPU 壓縮（libyuv）再走 USB 傳輸，會掉幀、有延遲。拿來放文件、監控視窗、聊天視窗最合適。

2. **Intel HD 530 只有兩個原生輸出在用**
   MSI 走 HDMI、ASUS 走 DisplayPort。第三台完全靠 USB 外掛，不佔用內顯的輸出埠。

3. **三張虛擬顯示卡只用了一張**
   `indirectdisplaydriver1/2` 是備用的，理論上可以再接兩台 USB 螢幕，但 CPU 壓縮負擔會疊加。

4. **重開機後若還是沒畫面**
   先確認啟動資料夾的捷徑還在（`shell:startup`）。某些清理工具或防毒軟體會清掉啟動項。

5. **ASUS VS238 已 15 年機齡**（2011 年製）
   是三台裡最可能先壞的一台，壞了直接換即可，接在 DisplayPort 上。

---

## 附錄：本次診斷的完整時間軸（2026-08-22）

| 時間 | 事件 |
| ------ | ------ |
| 06:57:55 | 轉接器插入，MI_03 綁定 `libusb0` 服務完成（系統事件記錄） |
| 06:58:01 | 內建驅動碟（`PROD_MS2160`）掛載完成 |
| ~07:05 | 開始診斷：確認裝置存在但虛擬顯示卡無子裝置 |
| 07:12:12 | 啟動 `WinUsbDisplay.exe`（PID 14232）→ **第三螢幕上線**（初始 1280×720） |
| 07:17:42 | 建立開機自啟捷徑 |
| ~07:19 | 端對端實測：砍程序 → 捷徑重啟（PID 9048）→ 螢幕恢復 1920×1080 |
