# Yama-Desktop 有線網路升級 1 Gbps 測速記錄（2026-12-18）

## 一、結論

Yama-Desktop 的有線網路從 **100 Mbps 升到 1 Gbps**，實測下載 **407.8 Mbps**。

瓶頸從頭到尾是**網路線／牆上網路孔只通 4 芯**，不是網卡、也不是 USB 孔位。

---

## 二、目前硬體配置（本次達成 1 Gbps 的組合）

| 項目 | 內容 |
| --- | --- |
| 網卡 | 外接 USB 網卡 Realtek RTL8153（硬體 ID `USB\VID_0BDA&PID_8153`） |
| 介面名稱 | 乙太網路 3 |
| IPv4 | 192.168.1.122（DHCP） |
| 閘道 | 192.168.1.1 |
| MAC | 00-E0-4C-68-12-E4 |

### 插孔位置（使用者口述，照實記錄）

Yama-Desktop 主機背板有兩個藍色 USB 3.0 Type-A 插孔，**目前插的是靠近電源供應器那一側的那一個**；以音源孔為參照，是**綠色音源孔（Line-out）下方**的那一個。此孔已實測可跑 1 Gbps。

### 系統偵測到的 USB 位置

- `ACPI(SS03)` / `USB(19)`
- 直連 USB 3.0 root hub（`USB\ROOT_HUB30`），**未**經過 VIA Labs hub

### ⚠️ 孔位不是速度的決定因素

今天曾三度換孔，系統回報的位置依序是：

1. `SS04` / `USB(20)`
2. `SS01` / `USB(17)`
3. `SS03` / `USB(19)`（目前）

三個都是 USB 3.0 SuperSpeed。前兩次都還是 100 Mbps（當時線材未換），所以**孔位不是速度的決定因素**。

---

## 三、待驗證項目

使用者預計把這張 USB 網卡移到背板**另一個**藍色 USB 3.0 Type-A 孔，位置描述為：

> 與 VGA 接頭同一排、在 VGA 上方、最旁邊，**紅色音源孔（Mic-in）下方**的那一個。

目的是確認那個孔是否也能跑 1 Gbps。換孔後的驗證指令見第七節。

---

## 四、千兆確認證據（三來源交叉驗證）

| 驗證項 | 結果 |
| --- | --- |
| `Get-NetAdapter` LinkSpeed | 1 Gbps |
| `Win32_NetworkAdapter.Speed` | 1000000000、FullDuplex = True |
| InterfaceMetric | 自動從 35 變 25（Windows 對 1 Gbps 的標準 metric） |
| `Speed & Duplex` 設定 | Auto Negotiation（RegistryValue 0），不是被鎖成固定千兆 |
| 封包錯誤 | 收發近 1 GB 僅 5 個錯誤封包（ReceivedPacketErrors 3、OutboundPacketErrors 2） |

**事件時間點**：14:01:51 介面從 Disconnected 轉成 `Up 1 Gbps`（在此之前每一筆紀錄都是 `Up 100 Mbps`）。

---

## 五、四種情境的實測對比

| 情境 | 協商速率 | 下載平均 Mbps | 上傳平均 Mbps | 下載最佳 Mbps | 延遲 | 有效輪數 |
| --- | --- | --- | --- | --- | --- | --- |
| ① 原本有線（USB 網卡，舊線） | 100 Mbps | 89.3 | 89.0 | 93.9 | ~1.6 ms | 13 |
| ② 換 USB 孔後（舊線） | 100 Mbps | 89.6 | 90.3 | 94.3 | 0 ms | 6 |
| ③ **換網路線後（現在）** | **1 Gbps** | **407.8** | **180.5** | **488.3** | 0 ms | 6 |
| ④ 無線 TP-Link 5GHz | 520 Mbps | 142.0 | 95.1 | 175.3 | 1.2 ms | 15 |
| ⑤ 無線退化到 2.4GHz 時 | 130 Mbps | 69.1 | 49.9 | — | 34 ms | 6 |

**千兆逐輪下載**：375.0 / 383.0 / 416.6 / 402.1 / 381.6 / 488.3 Mbps（6 輪全 HTTP 200，無錯誤）

**效益**：

- 比原本的 100M 有線快 **4.5 倍**（下載）／**2.0 倍**（上傳）
- 比無線 5GHz 快 **2.9 倍**／**1.9 倍**

