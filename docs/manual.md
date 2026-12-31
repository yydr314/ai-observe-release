# AI Observe 使用手冊

第一次使用請先完成 [README 的快速開始](../README.md#quick-start)。這份手冊說明每個頁面的功能、指標的計算方式，以及設定與維護方法。

**開始使用**

- [運作方式](#how-it-works)
- [遙測設定](#telemetry)

**操作說明**

- [專案總覽](#overview)
- [任務紀錄](#tasks)
- [改善建議](#suggestions)
- [改善成效](#outcomes)
- [專案管理](#projects)
- [同步狀態](#sync)

**參考資料**

- [指標說明](#metrics)
- [異常規則](#rules)
- [匯入任務證據](#evidence)
- [用 Hook 記錄檔案版本](#hooks)

**設定與維護**

- [環境變數](#env)
- [使用既有的觀測服務](#existing)
- [在 Grafana 查詢原始資料](#grafana)
- [保留期限、備份與移除](#maintenance)
- [疑難排解](#troubleshooting)

<a id="how-it-works"></a>

## 運作方式

```text
Claude Code ──OTLP──▶ Alloy ──▶ Loki   （日誌）──┐
                            ├─▶ Tempo  （追蹤）──┼─▶ AI Observe ─▶ 瀏覽器
                            └─▶ Mimir  （指標）──┘
```

Claude Code 送出遙測後，Alloy 會分送到 Loki、Tempo 和 Mimir。AI Observe 每 15 秒讀取一次新資料，整理後存入自己的資料庫。

幾個常用名詞：

| 名詞 | 意思 |
|---|---|
| **任務** | Claude Code 的一個 Session。續聊同一個 Session 會更新同一筆任務。 |
| **回合** | 從你送出一次提問，到 Claude Code 完成回應。 |
| **事件** | 時間線上的一筆紀錄，例如一次提問、一次模型請求或一次工具執行。 |
| **驗收** | 由你判斷任務結果是否符合需求，或以獨立的測試報告判定。 |

各服務的位址如下，都只開放本機連線。

| 服務 | 位址 |
|---|---|
| AI Observe | <http://127.0.0.1:8080> |
| Grafana | <http://localhost:3000> |
| Alloy 接收遙測 | `localhost:4317`（gRPC）、`localhost:4318`（HTTP） |
| Alloy 管理介面 | <http://localhost:12345> |
| Loki、Tempo、Mimir | `localhost:3100`、`localhost:3200`、`localhost:9009` |

<a id="telemetry"></a>

## 遙測設定

設定內容見 [README 步驟 3](../README.md#quick-start)。請寫在使用者層級的 `settings.json`，Claude Code 會忽略專案設定檔中用來開啟 `OTEL_LOG_*` 的值。修改後需要重新啟動 Claude Code。

| 設定 | 用途 | 關閉後的影響 |
|---|---|---|
| `OTEL_METRICS_INCLUDE_REPOSITORY` | 附上 Git 倉庫資訊，用來自動分組專案。需要 Claude Code 2.1.269 以上版本。 | 任務會歸入「未分類」，需手動指派。 |
| `OTEL_LOG_USER_PROMPTS` | 記錄提問原文。 | [改善建議](#suggestions)無法參考提問內容，也無法自動判斷人工糾正。 |
| `OTEL_LOG_ASSISTANT_RESPONSES` | 記錄助理回覆。未設定時沿用上一項的值。 | 在 Grafana 看不到回覆原文。 |
| `OTEL_LOG_TOOL_DETAILS` | 記錄工具參數，例如檔案路徑和指令。 | 重複操作、檔案重訪、增刪行數與測試結果可能無法計算。 |
| `OTEL_LOG_TOOL_CONTENT` | 在追蹤中記錄工具的輸入與輸出內容。 | Tempo 中沒有工具內容。 |

後四項可能包含原始碼、憑證或其他敏感內容。不想記錄時請設為 `"0"`。Token 用量與執行時間不受影響。

在 WSL、開發容器或遠端主機執行 Claude Code 時，`localhost` 可能連不到 Alloy。請把 `OTEL_EXPORTER_OTLP_ENDPOINT` 改成該環境可連線的位址。完整選項見 [Claude Code 官方文件](https://code.claude.com/docs/en/monitoring-usage)。

<a id="overview"></a>

## 專案總覽

用來觀察一個專案的整體狀況。上方可選擇專案、統計區間（最近 1 到 365 天）和模型。

![專案總覽](images/overview.png)

- **摘要卡片**顯示任務數、驗收成功率、平均 Token 與平均 AI 執行時間。每張卡片會註明有效樣本數與只有部分資料的任務數。
- **任務趨勢**有兩張圖，可各自切換指標。每個點代表一個任務，點選可開啟該任務。
- **異常事件排名**列出觸發次數最多的[異常規則](#rules)，點選會跳到相關事件。
- **頻繁修改的檔案**列出修改次數最多的檔案。
- **近期改善建議**列出此範圍內仍有效的 AI 建議。
- **指標明細**列出每項指標的平均、中位數與 P90。P90 表示 90% 的任務不超過這個數值。
- **近期任務**列出最近 10 個任務。

<a id="tasks"></a>

## 任務紀錄

左側選擇專案與任務，右側查看任務的詳細內容。

![任務紀錄](images/timeline.png)

### 指標摘要

最上方顯示 AI 執行時間、平均回合耗時、Token 用量、總處理量和快取讀取占比，計算方式見[指標說明](#metrics)。下方可展開以下內容：

- **Token 明細**：輸入、輸出、快取讀取與快取建立的 Token 數。
- **指標來源與完整性**：每項指標的資料來源與證據，點選會跳到時間線上的事件。
- **人工糾正**：可能是在糾正 Claude Code 的提問或操作。你可以逐筆標記「是」、「否」或「待確認」。
- **工具與檔案**：增刪行數、工具失敗率、每個檔案的讀寫次數，以及偵測到的異常。

按「重新分析」會重新計算這個任務的指標。

### 任務類型

可標記為錯誤修正、新功能、重構、測試、研究或其他，並填寫設定版本。這是選填欄位，標記後[改善成效](#outcomes)只會比較相同類型的任務，結果更準確。

### 獨立驗收

依實際結果標記「通過」或「未通過」。未驗收的任務不計入成功率。任務有新事件時，需要重新驗收。

### 執行時間線

事件由新到舊排列，可篩選來源或失敗事件，也可搜尋檔案、工具、模型或 ID。每頁可顯示 10、20、50 或 100 筆。

檔案只顯示檔名，前面的英數字是路徑的識別碼，例如 `4557c0feb480/handler.go`。相同路徑的識別碼相同，用來區分同名檔案。

展開事件可查看 Token、耗時、檔案變更和測試結果。「查看上層操作」會跳到觸發它的操作，Grafana 連結則會開啟原始的日誌或追蹤。

<a id="suggestions"></a>

## 改善建議

讓 AI 根據任務紀錄提出具體做法。每項建議都包含可複製的內容、觀察到的事實、可能原因、信心程度和引用的證據。

![改善建議，包含可複製到 CLAUDE.md 的條文與引用的證據](images/report.png)

### 產生建議

1. 在「任務紀錄」開啟任務，按「分析改善建議」。
2. 選擇評估來源，「手動評估」或「ChatGPT」。
3. 確認是否「包含提問原文」。預設為勾選，會自動帶入這個任務的提問，不需要自行貼上。
4. 視需要附上 `CLAUDE.md` 或 `AGENTS.md`，讓 AI 指出該修改哪些規則，最多 4 KB。
5. 按「預覽去敏證據」，確認內容沒有敏感資訊。預覽 30 分鐘內有效。
6. 確認送出。

**手動評估**不會自動傳送資料。確認後按「複製文字包」，貼給 Claude 或其他 AI，再把它回傳的 JSON 貼回來，按「驗證並匯入」。只貼 JSON 本身，不要包含 Markdown 的程式碼標記。

**ChatGPT** 會使用你的 ChatGPT 訂閱額度，第一次使用前需要[登入](#chatgpt)。

<a id="prompts"></a>

### 提問原文的使用方式

AI 會將任務中的所有回合視為同一段對話，連同每回合的上下文用量、閒置時間和人工糾正一起分析。可能得到的建議包括：

- 把反覆補充或糾正的提問，合併改寫成一則完整的提示詞。
- 指出從第幾回合起換了工作，應先用 `/clear` 開新對話。
- 指出適合在第幾回合前使用 `/compact`，以及要保留哪些重點。
- 把多次交代的相同規則，寫成 `CLAUDE.md` 或 `AGENTS.md` 的條文。

原文在預覽時從 Loki 讀取，預覽上方會顯示帶入、省略和未取得的則數。

| 項目 | 處理方式 |
|---|---|
| 單則提問 | 最多 1,000 字，超過時保留頭尾。 |
| 全部提問 | 合計最多 12,000 字。超過時優先保留第 1 回合、被糾正的回合及其前一回合，以及上下文暴增的回合。 |
| 回合數 | 最多列出 40 個回合，優先順序同上。 |
| 敏感資訊 | 遮罩密碼、金鑰、網址和電子郵件等片段。**檔名與其他文字會保留原樣**，請在送出前檢查。 |
| 無法取得原文 | 仍可產生建議，但 AI 無法參考那幾則提問的內容。 |

不想提供原文時，請取消勾選「包含提問原文」。

### 查看與採用建議

點選建議中的 E1、E2 等編號，可核對對應的原始事件。建議是 AI 的推論，請先確認證據再套用。

「改善建議」頁彙整專案內的所有建議，可依任務、類別和信心程度篩選。任務有新事件或分析規則改變後，舊建議會標示「已過期」。

實際套用後，按「我已採用」開始追蹤成效。

<a id="chatgpt"></a>

### 登入 ChatGPT（選用）

在主機的終端機執行以下指令，並依畫面指示完成授權：

```shell
docker exec -it --user evaluator ai-observe codex login --device-auth
```

完成後到「同步狀態 → 訂閱來源」按「重新檢查」。登入資訊存在 `ai-observe-auth` volume，請勿分享。

<a id="outcomes"></a>

## 改善成效

比較採用改動前後的任務，判斷改動有沒有效。

![改善成效，顯示「有改善」與採用前後的平均 Token](images/comparison.png)

### 開始追蹤

1. 先實際修改 `CLAUDE.md`、提示詞、模型或操作方式。
2. 在建議旁按「我已採用」。如果是自己想到的改動，請在「改善成效」按「記錄自己做的改動」。
3. 填寫改了什麼、開始時間和希望改善的指標，按「開始追蹤」。
4. 照常使用 Claude Code。採用前後各累積 5 個可比較的任務後，就會顯示結論。

### 結論的意思

| 結論 | 意思 |
|---|---|
| 累積任務中 | 任務數不足，畫面會顯示目前的數量。 |
| 有改善 | 指標朝期望的方向改變，而且不像隨機波動。 |
| 變差 | 指標朝相反方向改變，可以考慮還原這項改動。 |
| 看不出差異 | 差異還在正常波動範圍內。 |

### 如何比較

- 只比較任務類型和模型都相同的任務。改動類型是「更換模型」時，改為比較任務類型和設定版本相同的任務。
- 比較區間可選採用前後各 7、14、30 或 90 天。
- 最近 30 分鐘內仍有活動的任務，會等閒置後才納入。
- 其他指標同時變差，或區間內還有其他改動時，畫面會提醒你。
- 目標為「驗收成功率」時，只計入已驗收的任務。目標為「人工糾正次數」時，需要先判定提問。

任務難度不同也會影響結果，「有改善」不代表已證明因果關係。

<a id="projects"></a>

## 專案管理

- 有 Git 倉庫資訊的任務會自動分組，其他任務歸入「未分類」。
- 輸入名稱並按「新增專案」，可自行建立專案。
- 在「指派任務」可將任務移到其他專案。

<a id="sync"></a>

## 同步狀態

| 區塊 | 用途 |
|---|---|
| Loki、Tempo | 顯示同步結果、缺少 Session ID 的事件數與待補查的追蹤數。 |
| LGTM 連線與資料保留設定 | 修改服務位址、查詢條件和保留天數。 |
| Mimir · 服務層級趨勢 | 查詢最近 24 小時所有專案的活動量。 |
| 分析規則 | 調整目前專案的[異常判斷門檻](#rules)。 |
| 訂閱來源 | 檢查 ChatGPT 登入狀態，啟用自動判斷人工糾正。 |
| 歷史補查 | 補入過去的紀錄，每次最多 30 天。資料必須仍在 Loki 的保留期內。 |

第一次啟動只會讀取最近 24 小時。需要更早的資料時，請使用「歷史補查」。

### 自動判斷人工糾正

「人工糾正」是指你指出 Claude Code 的錯誤、遺漏，或要求修改先前的結果。單純追加需求或詢問原因不算。

登入 ChatGPT 後，可在「訂閱來源」勾選「使用 Codex 自動判斷人工糾正」。啟用後，**所有專案**尚未判定的歷史提問與之後的後續提問，都會分批把原文送到 ChatGPT，並使用訂閱額度。系統會略過偵測到敏感資訊的提問，但仍可能漏判。你隨時可以在時間線修改判斷結果。

<a id="metrics"></a>

## 指標說明

顯示方式：

- `N/A` 表示證據不足，無法計算。
- **部分資料**表示只有一部分操作可供計算。
- **至少**表示另有無法計算的操作，實際數字可能更高。

| 指標 | 計算方式 |
|---|---|
| AI 執行時間 | Claude Code 處理提問的時間，扣除等待你授權或回應的時間。同時執行的工作只計一次，兩次提問間的閒置時間不計入。 |
| 平均回合耗時 | AI 執行時間除以有執行紀錄的回合數。 |
| Token 用量（不含快取讀取） | 輸入 + 輸出 + 快取建立。 |
| 總處理量（含快取） | 上一項再加上快取讀取。任務列表和專案總覽使用這個數字。 |
| 快取讀取占比 | 快取讀取 ÷ 總處理量。 |
| 工具失敗率 | 失敗的工具呼叫占已知結果的比例。 |
| 疑似重複操作率 | 在時間窗內，以相同內容再次執行同一工具的比例。遙測不含檔案內容，無法確認檔案在期間是否改變，所以稱為「疑似」。 |
| 檔案重訪次數 | 同一檔案首次讀寫之後，再次讀寫的次數。 |
| 累計增刪行數 | Edit、Write 與 Bash 直接寫入的行數。透過腳本或 `sed -i` 修改的行數無法得知。暫存目錄與 Claude Code 記憶檔不計入。 |
| 測試失敗次數 | 優先使用匯入的測試報告，沒有報告時從 Bash 測試指令的結果判斷。 |
| 人工糾正次數 | 你標記或由 Codex 判定為糾正的次數。 |
| 驗收成功率 | 驗收通過的任務占已驗收任務的比例。 |

可自動辨識的測試指令包括 `go test`、`npm test`、`yarn test`、`pnpm test`、`pytest`、`cargo test`、`dotnet test` 和 `mvn test`。

<a id="rules"></a>

## 異常規則

門檻可在「同步狀態 → 分析規則」依專案調整。修改後會重新計算指標，舊的 AI 建議會標示為過期，驗收結果不變。

| 異常 | 預設條件 |
|---|---|
| 疑似重複讀取 | 120 秒內以相同方式讀取同一檔案 3 次 |
| 相同錯誤連續重試 | 同一工具連續出現相同錯誤 3 次 |
| 短時間內頻繁修改 | 300 秒內修改同一檔案 5 次 |
| 同一測試重複失敗 | 匯入的測試報告中，相同測試失敗 3 次 |
| 同檔案出現反向片段編輯 | 一次編輯把前一次的修改改回去 |

<a id="evidence"></a>

## 匯入任務證據

遙測不足以判斷結果時，可在任務頁展開「匯入任務證據」上傳檔案。每個檔案最多 5 MiB，請先移除敏感資訊。

| 格式 | 用途 |
|---|---|
| Go Test JSON、JUnit XML | 匯入測試結果。可填寫工具 ID 對應到測試指令。勾選「這是獨立驗收報告」則會更新驗收結果。 |
| Git Diff | 在任務末端顯示檔案差異。因為無法得知是誰修改，不計入累計增刪行數。 |
| 逐次檔案版本（JSON） | 提供每次編輯前後的完整內容，精確計算增刪行數。 |
| Hook 紀錄（JSONL） | 匯入[下一節](#hooks)產生的檔案版本紀錄。 |

逐次檔案版本的格式如下。`session_id` 使用畫面上的完整 ID，`tool_use_id` 使用時間線上的工具 ID。`actor` 可填 `agent`、`human` 或 `unknown`。檔案新增前或刪除後的內容填 `null`。

```json
{
  "session_id": "完整的 Session ID",
  "changes": [
    {
      "time": "2026-01-01T10:00:00Z",
      "tool_use_id": "工具 ID",
      "actor": "agent",
      "path": "main.go",
      "before": "A\n",
      "after": "B\n"
    }
  ]
}
```

同一檔案的紀錄請依時間排列，並一次提供完整序列。

<a id="hooks"></a>

## 用 Hook 記錄檔案版本

這是進階的選用功能，一般使用可以略過。它會記錄每次編輯前後的檔案雜湊，用來確認檔案是否改回先前的內容。需要 Python 3.9 以上版本。

<details>
<summary>展開設定步驟</summary>

1. 在要觀察的專案建立 `.claude/observe.py`。腳本只記錄相對路徑、時間、ID 和 SHA-256，不會儲存檔案內容，並會略過隱藏路徑和大於 5 MiB 的檔案。

   ```python
   import hashlib
   import json
   import os
   import sys
   from datetime import datetime, timezone
   from pathlib import Path


   def record():
       event = json.load(sys.stdin.buffer)
       root = Path(os.environ["CLAUDE_PROJECT_DIR"]).resolve()
       path = (Path(event["cwd"]) / event["tool_input"]["file_path"]).resolve()
       relative = path.relative_to(root)
       if any(part.startswith(".") for part in relative.parts):
           return
       digest = None
       if path.exists():
           if not path.is_file() or path.stat().st_size > 5 * 1024 * 1024:
               return
           digest = hashlib.sha256(path.read_bytes()).hexdigest()
       row = {
           "time": datetime.now(timezone.utc).isoformat(),
           "session_id": event["session_id"],
           "tool_use_id": event["tool_use_id"],
           "event": event["hook_event_name"],
           "path": relative.as_posix(),
           "sha256": digest,
       }
       folder = Path.home() / ".ai-observe"
       folder.mkdir(mode=0o700, exist_ok=True)
       with (folder / "changes.jsonl").open("a", encoding="utf-8") as output:
           output.write(json.dumps(row) + "\n")


   try:
       record()
   except (KeyError, OSError, ValueError, TypeError):
       pass
   ```

2. 在同一專案的 `.claude/settings.local.json` 加入以下設定。如果已有 `hooks`，請合併進去。若系統使用 `python3`，請替換兩處 `command`。

   ```json
   {
     "hooks": {
       "PreToolUse": [
         {
           "matcher": "^(Edit|Write)$",
           "hooks": [
             {
               "type": "command",
               "command": "python",
               "args": ["-I", "${CLAUDE_PROJECT_DIR}/.claude/observe.py"]
             }
           ]
         }
       ],
       "PostToolUse": [
         {
           "matcher": "^(Edit|Write)$",
           "hooks": [
             {
               "type": "command",
               "command": "python",
               "args": ["-I", "${CLAUDE_PROJECT_DIR}/.claude/observe.py"]
             }
           ]
         }
       ]
     }
   }
   ```

3. 重新啟動 Claude Code，輸入 `/hooks` 確認兩條規則都已載入。
4. 請 Claude Code 修改檔案後，將 `~/.ai-observe/changes.jsonl`（Windows 是 `%USERPROFILE%\.ai-observe\changes.jsonl`）匯入對應的任務。

Hook 只記錄 `Edit` 和 `Write`，不包含 Bash、MCP 或外部編輯器的修改。只有雜湊時無法計算行數。若要停用，移除這兩條規則並重新啟動 Claude Code。

</details>

<a id="env"></a>

## 環境變數

大部分設定可直接在「同步狀態」修改。需要固定設定或使用存取權杖時，可在 `docker run` 加上 `-e 名稱=值`。以環境變數指定的欄位會在畫面上鎖定。

| 變數 | 預設值 | 說明 |
|---|---|---|
| `LOKI_URL` | `http://loki:3100` | Loki 位址 |
| `TEMPO_URL` | `http://tempo:3200` | Tempo 位址 |
| `MIMIR_URL` | `http://mimir:9009/prometheus` | Mimir 位址 |
| `GRAFANA_PUBLIC_URL` | `http://localhost:3000` | 瀏覽器可開啟的 Grafana 位址 |
| `LOKI_SELECTOR` | `{service_name="claude-code"}` | Loki 查詢條件 |
| `LOKI_RETENTION_DAYS` | `30` | Loki 實際的保留天數，用來判斷同步缺口 |
| `RETENTION_DAYS` | `30` | AI Observe 保留原始資料的天數，1 到 3650 |
| `AUTO_CORRECTIONS` | `0` | 設為 `1` 會啟用[自動判斷人工糾正](#sync)，並將提問送到 ChatGPT |
| `LOKI_TENANT_ID`、`TEMPO_TENANT_ID`、`MIMIR_TENANT_ID` | 無 | 多租戶環境的租戶 ID |
| `LOKI_TOKEN`、`TEMPO_TOKEN`、`MIMIR_TOKEN` | 無 | 唯讀存取權杖，只能用環境變數設定 |
| `GRAFANA_ORG_ID` | `1` | Grafana 組織 ID |
| `LOKI_UID`、`TEMPO_UID` | `loki`、`tempo` | Grafana 資料來源 UID |

設定 `*_TOKEN` 時，請一併設定該服務的 `*_URL`，否則會使用預設位址。

<a id="existing"></a>

## 使用既有的觀測服務

如果已經有自己的 Loki 和 Tempo，可以不啟動 `grafana/compose.yaml`。請確認收集器會把 Claude Code 的日誌送到 Loki、追蹤送到 Tempo。Mimir 是選用的，用來補充增刪行數和活動趨勢。

- 服務在 Docker 網路內時，用 `docker network ls` 找到網路名稱，替換 `docker run` 中的 `claude-observability_default`。
- 服務在其他主機時，移除 `--network`，並以環境變數或「同步狀態」設定位址。

容器內的 `localhost` 是容器自己，不能用來連線到主機上的服務。

### 設定檔

| 檔案 | 用途 |
|---|---|
| `grafana/compose.yaml` | 定義五個服務、連接埠和 volume |
| `grafana/config/alloy.yaml` | Alloy 接收與轉送遙測的設定 |
| `grafana/config/loki.yaml`、`tempo.yaml`、`mimir.yaml` | 各服務的儲存設定，資料預設保留 30 天 |
| `grafana/config/grafana-datasources.yaml` | Grafana 資料來源 |
| `grafana/config/config.alloy` | 與 `alloy.yaml` 相同內容的 Alloy 原生語法版本，Compose 沒有使用 |

<a id="grafana"></a>

## 在 Grafana 查詢原始資料

開啟 <http://localhost:3000>，預設帳號與密碼都是 `admin`，登入後請更改。若要在第一次啟動前指定密碼，請建立 `grafana/.env`：

```text
GRAFANA_PASSWORD=你的密碼
```

在 [Explore](http://localhost:3000/explore) 選擇資料來源後，可使用以下查詢：

| 資料來源 | 查詢 |
|---|---|
| Loki | `{service_name="claude-code"}` |
| Tempo | `{ resource.service.name = "claude-code" }` |
| Mimir | `{__name__=~"claude_code_.+"}` |

<a id="maintenance"></a>

## 保留期限、備份與移除

### 保留期限

AI Observe 預設在 30 天後清除原始資料中的檔案差異、測試失敗明細和追蹤資訊。指標、驗收結果、改善建議和改善紀錄會繼續保留。縮短期限會永久清除已到期的資料。

提問原文保留在 Loki。產生改善建議時，遮罩後的原文會隨預覽暫存在 AI Observe，並在預覽失效或評估結束後清除。手動評估若一直沒有匯入結果，則會留到保留期限為止。AI 寫出的建議可能引用提問中的短句，這些內容會隨建議保留。

Loki、Tempo 和 Mimir 另外各自保留 30 天，可在 `grafana/config/` 修改。

<a id="backup"></a>

### 備份與還原

以下指令適用於 PowerShell、macOS 和 Linux。備份檔會存到目前的資料夾。

```shell
docker stop ai-observe
docker run --rm -v ai-observe-data:/data -v "${PWD}:/backup" alpine tar czf /backup/ai-observe-data.tgz -C /data .
docker start ai-observe
```

還原會覆寫目前的資料：

```shell
docker stop ai-observe
docker run --rm -v ai-observe-data:/data -v "${PWD}:/backup" alpine sh -c "rm -rf /data/* && tar xzf /backup/ai-observe-data.tgz -C /data"
docker start ai-observe
```

請勿讓兩個 AI Observe 容器同時使用同一個 volume。

### 暫停與移除

```shell
docker stop ai-observe
docker compose -f grafana/compose.yaml stop
```

只停止 AI Observe 時，觀測服務仍會繼續接收資料，下次啟動會自動補上。

若要完全移除，請執行以下指令。**這會永久刪除所有紀錄與登入資訊。**

```shell
docker rm -f ai-observe
docker volume rm ai-observe-data ai-observe-auth
docker compose -f grafana/compose.yaml down -v
```

最後從 Claude Code 的 `settings.json` 移除遙測設定。

<a id="troubleshooting"></a>

## 疑難排解

| 狀況 | 檢查方式 |
|---|---|
| 顯示「尚無 Claude 事件」 | 確認已重新啟動 Claude Code，並完成一次對話。確認 [Alloy](http://localhost:12345/-/ready) 已就緒。遙測要送到 `4317`，不是 `8080`。 |
| 顯示「連線異常」 | 在「同步狀態」查看錯誤訊息。確認 [Loki](http://localhost:3100/ready) 已就緒，且 AI Observe 在同一個 Docker 網路。剛啟動時請稍候約 30 秒。 |
| 顯示「部分資料缺失」 | 查看「同步狀態」。通常是追蹤還沒寫入 Tempo，系統會自動重試。 |
| 找不到專案 | 到「未分類」查看。確認 `OTEL_METRICS_INCLUDE_REPOSITORY` 為 `true`，且專案設有 Git 遠端倉庫。 |
| 看不到較早的任務 | 使用「歷史補查」。 |
| 很多指標顯示 `N/A` | 確認[遙測設定](#telemetry)中的 `OTEL_LOG_TOOL_DETAILS` 為 `1`，且已啟用追蹤。 |
| 預覽顯示提問原文「未取得」 | 確認 `OTEL_LOG_USER_PROMPTS` 為 `1`、Loki 連線正常，且提問仍在 Loki 的保留期內。設定只對之後的提問生效。 |
| ChatGPT 無法選擇 | 依[登入步驟](#chatgpt)登入後，按「重新檢查」。 |
| 無法開啟 8080 | 執行 `docker ps` 確認容器正在執行。連接埠被占用時，將 `-p` 改為例如 `127.0.0.1:8090:8080`。 |
| 找不到網路 `claude-observability_default` | 先執行 `docker compose -f grafana/compose.yaml up -d`。 |

查看服務日誌：

```shell
docker logs --tail 100 ai-observe
docker compose -f grafana/compose.yaml logs --tail 100
```
