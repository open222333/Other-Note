# Oracle Cloud 筆記

```
Oracle Cloud（OCI）建立 VPS 主機（運算執行處理 Compute Instance）的步驟：選 Always Free 規格、SSH 金鑰登入、開放連線埠的雙層防火牆設定，以及與 Linode 的差異。
```

> 適用時間：2026-11 整理；控制台介面與免費額度常變動，以官方頁面為準。

## 目錄

- [Oracle Cloud 筆記](#oracle-cloud-筆記)
  - [目錄](#目錄)
  - [參考資料](#參考資料)
- [與 Linode 的差異](#與-linode-的差異)
- [建立主機（Compute Instance）](#建立主機compute-instance)
  - [步驟 1：進入建立主機頁面](#步驟-1進入建立主機頁面)
  - [步驟 2：設定作業系統與永久免費規格](#步驟-2設定作業系統與永久免費規格)
  - [步驟 3：下載 SSH 登入金鑰](#步驟-3下載-ssh-登入金鑰)
- [開放對外連線埠（雙層防火牆）](#開放對外連線埠雙層防火牆)
  - [第一層：安全清單（控制台）](#第一層安全清單控制台)
  - [第二層：Ubuntu iptables](#第二層ubuntu-iptables)
- [例外狀況](#例外狀況)
  - [Out of host capacity（容量不足）](#out-of-host-capacity容量不足)
  - [SSH 金鑰權限錯誤](#ssh-金鑰權限錯誤)
  - [已開安全清單仍連不上](#已開安全清單仍連不上)
  - [私密金鑰遺失](#私密金鑰遺失)

## 參考資料

[雲端平台總覽：永久免費方案（Oracle Always Free 規格）](../04_雲端平台(CloudPlatform)_總覽.md)

[Linode 筆記](../Linode/Linode_筆記.md)

[Linux 工具 iptables / ip6tables 筆記](../../02_作業系統/Unix/Linux/Linux_工具/Linux_防火牆部分/Linux_工具_iptables_ip6tables(管理網路封包的處理和轉發).md)

[Linux 工具 OpenSSL / OpenSSH 筆記](../../02_作業系統/Unix/Linux/Linux_工具/Linux_SSH_工具/Linux_工具_OpenSSL_OpenSSH(連線、密鑰).md)

[Oracle Cloud Always Free Ampere A1 申請（yololab）](https://yololab.net/archives/oracle-cloud-always-free-ampere-a1-2-ocpu-12gb-2026)

[Oracle Cloud Free Tier 搶 A1 Flex 全攻略（k1chan）](https://k1chan.com/2026/02/20/%E3%80%902026-%E6%9C%80%E6%96%B0%E5%AF%A6%E6%88%B0%E3%80%91oracle-cloud-free-tier-%E6%90%B6-a1-flex-%E5%85%A8%E6%94%BB%E7%95%A5%EF%BC%88%E5%90%AB%E8%87%AA%E5%8B%95%E6%8E%9B%E6%A9%9F%E8%85%B3%E6%9C%AC/)

[免費 VPS 整理（vocus）](https://vocus.cc/article/688db36bfd89780001a64927)

[Oracle Cloud Ubuntu VM 開放連接埠（vrabe.tw）](https://vrabe.tw/blog/open-ports-for-oracle-cloud-vm-using-ubuntu/)

[Oracle Cloud 執行個體開放特定連接埠（ruyut）](https://www.ruyut.com/2023/03/oracle-cloud-instance-configuring-opening-specific-ports.html)

[r/oraclecloud：開放連接埠 / 防火牆設定討論](https://www.reddit.com/r/oraclecloud/comments/1alvqcc/help_with_opening_portsfirewall_settings/?tl=zh-hant)

[Oracle Cloud 開放連接埠（知乎）](https://zhuanlan.zhihu.com/p/720297194)

# 與 Linode 的差異

| 項目 | Linode | Oracle Cloud |
|---|---|---|
| VPS 名稱 | Linode | 運算執行處理（Compute Instance） |
| 登入方式 | 可用 root 密碼 | **預設只能用 SSH 金鑰**，不提供密碼登入 |
| 預設帳號（Ubuntu 映像） | root | `ubuntu` |
| 預設對外連接埠 | 全開（另設 Cloud Firewall 才限制） | **只開 SSH（22）** |
| 開放其他連接埠 | 不需額外設定 | **雙層都要開**：控制台安全清單 + 主機內 iptables |
| 介面 | 簡單 | 較複雜（VCN、子網路、安全清單） |

# 建立主機（Compute Instance）

## 步驟 1：進入建立主機頁面

```
登入 Oracle Cloud 控制台 → 左上角三條橫線選單
→ 運算（Compute）→ 執行處理（Instances）
→ 建立執行處理（Create instance）
```

## 步驟 2：設定作業系統與永久免費規格

只需修改以下兩個區塊，其餘保持預設。

**映像檔與資源配置（Image and shape）**

- 映像檔（Image）：「編輯」→ 選 **Ubuntu**（例如 Canonical Ubuntu 22.04 / 24.04），與 Linode 最接近、教學資源最多
- 資源配置（Shape）：「編輯」→ 變更資源配置（Change shape），**確認標示 Always Free 符合條件（Always Free-eligible）**

| 選項 | 機型 | 說明 |
|---|---|---|
| 首選（效能最強） | Ampere（Arm）→ `VM.Standard.A1.Flex` | OCPU 與記憶體拉到需要的免費額度上限；常出現容量不足 |
| 備選（通常有貨） | AMD → `VM.Standard.E2.1.Micro` | 1 OCPU / 1 GB RAM，可開 2 台 |

**網路功能（Networking）**

- 保持預設的虛擬雲端網路（VCN）與公用子網路
- 確認勾選 **指派公用 IPv4 位址（Assign a public IPv4 address）**

## 步驟 3：下載 SSH 登入金鑰

Oracle Cloud 預設不提供密碼登入，必須用金鑰連線。

1. 捲到 **新增 SSH 金鑰（Add SSH keys）** 區塊
2. 保持預設 **為我產生金鑰組（Generate a key pair for me）**
3. 點 **儲存私密金鑰（Save private key）**，下載 `.key` 檔並妥善保存（**只能下載一次**）
4. 點最下方 **建立（Create）**，約 1–2 分鐘後狀態變成綠色「執行中（Running）」，畫面顯示公用 IP

- 也可改選「上傳公開金鑰」，使用自己既有的 SSH 金鑰（例如 `~/.ssh/id_ed25519.pub`），就不用另外保管下載的私鑰

連線：

```bash
chmod 600 ~/Downloads/ssh-key.key        # 私鑰權限需限制為本人可讀
ssh -i ~/Downloads/ssh-key.key ubuntu@<公用IP>
```

# 開放對外連線埠（雙層防火牆）

防火牆分兩道關卡：**雲端控制台外層（安全清單）** 與 **Ubuntu 系統內層（iptables）**。架網站（80 / 443）或跑其他服務時，**兩層都要放行**，只開一層仍然連不上。

## 第一層：安全清單（控制台）

告訴 Oracle 的外部路由器允許流量進入主機。

```
執行處理詳細資訊（Instance Details）
→ 主要 VNIC 區塊的子網路（Subnet）藍色連結（通常名為 public subnet-...）
→ 預設安全清單（Default Security List for ...）
→ 新增傳入規則（Add Ingress Rules）
```

| 欄位 | 填寫 | 說明 |
|---|---|---|
| 無狀態（Stateless） | 不勾選 | 保持有狀態，回應流量自動放行 |
| 來源類型（Source Type） | `CIDR` | |
| 來源 CIDR（Source CIDR） | `0.0.0.0/0` | 允許所有外部 IP；只給特定來源時改填該 IP / 網段 |
| IP 協定（IP Protocol） | `TCP` | 遊戲伺服器、WireGuard VPN 等需要 UDP 的服務，**另外新增一條 `UDP` 規則** |
| 來源連接埠範圍 | 留空（All） | |
| 目的地連接埠範圍（Destination Port Range） | 要開放的 Port | 網站：`80,443`；多個用逗號、範圍用連字號，例如 `80,443,8080`、`8000-9000` |

填完按最下方 **新增傳入規則（Add Ingress Rules）** 儲存。

- 只開需要的連接埠；把 `80-65535` 全開雖然方便，但會暴露主機上所有服務

## 第二層：Ubuntu iptables

Oracle 的 Ubuntu 映像預設在系統底層擋掉 Port 22 以外的所有連線（INPUT 鏈最後一條是 REJECT），需 SSH 連進主機手動放行，新規則要插在 REJECT 之前。

```bash
# 1. SSH 連進主機
ssh -i <金鑰路徑>.key ubuntu@<公用IP>

# 2. 查看目前規則與行號，確認 REJECT 在第幾行
sudo iptables -L INPUT --line-numbers

# 3. 放行連接埠（以 80、443 為例，插在第 6 行即 REJECT 之前；依上一步結果調整行號，其他 Port 自行替換）
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 80 -j ACCEPT
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 443 -j ACCEPT

# UDP 服務（例如 WireGuard 51820）
sudo iptables -I INPUT 6 -m state --state NEW -p udp --dport 51820 -j ACCEPT

# 4. 儲存規則（必做，否則重開機後規則消失）
sudo netfilter-persistent save
```

# 例外狀況

## Out of host capacity（容量不足）

- 原因：該地區的 Ampere A1 免費資源已被搶完
- 解法：
  - 先改開 AMD `VM.Standard.E2.1.Micro`
  - 換離峰時段再嘗試開 A1

## SSH 金鑰權限錯誤

```
WARNING: UNPROTECTED PRIVATE KEY FILE!
```

- 原因：下載的 `.key` 檔權限太寬，SSH 拒絕使用
- 解法：`chmod 600 <金鑰路徑>.key`

## 已開安全清單仍連不上

- 原因：只開了第一層（控制台安全清單），主機內 iptables 仍擋住
- 解法：照[第二層：Ubuntu iptables](#第二層ubuntu-iptables) 放行，並確認規則在 REJECT 之前

## 私密金鑰遺失

- 自動產生的私鑰只能下載一次，遺失後無法再取得
- 需另行處理（例如重建主機，或透過主控台連線新增公鑰），做法以官方文件為準
- 預防：建立時改用「上傳公開金鑰」使用自己的金鑰，或立即備份下載的 `.key`
