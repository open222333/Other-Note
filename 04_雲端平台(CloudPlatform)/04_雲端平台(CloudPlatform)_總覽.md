# 04_雲端平台(CloudPlatform)_總覽

```
本文彙整主流雲端主機（VPS / IaaS）平台的月費、維護影響與適用對象，協助依需求快速選擇。
各平台詳細操作請見個別筆記。
```

## 目錄

- [04\_雲端平台(CloudPlatform)\_總覽](#04_雲端平台cloudplatform_總覽)
  - [目錄](#目錄)
  - [參考資料](#參考資料)
- [平台清單](#平台清單)
- [價位與維護影響比較](#價位與維護影響比較)
  - [維護影響評分說明](#維護影響評分說明)
- [需求選擇建議](#需求選擇建議)
- [永久免費方案](#永久免費方案)
  - [免費 VPS（完整虛擬機）](#免費-vps完整虛擬機)
  - [網站與應用程式託管（PaaS / Serverless）](#網站與應用程式託管paas--serverless)
  - [申請避坑重點](#申請避坑重點)

## 參考資料

- [Tencent(騰訊) 筆記](./Tencent(騰訊)/Tencent(騰訊)_筆記.md)
- [Linode 筆記](./Linode/Linode_筆記.md)
- [AWS(Amazon_Web_Services) 筆記](./AWS(Amazon_Web_Services)/AWS_筆記.md)
- [GCP(Google_Cloud_Platform) 筆記](./GCP(Google_Cloud_Platform)/GCP(Google_Cloud_Platform)_筆記.md)
- [Oracle Cloud(OCI) 筆記](./Oracle_Cloud(OCI)/Oracle_Cloud_筆記.md)
- [Baidu(百度) 筆記](./Baidu(百度)/Baidu_筆記.md)
- [Cloudflare Workers 筆記](../00_其他(工具_應用程式_網站)/CDN服務商(內容傳遞網路)/Cloudflare(網頁效能_全球CDN加速)/Cloudflare_Workers(無伺服器計算平台).md)

永久免費方案來源：

- [Oracle Cloud 免費方案整理（markkulab）](https://blog.markkulab.net/post/oracle-cloud-free-solutions)
- [GCP 終身免費方案（kucw.io）](https://kucw.io/blog/gcp-free-tier/)
- [GCP Always Free VPS 設定教學（clone-info）](https://clone-info.net/blog/gcp-always-free-vps-setup-guide/)
- [免費雲端服務整理（wolf-yuan.dev）](https://wolf-yuan.dev/zh-tw/blog/free-cloud/)
- [免費 VPS 整理（vocus）](https://vocus.cc/article/688db36bfd89780001a64927)

# 平台清單

| 平台 | 類型 | 主要用途 | 筆記 |
|---|---|---|---|
| Tencent（騰訊雲） | 綜合雲端平台 | 中國大陸／東南亞服務 | [連結](./Tencent(騰訊)/Tencent(騰訊)_筆記.md) |
| Linode（Akamai Cloud） | VPS | 新手、穩定運行 | [連結](./Linode/Linode_筆記.md) |
| AWS（含 Lightsail） | 綜合雲端平台 | 小型網站、API、企業服務 | [連結](./AWS(Amazon_Web_Services)/AWS_筆記.md) |
| GCP（Google Compute Engine） | 綜合雲端平台 | 24 小時服務、企業、Live Migration | [連結](./GCP(Google_Cloud_Platform)/GCP(Google_Cloud_Platform)_筆記.md) |
| Baidu（百度雲） | 綜合雲端平台 | 中國大陸服務 | [連結](./Baidu(百度)/Baidu_筆記.md) |
| Hetzner Cloud | VPS | 高 CP 值、自架服務 | 尚無獨立筆記 |
| Vultr Cloud Compute | VPS | 網站、Docker、遊戲 | 尚無獨立筆記 |
| DigitalOcean | VPS | 開發、測試環境 | 尚無獨立筆記 |
| Azure Virtual Machine | 綜合雲端平台 | Microsoft 生態 | 尚無獨立筆記 |
| Oracle Cloud（OCI） | 綜合雲端平台 | 永久免費 Arm VM（規格最大方） | [連結](./Oracle_Cloud(OCI)/Oracle_Cloud_筆記.md)，免費規格見[永久免費方案](#永久免費方案) |

# 價位與維護影響比較

> 價格為概略區間，實際以各平台當下報價為準。

| 雲端主機 | 最低月費 | 約新台幣 | 維護影響 | 適合對象 |
|---|---:|---:|---|---|
| Hetzner Cloud | €4.5–6 | NT$170–230 | ★★★☆☆（偶爾需重開機） | 高 CP 值、自架服務 |
| Vultr Cloud Compute | US$5 | NT$160 | ★★★☆☆ | 網站、Docker、遊戲 |
| Linode | US$5 | NT$160 | ★★★☆☆ | 新手、穩定運行 |
| DigitalOcean | US$4 | NT$130 | ★★★☆☆ | 開發、測試環境 |
| AWS Lightsail | US$5 起 | NT$160 起 | ★★★★☆ | 小型網站、API |
| Google Compute Engine | US$6–8 起 | NT$190–260 起 | ★★★★★（支援 Live Migration） | 24 小時服務、企業 |
| Azure Virtual Machine | US$6–10 起 | NT$190–320 起 | ★★★★☆ | Microsoft 生態 |

## 維護影響評分說明

| 評分 | 說明 |
|---|---|
| ★★★★★ | 大部分維護無須停機（Live Migration） |
| ★★★★☆ | 極少停機，維護影響低 |
| ★★★☆☆ | 偶爾需要重新開機 |
| ★★☆☆☆ | 維護停機較頻繁 |

# 需求選擇建議

| 需求 | 推薦平台 |
|---|---|
| 最低成本、自架服務 | Hetzner Cloud |
| 新手、穩定入門 VPS | Linode / DigitalOcean |
| Docker / 遊戲主機 | Vultr Cloud Compute |
| 小型網站、簡易 API | AWS Lightsail |
| 24 小時關鍵服務、企業級、不能停機 | Google Compute Engine |
| 既有 Microsoft 生態整合 | Azure Virtual Machine |
| 中國大陸／東南亞在地服務 | Tencent 騰訊雲 / Baidu 百度雲 |
| 零成本、永久免費 VPS | Oracle Cloud Always Free（規格最強）/ GCP e2-micro（註冊門檻低），見[永久免費方案](#永久免費方案) |
| 靜態網站、前端、輕量 API（不想維護主機） | Cloudflare Pages / Workers、Vercel / Netlify、GitHub Pages、Render |

# 永久免費方案

> 適用時間：2026-11 整理。免費額度與規格常變動，申請前以官方頁面為準。

- 不限期的免費雲端主機：**Oracle Cloud Always Free** 規格最強、最推薦，其次是 **Google Cloud（GCP）終身免費方案**
- AWS、Azure 的免費虛擬機大多只有前 12 個月或前 6 個月免費，期滿開始收費，**不屬於永久免費**

## 免費 VPS（完整虛擬機）

有完整作業系統控制權（root），適合架網站、跑自動化腳本、VPN、小型資料庫。

| 平台 | 免費規格 | 優點 | 限制與注意事項 |
|---|---|---|---|
| Oracle Cloud Free Tier | Arm：最高 4 OCPU + 24 GB RAM（可拆成 1–4 台）<br>AMD：2 台 1 OCPU + 1 GB RAM<br>儲存：合計 200 GB 區塊磁碟<br>流量：每月 10 TB 對外流量 | 規格極大方，可跑較大專案或遊戲伺服器；提供固定外部 IP | 註冊審核嚴格，信用卡與帳單地址須完全吻合，否則容易失敗<br>長期閒置（CPU / 記憶體使用率過低）可能被回收資源 |
| Google Cloud Free Tier | 1 台 e2-micro（2 vCPU 共享 + 1 GB RAM）<br>30 GB 標準永久磁碟（HDD）<br>每月 1 GB 北美傳出流量（不含中國與澳洲） | 註冊門檻低，綁信用卡即可開通；連線穩定，適合 LINE Bot、Discord Bot 等輕量服務 | 只能選美國三個區域：`us-west1`、`us-central1`、`us-east1`<br>磁碟必須選「標準永久磁碟」，選平衡型或 SSD 會扣款<br>超出 1 GB 流量會計費 |

## 網站與應用程式託管（PaaS / Serverless）

只需放靜態網頁、部落格或部署前後端 API，不想維護 Linux 主機時使用；無需綁信用卡，沒有意外扣款風險。

| 平台 | 免費內容 | 適合 | 注意 |
|---|---|---|---|
| Cloudflare Pages / Workers | 靜態網站無限頻寬；Workers 每天 10 萬次請求 | 靜態網站、邊緣運算 API，全球 CDN | — |
| Vercel / Netlify | 每月 100 GB 流量，自動化部署 | Next.js、React、Vue 等前端框架 | — |
| GitHub Pages | 純靜態網頁託管 | 個人履歷、技術文件 | 只能放 HTML / CSS / JS |
| Render | 後端容器與資料庫（512 MB RAM、每月 750 小時） | 小型後端 API | 閒置 15 分鐘自動休眠，喚醒需數十秒冷啟動 |

## 申請避坑重點

1. **準備有效信用卡**：Oracle、GCP 都要驗證信用卡（預刷約 1 美元再退還）以防機器人濫用
   - 擔心超額扣款：設定「帳單預算快訊」，或使用額度可控的簽帳金融卡（視平台接受度）
2. **注意規格選項（GCP）**：建立 VM 時預設常勾選付費的磁碟類型或監控服務（Ops Agent）
   - 手動改為「標準永久磁碟」
   - 關閉自動快照備份
   - 確認帳單為 0 元
