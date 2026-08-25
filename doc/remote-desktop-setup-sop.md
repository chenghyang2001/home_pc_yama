# 遠端連線實體主機 SOP（Windows）

> 建立日期：2026-08-14
> 首次實作機器：Yama-Desktop（南港家用機，Windows 10 家用版，雙 1920×1080 螢幕）
> 用途：任何一台實體 Windows 主機要留在原地開機，人在別的地方（公司／外出）連進來看畫面並操作。

---

## 一、適用場景

- 有一台**實體主機**留在 A 地（家裡／機房）持續開機
- 人在 B 地（公司／外面），需要連進來**看到畫面並操作**
- 主機是**多螢幕**，希望能同時看到或切換
- 兩地都在 NAT 後面，無法直接 port forwarding（或不想開）

不適用：純指令操作（那用 SSH 就好）、只要傳檔（用雲端硬碟）。

---

## 二、核心觀念：這是「兩個獨立問題」

很多人把遠端桌面當成一件事，其實要分開解：

| 層 | 問題 | 解法工具 |
| --- | --- | --- |
| **① 網路可達性** | 主機在 NAT 內網，外面連不進去 | Tailscale / ZeroTier（mesh VPN） |
| **② 畫面傳輸** | 抓螢幕、編碼、串流、送滑鼠鍵盤 | RustDesk / VNC / Parsec / CRD |

**Tailscale 只解決 ①**，它不會給你畫面。你仍然需要一個 ② 的工具。

好處是有了 ① 之後，② 可以走「純直連」不經過任何第三方中繼伺服器：
畫面走 WireGuard 加密隧道，延遲更低，也不必信任遠端軟體廠商的中繼。

---

## 三、Step 0：前置環境檢查（**先跑這段，結果決定後面怎麼選**）

```powershell
# 3-1 Windows 版本 + 螢幕數量
$os = Get-CimInstance Win32_OperatingSystem
Write-Output ('OS: ' + $os.Caption + ' | Build: ' + $os.BuildNumber)
Add-Type -AssemblyName System.Windows.Forms
[System.Windows.Forms.Screen]::AllScreens |
  ForEach-Object { Write-Output ($_.DeviceName + ' ' + $_.Bounds.Width + 'x' + $_.Bounds.Height + ' Primary=' + $_.Primary) }

# 3-2 已安裝的遠端軟體
$keys = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*',
        'HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*',
        'HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*'
Get-ItemProperty $keys -ErrorAction SilentlyContinue |
  Where-Object { $_.DisplayName -match 'RustDesk|AnyDesk|TeamViewer|Parsec|Chrome Remote|Tailscale|VNC|Sunshine|ZeroTier' } |
  Select-Object DisplayName, DisplayVersion | Format-Table -AutoSize

# 3-3 電源是否會睡眠（AC 供電時；0x0 = 永不睡眠 = 正確）
powercfg /query SCHEME_CURRENT SUB_SLEEP STANDBYIDLE | Select-String 'AC 電源設定索引|Current AC Power Setting Index'
```

### 判讀結果

| 檢查項 | 結果 | 意義 |
| --- | --- | --- |
| Windows **家用版**（Home） | — | ❌ **沒有 RDP 伺服器**，`mstsc` 路線直接排除 |
| Windows 專業版（Pro）以上 | — | ✅ 可用 RDP，但 RDP 會**鎖住本機畫面**且遠端只給單螢幕，多螢幕需求仍建議走 RustDesk |
| STANDBYIDLE ≠ 0x0 | — | ⚠️ 必須改成永不睡眠，否則遠端叫不醒（見 Step 1） |

> **家用版沒有 RDP 是硬限制**，登錄檔 `fDenyTSConnections` 就算改成 0 也沒用，
> 因為家用版根本沒有 Terminal Server 服務元件。要 RDP 只能升級 Pro。

---

## 四、方案比較（依需求選）

| 方案 | 多螢幕表現 | 需要 Tailscale | 對端需求 | 延遲 | 費用 |
| --- | --- | --- | --- | --- | --- |
| **RustDesk** ⭐主力 | 可切換單螢幕，也可「全部拼接」同時看 | 建議（可純直連） | 可用綠色版 exe 免安裝 | 中低 | 免費開源 |
| **Chrome Remote Desktop** ⭐備援 | 可切換／可全部顯示 | 不需要 | 只要 Chrome 瀏覽器 | 中 | 免費 |
| Parsec | 免費版一次一螢幕，可熱切換 | 不需要 | 要裝 client | 最低（硬體編碼） | 免費／付費 |
| VNC (TightVNC) | 直接傳整片大桌面，天然同時看 | **必須**（裸奔極危險） | 要裝 viewer | 高、畫質差 | 免費 |
| RDP | 遠端 session 單螢幕、鎖本機畫面 | 建議 | 內建 mstsc | 低 | 需 Pro 版 |

