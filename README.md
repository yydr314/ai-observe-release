# AI Observe

AI Observe 是在自己電腦上執行的 **Claude Code 分析工具**。它把每次對話中的提問、模型請求、工具操作與測試結果整理成時間線，並計算 Token 用量、執行時間、重複操作等指標，幫你找出 Claude Code 把時間和 Token 花在哪裡，以及調整做法後有沒有改善。

![專案總覽，顯示任務數、驗收成功率、平均 Token、平均 AI 執行時間與任務趨勢](docs/images/overview.png)

*本專案的截圖都使用合成資料。*

這個專案提供 Docker image 的使用說明，以及執行所需的 Grafana 觀測服務設定。程式的原始碼目前沒有公開。

[功能](#features) · [快速開始](#quick-start) · [資料與隱私](#privacy) · [更新](#update) · [**完整使用手冊**](docs/manual.md)

## 為什麼需要它

Claude Code 完成任務後，你看得到結果，卻不容易回答這些問題：

- 這個任務為什麼用了這麼多 Token？是不是一直重讀同一個檔案？
- 哪些指令反覆失敗？哪些檔案被改了又改？
- 在 `CLAUDE.md` 加了一條規則，之後真的變好了嗎？

AI Observe 讀取 Claude Code 內建的 OpenTelemetry 遙測來回答這些問題。你可以從專案趨勢一路點到單次操作，看到數字背後的原始紀錄。

<a id="features"></a>

## 功能

| 頁面 | 可以做什麼 |
|---|---|
| **專案總覽** | 查看任務數、驗收成功率、Token 與執行時間的趨勢，以及異常事件排名和最常修改的檔案。 |
| **任務紀錄** | 依時間線查看一次對話的所有操作，找出重複讀取、連續重試、反覆修改等異常，並標記任務是否驗收通過。 |
| **改善建議** | 將遮罩後的操作紀錄與提問交給 AI 分析，取得可直接複製到 `CLAUDE.md` 的條文、改寫後的提示詞或操作步驟。 |
| **改善成效** | 記錄你採用的改動，自動比較採用前後的任務，判斷「有改善」、「變差」或「看不出差異」。 |
| **專案管理** | 依 Git 倉庫自動分組任務，也可以自行建立專案並指派任務。 |
| **同步狀態** | 檢查資料來源、補查歷史紀錄、調整異常判斷門檻與資料保留天數。 |

其他功能：

- 每個指標都能點回原始事件，並可在 Grafana 開啟對應的日誌與追蹤。
- 可匯入 Go Test JSON、JUnit XML、Git Diff 等檔案，補足遙測缺少的資訊。
- 資料不足時顯示 `N/A` 或「部分資料」，不會當成零。

**查看任務和指標不需要額外的 AI 訂閱或 API Key。** 只有選用的 ChatGPT 自動分析需要 ChatGPT 帳號，你也可以把分析內容貼給 Claude 或其他 AI。

<a id="quick-start"></a>

## 快速開始

### 需要準備

- [Docker](https://docs.docker.com/get-started/get-docker/) 與 Compose v2。Windows 請使用 Linux 容器。
- 已登入的 [Claude Code](https://code.claude.com/docs/en/setup)。
- 未被占用的連接埠 `3000`、`3100`、`3200`、`4317`、`4318`、`8080`、`9009`、`12345`。

Image 支援 `linux/amd64` 與 `linux/arm64`，可用於一般 PC 和 Apple Silicon Mac。

### 1. 下載這個專案並啟動觀測服務

```shell
git clone https://github.com/yydr314/ai-observe-release.git
cd ai-observe-release
docker compose -f grafana/compose.yaml up -d
```

這會啟動五個服務。Alloy 接收 Claude Code 的遙測，Loki、Tempo、Mimir 分別儲存日誌、追蹤和指標，Grafana 用來查看原始紀錄。

### 2. 下載並啟動 AI Observe

```shell
docker pull ghcr.io/yydr314/ai-observe:latest
docker run -d --name ai-observe --restart unless-stopped --network claude-observability_default -p 127.0.0.1:8080:8080 -v ai-observe-data:/data -v ai-observe-auth:/home/evaluator ghcr.io/yydr314/ai-observe:latest
```

開啟 **<http://127.0.0.1:8080>**。此時顯示「尚無 Claude 事件」是正常的。

> [!IMPORTANT]
> AI Observe 沒有登入功能，只適合個人在本機使用。請保留指令中的 `127.0.0.1`，不要對外開放連接埠。

### 3. 讓 Claude Code 送出遙測

編輯**使用者層級**的設定檔。Windows 是 `%USERPROFILE%\.claude\settings.json`，macOS、Linux 和 WSL 是 `~/.claude/settings.json`。如果檔案已有 `env`，請把下列欄位合併進去。

```json
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "CLAUDE_CODE_ENHANCED_TELEMETRY_BETA": "1",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_TRACES_EXPORTER": "otlp",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_EXPORTER_OTLP_PROTOCOL": "grpc",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "http://localhost:4317",
    "OTEL_EXPORTER_OTLP_METRICS_TEMPORALITY_PREFERENCE": "cumulative",
    "OTEL_METRIC_EXPORT_INTERVAL": "10000",
    "OTEL_LOGS_EXPORT_INTERVAL": "5000",
    "OTEL_METRICS_INCLUDE_REPOSITORY": "true",
    "OTEL_LOG_USER_PROMPTS": "1",
    "OTEL_LOG_ASSISTANT_RESPONSES": "1",
    "OTEL_LOG_TOOL_DETAILS": "1",
    "OTEL_LOG_TOOL_CONTENT": "1"
  }
}
```

最後四項 `OTEL_LOG_*` 會記錄提問、回覆、工具參數與輸出，其中可能包含原始碼或憑證。這些資料會存在本機的 Docker volume。不想記錄時可改為 `"0"`，但部分指標會無法計算。詳見[手冊的遙測設定](docs/manual.md#telemetry)。

### 4. 查看第一個任務

1. 重新啟動 Claude Code，在任一專案開啟新對話並完成一個小任務。
2. 等待約 30 秒，回到 AI Observe 按「立即同步」。
3. 在「任務紀錄」選擇專案和剛才的任務。找不到專案時，先看「未分類」。

![任務紀錄，左側是任務列表，右側是指標摘要與執行時間線](docs/images/timeline.png)

接下來可以參考手冊，[取得改善建議](docs/manual.md#suggestions)並[確認改動有沒有效](docs/manual.md#outcomes)。

<a id="privacy"></a>

## 資料與隱私

- 遙測、分析結果與設定都存在你電腦上的 Docker volume。
- 只有你按下「確認送至 ChatGPT」，或自行啟用「自動判斷人工糾正」時，AI Observe 才會把內容送到 ChatGPT。前者預設包含這個任務的提問原文，會先讓你預覽，也可以取消勾選。後者啟用後會自動分批送出提問原文。
- 遮罩功能無法辨認所有敏感資訊，送出前請自行檢查。
- 原始資料預設保留 30 天，可在「同步狀態」調整。

<a id="update"></a>

## 更新

```shell
docker pull ghcr.io/yydr314/ai-observe:latest
docker stop ai-observe
docker rm ai-observe
```

接著重新執行[步驟 2](#quick-start) 的 `docker run`。資料存在 volume 中，移除容器不會遺失。更新前建議先[備份](docs/manual.md#backup)。

若要固定版本，請把 `latest` 換成版本號，例如 `1.0.0`。

## 遇到問題

先查看手冊的[疑難排解](docs/manual.md#troubleshooting)。若仍無法解決，歡迎[開 issue](https://github.com/yydr314/ai-observe-release/issues)，並附上 `docker logs --tail 100 ai-observe` 的內容。張貼前請移除敏感資訊。

## 第三方軟體

Image 內含 [OpenAI Codex CLI](https://github.com/openai/codex)，授權與聲明位於 `/usr/share/licenses/codex/`。Alloy、Loki、Tempo、Mimir 和 Grafana 由 Compose 從官方 image 下載，適用各自的授權。

AI Observe 不是 Anthropic、OpenAI 或 Grafana Labs 的官方產品。
