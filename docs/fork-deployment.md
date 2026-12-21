# 从 GitHub fork 构建并迁移本机面板

2026-12-21 在 macOS Apple Silicon 和 Docker Desktop 上验证。将原先运行上游镜像的 Tick Stock Panel 迁移到自己的 fork 构建，容器名为 `tsp`，入口为 `127.0.0.1:3018`。 [本次使用的 fork](https://github.com/Finley1991/tick-stock-panel) · [当前面板](http://127.0.0.1:3018/)

其他平台和首次安装见[部署指南](./deployment.md)。

## 已迁移实例的日常启停

已有的 `tsp` 容器停止后，可以从项目根目录直接启动。Docker 会沿用容器已经保存的镜像、端口、环境和数据挂载。

```bash
docker start tsp
# 等面板初始化完成后检查健康状态
curl -fsS http://127.0.0.1:3018/health
```

需要停机时执行 `docker stop -t 30 tsp`。下方的构建和复制步骤用于首次迁移或重建容器。

## 固定运行版本

先核对旧容器的镜像和实际挂载。迁移时从 fork 取当前正在运行的提交，等切换验收后再单独安排升级。这次使用 `7e7b5d675ef218bfa0501dc211a6834aca9e628c`，应用版本为 `0.5.3`。

```bash
docker inspect tsp --format 'image={{.Image}} mounts={{range .Mounts}}{{.Source}} -> {{.Destination}} {{end}}'
docker image inspect "$(docker inspect tsp --format '{{.Image}}')" \
  --format '{{index .Config.Labels "org.opencontainers.image.revision"}}'
curl -fsS http://127.0.0.1:3018/health
```

仅在首次迁移时创建 fork 并克隆。在目标父目录执行以下命令。已有 fork 或克隆时，直接进入对应目录，核对 `origin` 后使用。

```bash
gh repo fork shy3130/tick-stock-panel --clone=false
gh repo clone Finley1991/tick-stock-panel tick-stock-panel
cd tick-stock-panel
git remote -v
git switch -c codex/local-deployment 7e7b5d675ef218bfa0501dc211a6834aca9e628c
```

## 构建本地镜像

从 fork 克隆的项目根目录执行。此次使用标准 Dockerfile 与锁文件，直连依赖源。构建前确认 Docker 有足够内存和磁盘。

```bash
docker build --progress plain --build-arg USE_CN_MIRROR=0 \
  --label org.opencontainers.image.source=https://github.com/Finley1991/tick-stock-panel \
  --label org.opencontainers.image.revision="$(git rev-parse HEAD)" \
  --tag finley1991/tick-stock-panel:local-7e7b5d6 .
```

本次 Docker Desktop 分配约 4.8 GiB 内存。前后端构建与旧面板并行运行时，旧容器被 OOM 杀停，`OOMKilled=true`、退出码为 `137`。镜像随后构建成功。再次迁移时，可先增加 Docker 可用内存，或在计划停机窗口内构建。若再次发生意外退出，保留旧容器和数据挂载，在镜像构建完成后核验数据副本再启动新容器。若构建失败，直接启动旧容器恢复服务。

## 保留凭据和运行数据

| 位置 | 需要保留的内容 |
| --- | --- |
| 项目根目录 `.env` | 旧 `docker run` 实际注入的环境值。本次包含 `AUTH_PASSWORD`、`TICKFLOW_API_KEY` 和 `TUSHARE_API_KEY`。 |
| `data/user_data/` | 面板偏好、数据源路由、刷新开关、AI 模型配置和保存在面板内的凭据。 |
| 完整的 `data/` | 已安装的数据源插件和采集扩展、扩展表及定时配置、已有行情、财务及其他运行数据。 |

在本机准备与旧容器有效值一致的 `.env`，限制文件权限为 `0600`。如原始环境文件已更新过，以旧容器的有效环境为准。迁移时允许本机脚本直接读取有效值并写入目标文件，日志只记录变量名及核对结果。`.env` 和 `data/` 留在本机并由 Git 忽略，避免把 `secrets.json`、运行数据和运行时环境附到文档或镜像。配置优先级见[环境与数据配置](./configuration.md)。

数据源的注册代码、上游接口映射和两个安装包的重建命令见 [simai_flow 数据源源码与接入](./simai-flow-data-source.md)。

## 停机复制与切换

在「数据」页检查财务、行情流水线和扩展采集任务，等活动任务结束后切换。以下流程适用于旧容器的 `/app/data` 为单个宿主机绑定目录，且新克隆下尚无 `data/` 的情况。如果已存在目标数据目录，先核对它的用途。

从新克隆根目录执行整段。保留原目录和旧容器，以便回退。比较结果有差异时，脚本在启动新容器前退出。

```bash
(
  set -eu
  panel_old_data=$(docker inspect tsp --format '{{range .Mounts}}{{if and (eq .Type "bind") (eq .Destination "/app/data")}}{{.Source}}{{end}}{{end}}')
  panel_new_data="$PWD/data"
  panel_backup=tsp-pre-fork-20261221
  panel_image=finley1991/tick-stock-panel:local-7e7b5d6
  test -n "$panel_old_data" && test -d "$panel_old_data" && test "$panel_old_data" != "$panel_new_data" || exit 1
  test -f .env && test ! -e "$panel_new_data" || exit 1
  git check-ignore -q .env && git check-ignore -q data/example.parquet || exit 1
  docker image inspect "$panel_image" >/dev/null
  if docker container inspect "$panel_backup" >/dev/null 2>&1; then
    exit 1
  fi

  chmod 600 .env
  if [ "$(docker inspect tsp --format '{{.State.Running}}')" = true ]; then
    docker stop -t 30 tsp
  fi
  mkdir -m 700 "$panel_new_data"
  rsync -a "$panel_old_data/" "$panel_new_data/"
  panel_copy_diff=$(rsync -acni "$panel_old_data/" "$panel_new_data/")
  test -z "$panel_copy_diff"
  chmod 700 "$panel_new_data"

  docker rename tsp "$panel_backup"
  docker run -d --name tsp -p 127.0.0.1:3018:3018 \
    --env-file .env -e DATA_DIR=/app/data \
    --mount "type=bind,source=$panel_new_data,target=/app/data" \
    "$panel_image"
)
```

## 重启后验收

```bash
docker inspect tsp --format 'running={{.State.Running}} image={{.Config.Image}}'
docker inspect tsp --format '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}'
curl -fsS http://127.0.0.1:3018/health
```

健康接口应返回 `status: ok` 和预期版本，首页及其 JavaScript 资源应能加载。再登录面板逐项核对。

| 检查 | 本次验收结果 |
| --- | --- |
| 数据源 | `simai_flow 0.6.1` 正常加载。日线、复权、个股分钟、全市场分钟、实时行情、五档和财务的路由均保留。贵州茅台 Tushare 日线试拉成功。五档由该插件内的新浪数据源提供。 |
| 后台开关 | 股票实时行情保持开启，全市场分钟自动刷新保持关闭。个股分时试拉和全市场分钟落盘是独立链路。 |
| 同花顺扩展表 | `ext_gn_ths` 和 `ext_hy_ths` 都保留 1,440 分钟采集计划。本次迁移后复查分别有 5,589 和 5,585 只股票，贵州茅台仍能查到白酒概念和白酒行业。 |
| 大模型 | 「设置 → AI」保留 `deepseek-flash` 和原凭据。用设置页的连通性测试发出最小请求，实际返回成功。 |
| 财务数据 | 已入库的利润表和股本记录仍可读。迁移前全量同步失败的财务指标、资产负债表和现金流量表仍缺数据。 |

如果需要通过 API 复核，从已登录会话读取 `/api/settings/preferences`、`/api/settings/data-sources`、`/api/ext-data` 和 `/api/financials/status`。AI 验证可调用 `/api/settings/ai/test`，让服务端读取已存凭据。确认结果后注销临时会话。

## 回退到旧容器

切换后发现服务或配置无法恢复时，可停止新容器并恢复旧容器名。旧容器继续使用原数据目录。切换后写入的数据留在新目录，回退前需核对是否有新增记录需要另行保留。

```bash
docker stop -t 30 tsp
docker rename tsp tsp-fork-paused
docker rename tsp-pre-fork-20261221 tsp
docker start tsp
curl -fsS http://127.0.0.1:3018/health
```

如果新容器创建失败且 `tsp` 这个名字空闲，从恢复旧容器名开始。如果复制阶段失败且旧容器尚未改名，直接执行 `docker start tsp`。整个流程保留两份数据目录。