**推薦組合：RustDesk（主力）+ Chrome Remote Desktop（備援）+ Tailscale（網路層）**

備援的意義：萬一對端網路把 Tailscale 的 UDP 打洞和 DERP relay 都擋死，
CRD 走純 HTTPS（443）幾乎不可能被擋。兩套並存成本很低，值得。

---

## 五、Step 1：電源設定（**最容易忘、忘了就全白做**）

主機螢幕可以關，但**系統絕不能睡眠**，否則遠端連不上也叫不醒。

```powershell
# 需系統管理員權限
powercfg /change standby-timeout-ac 0      # AC 供電永不睡眠
powercfg /change hibernate-timeout-ac 0    # AC 供電永不休眠
powercfg /change monitor-timeout-ac 10     # 螢幕 10 分鐘關掉（省電，不影響遠端）
```

驗證：重跑 Step 0 的 3-3，`AC 電源設定索引` 應為 `0x00000000`。

> 另外檢查 BIOS/UEFI 是否有「停電後自動開機（AC Power Recovery）」，
> 建議設成 Power On，這樣家裡跳電復電後主機會自己起來。

---

## 六、Step 2：Tailscale（網路層）

### 安裝

```powershell
winget install --id tailscale.tailscale -e --accept-package-agreements --accept-source-agreements
```

### 登入（關鍵）

**兩端必須用「同一個帳號」登入**，才會在同一個 tailnet 裡互相看得到。

```powershell
& 'C:\Program Files\Tailscale\tailscale.exe' up
```

### 查自己的 Tailscale IP 與 tailnet 成員

```powershell
& 'C:\Program Files\Tailscale\tailscale.exe' ip -4        # 自己的 100.x.x.x
& 'C:\Program Files\Tailscale\tailscale.exe' status --peers # 所有成員
```

記下主機的 `100.x.x.x`，後面直連要用。

> **重要**：Tailscale IP 是固定的（綁在裝置上，不會像 DHCP 那樣變動），
> 所以可以安心寫死在連線設定裡，不需要 DDNS。

---

## 七、Step 3：RustDesk（畫面層主力）

### 7-1 下載（winget 沒有收錄，必須從官方 GitHub 抓）

```bash
# 查最新版本與下載連結
curl -s https://api.github.com/repos/rustdesk/rustdesk/releases/latest | python -c "
import json,sys
d = json.load(sys.stdin)
print('版本:', d['tag_name'])
for a in d['assets']:
    n = a['name']
    if 'x86_64' in n and (n.endswith('.exe') or n.endswith('.msi')):
        print(f\"  {n}  {a['size']/1024/1024:.1f} MB\")
        print(f\"      {a['browser_download_url']}\")
"
```

- **主機端（被連的那台）用 `.msi`** —— MSI 安裝會自動註冊 Windows 服務
- **對端（連出去的那台）用 `.exe`** —— 可當綠色版直接執行，公司電腦不給裝也能用

### 7-2 安裝（需系統管理員）

```powershell
msiexec /i "<MSI 完整路徑>" /qn /norestart
```

驗證服務已註冊且開機自啟：

```powershell
Get-Service -Name 'RustDesk*' | Select-Object Name,Status,StartType
# 期望：RustDesk  Running  Automatic
```

> **為什麼一定要服務模式**：沒有服務模式的話，主機重開機後在「還沒有人登入」的狀態下
> 是沒有使用者 session 的，你從遠端連進去只會看到黑畫面，等於白做。
> 服務模式讓 RustDesk 在登入畫面前就能運作。

### 7-3 設定固定密碼

RustDesk 預設是**臨時密碼**，每次重啟都會變，而且要有人坐在主機前唸給你聽 ——
對無人值守的遠端主機完全不可行，**必須改固定密碼**。

```powershell
# 需系統管理員。密碼建議從檔案讀，避免出現在命令列與 process list
& 'C:\Program Files\RustDesk\rustdesk.exe' --password '<你的強密碼>'
```

取得這台的 RustDesk ID：

```powershell
& 'C:\Program Files\RustDesk\rustdesk.exe' --get-id
```

### 7-4 開啟 Direct IP Access（搭配 Tailscale 走純直連）

預設 RustDesk 的畫面會經過官方公用中繼（`rs-*.rustdesk.com`）轉發。
開啟 Direct IP Access 後，可以直接連 Tailscale IP，畫面完全不經第三方。

設定檔位置（**服務模式的設定檔在系統目錄，不是使用者的 AppData**）：

```
C:\Windows\ServiceProfiles\LocalService\AppData\Roaming\RustDesk\config\RustDesk2.toml
```

