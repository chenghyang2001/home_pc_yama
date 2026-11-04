# Session 9 — 訊息回覆代筆 × 2 ＋ 藍牙麥克風收音實測驗證

**日期**：2026-11-04（星期三）
**主機**：Yama-Desktop（Windows 10 Home 19045）
**Session 名稱**：YAMA
**專案目錄**：`%USERPROFILE%\workspace\home_pc_yama`（git repo，branch `master`）
**前次 session**：Session 8（2026-08-22，USB 轉 HDMI 第三螢幕修復）

---

## 完成事項

### 一、代筆回覆「印北」回收業者 LINE 訊息（兩輪增修）

對方訊息（下午 2:01）：專員致電未接通，要確認使用者的手機號碼是否正確、以及方便聯繫的時間。

> 🔒 本檔不記錄實際號碼 —— 本 repo 為 **PUBLIC**，個資一旦 commit 就永久留在公開 git 歷史。代筆的技術重點是回覆的**結構**，與號碼內容無關。

- **第一輪**：產出回覆，涵蓋三個要點 ——（1）沒聽到電話聲、不確定為何未接通（2）確認號碼正確（3）現在方便接聽、請專員再撥一次。同時給「完整版」與「簡短版」兩種長度供挑選
  - 註：回覆稿本身要帶號碼（對方要求確認），但**summary 不留存** —— 交付給使用者的即時內容與入版控的紀錄，個資處理標準不同
- **第二輪**：依使用者追加需求補上「或提供貴司電話，我直接撥過去跟專員確認**回收時間**」的替代方案，讓對方二選一而非單向等待回電
- 貼圖先等指令規則生效：第一則訊息只有圖片 → 只回「收到 1 張圖，還有下一個指令嗎？」，不預先分析

### 二、代筆回覆弟弟詢問「用 AI 開發程式的效率高不高」

對方訊息（下午 3:52）：「楊胖胖，有時間討論一下，我想知道你用 ai 開發程式的效率高不高」

- 判定為家人對話 → 文體從前一題的「對外商務禮貌」切換為「口語但有禮貌」，不套用公司信件格式
- 回覆涵蓋三點：隨時有空／現在就可以、AI 開發效率實際感受蠻高、可以談怎麼做比較適合他的情況，結尾用問句收（「要不要現在先聊幾句？」）推進對話
- 同樣給完整版與簡短版兩種

### 三、藍牙耳機連線與麥克風收音實測（本 session 技術主軸）

使用者剛連上藍牙，要確認「有沒有連上」與「收音是不是好的」。分四層驗證：

1. **裝置枚舉** —— `Get-PnpDevice -Class AudioEndpoint -Status OK` 查到 `ifive K200` 同時掛著 **Hands-Free AG Audio（HFP，有麥克風）** 與 **Stereo（A2DP，無麥克風）** 兩個端點，確認藍牙已連上
2. **預設錄音裝置** —— 載入 `bt-mic-switch` skill，跑 `switch-bt-mic.ps1 -List`，得 `Index=4 預設=True Name=耳機 (ifive K200 Hands-Free AG Audio)`，**已指向 HFP，不需切換**
3. **實際收音（關鍵步驟）** —— 前兩層只證明「裝置在、設定對」，不證明「真的收得到聲音」。用 ffmpeg dshow 錄 5 秒實際音訊，再用 `volumedetect` 濾鏡量測
4. **判讀** —— 平均 **-23.8 dB**、尖峰 **-8.7 dB**。對照靜音基準約 -90 dB，確認為健康說話音量且未爆音

結論：藍牙連線 ✅、預設錄音裝置 ✅、實際收音 ✅，Win+H 語音輸入可直接使用。

---

## 關鍵技術筆記

### 1. `Get-AudioDevice -RecordingMeter` 在本機版本不存在 → 改用 ffmpeg 量測

第一次嘗試用 `AudioDeviceCmdlets` 的 `-RecordingMeter` 讀音量表，噴 `AmbiguousParameterSet` 錯誤。查 `(Get-Command Get-AudioDevice).ParameterSets` 列出全部 16 個參數集：

```
List / ID / Index / Version
Playback / PlaybackMute / PlaybackVolume / PlaybackCommunication(+Mute/Volume)
Recording / RecordingMute / RecordingVolume / RecordingCommunication(+Mute/Volume)
```

**沒有任何 `*Meter` 參數集** —— 本機安裝的版本不支援即時音量表。改用 ffmpeg 錄一段再分析，反而更可靠（有實際波形檔可回放佐證，不只是瞬時數字）。

### 2. ffmpeg dshow 指定中文裝置名 → 用 Alternative name 繞開 cp950

裝置名是「耳機 (ifive K200 Hands-Free AG Audio)」含中文，在 cp950 環境下用 `-i audio="耳機 (...)"` 容易因編碼轉換失敗而找不到裝置。`-list_devices true` 的輸出同時提供 Alternative name：

```
@device_cm_{33D9A762-90C8-11D0-BD43-00A0C911CE86}\wave_{0CDEB08B-0FCC-4108-8E92-C4AA5B251CC7}
```

這是純 ASCII 的 GUID 形式，直接拿來當 `-i audio=` 的值，完全避開編碼問題。**凡是中文裝置名的 dshow 操作，一律優先用 Alternative name。**

