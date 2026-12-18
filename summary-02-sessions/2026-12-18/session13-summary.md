# Session 13：Yama-Desktop 有線網路修復至 1 Gbps 與有線／無線完整對比

**日期**：2026-12-18
**機器**：Yama-Desktop（Windows 10 Home，ASUS H110I-PLUS）
**主題**：有線網卡測速診斷 → 找出 100 Mbps 真因 → 三個 USB 3.0 孔驗證 → 有線 vs 無線對比

---

## 完成事項

### 一、推翻舊結論：有線 100 Mbps 的真因是網路線，不是主機板 RJ45 針腳

- 舊記憶寫著「主機板 RJ45 實體鏈路只能協商 100BASE-TX，是針腳問題，有線無解」—— **歸因錯誤，已更正**。
- 排除過程（每步都實測）：板載 PCIe RTL8168 得 89.5 Mbps → 換外接 USB RTL8153（不同晶片、不同匯流排）仍 89.6 Mbps → 換三個不同 USB 3.0 孔全部仍 100 Mbps → 確認 `Speed & Duplex` 全程為 Auto Negotiation 且驅動選項內含 `1.0 Gbps Full Duplex` → **只換了乙太網路線那一側，14:01:51 立刻協商到 1 Gbps**。
- 真因：**網路線或牆上網路孔只接通 pin 1/2/3/6 四芯**。100BASE-TX 只需這四芯，故「乾淨降速」且封包錯誤為 0。
- 正確診斷順序：**先換線／換牆上孔 → 再懷疑網卡**。乙太協商速率只取決於銅線側與對端埠，與 USB 匯流排世代無關。
- 附帶推論：板載 Realtek PCIe GbE 很可能本來就是好的，當初 89.5 Mbps 是被同一條瑕疵線壓住。

### 二、三個 USB 3.0 孔接有線全部達 1 Gbps（孔位非變因）

| 系統識別 | 實體位置 | 下載／上傳 Mbps | 穩定度（下載全距） |
| --- | --- | --- | --- |
| `SS01`／`USB(17)` | **機殼頂部前置面板左側藍色 Type-A** | 387.4／179.5（對比輪 415.4～426.7） | 157.6 |
| `SS03`／`USB(19)` | 背板，電源側、**綠色** Line-out 下方 | 407.8／180.5 | 113.3 |
| `SS04`／`USB(20)` | 背板，VGA 上方最旁邊、**紅色** Mic-in 下方 | 407.8／186.0 | **30.5（最穩）** |

- 三孔皆直連 `USB\ROOT_HUB30`、皆為 SuperSpeed、電氣等價，下載平均差約 5%（測速抖動內）。
- **最乾淨的對照實驗**：`SS04` 正是最初插的那個孔，當時只有 100 Mbps —— 同一個孔、同一張卡，只換了線就 100 Mbps → 1 Gbps。
- 推翻的假設：原先懷疑「機殼前置面板接在 VIA Labs hub（USB 2.0）上」，經**四種獨立方法**否證（父節點為 root hub／ACPI 節點為 `SSxx`／位置路徑只有一層／從 hub 反查子裝置清單裡沒有網卡）。前置面板的 USB 3.0 header 直接拉到主機板 `SS01`。
- 修正一筆自己的記錄錯誤：`SS01` 原被誤記為「背板第二輪試的藍孔」，實為機殼頂部孔。

### 三、有線 vs 無線完整對比（5GHz 對照 35 輪＝有線 18＋無線 17；2.4GHz 對照 21 輪＝有線 11＋無線 10）

| 情境 | 下載平均 | 上傳平均 | 延遲 | 有效輪數 |
| --- | --- | --- | --- | --- |
| **有線 1 Gbps（與 5GHz 同輪）** | **415.4** | **208.2** | 0.00 ms | 18 |
| 有線 1 Gbps（與 2.4GHz 同輪） | 426.7 | 210.1 | 0.3 ms | 11 |
| **無線 5GHz ch52** | **240.2** | **99.4** | 1.00 ms | 17 |
| 無線 2.4GHz ch6 | 65.0 | 65.0 | 1.4 ms | 10 |
| 無線 5GHz ch149（稍早，拔卡前） | 142.0 | 95.1 | 1.2 ms | 15 |
| 有線 100 Mbps（舊線時期） | 89.3～89.6 | 89.0～90.3 | ~1.6 ms | 13 + 6 |

