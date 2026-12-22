# Linux 工具 OpenSSL OpenSSH(連線、密鑰)

```
OpenSSL / OpenSSH：金鑰與憑證產生、ssh / scp / ssh-copy-id / sshpass 連線與傳檔。
```

> 適用版本：部分內容以 CentOS 7 撰寫（已停止維護），新版系統的套件名稱與指令可能不同

## 目錄

- [Linux 工具 OpenSSL OpenSSH(連線、密鑰)](#linux-工具-openssl-openssh連線密鑰)
  - [目錄](#目錄)
  - [參考資料](#參考資料)
    - [指令相關](#指令相關)
    - [憑證相關](#憑證相關)
    - [設定檔相關](#設定檔相關)
    - [深入學習相關](#深入學習相關)
    - [範例相關](#範例相關)
    - [例外相關](#例外相關)
- [安裝](#安裝)
  - [CentOS7](#centos7)
- [指令](#指令)
  - [openssl 指令](#openssl-指令)
    - [生成密鑰](#生成密鑰)
  - [ssh指令](#ssh指令)
  - [scp指令 (傳遞檔案)](#scp指令-傳遞檔案)
    - [rsync 與 scp 區別](#rsync-與-scp-區別)
  - [ssh-copy-id 指令](#ssh-copy-id-指令)
  - [sshpass(傳送密碼)](#sshpass傳送密碼)
- [常用](#常用)
  - [ssh\_config(紀錄主機連線資訊)](#ssh_config紀錄主機連線資訊)
    - [常用建立連線設定步驟](#常用建立連線設定步驟)
  - [公鑰(.pub 文件)傳送到另一個電腦使用](#公鑰pub-文件傳送到另一個電腦使用)
  - [連線設定1](#連線設定1)
  - [腳本 自動化生成 SSH 密鑰對並配置 SSH 連接](#腳本-自動化生成-ssh-密鑰對並配置-ssh-連接)
  - [改用金鑰登入並關閉密碼登入](#改用金鑰登入並關閉密碼登入)
  - [排查 SSH 金鑰認證未生效（某主機仍要求密碼）](#排查-ssh-金鑰認證未生效某主機仍要求密碼)
  - [排查 SSH 暴力破解（大量密碼登入失敗）](#排查-ssh-暴力破解大量密碼登入失敗)
    - [關閉密碼登入](#關閉密碼登入)

## 參考資料

[Using OpenSSL s_client commands to test SSL connectivity](https://docs.pingidentity.com/bundle/solution-guides/page/iqs1569423823079.html)

[OpenSSL commands](https://www.openssl.org/docs/man3.0/man1/)

[age 筆記（用 SSH 公鑰或 age 金鑰加密檔案）](../Linux_加密/Linux_工具_age(檔案公鑰加密).md)

[OpenSSH Manual Pages](https://www.openssh.com/manual.html)

[openssl-rand, rand - generate pseudo-random bytes](https://www.openssl.org/docs/man1.0.2/man1/openssl-rand.html)

### 指令相關

[ssh(1) - Linux man page](https://linux.die.net/man/1/ssh)

[scp(1) - Linux man page](https://linux.die.net/man/1/scp)

[sshpass(1) - Linux man page](https://linux.die.net/man/1/sshpass)

[ssh-keygen(1) — Linux manual page](https://man7.org/linux/man-pages/man1/ssh-keygen.1.html)

[ssh-copy-id - Man Page](https://www.mankier.com/1/ssh-copy-id)

### 憑證相關

[Certificate Decoder - 查看憑證資訊(日期)](https://www.sslshopper.com/certificate-decoder.html)

### 設定檔相關

[ssh ssh_config — OpenSSH 客戶端配置文件](https://man.openbsd.org/OpenBSD-current/man5/ssh_config.5)

[ssh ssh_config — OpenSSH 客戶端配置文件](https://linux.die.net/man/5/ssh_config)

[增進 SSH 使用效率 - ssh_config](https://chusiang.gitbooks.io/working-on-gnu-linux/content/20.ssh_config.html)

### 深入學習相關

[How does `scp` differ from `rsync`? - `scp` 與 `rsync` 有何不同？](https://stackoverflow.com/questions/20244585/how-does-scp-differ-from-rsync)

### 範例相關

[Automated ssh-keygen without passphrase - 自動生成不要passphrase,相同檔名處理](https://unix.stackexchange.com/questions/69314/automated-ssh-keygen-without-passphrase-how)

[ssh 跳過第一次指紋確認](https://stackoverflow.com/questions/21383806/how-can-i-force-ssh-to-accept-a-new-host-fingerprint-from-the-command-line)

### 例外相關

[SSH Key: “Permissions 0644 for 'id_rsa.pub' are too open.” on mac - SSH 金鑰：id_rsa.pub 的權限 0644 過於開放。 蘋果電腦](https://stackoverflow.com/questions/29933918/ssh-key-permissions-0644-for-id-rsa-pub-are-too-open-on-mac)

[How to disable strict host key checking in ssh?](https://askubuntu.com/questions/87449/how-to-disable-strict-host-key-checking-in-ssh)

ssh 連線都會存機器 host identify 機器在更新時會 host identify 會變

# 安裝

## CentOS7

```bash
yum install -y sshpass
```

# 指令

## openssl 指令

```bash
# 查看版本
openssl version

# 查看憑證資訊（日期、Subject、Issuer 等）
openssl x509 -in certificate.crt -text -noout

# 測試 SSL/TLS 連線
openssl s_client -connect host:443

# 產生隨機 hex 字串（32 bytes）
openssl rand -hex 32

# 產生隨機 base64 字串（32 bytes）
openssl rand -base64 32
```

### 生成密鑰

```bash
# syntax
openssl rand [-out file] [-rand file(s)] [-base64] [-hex] num

# 產生 16 bytes 二進制 key 並寫入檔案
openssl rand 16 > /path/to/key.key

# 生成 RSA 私鑰（2048 bits）
openssl genrsa -out private.key 2048

# 從私鑰提取公鑰
openssl rsa -in private.key -pubout -out public.key

# SSH RSA 密鑰（4096 bits）
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -C "your@email.com"

# SSH Ed25519 密鑰（推薦，速度快、安全性高）
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C "your@email.com"
```

## ssh指令

```bash
# -L 指定將本地（客戶端）主機上的給定端口轉發到遠程端的給定主機和端口
ssh username@host_ip:port -fN -L [bind_address:]port:host:hostport
	-1：強制使用ssh協議版本1
	-2：強制使用ssh協議版本2
	-4：強制使用IPv4地址
	-6：強制使用IPv6地址
	-A：開啟認證代理連接轉發功能
	-a：關閉認證代理連接轉發功能
	-b：使用本機指定地址作為對應連接的源ip地址
	-C：請求壓縮所有數據
	-c：選擇所加密的密碼型式（blowfish|3des 預設是3des）
	-e：設定跳脫字符
	-F：指定ssh指令的配置文件
	-f：後台執行ssh指令
	-g：允許遠程主機連接主機的轉發端口
	-i：指定身份文件（預設是在使用者的家目錄中的.ssh/identity）
	-l：指定連接遠程服務器登錄用戶名
	-N：不執行遠程指令
	-n：重定向stdin 到/dev/null
	-o：指定配置選項
	-p：指定遠程服務器上的端口（默認22）
	-P：使用非特定的port 去對外聯機（注意這個選項會關掉RhostsAuthentication 和RhostsRSAAuthentication）
	-q：靜默模式
	-T：禁止分配偽終端
	-t：強製配置pseudo-tty
	-v：打印更詳細信息
	-X：開啟X11轉發功能
	-x：關閉X11轉發功能
	-y：開啟信任X11轉發功能
	-L listen-port:host:port 指派本地的port 到達端機器地址上的port

ssh-keygen
	-m PEM 將金鑰格式設定為 PEM
	-t rsa 要建立的金鑰類型，在此案例中採用 RSA 格式
	-b 4096 金鑰中的位元數，在此案例中為 4096
	-C "azureuser@myserver" 附加至公開金鑰檔案結尾以便輕鬆識別的註解。 通常會以電子郵件地址作為註解，但您可以使用任何最適合您的基礎結構的項目。
	-f ~/.ssh/mykeys/myprivatekey 私密金鑰檔案的檔案名稱 (如果選擇不使用預設名稱)。 加上 .pub 的對應公開金鑰檔案會產生在相同的目錄中。 此目錄必須已存在。
	-N mypassphrase = 用來存取私密金鑰檔案的其他複雜密碼。

# Remove old key
ssh-keygen -R $target_host

# Add the new key
ssh-keyscan $target_host >> ~/.ssh/known_hosts
```

## scp指令 (傳遞檔案)

```bash
### 指令 scp  ###
scp [帳號@來源主機]:來源檔案 [帳號@目的主機]:目的檔案

# 複製目錄 -r 參數
scp -r /path/folder1 myuser@192.168.0.1:/path/folder2

# 保留檔案時間與權限 -p 參數
scp -p /path/file1 myuser@192.168.0.1:/path/file2

# 將資料壓縮之後再傳送，減少網路頻寬的使用量 -C 參數
scp -C /path/file1 myuser@192.168.0.1:/path/file2

# 限制傳輸速度 -l 指定可用的網路頻寬上限值（單位為 Kbit/s）：
scp -l 400 /path/file1 myuser@192.168.0.1:/path/file2

# 使用 2222 連接埠 -P
scp -P 2222 /path/file1 myuser@192.168.0.1:/path/file2

# 使用 IPv4 -4
scp -4 /path/file1 myuser@192.168.0.1:/path/file2

# 使用 IPv6 -6
scp -6 /path/file1 myuser@192.168.0.1:/path/file2
```

### rsync 與 scp 區別

```
主要區別在於它們複製文件的方式。

scp基本上讀取源文件並將其寫入目標。它在本地或通過網絡執行簡單的線性複制。

rsync還可以在本地或通過網絡複製文件。但它採用特殊的增量傳輸算法和一些優化來使操作更快。考慮通話。

rsync有大量的命令行選項，允許用戶微調其行為。它支持複雜的過濾規則，以批處理模式、守護模式等方式運行，scp只有幾個開關。
```

## ssh-copy-id 指令

```bash
# 複製公鑰至遠端主機（自動寫入 ~/.ssh/authorized_keys）
ssh-copy-id user@host

# 指定公鑰檔案
ssh-copy-id -i ~/.ssh/id_rsa.pub user@host

# 指定連接埠
ssh-copy-id -i ~/.ssh/id_rsa.pub -p 2222 user@host
```

## sshpass(傳送密碼)

```bash
# 用 sshpass 傳送密碼 123qwe，ssh 登入 kvm7.deyu.wang 在目錄 /root 下產生一個檔案 abc 內容為 aaaa。 遠端連線時目錄 .ssh 中有一個檔案 known_hosts 會記錄曾經連線過的信任主機，若連線主機重新安裝或更換 ip，其 host key 不同，ssh 會產生警告訊息，要求確認並刪除在 known_hosts 中的記錄，才能連線。選項 -o StrictHostKeyChecking=no 就是不進行 host key 的檢查，以避免此中斷程式的動作
sshpass -p123qwe ssh -o StrictHostKeyChecking=no kvm7.deyu.wang "echo aaaa > /root/abc"

# 遠程創建文件file
sshpass -p 123456 ssh admin@1.1.1.1 "touch file"
# 把本地文件file1傳入遠程機器1.1.1.2上的用戶目錄下
sshpass -p 123456 scp file1 admin@1.1.1.2:~

rsync -av -e "sshpass -p123qwe ssh" b.txt kvm7.deyu.wang:
```

```Ruby
=begin
sshpass.rb 是一個 Ruby 語言編寫的工具，用於通過 SSH 密碼自動登錄遠程服務器。
它的作用是簡化在腳本或命令行中通過 SSH 登錄的過程，特別是當需要自動化執行需要 SSH 登錄的任務時。

這個工具的原理是使用 sshpass 命令來將密碼傳遞給 SSH 客戶端，從而實現自動登錄遠程服務器。
通過 sshpass.rb，可以在 Ruby 程式中方便地使用 SSH 登錄功能，而不需要手動輸入密碼。
=end
require 'sshpass'

host = 'example.com'
user = 'username'
password = 'your_password'
command = 'ls -l'

# 使用 sshpass.rb 登錄遠程主機並執行命令
output = SSHPass.run(host, user, password, command)

puts "Command output:"
puts output
```

# 常用

## ssh_config(紀錄主機連線資訊)

```bash
# 編輯設定
vim ~/.ssh/config

# - master
Host            master                # 代號
Hostname        192.168.11.24        # IP or Domain name
Port            2222                # 指定埠口
User            jonny                # 使用者名稱
identityfile    ~/.ssh/id_rsa_24    # 指定金鑰

# - slave
Host            slave                # 代號
Hostname        192.168.11.25        # IP or Domain name
Port            2223                # 指定埠口
User            jonny                # 使用者名稱
identityfile    ~/.ssh/id_rsa_25    # 指定金鑰

# 使用代號進行連線
ssh slave
sftp


# 另一種格式
Host ssh-jp-manager
    User root
    HostName 192.168.11.25
    Port 22
    ServerAliveInterval 60
    IdentityFile ~/.ssh/id_rsa

Host test1
	User            root
	HostName        192.168.11.1
	ServerAliveInterval     60
	IdentityFile	 ~/.ssh/test1
Host test2
	User            root
	HostName        192.168.11.2
	ServerAliveInterval     60
	IdentityFile     ~/.ssh/test2
Host test3
	User            user
	HostName        192.168.11.3
	ServerAliveInterval     60
	IdentityFile     ~/.ssh/test3
```

`背景建立 連線通道`

建立 SSH 隧道，將來自本地端口的流量通過 SSH 連接轉發到遠程主機

user@host: 這是用於指定 SSH 連接的目標主機的用戶名和主機地址。
user 是目標主機上的用戶名，host 是目標主機的 IP 地址或主機名。

-fN: 這是兩個選項的組合。
-f 表示在背景運行 SSH 連接，並且不會打開 shell。
-N 表示不執行任何命令，僅用於轉發端口。

-L 127.0.0.1:port:host_ip:port:
這是用於定義本地端口轉發的選項。
這告訴 SSH 在本地主機的 127.0.0.1 地址的 port 端口上監聽，並將來自該端口的流量轉發到遠程主機的 host_ip 地址的 port 端口上。

```bash
ssh user@host -fN -L 127.0.0.1:port:host_ip:port
```

### 常用建立連線設定步驟

```bash
ssh-keygen -f ~/.ssh/$hostname

# 複製公鑰
ssh-copy-id -i ~/.ssh/$hostname.pub $user@$host

# 測試
ssh -i ~/.ssh/$hostname $user@$host "echo ok"

# 編輯 填入資料
vim ~/.ssh/config

Host $hostname
		User            $user
		HostName        $host
		ServerAliveInterval     60
		IdentityFile     ~/.ssh/$hostname
```

## 公鑰(.pub 文件)傳送到另一個電腦使用

將 SSH 公鑰文件（即 .pub 文件）添加到目標服務器或系統的授權文件中

若還沒有訪問目標服務器，請使用 SSH 登錄到該服務器。

```bash
ssh username@hostname
```

創建 SSH 授權文件：

在目標服務器上，創建 .ssh 目錄（如果不存在），然後創建 authorized_keys 文件用於存儲授權的公鑰。

```bash
mkdir -p ~/.ssh
touch ~/.ssh/authorized_keys
```

將公鑰添加到授權文件中：

打開 authorized_keys 文件，將公鑰（即 .pub 文件的內容）添加到這個文件中。

可以使用文本編輯器（如 nano 或 vim）來編輯文件：

```bash
nano ~/.ssh/authorized_keys
```

設置授權文件的權限：

確保 authorized_keys 文件的權限設置正確，只有擁有者可以讀取和寫入，其他用戶無權限。

```bash
chmod 600 ~/.ssh/authorized_keys
```

## 連線設定1

```bash
### 使用ssh key連線設定 ###

# Linux 伺服器的部份，如果要提高安全性
vim /etc/ssh/sshd_config

# 修改以下的設定
# 停用密碼認證的登入方式
# PasswordAuthentication no
# 只允許金鑰認證
# PubkeyAuthentication yes

# 重啟
/etc/init.d/sshd restart

### 上傳金鑰的方法 ###

# 複製公鑰 到Linux伺服器上的 ~/.ssh/authorized_keys
ssh user@host 'mkdir -p ~/.ssh; cat >> ~/.ssh/authorized_keys' <  /home/username/.ssh/key.pub

# 複製公鑰
ssh-copy-id -i ~/.ssh/key.pub user@host

# 測試
ssh -i ~/.ssh/key user@host "echo ok"

# 測試遠程檔案是否存在
ssh $ssh_host test -e $file
ssh root@203.0.113.30 test -e /var/myapp/uploads/UP-xxxx/UP-xxxx.mp4

# chmod u=rw,go= file
# 對file的所有者設定讀寫權限，清空該使用者群組和其他使用者對file的所有權限（空格代表無權限）
chmod -R go= ~/.ssh

### 設定ssh-agent 改善每次登入都要輸入Passphrase ###
# 第一種
# 首先啟動ssh-agent
eval ssh-agent -s

# 將私鑰給ssh-agent來保管 使用ssh-add來指定金鑰。再輸入產生金鑰時所設定的Passphrase。
eval `ssh-agent -s`
ssh-add
# Enter passphrase for /root/.ssh/id_rsa:  #輸入Passphrase密碼

# 第二種
vim /root/.bash_profile

SSH_ENV=$HOME/.ssh/environment
function start_agent {
     echo "Initialising new SSH agent..."
     /usr/bin/ssh-agent | sed 's/^echo/#echo/' > ${SSH_ENV}
     echo succeeded
     chmod 600 ${SSH_ENV}
     . ${SSH_ENV} > /dev/null
     /usr/bin/ssh-add;
}
# Source SSH settings, if applicable
if [ -f "${SSH_ENV}" ]; then
     . ${SSH_ENV} > /dev/null
     #ps ${SSH_AGENT_PID} doesn't work under cywgin
     ps -ef | grep ${SSH_AGENT_PID} | grep ssh-agent$ > /dev/null || {
         start_agent;
     }
else
     start_agent;
fi



### ssh 遠端設定 ###
vim /etc/sshd/sshd_config
	# shh 使用port
	# Port 22
	# 限制root使用ssh登入
	# PermitRootLogin no
	# 使用密碼登入
	# PasswordAuthentication

# 設定固定ip 設定檔位置
vim /etc/sysconfig/network-scripts/ifcfg-eth0
	# DEVICE=網卡的代號
	# BOOTPROTO=是否使用 dhcp
	# HWADDR=是否加入網卡卡號(MAC)
	# IPADDR=IP位址
	# NETMASK=子網路遮罩
	# ONBOOT=要不要預設啟動此介面
	# GATEWAY=通訊閘

# 主機名稱 設定檔位置
vim /etc/sysconfig/network
	# NETWORKING=要不要有網路
	# NETWORKING_IPV6=支援IPv6否？
	# HOSTNAME=你的主機名

# DNS IP 設定檔位置
vim /etc/resolv.conf
    # nameserver DNS的IP
	# 私有 IP 對應的主機名稱 設定檔位置 /etc/hosts
	# 私有IP 主機名稱 別名

# 重新啟動整個網路的參數 很快的恢復系統預設的參數值。
/etc/init.d/network restart

# 啟動或者是關閉某張網路介面。
ifup eth0 (ifdown eth0)

# 啟動ssh服務
/etc/init.d/sshd restart
netstat -tlnp | grep ssh

# 防火牆設定
# 查看
firewall-cmd --zone=public --list-all
# 對外開放 6379 port
firewall-cmd --zone=public --add-port=6379/tcp --permanent
	# --permanent 指定為永久設定，否則在 firewalld 重啟或是重新讀取設定，就會失效
# 重新讀取 firewall 設定
firewall-cmd --reload


# If you want to decode certificates on your own computer, run this OpenSSL command:
# 解碼證書
openssl x509 -in certificate.crt -text -noout
```

## 腳本 自動化生成 SSH 密鑰對並配置 SSH 連接

```
生成 SSH 密鑰對，文件名為 ~/.ssh/$host_name。
將生成的公鑰複製到指定的遠程主機。
在本地的 SSH 配置文件 ~/.ssh/config 中添加配置條目。
```

setup_ssh.sh

```bash
#!/bin/bash

# 檢查是否提供了主機名和 IP
if [ -z "$1" ] || [ -z "$2" ]; then
  echo "Usage: $0 <host_name> <host_ip>"
  exit 1
fi

host_name=$1
host_ip=$2

# 生成 SSH 密鑰對
ssh-keygen -f ~/.ssh/$host_name -N ""

# 複製公鑰到遠程主機
ssh-copy-id -i ~/.ssh/$host_name.pub root@$host_ip

# 更新 SSH 配置文件
echo -e "\nHost $host_name\n    User root\n    HostName $host_ip\n    ServerAliveInterval 60\n    IdentityFile ~/.ssh/$host_name" >> ~/.ssh/config

echo "SSH configuration for $host_name ($host_ip) has been set up."
```

使腳本可執行

```sh
chmod +x setup_ssh.sh
```

執行腳本並提供主機名和 IP 地址

```bash
./setup_ssh.sh jp-elasticsearch-dev 172.0.0.1
```

## 改用金鑰登入並關閉密碼登入

以 Ubuntu / Debian 為例。設定過程中**保持目前的 SSH 連線不要關**，新連線確認能用 key 登入後再離開，以免把自己鎖在外面；也先確認主機商後台有網頁主控台（Console）可救援。

**1. 產生 key（本機，已有可跳過）**

```bash
# 預設檔名 ~/.ssh/id_ed25519，ssh 會自動使用
ssh-keygen -t ed25519

# 或指定檔名（一台主機一把 key 時常用），之後要用 -i 或 ~/.ssh/config 指定
ssh-keygen -t ed25519 -f ~/.ssh/myserver
```

**2. 公鑰放上伺服器（本機）**

```bash
ssh-copy-id user@203.0.113.10
ssh-copy-id -i ~/.ssh/myserver.pub user@203.0.113.10    # 指定檔名的 key
```

Windows 沒有 `ssh-copy-id`：把 `.pub` 內容貼到伺服器的 `~/.ssh/authorized_keys`（一把 key 一行），再在伺服器上設定權限：

```bash
chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys
```

**3. 確認 key 可以登入（本機）**

停用密碼、只用 key 測試，成功登入才繼續：

```bash
ssh -o PasswordAuthentication=no -o KbdInteractiveAuthentication=no user@203.0.113.10
```

**4. 關閉密碼登入（伺服器）**

```bash
sudo tee /etc/ssh/sshd_config.d/00-key-only.conf <<'EOF'
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password
EOF
```

- 檔名用 `00-` 開頭：sshd 對同一參數採用**先讀到的值**，雲端主機常有 `50-cloud-init.conf` 設 `PasswordAuthentication yes`，用 `00-` 才能優先於它（Ubuntu 的 `sshd_config` 預設會 `Include /etc/ssh/sshd_config.d/*.conf`）。
- `prohibit-password` = root 只能用 key 登入；要完全禁止 root 登入改成 `no`，但要先確認有其他能用 key 登入且具 sudo 權限的帳號。

**5. 檢查語法並重新載入（伺服器）**

```bash
sudo sshd -t && sudo systemctl reload ssh
```

- `sshd -t` 檢查設定檔語法，有錯就停在這裡，不會繼續載入。
- `systemctl reload ssh` 讓執行中的 sshd 重新讀設定，**不中斷現有連線**。
- sshd 只在啟動或重新載入時讀設定檔，之後每次改 `/etc/ssh/sshd_config` 或 `/etc/ssh/sshd_config.d/` 都要再執行一次；重開機會自動讀新設定。
- RHEL / Rocky / CentOS 的服務名稱是 `sshd`（`systemctl reload sshd`、`journalctl -u sshd`）。

**6. 驗證**

```bash
# 伺服器：實際生效的設定
sudo sshd -T | grep -Ei '^(passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication|permitrootlogin)'

# 伺服器：確認有重新載入
sudo journalctl -u ssh -n 20 --no-pager
```

- `sshd -T` 應看到 `passwordauthentication no`、`kbdinteractiveauthentication no`；`permitrootlogin` 可能顯示 `without-password`，意思與 `prohibit-password` 相同。
- journalctl 看到 `Received SIGHUP; restarting.` 與 `Reloaded ssh.service`，且時間晚於修改設定檔的時間，就代表已套用。

本機開新視窗強制用密碼登入，出現 `Permission denied (publickey)` 代表密碼登入已關閉；最後再用 key 正常登入一次，成功後才關掉原本的連線：

```bash
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password,keyboard-interactive user@203.0.113.10
ssh user@203.0.113.10
```

> 私鑰務必備份。萬一遺失，只能透過主機商的 Console 救援。

## 排查 SSH 金鑰認證未生效（某主機仍要求密碼）

情境：多台主機中只有某一台 ssh 時仍要輸入密碼，其他主機不需要。

**排查步驟**

```bash
# 1. 確認本機 ~/.ssh/config 是否有為該主機指定 IdentityFile
cat ~/.ssh/config

# 2. 確認目標主機的 authorized_keys 是否有本機公鑰
cat ~/.ssh/authorized_keys

# 3. 若沒有，將公鑰複製過去
ssh-copy-id -i ~/.ssh/id_rsa.pub root@<host_ip>

# 4. 確認目標主機 SSH daemon 設定允許金鑰認證
grep -E 'PubkeyAuthentication|AuthorizedKeysFile' /etc/ssh/sshd_config
# 應為：PubkeyAuthentication yes
#       AuthorizedKeysFile .ssh/authorized_keys

# 5. 確認 authorized_keys 與 .ssh 目錄的權限
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

**用 vim 手動貼上公鑰**

直接複製 `.pub` 內容貼入 vim 不會有問題，但需注意：
- 每把 key 必須是**一行**，不可有換行
- 使用 `:set paste` 防止 vim 自動縮排干擾貼上內容

```bash
vim ~/.ssh/authorized_keys
# 在 vim 內先執行：
:set paste
# 貼上後執行：
:set nopaste
```

貼完後確認格式（每行應以 `ssh-rsa`、`ssh-ed25519` 等開頭）：

```bash
cat ~/.ssh/authorized_keys
```

## 排查 SSH 暴力破解（大量密碼登入失敗）

情境：對外主機開著 `PasswordAuthentication yes`，日誌出現大量 `Failed password`，需確認是否有人成功登入。

**案例（2026-10-12）**

- 24 小時內 7724 次密碼登入失敗，0 次密碼登入成功
- 7 天內成功登入皆為管理者 IP、用金鑰登入的 root
- 被猜最多的帳號：`root` 3468、`admin` 209、`ubuntu` 187、`user` 99、`deploy` 66
- 攻擊來源前幾名：`198.51.100.72`、`198.51.100.202`（各約 1460 次）、`198.51.100.191`、`192.0.2.145`、`192.0.2.103`

**檢查指令**

```bash
# 即時看登入失敗
journalctl -u ssh -f | grep --line-buffered "Failed password"

# 過去 24 小時失敗次數
journalctl -u ssh --since "24 hours ago" -o cat | grep -c "Failed password"

# 攻擊來源 IP 排行
journalctl -u ssh --since "24 hours ago" -o cat | grep "Failed password" | grep -oE "from [0-9.]+" | sort | uniq -c | sort -rn | head

# 成功登入紀錄（確認有沒有不是自己的）
journalctl -u ssh --since "7 days ago" -o cat | grep "Accepted"

# 目前登入中的使用者
who

# 查看 sshd 實際生效的認證設定
sshd -T | grep -E "permitrootlogin|passwordauthentication|pubkeyauthentication"
```

> CentOS / RHEL 的 unit 名稱是 `sshd`，改用 `journalctl -u sshd`。

**判讀**

| 設定 | 值 | 意思 |
|---|---|---|
| `permitrootlogin` | `yes` | root 可以登入 |
| `passwordauthentication` | `yes` | 可用密碼登入，因此持續被猜密碼 |
| `pubkeyauthentication` | `yes` | 可用金鑰登入 |

### 關閉密碼登入

已改用金鑰登入時，關閉密碼登入對自己無影響，可完全擋掉猜密碼攻擊。步驟見 [改用金鑰登入並關閉密碼登入](#改用金鑰登入並關閉密碼登入)。

進一步可加裝 Fail2Ban，自動封鎖反覆登入失敗的 IP，見 [Linux 工具 Fail2Ban(防止暴力破解攻擊)](<../Linux_防止暴力破解攻擊/Linux_工具_Fail2Ban(防止暴力破解攻擊).md>)。