**可直接複製重跑的麥克風驗收流程**（兩步）：

```bash
# 步驟 1：列出錄音裝置，抄下目標裝置的 Alternative name（@device_cm_{...}\wave_{...}）
ffmpeg -hide_banner -list_devices true -f dshow -i dummy

# 步驟 2：錄 5 秒並量測音量（錄的同時對著麥克風講話）
ffmpeg -hide_banner -loglevel warning -y \
  -f dshow -i audio="@device_cm_{GUID}\wave_{GUID}" \
  -t 5 mic_test.wav
ffmpeg -hide_banner -i mic_test.wav -af volumedetect -f null - 2>&1 | grep volume
```

步驟 1 必跑 —— Alternative name 的 GUID 每台機器、每個裝置都不同，不能沿用別處抄來的值。

### 3. 麥克風收音判讀基準（volumedetect）

| mean_volume | 判讀 |
| --- | --- |
| 約 -90 dB | 完全靜音，沒收到任何聲音 |
| -60 ~ -40 dB | 只有環境底噪，人聲沒進來 |
| **-30 ~ -15 dB** | **健康的說話音量** |
| > -6 dB（max 逼近 0） | 過大，有爆音風險 |

本次 mean -23.8 / max -8.7，落在健康區間。這組基準可重複用於任何麥克風驗收。

### 4. 「設定對了」不等於「真的能用」——與 Session 8 同一個教訓

Session 8 的教訓是「`Status = OK` 只代表驅動載入成功，不代表鏈路通」，要查 `DEVPKEY_Device_Children` 才算數。本次同構：**預設錄音裝置指向 HFP 只代表設定正確，不代表麥克風真的在收音**，要實際錄一段量測才算數。兩次都是「組態層綠燈 ≠ 功能層綠燈」。

### 5. HFP 與 A2DP 的取捨（藍牙先天限制）

| 設定檔 | 播放 | 麥克風 | 音質 |
| --- | --- | --- | --- |
| A2DP（Stereo） | ✅ | ❌ | 高（立體聲） |
| HFP（Hands-Free） | ✅ | ✅ | 低（單聲道電話音質） |

目前走 HFP 所以有麥克風但播放偏悶，這是協定限制不是故障。純聽音樂時把預設錄音裝置切回其他裝置，Windows 才會協商回 A2DP。

---

## 產出檔案

| 檔案 | 大小 | 說明 |
| --- | --- | --- |
| `summary-02-sessions/2026-11-04/session9-summary.md` | — | 本檔 |
| `.gitignore`（修改） | +3 行 | 加入 `.claude/session-state.md` 排除規則 |
| `<scratchpad>/bt_mic_test.wav` | 862,322 bytes（約 842 KB） | 5 秒收音測試錄音，44.1kHz stereo PCM；暫存區檔案，session 結束即清除，未入版控 |

本 session 未產生新的程式碼檔案，三 agent 鐵律未觸發。

---

## HANDOFF（下次 session 優先處理）

### 立即行動

- [ ] **NotebookLM auth 已 634 小時逼近過期** —— 要用任何 NLM 功能前先跑 `bash ~/.claude/scripts/nlm-login.sh`，否則操作會中途失敗
- [ ] **候選記憶累積 1513 條**（門檻 50，超標 30 倍）—— 跑 `/memory-review` 清一輪，拖越久審查成本越高
- [ ] **本專案缺 `.claudeignore`** —— SessionStart hook 持續提醒，建立以免浪費 token 掃無用檔案

### 進行中（需接續）

- 無跨 session 未完成工作。本 session 兩則回覆代筆 ＋ 一項藍牙麥克風驗證皆已完成交付。
- 回收業者後續：使用者已拿到回覆稿，實際是否送出、專員是否回電、回收時間是否談定，皆不在本 session 範圍，下次若提起需重新確認狀態。

### 注意事項

- **貼圖先等指令規則本 session 生效兩次且運作正常** —— 使用者兩度只貼圖不附文字，照規則只回「收到 N 張圖」，等補上需求才動作。繼續維持。
- **藍牙耳機型號 ifive K200** —— `bt-mic-switch` skill 的預設 `*Hands-Free*` 萬用比對能正確命中，不需設 `BT_MIC_MATCH` 環境變數。
- **`AudioDeviceCmdlets` 本機版本無音量表功能** —— 未來要量麥克風音量直接走 ffmpeg 路線，不要再試 `-RecordingMeter`。
- **🔴 本 repo 是 PUBLIC**（`https://github.com/chenghyang2001/home_pc_yama`）—— 寫 summary 時不可留電話、地址、帳號等個資，commit 後即永久存在公開歷史。本次 Reviewer subagent 就是靠這點攔下一組手機號碼。往後代筆類 session 的 summary 一律只記「回覆結構」不記「個資內容」。
- `.claude/` 目錄處理結果：內含 `session-state.md`（hook 每次 prompt 覆寫的機器特定暫存），**已加入 `.gitignore`，不入版控**。注意這與「立即行動」第 3 項的 `.claudeignore` 是**不同檔案**：前者管 git 追蹤，後者管 Claude 掃描範圍，兩者互不相干。