- 倍率：**2.4GHz 時有線快 6.6×；5GHz 時收斂到 1.7×**（上傳 3.2× → 2.1×）。切 5GHz 讓無線下載翻 3.7 倍。
- 兩輪有線數據高度一致（415.4 vs 426.7，差 2.6%）→ 測試環境穩定、對比乾淨。
- 實用結論：5GHz 下無線對上網、看影片、遠端桌面完全夠用。

### 四、發現無線仍被 USB 2.0 天花板壓制（唯一未解決項）

無線掛在 VIA Labs hub 的 `HS04`（父節點 `USB\VID_214B&PID_7260`、兩層路徑 `USB(4)#USB(1)`），480 Mbps 上限且與鍵鼠／音效／隨身碟共享。

| 證據 | 數值 | 意義 |
| --- | --- | --- |
| 鏈路 vs 實測 | 585 Mbps → 240.2 | 只發揮 41% |
| 與歷史特徵值比對 | 歷史 238.9 vs 本次 240.2 | 幾乎一致（差 0.5%） |
| 離散度 | 全距僅 51.1，17 輪中 15 輪在 232～255 | 平頂曲線＝撞硬天花板 |

**鐵證**：鏈路從 520 → 585 Mbps（+12.5%），實測卻只從 238.9 → 240.2（+0.5%）。空口變快、實測沒變快 → 瓶頸在 USB 2.0 匯流排不在 Wi-Fi。

---

## 關鍵技術筆記

1. **千兆真偽三來源交叉驗證**：`Get-NetAdapter` LinkSpeed ＋ `Win32_NetworkAdapter.Speed`（1000000000）＋ InterfaceMetric（1 Gbps 給 25、100 Mbps 給 35）；另查 `*SpeedDuplex` 須為 Auto Negotiation（被鎖成固定千兆會造成假象）、`Get-NetAdapterStatistics` 封包錯誤是否以千計（本次實測零錯誤）。
2. **判斷 USB 網卡有無被繞到 USB 2.0 hub**：`DEVPKEY_Device_Parent` 是否為 `USB\ROOT_HUB30`、`DEVPKEY_Device_LocationPaths` 的 ACPI 節點是 `SSxx` 還是 `HSxx`、位置路徑是一層還是兩層（兩層＝經過 hub）。
3. **判讀 Wi-Fi 頻段只能看通道，不能看 Radio type**：TP-Link 驅動在 2.4GHz 連線時仍回報 `802.11ac`（5GHz 專屬標準），是把網卡最高能力當成當前模式。2.4G = ch1–13、5G = ch36 以上。
4. **無線熱插拔後不會自動連線**：需 `netsh wlan connect name="Peterhome" interface="Wi-Fi 5"`（約 12 秒上線、**不需管理員權限**）。
5. **切 5GHz 用 skill `wifi-band -Mode upgrade`**：一次成功、不需管理員、未改登錄檔也未動設定檔。前置條件是「無線已連線」，否則回 `NO_WIFI` exit 2。
6. **無線三度自行斷線的歸因修正**：13:53、約 15:30、約 15:40～15:43 三次（連上撐幾分鐘就斷、斷了不自己回來）。原推測為 USB hub 供電不穩，**但切 5GHz 後 17 輪全程零斷線** → 改判與 2.4GHz 頻段壅塞／干擾較相關。
7. **路由 metric 自動排好不用手動調**：有線恆 25（最優先）；無線 Disconnected 時顯示 25（**看似打平，是假象**）、連 2.4GHz 時 45、連 5GHz 時 35。先前「兩卡打平、流量走錯邊」的疑慮是未連線狀態的誤判。
8. **net-speedwatch 的數據可信度**：每張卡用 `curl --interface <該卡 IPv4>` 強制綁定並比對 `%{local_ip}`，故兩卡數據各走各的、不受 metric 影響；但瀏覽器等一般程式會依 metric 走有線。
9. **跨機器協作**：HP1 控制台三度索取測試結果，已回覆並請其修正「主機板 RJ45 針腳問題」的錯誤記錄。HP1 同款 RTL8153 插 USB 3.0 孔為 422～494 Mbps、插 USB 2.0 孔 259～304 Mbps，成為本次排除 USB 2.0 的對照基準。

