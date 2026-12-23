# Tavily(AI網路搜尋API)

```
Tavily：專門給 AI 用的網路搜尋 API，送出關鍵字回傳整理好的結果（標題、網址、內文摘要），可限定只搜指定網站；適合當 AI 問答「資料庫查不到時」的備援搜尋。含與 Brave Search API 的比較。
```

> 適用時間：2026-12 整理；免費額度為先前查到的方案，之後可能會變，以官方頁面為準。

## 目錄

- [Tavily(AI網路搜尋API)](#tavilyai網路搜尋api)
  - [目錄](#目錄)
  - [參考資料](#參考資料)
- [概念](#概念)
  - [與 Brave Search API 比較](#與-brave-search-api-比較)
- [安裝](#安裝)
- [配置文檔](#配置文檔)
  - [限定搜尋網站](#限定搜尋網站)
- [用法](#用法)
  - [在 AI 問答中的流程](#在-ai-問答中的流程)
  - [Python 呼叫範例](#python-呼叫範例)
- [例外狀況](#例外狀況)

## 參考資料

[Tavily 官網](https://tavily.com/)

[Tavily 文件](https://docs.tavily.com/)

[Brave Search API](https://brave.com/search/api/)

[AI 免費額度輪換問答設計(系統設計文件)](../../01_程式語言/AI/AI_免費額度輪換問答設計(系統設計文件).md)

[Retrieval-Augmented Generation (RAG)(檢索增強)](Retrieval-Augmented_Generation_(RAG)(檢索增強).md)

# 概念

- 不是給人用的搜尋引擎，而是讓程式透過 **API** 呼叫：送出關鍵字，回傳整理好的搜尋結果（標題、網址、內文摘要），方便 AI 直接讀
- 推薦原因：

| 優點 | 說明 |
|---|---|
| 免費額度 | 每月 1,000 次，**不用綁信用卡** |
| 能限定網站 | 只搜指定的幾個站，減少垃圾結果 |
| 專為 AI 設計 | 結果已整理過，比自己抓網頁省事，也省 AI 的 token 用量 |
| 設定簡單 | 申請完就是一串 API key，貼進後台即可 |

## 與 Brave Search API 比較

| 項目 | Tavily | Brave Search API |
|---|---|---|
| 定位 | 給 AI 用的搜尋，結果已整理成摘要 | 通用搜尋 API，功能差不多 |
| 免費額度 | 每月 1,000 次 | 每月約 5 美元免費額度 |
| 信用卡 | **不用綁** | **要綁** |
| 限定網站 | 支援 | 支援（查詢語法 `site:`） |

- 不想多註冊一個服務時，不設也沒問題，AI 只用資料庫回答

# 安裝

1. 到 Tavily 官網註冊並取得 API key
2. 安裝 Python SDK（直接打 REST API 也可以）：

```bash
pip install tavily-python
```

- API key 存後台設定（例如 `app_settings`）或環境變數 `TAVILY_API_KEY`，**不要寫進程式碼或版控**

# 配置文檔

## 限定搜尋網站

以星際公民公會網站為例，只搜以下網站：

| 來源 | 網域 |
|---|---|
| 官網、Spectrum 論壇 | `robertsspaceindustries.com`（Spectrum 在官網網域底下） |
| Reddit | `reddit.com` |
| 星際公民 Wiki | `starcitizen.tools` |
| YouTube | `youtube.com` |
| bilibili | `bilibili.com` |

- 網域清單放後台設定，可增減，不寫死

# 用法

## 在 AI 問答中的流程

```
Discord /ask 問題
   ▼
AI 先呼叫資料庫工具 ──► 查得到 → 回答
   │ 查不到
   ▼
呼叫 web_search（Tavily，只搜指定網站）
   ▼
AI 讀摘要後回答，並附上來源網址
```

- 未設定 API key 時，不提供 `web_search` 工具給 AI，只用資料庫回答
- 回答**必須附來源網址**，讓使用者能自行查證

## Python 呼叫範例

> 參數名稱依官方文件為準。

```python
import os
from tavily import TavilyClient

ALLOWED_DOMAINS = [
    'robertsspaceindustries.com', 'reddit.com', 'starcitizen.tools',
    'youtube.com', 'bilibili.com',
]

client = TavilyClient(api_key=os.environ['TAVILY_API_KEY'])

def web_search(query: str) -> list[dict]:
    """給 AI 用的工具：只在指定網站搜尋，回傳精簡欄位。"""
    resp = client.search(query, include_domains=ALLOWED_DOMAINS, max_results=5)
    return [
        {'title': r['title'], 'url': r['url'], 'content': r['content'][:500]}
        for r in resp.get('results', [])
    ]
```

# 例外狀況

- **免費額度用完**：當月停止網路搜尋，AI 改為只用資料庫回答，並在後台顯示狀態；Discord 端要做每人限流，避免少數人用光額度
- **搜尋結果不可靠**：Reddit、影片標題等內容未必正確，系統提示應要求 AI 標明來源，不把網路內容當成資料庫的確定資料
- **隱私**：使用者的問題會送到 Tavily，要讓成員知道