要在 `[options]` 區塊下加入：

```toml
[options]
direct-server = 'Y'
direct-access-port = '21118'
```

**必須按這個順序做，否則設定會被服務蓋掉**：

```powershell
# 需系統管理員
$cfg = 'C:\Windows\ServiceProfiles\LocalService\AppData\Roaming\RustDesk\config\RustDesk2.toml'

# ① 先停服務（關鍵！見「踩坑清單」第 3 條）
Stop-Service RustDesk -Force
Start-Sleep -Seconds 3

# ② 改設定檔（用 .NET 寫入避免 BOM，見踩坑第 4 條）
$c = [System.IO.File]::ReadAllText($cfg)
if ($c -notmatch 'direct-server') {
  $c = $c -replace '(?m)^\[options\]', "[options]`r`ndirect-server = 'Y'`r`ndirect-access-port = '21118'"
  [System.IO.File]::WriteAllText($cfg, $c, (New-Object System.Text.UTF8Encoding($false)))
}

# ③ 開防火牆
New-NetFirewallRule -DisplayName 'RustDesk Direct 21118' -Direction Inbound `
  -Protocol TCP -LocalPort 21118 -Action Allow -Profile Any

# ④ 再啟動服務
Start-Service RustDesk
```

---

## 八、Step 4：Chrome Remote Desktop（備援）

### 安裝 Host 元件

```powershell
winget install --id Google.ChromeRemoteDesktopHost -e --silent `
  --accept-package-agreements --accept-source-agreements
```

### 配對（**只能本人在瀏覽器操作，無法用指令代勞**）

1. 在**主機上**開 Chrome → `https://remotedesktop.google.com/access`
2. 「設定遠端存取」→ 因 host 已安裝，會直接跳到設 **PIN 碼**（至少 6 位數）
3. 對端用**同一個 Google 帳號**登入同一網址即可連線

驗證配對成功：

```powershell
Get-Service -Name 'chromoting' | Select-Object Name,Status,StartType
# 配對前：Stopped / Manual
# 配對後：Running / Automatic   ← 這是判斷依據
```

---

## 九、Step 5：驗證（**設定檔寫對 ≠ 真的能連**）

```powershell
# ① Port 21118 有沒有真的在監聽
Get-NetTCPConnection -LocalPort 21118 -State Listen |
  Select-Object LocalAddress,LocalPort,State,OwningProcess

# ② 從 Tailscale IP 實測 TCP 連通（最關鍵的一步）
$r = Test-NetConnection -ComputerName <主機的100.x.x.x> -Port 21118
"TcpTestSucceeded = " + $r.TcpTestSucceeded    # 必須是 True

# ③ 服務狀態
Get-Service RustDesk,chromoting | Select-Object Name,Status,StartType
```

`TcpTestSucceeded = True` 才代表：設定檔正確 **且** 服務真的在 Tailscale 介面上監聽
**且** Windows 防火牆放行。三者缺一都會是 False。

### 上線前最後測試（強烈建議）

**人還在主機旁邊時**，先用**手機熱點**（模擬外部網路）測一次完整連線。
確認通了再離開，否則到了公司才發現連不上會非常麻煩。

---

## 十、Step 6：對端（連入的那台）設定

1. 安裝 Tailscale，**用與主機相同的帳號登入**
2. 安裝 RustDesk（或直接跑綠色版 `.exe`，公司機不給裝時用這招）
3. 連線時**直接輸入 Tailscale IP**（`100.x.x.x`）而不是 RustDesk ID
   → 這樣才會走直連；填 ID 會走官方中繼
4. 連不上時的 fallback 順序：
   `Tailscale IP 直連` → `RustDesk ID 中繼` → `Chrome Remote Desktop`

### 多螢幕操作

連上後，視窗**上方工具列的「顯示器」圖示**可切換：

| 模式 | 效果 | 適用 |
| --- | --- | --- |
| 全部螢幕拼接 | 兩螢幕合成一片（如 3840×1080）同時看 | 要同時監看兩個螢幕 |
| 單螢幕切換 | 一次一個，點圖示切換 | 對端螢幕小、要看細節 |
| 多視窗分離 | 每個螢幕各自一個視窗 | 對端也是多螢幕時最好用 |

---

## 十一、踩坑清單（實作 Yama-Desktop 時真的踩到的）

