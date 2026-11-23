# Cloudflare 筆記

```
Cloudflare是一家總部位於舊金山的美國跨國科技企業，以向客戶提供基於反向代理的內容傳遞網路及分佈式域名解析服務為主要業務。
```

## 目錄

- [Cloudflare 筆記](#cloudflare-筆記)
	- [目錄](#目錄)
	- [參考資料](#參考資料)
		- [心得相關](#心得相關)
- [配置文檔](#配置文檔)
	- [建立唯讀 API 權杖（API Token）](#建立唯讀-api-權杖api-token)
- [狀況](#狀況)
	- [新增網站 出現 is not a registered domain](#新增網站-出現-is-not-a-registered-domain)
- [回報](#回報)
	- [取得票證](#取得票證)
	- [票證追蹤](#票證追蹤)


## 參考資料

[官方網站](https://www.cloudflare.com/zh-tw/)

[Cloudflare API v4 Documentation](https://api.cloudflare.com/)

[Cloudflare’s API](https://developers.cloudflare.com/fundamentals/api/)

[Getting access to the Cloudflare API](https://developers.cloudflare.com/api/)

[Add domain API](https://developers.cloudflare.com/api/operations/pages-domains-add-domain)

### 心得相關

[无法将我的域名添加到 Cloudflare](https://support.cloudflare.com/hc/zh-cn/articles/205359838-%E6%97%A0%E6%B3%95%E5%B0%86%E6%88%91%E7%9A%84%E5%9F%9F%E5%90%8D%E6%B7%BB%E5%8A%A0%E5%88%B0-Cloudflare-)

[通过自动化将多个站点添加到 Cloudflare](https://developers.cloudflare.com/support/other-languages/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87/%E9%80%9A%E8%BF%87%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B0%86%E5%A4%9A%E4%B8%AA%E7%AB%99%E7%82%B9%E6%B7%BB%E5%8A%A0%E5%88%B0-cloudflare/)

# 配置文檔

## 建立唯讀 API 權杖（API Token）

用途：排查設定時讓腳本或協作者「只能看、不能改」單一 zone。選單名稱為繁體中文介面，括號內為英文原名（各版本翻譯可能略有不同）。

1. 右上角頭像 → **我的個人資料**（My Profile）
2. 左側 **API 權杖**（API Tokens）→ **建立權杖**（Create Token）
3. 最下面的 **自訂權杖**（Custom token）→ **開始使用**（Get started）
4. **權杖名稱**：用途好辨識即可，例如 `ssl-check-readonly`
5. **權限**（Permissions）：依需要新增，全部選 **讀取**（Read）

   | 第一欄 | 第二欄 | 第三欄 | 用途 |
   |---|---|---|---|
   | 區域（Zone） | 區域設定（Zone Settings） | 讀取（Read） | SSL 模式、Always Use HTTPS 等 |
   | 區域（Zone） | 設定規則（Config Rules） | 讀取（Read） | Configuration Rules |
   | 區域（Zone） | 頁面規則（Page Rules） | 讀取（Read） | Page Rules |

6. **區域資源**（Zone Resources）：**包含**（Include）→ **特定區域**（Specific zone）→ `example.com`
7. **TTL**（有效期限）：只設到需要的時間，例如今天到明天
8. **繼續至摘要**（Continue to summary）→ **建立權杖**（Create Token）
9. 複製權杖，**只會顯示這一次**

使用（權杖放環境變數，不寫進指令、檔案或筆記）：

```bash
read -rs CF_API_TOKEN && export CF_API_TOKEN

# 確認權杖有效
curl -s -H "Authorization: Bearer $CF_API_TOKEN" \
  https://api.cloudflare.com/client/v4/user/tokens/verify | jq '.result.status'   # "active"
```

- 查詢 SSL 模式等設定的 API 指令見 [Cloudflare SSL 筆記](Cloudflare_SSL(SSL_TLS憑證管理).md) 的「從原始伺服器判斷實際生效的 SSL 模式」。
- 用完撤銷：**API 權杖** 頁面 → 該權杖右邊「⋯」→ **刪除**（Delete）；並 `unset CF_API_TOKEN`。

# 狀況

## 新增網站 出現 is not a registered domain

```
域名沒辦法新增到cloudflare的話，要先檢查  whois 的註冊紀錄，沒註冊紀錄的話要找 namecheap ，有註冊紀錄要這邊回報給cloudflare
```

```bash
# 確認域名沒有DNSSEC設定
dig +short ds cloudflare.com

# 將域添加到 Cloudflare 之前
# 域必須為有效的工作域名服務器返回 NS 記錄
dig +short ns cloudflare.com
ns3.cloudflare.com. ns4.cloudflare.com. ns5.cloudflare.com. ns6.cloudflare.com. ns7.cloudflare.com.

# 將域添加到 Cloudflare 之前
# 域在查詢時必須返回有效的 SOA 記錄
dig +short soa cloudflare.com
ns3.cloudflare.com. dns.cloudflare.com.2029202248 10000 2400 604800 300
```

# 回報

## 取得票證

位置：
右上角 支援 -> 聯絡支援(需開啟新的支援入口)

有什麼我們可以幫忙的嗎? -> Cloudflare Registrar
您遇到什麼類型的 cloudflare registrar issue? -> WHOIS

## 票證追蹤

https://support.cloudflare.com/hc/zh-cn/requests/{票證ID}