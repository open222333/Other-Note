# LibreNMS(開源網路裝置服務監控系統)

```
LibreNMS 是開源的網路與服務監控系統（PHP + MariaDB），透過 SNMP 向被監控主機收集資料：
全 Web 化操作介面、裝置連線狀態、效能與流量記錄、服務狀態檢查、多種警報通知、支援 Nagios Plugin、多種身分驗證。
本篇是監控端（Server，Docker 部署）與 LibreNMS 專用的擴充監控（nginx、Docker）；
被監控端 snmpd 的安裝與設定見 SNMP 筆記。
```

## 目錄

- [LibreNMS(開源網路裝置服務監控系統)](#librenms開源網路裝置服務監控系統)
  - [目錄](#目錄)
  - [參考資料](#參考資料)
    - [教學相關](#教學相關)
- [安裝](#安裝)
  - [Server 端（Docker）](#server-端docker)
- [配置文檔](#配置文檔)
  - [docker-compose.yml](#docker-composeyml)
- [Client 端擴充監控（extend）](#client-端擴充監控extend)
  - [監控 nginx](#監控-nginx)
  - [監控 Docker](#監控-docker)
- [例外狀況](#例外狀況)
  - [nginx 擴充抓不到資料（localhost 解析到 IPv6）](#nginx-擴充抓不到資料localhost-解析到-ipv6)

## 參考資料

[LibreNMS 官方網站](https://www.librenms.org/)

[LibreNMS docker- github](https://github.com/librenms/docker)

[LibreNMS Docs 文檔](https://docs.librenms.org/)

[LibreNMS Applications（nginx、Docker 等擴充監控）](https://docs.librenms.org/Extensions/Applications/)

[librenms-agent（擴充腳本）](https://github.com/librenms/librenms-agent)

[LibreNMS Community 論壇](https://community.librenms.org/)

[SNMP 筆記（被監控端 snmpd 安裝、設定、防火牆）](SNMP_Simple_Network_Management_Protocol(簡單網路管理協定).md)

[Docker 筆記（安裝 Docker）](<../../../00_其他(工具_應用程式_網站)/DevOps(Development和Operations的組合詞)/Docker(開放平臺軟體)/Docker_筆記.md>)

### 教學相關

[開源網路裝置服務監控系統](https://www.jason.tools/%E9%96%8B%E6%BA%90%E7%B6%B2%E8%B7%AF%E8%A3%9D%E7%BD%AE%E6%9C%8D%E5%8B%99%E7%9B%A3%E6%8E%A7%E7%B3%BB%E7%B5%B1)

# 安裝

## Server 端（Docker）

先安裝 Docker 與 Docker Compose（見 Docker 筆記），再用官方 repo 的 compose 範例：

```bash
git clone https://github.com/librenms/docker.git docker-librenms
cd docker-librenms/examples/compose

vim .env                 # 改 TZ、PUID / PGID、MYSQL_PASSWORD
vim librenms.env         # 視需要調整
vim msmtpd.env           # 寄信設定（警報通知用）

docker compose up -d
docker compose ps
```

`.env` 重點：

```bash
TZ=Asia/Taipei
MYSQL_PASSWORD=$LIBRENMS_DB_PASSWORD     # 換成自己的密碼，.env 不要進版控
APP_DEBUG=false                          # 排錯時才改 true
```

- 使用官方 image（`librenms/librenms`），不需要 `docker buildx bake` 自己 build。
- 啟動後開 `http://<監控主機>:8000` 建立管理員帳號，再到 **Devices → Add Device** 填被監控主機 IP 與 SNMP community。

# 配置文檔

## docker-compose.yml

官方範例已可直接使用；要自訂時，同一個 image 的四個服務（主程式、dispatcher、syslog-ng、snmptrapd）用 YAML anchor 共用設定：

```yml
x-librenms: &librenms
  image: librenms/librenms:latest
  cap_add: [NET_ADMIN, NET_RAW]
  env_file: ./librenms.env
  volumes:
    - ./librenms:/data
  restart: always

x-librenms-env: &librenms-env
  TZ: ${TZ}
  PUID: ${PUID}
  PGID: ${PGID}
  DB_HOST: db
  DB_NAME: ${MYSQL_DATABASE}
  DB_USER: ${MYSQL_USER}
  DB_PASSWORD: ${MYSQL_PASSWORD}
  DB_TIMEOUT: 60
  APP_DEBUG: ${APP_DEBUG}

services:
  db:
    image: mariadb:10.5                     # 沿用既有部署版本；升級 MariaDB 前先備份 ./db
    container_name: librenms_db
    command:
      - mysqld
      - --innodb-file-per-table=1
      - --lower-case-table-names=0
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
    volumes:
      - ./db:/var/lib/mysql
    environment:
      TZ: ${TZ}
      MYSQL_RANDOM_ROOT_PASSWORD: "yes"     # 不要用 MYSQL_ALLOW_EMPTY_PASSWORD
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    restart: always

  redis:
    image: redis:5.0-alpine
    container_name: librenms_redis
    environment:
      TZ: ${TZ}
    restart: always

  msmtpd:
    image: crazymax/msmtpd:latest
    container_name: librenms_msmtpd
    env_file: ./msmtpd.env
    restart: always

  librenms:
    <<: *librenms
    container_name: librenms
    hostname: librenms
    ports:
      - "8000:8000"                          # Web 介面
    depends_on: [db, redis, msmtpd]
    environment:
      <<: *librenms-env

  dispatcher:                                # 輪詢（polling）排程
    <<: *librenms
    container_name: librenms_dispatcher
    hostname: librenms-dispatcher
    depends_on: [librenms, redis]
    volumes:
      - ./librenms:/data
      - ./rrd:/opt/librenms/rrd
    environment:
      <<: *librenms-env
      DISPATCHER_NODE_ID: dispatcher1
      SIDECAR_DISPATCHER: 1

  syslogng:                                  # 接收 syslog
    <<: *librenms
    container_name: librenms_syslogng
    hostname: librenms-syslogng
    depends_on: [librenms, redis]
    ports:
      - "514:514/tcp"
      - "514:514/udp"
    environment:
      <<: *librenms-env
      SIDECAR_SYSLOGNG: 1

  snmptrapd:                                 # 接收 SNMP trap
    <<: *librenms
    container_name: librenms_snmptrapd
    hostname: librenms-snmptrapd
    depends_on: [librenms, redis]
    ports:
      - "162:162/tcp"
      - "162:162/udp"
    environment:
      <<: *librenms-env
      SIDECAR_SNMPTRAPD: 1
```

- 不需要 syslog / SNMP trap 時，可刪掉 `syslogng`、`snmptrapd` 兩個服務。
- `version:` 欄位在新版 Docker Compose 已廢棄，不用寫。

# Client 端擴充監控（extend）

被監控主機先依 SNMP 筆記裝好 snmpd，再加 LibreNMS 的擴充腳本。腳本放 `/etc/snmp/`，在 `snmpd.conf` 用 `extend` 登記，LibreNMS 下次輪詢會自動偵測（或到裝置 **Edit → Applications** 勾選）。

## 監控 nginx

1. nginx 開啟 `stub_status`（只允許本機）：

```nginx
location /nginx-status {
    stub_status on;
    access_log off;
    allow 127.0.0.1;
    allow ::1;
    deny all;
}
```

2. 下載腳本並登記：

```bash
sudo wget https://raw.githubusercontent.com/librenms/librenms-agent/master/snmp/nginx -O /etc/snmp/nginx
sudo chmod +x /etc/snmp/nginx
grep -q "extend nginx" /etc/snmp/snmpd.conf || echo "extend nginx /etc/snmp/nginx" | sudo tee -a /etc/snmp/snmpd.conf
sudo systemctl restart snmpd

/etc/snmp/nginx          # 測試：要輸出數字，不是錯誤訊息
```

- 抓不到資料時見例外狀況「nginx 擴充抓不到資料」。

## 監控 Docker

```bash
# 1. 主機名稱要能解析（docker-stats.py 需要），已存在就不重複加
grep -q "$(hostname)" /etc/hosts || echo "127.0.0.1 $(hostname)" | sudo tee -a /etc/hosts

# 2. 相依套件
sudo apt update && sudo apt install -y python3-pip python3-dateutil     # Ubuntu / Debian
sudo dnf install -y python3-pip python3-dateutil                         # CentOS / RHEL

# 3. 下載腳本並登記
sudo wget https://github.com/librenms/librenms-agent/raw/master/snmp/docker-stats.py -O /etc/snmp/docker-stats.py
sudo chmod +x /etc/snmp/docker-stats.py
grep -q "extend docker" /etc/snmp/snmpd.conf || echo "extend docker /etc/snmp/docker-stats.py" | sudo tee -a /etc/snmp/snmpd.conf

# 4. Ubuntu / Debian：snmpd 以 Debian-snmp（或 snmp）身分執行，要能讀 Docker
sudo usermod -aG docker Debian-snmp 2>/dev/null || sudo usermod -aG docker snmp

sudo systemctl restart snmpd

# 5. 測試（以 snmpd 的身分執行）
sudo -u Debian-snmp /etc/snmp/docker-stats.py || sudo -u snmp /etc/snmp/docker-stats.py
```

- CentOS / RHEL 的 snmpd 預設以 root 執行，不用第 4 步，直接執行 `/etc/snmp/docker-stats.py` 測試。
- 加入 `docker` 群組等同給 root 權限，snmpd 主機要確實限制 SNMP 來源 IP。

# 例外狀況

## nginx 擴充抓不到資料（localhost 解析到 IPv6）

- 原因：腳本連 `http://localhost/nginx-status`；`/etc/hosts` 有 `::1 localhost` 時，`localhost` 可能解析成 IPv6，nginx 沒有 listen IPv6 就連不到。
- 確認：

```bash
getent hosts localhost
curl -s http://localhost/nginx-status
curl -s http://127.0.0.1/nginx-status
```

- 解法（擇一）：
  - nginx 加 `listen [::1]:80;`（只聽 IPv6 本機）。
  - 從 `/etc/hosts` 的 `::1` 那行移除 `localhost` 別名（保留 `ip6-localhost`）。
