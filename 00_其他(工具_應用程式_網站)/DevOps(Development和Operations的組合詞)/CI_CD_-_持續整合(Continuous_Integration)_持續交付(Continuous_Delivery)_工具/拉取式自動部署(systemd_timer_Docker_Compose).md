# 拉取式自動部署(systemd timer Docker Compose)

```
單機自動部署：伺服器用 systemd timer 每分鐘 git fetch 比對 GitHub main，有新 commit 就 docker compose 重新建置；不用在 GitHub 存 SSH 金鑰、不用開放額外埠號。含部署腳本範例、建置失敗保護與和 Kubernetes / GitOps 的比較。
```

## 目錄

- [拉取式自動部署(systemd timer Docker Compose)](#拉取式自動部署systemd-timer-docker-compose)
  - [目錄](#目錄)
  - [參考資料](#參考資料)
- [概念](#概念)
  - [推送式與拉取式比較](#推送式與拉取式比較)
  - [部署流程](#部署流程)
- [安裝](#安裝)
- [配置文檔](#配置文檔)
  - [部署腳本](#部署腳本)
  - [systemd service](#systemd-service)
  - [systemd timer](#systemd-timer)
- [指令](#指令)
- [與 Kubernetes / GitOps 的差別](#與-kubernetes--gitops-的差別)
- [例外狀況](#例外狀況)
  - [建置成功但容器啟動失敗](#建置成功但容器啟動失敗)
  - [伺服器上的修改被覆蓋](#伺服器上的修改被覆蓋)
  - [同一個失敗的 commit 不再重試](#同一個失敗的-commit-不再重試)

## 參考資料

[CI CD 總覽](CI_CD_總覽.md)

[Docker 筆記](../Docker(開放平臺軟體)/Docker_筆記.md)

[Kubernetes_K8S(DevOps平台)](../Kubernetes_K8S(DevOps平台).md)

[k3s(輕量K8s)](../k3s(輕量K8s).md)

[Git 筆記](../Git(版本紀錄)/Git_筆記.md)

[systemd.timer 官方文件](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)

# 概念

## 推送式與拉取式比較

| 方式 | 做法 | 優點 | 缺點 |
|---|---|---|---|
| 推送式（Push） | GitHub Actions 用 SSH 連進伺服器執行部署 | 推送後立即部署 | 要把 **SSH 私鑰存在 GitHub**；伺服器要對外開放 SSH |
| **拉取式（Pull）** | 伺服器定時 `git fetch` 檢查，有新 commit 就部署 | **不用在 GitHub 存金鑰**；**不用多開埠**，伺服器只需能連出去；公開 repo 拉取不需帳密 | 推送後最多晚約 1 分鐘才開始部署（另加建置時間） |

## 部署流程

```
你 git push → GitHub main
                 ↑ 每分鐘 git fetch 比對
伺服器 systemd timer → 部署腳本 → 有新 commit → docker compose 重新建置 → 換上新容器
```

部署腳本每次執行：

1. `git fetch` 比對伺服器版本與 GitHub `main`；相同就直接結束，不重新建置
2. 不同就把伺服器副本更新成 GitHub 版本，執行 `docker compose up -d --build`
3. **建置失敗**：舊容器繼續運作（網站不掛），程式碼退回原版本；記錄這個失敗的 commit，**不每分鐘重試**（避免小機器資源被塞爆），等推送修正後才再建置
4. 成功後清除舊 Docker 映像檔，避免佔用磁碟

# 安裝

前置條件：

- 伺服器已 clone repo（例如 `~/app`），執行身分（例如 `ubuntu`）可執行 docker：

```bash
sudo usermod -aG docker ubuntu   # 重新登入後生效
```

- 私有 repo 需另外設定唯讀的 Deploy Key 或 token；公開 repo 不需要

建立檔案（內容見下方配置文檔）後啟用：

```bash
sudo install -m 755 deploy.sh /usr/local/bin/app-deploy
sudo systemctl daemon-reload
sudo systemctl enable --now app-deploy.timer
systemctl list-timers app-deploy.timer
```

# 配置文檔

| 檔案 | 作用 |
|---|---|
| `/usr/local/bin/app-deploy` | 部署腳本 |
| `/etc/systemd/system/app-deploy.service` | 以指定使用者身分執行腳本 |
| `/etc/systemd/system/app-deploy.timer` | 定時觸發 service |

## 部署腳本

> 依上述行為整理的範例，路徑與名稱依專案調整。

```bash
#!/usr/bin/env bash
# /usr/local/bin/app-deploy：拉取式自動部署
set -euo pipefail

REPO_DIR="$HOME/app"
BRANCH="main"
STATE_DIR="$HOME/.local/state/app-deploy"
FAILED_FILE="$STATE_DIR/failed_commit"
FORCE=0
[[ "${1:-}" == "--force" ]] && FORCE=1

mkdir -p "$STATE_DIR"
# 避免上一次還沒跑完又被觸發
exec 9>"$STATE_DIR/lock"
flock -n 9 || exit 0

cd "$REPO_DIR"
git fetch --quiet origin "$BRANCH"
LOCAL=$(git rev-parse HEAD)
REMOTE=$(git rev-parse "origin/$BRANCH")

# 沒有新 commit 就結束
if [[ "$LOCAL" == "$REMOTE" && $FORCE -eq 0 ]]; then
  exit 0
fi

# 同一個失敗過的 commit 不重試（--force 例外）
if [[ $FORCE -eq 0 && -f "$FAILED_FILE" && "$(cat "$FAILED_FILE")" == "$REMOTE" ]]; then
  echo "跳過先前建置失敗的 commit ${REMOTE:0:7}"
  exit 0
fi

echo "部署 ${LOCAL:0:7} → ${REMOTE:0:7}"
git reset --hard "$REMOTE"   # 以 GitHub 為準；未追蹤的 .env 不受影響

if docker compose up -d --build; then
  rm -f "$FAILED_FILE"
  docker image prune -f
  echo "部署成功 ${REMOTE:0:7}"
else
  echo "$REMOTE" > "$FAILED_FILE"
  git reset --hard "$LOCAL"
  echo "建置失敗，程式碼已退回 ${LOCAL:0:7}，舊容器維持運作" >&2
  exit 1
fi
```

## systemd service

```ini
# /etc/systemd/system/app-deploy.service
[Unit]
Description=Pull-based auto deploy
Wants=network-online.target
After=network-online.target docker.service

[Service]
Type=oneshot
User=ubuntu
ExecStart=/usr/local/bin/app-deploy
```

## systemd timer

```ini
# /etc/systemd/system/app-deploy.timer
[Unit]
Description=Run app-deploy every minute

[Timer]
# 開機後 2 分鐘開始
OnBootSec=2min
# 每次跑完隔 1 分鐘再跑（不會重疊）
OnUnitInactiveSec=1min

[Install]
WantedBy=timers.target
```

- systemd 設定檔的註解要獨立一行，不能寫在值的後面
- `OnUnitInactiveSec` 從上次執行**結束**起算；`OnUnitActiveSec` 從上次**開始**起算，建置較久時可能重疊

# 指令

```bash
# 看部署紀錄
journalctl -u app-deploy -n 50 --no-pager

# 立即部署，不等 1 分鐘
sudo systemctl start app-deploy

# 強制重新建置（包括失敗過的 commit）
/usr/local/bin/app-deploy --force

# 暫停 / 恢復自動部署
sudo systemctl stop app-deploy.timer
sudo systemctl start app-deploy.timer

# 查看下次執行時間
systemctl list-timers app-deploy.timer
```

# 與 Kubernetes / GitOps 的差別

拉取式自動部署**不是** Kubernetes，但概念上接近 **GitOps**（以 Git 為準、由部署端主動拉取同步，例如 Argo CD、Flux）。Argo CD / Flux 通常跑在 Kubernetes 上。

| 項目 | 本做法（systemd + Compose） | Kubernetes（+ GitOps） |
|---|---|---|
| 解決的問題 | 單機自動部署 | 多台機器的容器編排 |
| 機器數 | 1 台 | 多節點叢集（k3s 也可單機） |
| 部署觸發 | systemd timer 每分鐘拉 Git | Argo CD / Flux 拉 Git 同步 |
| 更新方式 | `docker compose up -d` 重建容器，**有短暫中斷** | 滾動更新，新 Pod 就緒才移除舊的，**可不中斷** |
| 失敗處理 | 建置失敗維持舊容器；啟動失敗需另外處理 | readiness 檢查不過就不切換，可一鍵回滾版本 |
| 自我修復 | 靠 Compose `restart` 策略 | Pod 掛掉自動重建、節點故障自動搬移 |
| 擴充 | 手動調整 | 依負載自動增減副本 |
| 資源需求 | 很低，1 GB 機器可用 | 控制平面本身就吃資源，1 GB 機器加上服務很吃緊 |
| 學習 / 維護成本 | 低 | 高 |

選擇建議：

- 單台小機器、個人或小專案 → 本做法就夠用
- 需要不中斷更新、多台機器、自動擴充 → 再考慮 k3s / Kubernetes + Argo CD / Flux

# 例外狀況

## 建置成功但容器啟動失敗

- 腳本只保護「建置失敗」：`docker compose up -d --build` 建置失敗時不會動到運作中的容器
- 建置成功、但新容器啟動後崩潰時，舊容器已被替換，網站會掛
- 對策：在 `docker-compose.yml` 加 `healthcheck`，部署後檢查健康狀態，失敗時退回上一個 commit 再 `up -d --build`

## 伺服器上的修改被覆蓋

- 腳本用 `git reset --hard` 以 GitHub 為準，直接在伺服器改的程式碼會在下次部署時消失
- 未追蹤的檔案（例如 `.env`）不受影響；設定放 `.env`，程式修改一律走 git push

## 同一個失敗的 commit 不再重試

- 現象：推送後網站沒更新，紀錄顯示「跳過先前建置失敗的 commit」
- 解法：推送修正後會自動建置；確定要重試同一個 commit 時執行 `app-deploy --force`
