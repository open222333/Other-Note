# Linux 工具 tar(副檔名tar 壓縮工具)

```
tar是Unix和類Unix系統上的歸檔打包工具，可以將多個檔案合併為一個檔案，打包後的檔名亦為「tar」。
目前，tar檔案格式已經成為POSIX標準，最初是POSIX.1-1988，目前是POSIX.1-2001。

tar代表未壓縮的tar檔案。
已壓縮的tar檔案則附加資料壓縮格式的副檔名，如經過gzip壓縮後的tar檔案，副檔名為「.tar.gz」。
由於受到DOS8.3檔名格式的限制，常使用下列縮寫：

.tgz等價於.tar.gz
.tbz與tb2等價於.tar.bz2
.taz等價於.tar.Z
.tlz等價於.tar.lzma
.txz等價於.tar.xz
```

## 目錄

- [Linux 工具 tar(副檔名tar 壓縮工具)](#linux-工具-tar副檔名tar-壓縮工具)
	- [目錄](#目錄)
	- [參考資料](#參考資料)
		- [範例相關](#範例相關)
- [指令](#指令)
	- [打包大型備份（已壓縮的檔案不再壓縮）](#打包大型備份已壓縮的檔案不再壓縮)

## 參考資料

[tar(1) - Linux man page](https://linux.die.net/man/1/tar)

[tar(1) — Linux manual page](https://man7.org/linux/man-pages/man1/tar.1.html)

[tar wiki](https://zh.wikipedia.org/zh-tw/Tar)

[GNU Tar 官方網站](https://www.gnu.org/software/tar/)

### 範例相關

[[Linux] .tar .tar.gz 常用壓縮打包指令 (打包、壓縮、解壓縮)](https://richarlin.tw/blog/linux-tar/)

# 指令

```bash
tar 功能 選項 檔案
	# 功能
	# -c，--create 建立新的tar檔案
	# -x，--extract，--get 解開tar檔案
	# -t，--list 列出tar檔案中包含的檔案的資訊
	# -r，--append 附加新的檔案到tar檔案中
	# -u，--update 用已打包的檔案的較新版本更新tar檔案
	# -A，--catenate，--concatenate 將tar檔案作為一個整體追加到另一個tar檔案中
	# -d，--diff，--compare 將檔案系統里的檔案和tar檔案里的檔案進行比較
	# --delete 刪除tar檔案里的檔案。注意，這個功能不能用於已儲存在磁帶上的tar檔案！

	# 常用選項
	# -v，--verbose 列出每一步處理涉及的檔案的資訊，只用一個「v」時，僅列出檔名，使用兩個「v」時，列出權限、所有者、大小、時間、檔名等資訊。
	# -k，--keep-old-files 不覆蓋檔案系統上已有的檔案
	# -f，--file [主機名:]檔名 指定要處理的檔名。可以用「-」代表標準輸出或標準輸入。
	# -P，--absolute-names 使用絕對路徑
	# -j，--bzip2 呼叫bzip2執行壓縮或解壓縮。注意，由於部分老版本的tar使用-I實現本功能，因此，編寫指令碼時，最好使用--bzip2。
	# -J，--xz，--lzma 呼叫XZ Utils執行壓縮或解壓縮。依賴XZ Utils。
	# -z，--gzip，--gunzip，--ungzip 呼叫gzip執行壓縮或解壓縮
	# -Z，--compress，--uncompress 呼叫compress執行壓縮或解壓縮

# 列出home_backup.tar檔案里已被打包的檔案
tar -tf home_backup.tar

# 存取 tar 格式的套件名稱為「tar」，此格式僅進行打包，並沒有使用壓縮。
# 解包
tar -xvf File.tar
# 指定解壓出test.c這個檔案。 解壓過程中會自動建立home這個子目錄。
tar -xvf home_backup.tar home/test.c
# 在當前目錄下解壓home_back.tar
tar -xvf home_backup.tar

# 打包(無壓縮)
tar -cvf File.tar DirName
# 將/home目錄下的所有檔案打包入home_backup.tar檔案中
tar -cvf home_backup.tar /home

# -C 先切換到指定目錄再打包（-C 與目錄之間有沒有空格都可以）
# 將 /root/sysin/ 下面的所有文件打包，不要包含 sysin 目錄
# 注意：不要寫 -C /root/sysin/ *，* 是 shell 在「目前目錄」展開的，不是在 -C 的目錄
tar -zcvf sysin.tar.gz -C /root/sysin .

# 將 /opt/sysin/a.log 文件打包到當前同目錄下，不要帶路徑，即解壓後只有 a.log 單個文件。
tar -zcvf /opt/sysin/a.tar.gz -C /opt/sysin a.log

# 存取 .tar.gz 格式的套件為「gzip」，此格式會進行打包並且壓縮。
# 解壓縮
tar -zxvf File.tar.gz
# 壓縮
tar -zcvf File.tar.gz DirName
```

## 打包大型備份（已壓縮的檔案不再壓縮）

情境：把幾個備份目錄（例如 mydumper 輸出、設定檔備份）打包成單一檔案，方便搬移或封存。

**1. 確認檔案都在、空間夠用**

```bash
cd /data && ls -ld config_backup/*.tar.gz dump_full dump_others \
  && du -shc dump_full dump_others config_backup \
  && df -h /data
```

- 不壓縮時，打包檔大小約等於原始檔案總和，所以 `df` 的可用空間要大於 `du` 的 total。

**2. 打包（在 tmux 裡執行）**

```bash
cd /data && time tar cf /data/backup_$(date +%Y%m%d).tar \
  config_backup/config_host-a_YYYYMMDD.tar.gz \
  config_backup/config_host-b_YYYYMMDD.tar.gz \
  dump_full dump_others \
  && ls -lh /data/backup_*.tar
```

- 用 `tar cf`、**不加 `-z`**：裡面的檔案都已經是 `.gz`，再壓縮一次幾乎不會變小，只會多花大量時間和 CPU。
- `cd /data` 再用**相對路徑**：解開時是 `dump_full/...`，不會帶 `/data/` 開頭的絕對路徑（GNU tar 預設也會去掉開頭的 `/`，但用相對路徑最清楚）。
- 數十 GB 大約要幾分鐘，在 tmux 裡跑，避免 SSH 斷線中斷（見 [tmux 筆記](Linux_工具_tmux(終端機管理工具).md)）。

**3. 確認打包內容完整**

先算原始檔案數，再和 tar 裡的檔案數比對：

```bash
cd /data
find dump_full -type f | wc -l          # 例：A
find dump_others -type f | wc -l        # 例：B
# 預期總檔案數 = A + B + 設定檔備份數（此例 2）

TAR=/data/backup_YYYYMMDD.tar           # 跑到隔天時 $(date) 會變，直接寫死檔名
tar tf "$TAR" | grep -vc '/$'           # 總檔案數（排除目錄）→ A + B + 2
tar tf "$TAR" | grep -c '^dump_full/.'  # → A
tar tf "$TAR" | grep -c '^dump_others/.' # → B
```

- `tar tf` 會讀完整個檔案，順便確認 tar 檔沒有損壞。
- `grep -c '^dump_full/.'`：排除 `dump_full/` 目錄本身這一行，只算裡面的項目。

**4. 確認無誤後才刪原始檔（選擇性）**

```bash
cd /data && rm -rf dump_full dump_others config_backup
```

- 第 3 步的數字全部正確再執行；刪除後只剩 `.tar` 檔。
- 若打包檔要搬到別台，建議先 `sha256sum backup_YYYYMMDD.tar > backup_YYYYMMDD.tar.sha256`，搬完在目的地用 `sha256sum -c` 驗證，再刪來源。