---

## 產出檔案

| 檔案 | 說明 | commit |
| --- | --- | --- |
| `doc/yama-network-1gbps-2026-12-18.md` | 詳細報告（584 行，22 節，逐輪原始數據） | `e9ee1d8` → `2b3ffb6` → `b818a28` → `74336eb` |
| `doc/yama-network-summary-2026-12-18.md` | 當日總結報告（162 行） | `d7f34dd` |
| `summary-02-sessions/2026-12-18/session13-summary.md` | 本檔 | 本次 |
| `~/.claude/projects/C--Users-user-workspace-home-pc-yama/memory/yama-desktop-network.md` | 大幅改寫：推翻舊結論、USB 埠地圖、有線/無線對比、USB 2.0 天花板 | ~/.claude repo |
| `~/.claude/projects/C--Users-user-workspace-home-pc-yama/memory/yama-desktop-diagnosis-pitfalls.md` | 更正「4 芯不通」歸因順序、新增千兆真偽交叉驗證法 | ~/.claude repo |
| `~/.claude/projects/C--Users-user-workspace-home-pc-yama/memory/MEMORY.md` | 索引行更新 | ~/.claude repo |

**寄出的 Gmail（4 封）**：`1a287dcb49eb611f`（首版記錄）、`1a287e4aec86804c`（A/B 孔驗證）、`1a2882b835b37082`（有線 vs 無線）、`1a288411f79b9359`（當日總結）。

**原始數據 CSV**（⚠️ 在 `%TEMP%`，重開機可能被清）：`%TEMP%\net-speedwatch\speedwatch.csv`、`events.csv`，累積八種情境。

---

## HANDOFF（下次 session 優先處理）

### 立即行動

- [ ] **把無線網卡從 VIA hub 的 USB 2.0 孔移到背板空著的 USB 3.0 藍孔**（`SS03` 綠色音源孔下方 或 `SS04` 紅色音源孔下方，有線已移到頂部 `SS01`，兩孔皆空）→ 解除 480 Mbps 天花板，預期下載從 240 提升到 400+ Mbps、有線/無線倍率收斂到 1.1× 以內。移孔後用 `net-speedwatch` 重測一輪並更新 `doc/yama-network-1gbps-2026-12-18.md`。
- [ ] **把新網路線接回主機板板載 RJ45 測一次**（替板載 Realtek PCIe GbE 平反）→ 若也達 1 Gbps，即可確認主機板無損、那張 USB 網卡可以收起來、省一個 USB 孔。
- [ ] 機殼頂部兩個 Type-C 孔未測，有需要再驗。

### 進行中（需接續）

- 無進行中的背景工作。所有測速視窗已停乾淨（powershell／curl／ping 無殘留），四份 Gmail 已寄出，兩份報告已 commit + push，記憶已更新。
- 關機時最終狀態：有線「乙太網路 3」Up / 1 Gbps / 192.168.1.122（頂部 `SS01`）；無線「Wi-Fi 5」Up / 585 Mbps 5GHz ch52 / 192.168.1.123（VIA hub `HS04`）；板載 RJ45 Disconnected 未接線。對外流量優先走有線。

### 注意事項

- **舊記憶的「有線無解、RJ45 針腳問題」已全面更正**，若在其他文件或其他機器（HP1）看到舊說法，一律以本 session 的結論為準：真因是線材／牆上孔只通 4 芯。
- **無線網卡熱插拔後不會自動連線**，下次插拔後要手動 `netsh wlan connect name="Peterhome" interface="Wi-Fi 5"`。
- **無線可能又落在 2.4GHz**（AP 自行選道，曾見 ch6／ch52／ch149），測速前務必先用 `netsh wlan show interfaces` 確認通道，否則數據會低估 3.5 倍。切頻段用 `wifi-band -Mode upgrade`。
- **RTL8153 驅動版本偏舊**（`10.5.920.2015`），目前不是瓶頸（已實證能跑 1 Gbps），若日後異常再列入檢查；更新需管理員權限。
- 測速每輪每卡約吃 100 MB 下載＋25 MB 上傳，對外只剩單一鏈路時測完務必 `-Stop`，否則會拖垮遠端連線。
- CSV 在 `%TEMP%`，重開機後若要回溯原始逐輪數據，可能已被清除 —— 重要統計已寫進報告與記憶。
