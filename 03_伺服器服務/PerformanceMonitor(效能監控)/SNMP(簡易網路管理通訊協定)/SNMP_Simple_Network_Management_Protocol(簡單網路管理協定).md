# SNMP Simple Network Management Protocol(簡單網路管理協定)

```
SNMP（Simple Network Management Protocol）是 IETF 定義的網路管理協定，
讓監控系統（例如 LibreNMS）向被監控主機上的 agent（snmpd）查詢 CPU、記憶體、磁碟、網路流量等資料。
本篇是被監控端（Client，snmpd）的安裝與設定；監控端（Server）見 LibreNMS 筆記。
```

> 適用版本：CentOS / RHEL 系（net-snmp）、Ubuntu / Debian（snmpd）；SNMP v2c

## 目錄

- [SNMP Simple Network Management Protocol(簡單網路管理協定)](#snmp-simple-network-management-protocol簡單網路管理協定)
  - [目錄](#目錄)
  - [參考資料](#參考資料)
- [安裝](#安裝)
- [配置文檔](#配置文檔)
  - [Ubuntu / Debian（rocommunity 寫法）](#ubuntu--debianrocommunity-寫法)
  - [CentOS / RHEL（com2sec 寫法）](#centos--rhelcom2sec-寫法)
  - [防火牆](#防火牆)
- [指令](#指令)
- [說明](#說明)
  - [view 與 OID 範圍](#view-與-oid-範圍)
- [例外狀況](#例外狀況)
  - [Ubuntu 無法 listen udp:161](#ubuntu-無法-listen-udp161)

## 參考資料

[簡單網路管理協定](https://zh.wikipedia.org/wiki/%E7%AE%80%E5%8D%95%E7%BD%91%E7%BB%9C%E7%AE%A1%E7%90%86%E5%8D%8F%E8%AE%AE)

[snmpd.conf – configuration file for the Net-SNMP agent” (man page) - 此頁對 view、include／exclude、OID 子樹等指令有詳細說明](https://www.net-snmp.org/docs/man/snmpd.conf.html)

[“snmpd.examples(5) – example configuration for the Net-SNMP agent” (openSUSE 手冊頁) - 提供多個實例，包含 view-based 權限控制的範例。](https://manpages.opensuse.org/Tumbleweed/net-snmp/snmpd.examples.5.en.html)

[IBM 文件 “Configuring access control using View-Based Access Control” - 非專門針對 Net-SNMP，但其講解了 SNMP 的 View／Access Control 機制](https://www.ibm.com/docs/en/linux-on-systems?topic=s-access-control)

[LibreNMS 筆記（監控端安裝、nginx / Docker 擴充監控）](LibreNMS(開源網路裝置服務監控系統).md)

# 安裝

```bash
# Ubuntu / Debian
sudo apt install -y snmpd snmp

# CentOS / RHEL
sudo dnf install -y net-snmp net-snmp-utils      # CentOS 7 用 yum
```

```bash
sudo systemctl enable --now snmpd
```

# 配置文檔

設定檔：`/etc/snmp/snmpd.conf`。以下的監控主機（LibreNMS）IP 以 `203.0.113.25` 為例，community 以 `<COMMUNITY>` 表示。

- community 等同密碼：不要用預設的 `public` / `private`，改用隨機字串。
- 只允許監控主機的 IP，**不要寫 `default`**（`default` = 任何來源都能查）。

改完重啟：

```bash
sudo systemctl restart snmpd
```

## Ubuntu / Debian（rocommunity 寫法）

```conf
# 1. 註解掉只聽本機的設定
#agentAddress  127.0.0.1,[::1]

# 2. 改成對外監聽 UDP 161（IPv6 只聽本機）
agentAddress udp:161,udp6:[::1]:161

# 3. 可查詢的 OID 範圍（.1 = 全部；只要基本資訊用 .1.3.6.1.2.1.1）
view   systemonly  included   .1

# 4. 唯讀 community，只允許監控主機
rocommunity <COMMUNITY>  203.0.113.25/32  -V systemonly
```

## CentOS / RHEL（com2sec 寫法）

```conf
# 1. 註解掉預設設定
#com2sec notConfigUser  default       public
#access  notConfigGroup ""      any       noauth    exact  systemview none none

# 2. 只允許監控主機，使用 <COMMUNITY>
com2sec notConfigUser  203.0.113.25/32   <COMMUNITY>
access  notConfigGroup ""      any       noauth    exact  all none none

# 3. 取消註解（view all 讓上面的 access 能看全部 OID；disk 監控根目錄）
view all    included  .1                               80
disk / 10000
```

## 防火牆

只對監控主機開放 UDP 161（ICMP 讓 LibreNMS 能 ping 判斷存活）：

```
Linode Cloud Firewall → Inbound Rule
Protocol:    UDP
Ports:       161
IP/Netmask:  203.0.113.25/32
```

```bash
sudo iptables -A INPUT -s 203.0.113.25/32 -p udp --dport 161 -j ACCEPT
sudo iptables -A INPUT -s 203.0.113.25/32 -p icmp -j ACCEPT
```

# 指令

```bash
# 本機測試
snmpwalk -v2c -c '<COMMUNITY>' localhost system

# 從監控主機測試（203.0.113.10 = 被監控主機）
snmpwalk -v2c -c '<COMMUNITY>' 203.0.113.10 system

# 確認 snmpd 監聽的位址與 port
sudo ss -ulnp | grep 161
```

# 說明

## view 與 OID 範圍

```
view   systemonly  included   .1.3.6.1.2.1.1
```

| 欄位 | 說明 |
|---|---|
| `view` | 定義一個可查詢的 OID 範圍 |
| `systemonly` | view 名稱（自訂，例如 `limited`、`sysview`） |
| `included` | 包含該範圍（相對於 `excluded`） |
| `.1.3.6.1.2.1.1` | OID 範圍；`.1` = 整棵 MIB 樹 |

`.1.3.6.1.2.1.1` 是 MIB-2 的 system 群組，只含 `sysDescr`、`sysObjectID`、`sysUpTime`、`sysContact`、`sysName`、`sysLocation`、`sysServices`。LibreNMS 要收 CPU、記憶體、磁碟、流量等資料時，view 要用 `.1`。

# 例外狀況

## Ubuntu 無法 listen udp:161

改用 TCP 監聽，監控端也要改用 TCP 查詢：

```conf
agentAddress tcp:161,udp6:[::1]:161
```

```bash
snmpwalk -v2c -c '<COMMUNITY>' tcp:203.0.113.10:161 system
```

- 防火牆規則也要改成 TCP 161。
