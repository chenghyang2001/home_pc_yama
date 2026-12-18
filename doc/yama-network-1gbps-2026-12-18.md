# Yama-Desktop 有線網路升級 1 Gbps 測速記錄（2026-12-18）

## 一、結論

Yama-Desktop 的有線網路從 **100 Mbps 升到 1 Gbps**，實測下載 **407.8 Mbps**。

瓶頸從頭到尾是**網路線／牆上網路孔只通 4 芯**，不是網卡、也不是 USB 孔位。

**A／B 兩個背板 USB 3.0 孔皆已驗證完成：兩孔都是真 USB 3.0 埠、都協商 1 Gbps、下載平均都是 407.8 Mbps，實質等效，插哪個都一樣。**

升級後的新發現：**目前的瓶頸已經不在電腦端**（詳見第十節）。

---

## 二、目前硬體配置（本次達成 1 Gbps 的組合）

| 項目 | 內容 |
| --- | --- |
| 網卡 | 外接 USB 網卡 Realtek RTL8153（硬體 ID `USB\VID_0BDA&PID_8153`） |
| 介面名稱 | 乙太網路 3 |
| IPv4 | 192.168.1.122（DHCP） |
| 閘道 | 192.168.1.1 |
| MAC | 00-E0-4C-68-12-E4 |
| 目前插孔 | **B 孔**（`ACPI(SS04)` / `USB(20)`） |

### 插孔位置（使用者口述，照實記錄）

Yama-Desktop 主機背板有兩個藍色 USB 3.0 Type-A 插孔，本次兩個都測過：

- **A 孔**：靠近電源供應器那一側；以音源孔為參照，是**綠色音源孔（Line-out）下方**的那一個。系統識別 `ACPI(SS03)` / `USB(19)`。
- **B 孔**：與 VGA 接頭同一排、在 VGA 上方、最旁邊；以音源孔為參照，是**紅色音源孔（Mic-in）下方**的那一個。系統識別 `ACPI(SS04)` / `USB(20)`。**網卡目前插在這一孔。**

兩孔皆已實測可跑 1 Gbps。

### 系統偵測到的 USB 位置

目前（B 孔）：

- `ACPI(SS04)` / `USB(20)` / `Port_#0020.Hub_#0001`
- 父節點 `USB\ROOT_HUB30`（USB 3.0 根集線器），**沒有**被繞到 VIA Labs hub

先前（A 孔）：

- `ACPI(SS03)` / `USB(19)`
- 直連 USB 3.0 root hub（`USB\ROOT_HUB30`），**未**經過 VIA Labs hub

### ⚠️ 孔位不是速度的決定因素

今天曾三度換孔，系統回報的位置依序是：

1. `SS04` / `USB(20)`
2. `SS01` / `USB(17)`
3. `SS03` / `USB(19)`

三個都是 USB 3.0 SuperSpeed。前兩次都還是 100 Mbps（當時線材未換），所以**孔位不是速度的決定因素**。

---

## 三、B 孔驗證結果（已驗證完成）

原先預計把 USB 網卡移到背板**另一個**藍色 USB 3.0 Type-A 孔（與 VGA 同排、VGA 上方最旁邊、紅色音源孔 Mic-in 下方）確認是否也能跑 1 Gbps。**驗證已完成，結果如下。**

### 結論

B 孔**也是真 USB 3.0 埠、協商 1 Gbps、實測下載平均 407.8 Mbps，與 A 孔完全相同**。兩孔實質等效，插哪個都一樣。

### 系統識別（一個值得記錄的巧合）

B 孔的系統識別是 `ACPI(SS04)` / `USB(20)` / `Port_#0020.Hub_#0001`，父節點 `USB\ROOT_HUB30`（USB 3.0 根集線器），**沒有**被繞到 VIA Labs hub。

**巧合**：`SS04` 正是今天排查最一開始網卡所插的那個孔。當時只跑 100 Mbps，不是孔的問題，而是線還沒換。繞一圈回到原點反而構成最乾淨的對照實驗：**同一個孔、同一張網卡，只換了網路線，100 Mbps → 1 Gbps**。

### B 孔逐輪數據（5 輪，全 HTTP 200、無退避、無綁定失敗、無逾時）

| # | 時間 | 下載 Mbps | 上傳 Mbps | ping ms | LinkSpeed |
| --- | --- | --- | --- | --- | --- |
| 1 | 14:37:39 | 428.4 | 160.7 | 0 | 1 Gbps |
| 2 | 14:37:50 | 405.7 | 181.4 | 0 | 1 Gbps |
| 3 | 14:38:00 | 401.3 | 181.5 | 2 | 1 Gbps |
| 4 | 14:38:11 | 397.9 | 178.2 | 1 | 1 Gbps |
| 5 | 14:38:21 | 405.7 | 228.1 | 0 | 1 Gbps |
| **平均** | | **407.8** | **186.0** | **0.6** | |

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

## 五、各種情境的實測對比

| 情境 | 協商速率 | 下載平均 Mbps | 上傳平均 Mbps | 下載最佳 Mbps | 延遲 | 有效輪數 |
| --- | --- | --- | --- | --- | --- | --- |
| ① 原本有線（USB 網卡，舊線） | 100 Mbps | 89.3 | 89.0 | 93.9 | ~1.6 ms | 13 |
| ② 換 USB 孔後（舊線） | 100 Mbps | 89.6 | 90.3 | 94.3 | 0 ms | 6 |
| ③ **換網路線後（A 孔）** | **1 Gbps** | **407.8** | **180.5** | **488.3** | 0 ms | 6 |
| ④ **換網路線後（B 孔，目前）** | **1 Gbps** | **407.8** | **186.0** | **428.4** | 0.6 ms | 5 |
| ⑤ 無線 TP-Link 5GHz | 520 Mbps | 142.0 | 95.1 | 175.3 | 1.2 ms | 15 |
| ⑥ 無線退化到 2.4GHz 時 | 130 Mbps | 69.1 | 49.9 | — | 34 ms | 6 |