**旁證**：每輪測速耗時從 100 Mbps 時的約 30 秒縮短到約 10 秒。

---

## 六、診斷過程與推翻的舊結論

原本的記錄寫「主機板（ASUS H110I-PLUS）RJ45 實體鏈路只能協商 100BASE-TX，是 RJ45 針腳問題，有線無解」——**這個歸因是錯的**。

今天的排除過程：

1. 板載 PCIe 網卡 Realtek RTL8168：實測 89.5 Mbps，協商 100 Mbps
2. 換成外接 USB 網卡 RTL8153（完全不同晶片、完全不同匯流排）：實測 89.6 Mbps，仍是 100 Mbps
3. USB 側換過三個不同的 USB 3.0 SuperSpeed 孔：全部仍是 100 Mbps
4. 確認 `Speed & Duplex` 一直是 Auto Negotiation，沒有被鎖
5. **只更換了乙太網路線那一側 → 立刻協商到 1 Gbps**

**結論**：真因是**網路線或牆上網路孔只接通 pin 1/2/3/6 四芯**。100BASE-TX 只需要這四芯，所以會「乾淨降速」到 100M 且封包錯誤為 0 —— 這是「**封包錯誤 0 不代表實體層正常**」的典型案例。

**正確的診斷順序**應該是：先換線／換牆上孔，再懷疑網卡。

### 附帶推論

**板載 Realtek PCIe GbE 網卡很可能本來就是好的**，當初的 89.5 Mbps 是被同一條瑕疵線壓住。

建議日後把新網路線接回主機板的 RJ45 孔測一次，若也跑到 1 Gbps，就能確認主機板無損、這張 USB 網卡其實可以省下。

---

## 七、目前風險

- 無線網卡（TP-Link USB）已於 14:00:33 拔除，目前**對外連線單點依賴這條有線**。拔掉網路線或拔掉這張 USB 網卡，遠端連線（Remote Control）會立刻中斷。
- 無線網卡先前曾因換 USB 孔被連帶打到 2.4GHz ch6（鏈路從 520 掉到 130 Mbps），若插回來需確認頻段，必要時用 `wifi-band` skill 切回 5GHz。

---

## 八、換孔後的驗證指令

```powershell
# 1. 看協商速率是否仍為 1 Gbps
Get-NetAdapter -Name "乙太網路 3" | Select-Object Name,Status,LinkSpeed

# 2. 交叉驗證（Speed 應為 1000000000）
Get-CimInstance Win32_NetworkAdapter | Where-Object { $_.InterfaceIndex -eq 55 } | Select-Object Name,Speed,NetConnectionStatus

# 3. 確認插的是 USB 3.0（LocationPaths 應含 ACPI(SSxx) 而非 HSxx）
$id = (Get-PnpDevice -PresentOnly -Class Net | Where-Object { $_.FriendlyName -like "*USB GbE*" }).InstanceId
Get-PnpDeviceProperty -InstanceId $id -KeyName "DEVPKEY_Device_LocationPaths","DEVPKEY_Device_Parent","DEVPKEY_Device_LocationInfo"

# 4. 看封包錯誤（錯誤以千計代表線材勉強撐千兆）
Get-NetAdapterStatistics -Name "乙太網路 3" | Select-Object ReceivedBytes,ReceivedPacketErrors,SentBytes,OutboundPacketErrors
```

實際測速用 skill `net-speedwatch`（唯讀）：

```bash
S="$(cygpath -w "$HOME/.claude/skills/net-speedwatch/scripts/start.ps1")"
powershell -NoProfile -ExecutionPolicy Bypass -File "$S"          # 開
powershell -NoProfile -ExecutionPolicy Bypass -File "$S" -Stop    # 停
```

⚠️ 每輪約吃 100 MB 下載 + 25 MB 上傳。對外只剩單一鏈路時，測完記得停掉。

---

## 九、參考數據

同款 RTL8153 網卡在另一台機器（HP1）的表現：

| 插孔 | 下載 Mbps | 上傳 Mbps |
| --- | --- | --- |
| USB 3.0 | 422～494 | 123～137 |
| USB 2.0 | 259～304 | — |

Yama 現在的 407.8 Mbps 與 HP1 的 USB 3.0 表現同級。

**CSV 原始數據位置**：`%TEMP%\net-speedwatch\speedwatch.csv`、`%TEMP%\net-speedwatch\events.csv`