| # | 坑 | 症狀 | 解法 |
| --- | --- | --- | --- |
| 1 | **Windows 家用版沒有 RDP 伺服器** | `mstsc` 連不進去，改登錄檔也沒用 | 改用 RustDesk／CRD，或升級 Pro |
| 2 | **winget 沒有收錄 RustDesk** | `winget search rustdesk` → No package found | 從 GitHub Releases API 抓官方 MSI／EXE |
| 3 | **改設定檔前沒停服務 → 改動被蓋掉** | 改完 toml 重啟，設定又變回去 | 一定要 `Stop-Service` → 改檔 → `Start-Service` |
| 4 | **PowerShell `Out-File -Encoding UTF8` 會加 BOM** | toml 解析失敗或設定不生效 | 用 `[System.IO.File]::WriteAllText($p,$c,(New-Object System.Text.UTF8Encoding($false)))` |
| 5 | **服務模式設定檔不在使用者 AppData** | 改了 `%APPDATA%\RustDesk` 沒有效果 | 服務模式路徑是 `C:\Windows\ServiceProfiles\LocalService\AppData\Roaming\RustDesk\config\` |
| 6 | 該路徑**非管理員讀不到** | `Test-Path` 回 Access is denied | 所有相關操作都要提權執行 |
| 7 | **沒裝服務模式 → 重開機後黑畫面** | 主機重啟後連進去看不到桌面 | 用 MSI 安裝（自動註冊服務），確認 StartType=Automatic |
| 8 | **臨時密碼每次重啟都變** | 出門後就再也連不進來 | 一定要設固定密碼 |
| 9 | **主機睡眠 → 遠端叫不醒** | 白天還能連，晚上就斷 | `powercfg /change standby-timeout-ac 0` |
| 10 | 提權指令有大量引號時難寫 | 引號地獄、跳脫錯誤 | 用 `powershell -EncodedCommand <base64 of UTF-16LE>` 完全繞開 |

### 提權執行的實用技巧

在非管理員 shell 中要跑需要提權的指令，且指令含大量引號時：

```bash
B64=$(PYTHONUTF8=1 python <<'PYEOF'
import base64
s = r"""
<這裡放 PowerShell 腳本，結果寫進 log 檔以便回讀>
"""
print(base64.b64encode(s.encode('utf-16-le')).decode())
PYEOF
)
powershell -NoProfile -Command "Start-Process powershell -Verb RunAs -ArgumentList '-NoProfile','-WindowStyle','Hidden','-EncodedCommand','$B64'"
```

UAC 對話框會跳在使用者桌面上，按「是」後執行。
因為拿不到子行程的 stdout，**腳本內要把結果寫進 log 檔**，主流程再輪詢讀取。

---

## 十二、安全注意事項

- **RustDesk 固定密碼要夠強**（建議 20 位隨機），因為只要知道 ID + 密碼就能連進來
- 開了 Direct IP Access 後，安全邊界主要靠 Tailscale；不要把 21118 直接對公網開放
- 若追求最高安全性，可在 RustDesk 設定中**只允許直連、關閉 ID/中繼連線**
  （代價：Tailscale 掛掉就完全連不進來，所以務必保留 CRD 當備援）
- **RustDesk 連線時主機螢幕是亮著的**（不像 RDP 會鎖屏），旁人走過看得到畫面內容
- 密碼不要寫進任何會進版控或會被分享的檔案

---

## 十三、各機器實例參數（每台自己填，**密碼不要寫在這裡**）

| 機器名稱 | Tailscale IP | RustDesk ID | 區網 IP | 螢幕 | OS | 完成日期 |
| --- | --- | --- | --- | --- | --- | --- |
| Yama-Desktop（南港家用機） | `100.108.252.14` | `125425593` | `192.168.1.107` | 2× 1920×1080 | Win10 家用版 19045 | 2026-08-14 |
| （下一台） | | | | | | |

> 密碼請自行保管在密碼管理器，**不要記錄在本文件**。

---

## 十四、新機器快速套用檢查表

```
[ ] Step 0  跑前置檢查，確認 OS 版本／螢幕數／電源設定
[ ] Step 1  powercfg 關睡眠 + BIOS 設定停電自動開機
[ ] Step 2  裝 Tailscale + 用同一帳號登入 + 記下 100.x.x.x
[ ] Step 3a 從 GitHub 下載 RustDesk MSI
[ ] Step 3b msiexec 安裝，確認服務 Running/Automatic
[ ] Step 3c 設固定強密碼，記下 RustDesk ID
[ ] Step 3d 停服務 → 改 toml 開 direct-server → 開防火牆 21118 → 啟動服務
[ ] Step 4  裝 CRD Host + 瀏覽器配對設 PIN，確認 chromoting 轉 Automatic
[ ] Step 5  驗證 Test-NetConnection <100.x.x.x>:21118 = True
[ ] Step 5b 用手機熱點實測外網連線（人還在主機旁時）
[ ] Step 6  對端裝 Tailscale（同帳號）+ RustDesk，用 IP 直連
[ ] 更新第十三節的機器參數表
```