**千兆逐輪下載（A 孔）**：375.0 / 383.0 / 416.6 / 402.1 / 381.6 / 488.3 Mbps（6 輪全 HTTP 200，無錯誤）

**千兆逐輪下載（B 孔）**：428.4 / 405.7 / 401.3 / 397.9 / 405.7 Mbps（5 輪全 HTTP 200，無錯誤）

**效益**：

- 比原本的 100M 有線快 **4.5 倍**（下載）／**2.0 倍**（上傳）
- 比無線 5GHz 快 **2.9 倍**／**1.9 倍**

**旁證**：每輪測速耗時從 100 Mbps 時的約 30 秒縮短到約 10 秒。

---

## 六、A 孔 vs B 孔逐項對比

| 指標 | A 孔（SS03／USB(19)）電源側、綠色 Line-out 下方 | B 孔（SS04／USB(20)）VGA 上方最旁邊、紅色 Mic-in 下方 | 差異 |
| --- | --- | --- | --- |
| 協商速率 | 1 Gbps | 1 Gbps | 相同 |
| 下載平均 | 407.8 | 407.8 | 0.0（完全相同） |
| 下載最佳 | 488.3 | 428.4 | −59.9 |
| 下載最低 | 375.0 | 397.9 | +22.9 |
| 下載全距（離散度） | 113.3 | 30.5 | B 孔更穩定 |
| 上傳平均 | 180.5 | 186.0 | +5.5 |
| 上傳最佳 | 225.6 | 228.1 | +2.5 |
| ping 平均 | 0.0 ms | 0.6 ms | +0.6 |
| 封包錯誤 | 3 收 / 2 發（約 1 GB 流量） | 0 收 / 0 發（約 600 MB 流量） | 都可忽略 |
| 有效輪數 | 6 | 5 | |

**判讀**：兩孔下載平均一模一樣（407.8），最佳／最低的差異落在正常測速抖動範圍內；B 孔離散度反而更小（全距 30.5 vs 113.3），上傳還略高 5.5 Mbps。**兩孔實質等效，可擇一使用。**

**排除 USB 2.0 的依據**：B 孔下載最低 397.9、從未低於 390，遠離 USB 2.0 的特徵區間（HP1 同款網卡插 USB 2.0 孔只有 259～304 Mbps）。

---

## 七、背板 USB 埠地圖（三輪換孔累積，已補完）

| 系統識別 | 實體位置 | 世代 |
| --- | --- | --- |
| `SS01` / `USB(17)` | 第二輪試的那個藍色孔 | USB 3.0 |
| `SS03` / `USB(19)` | 電源供應器側、綠色音源孔（Line-out）下方 = **A 孔** | USB 3.0 |
| `SS04` / `USB(20)` | 與 VGA 同排、VGA 上方最旁邊、紅色音源孔（Mic-in）下方 = **B 孔** | USB 3.0 |
| `HS02` / `USB(2)` | 外接 VIA Labs hub（鍵鼠 + 音效／隨身碟掛在其下） | USB 2.0 |

---

## 八、診斷過程與推翻的舊結論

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

## 九、目前狀態與風險

- 網卡目前插在 **B 孔**（`SS04`），介面「乙太網路 3」、1 Gbps、192.168.1.122，ping 閘道 192.168.1.1 為 4 送 4 收、0% 遺失、0 ms。
- 無線網卡（TP-Link USB）仍拔除，**對外連線單點依賴這條有線**。拔掉網路線或拔掉這張 USB 網卡，遠端連線（Remote Control）會立刻中斷。
- 無線網卡先前曾因換 USB 孔被連帶打到 2.4GHz ch6（鏈路從 520 掉到 130 Mbps），若插回來需確認頻段，必要時用 `wifi-band` skill 切回 5GHz。
- 測速視窗已全部停乾淨（powershell／curl／ping 均無殘留）。
- CSV 已累積五種情境：無線 5GHz／無線 2.4GHz／有線 100M（兩輪）／有線 1G A 孔／有線 1G B 孔，位置 `%TEMP%\net-speedwatch\`。

---

## 十、新結論：目前瓶頸已不在電腦端

USB 匯流排 5 Gbps、乙太協商 1 Gbps、封包零錯誤，而實測下載約 400 / 上傳約 185 Mbps —— 這個限制已經**不是 USB 也不是網卡**，而是：

- 對外網路線路（ISP 實際頻寬）
- 路由器／交換器效能
- 或測速伺服器端

**換孔不會再改善這個數字。**

---

## 十一、換孔後的驗證指令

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

## 十二、參考數據

同款 RTL8153 網卡在另一台機器（HP1）的表現：

| 插孔 | 下載 Mbps | 上傳 Mbps |
| --- | --- | --- |
| USB 3.0 | 422～494 | 123～137 |
| USB 2.0 | 259～304 | — |

Yama 現在的 407.8 Mbps 與 HP1 的 USB 3.0 表現同級；HP1 的 USB 2.0 數字（259～304）也是本次排除「B 孔是不是 USB 2.0」的對照基準。

**CSV 原始數據位置**：`%TEMP%\net-speedwatch\speedwatch.csv`、`%TEMP%\net-speedwatch\events.csv`
