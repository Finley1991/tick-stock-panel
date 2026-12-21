# simai_flow 数据源源码与接入

面板运行的是 `simai_flow` 数据源插件 `0.6.1` 和 `simai_flow.ths` 后端采集扩展 `0.1.0`。两者都已在 Tick Stock Panel `0.5.3` 验证。代码在独立的私有仓库维护，下面摘录运行入口和取数规则。 [simai_flow 源码仓库](https://github.com/Finley1991/simai_flow)

| 组件 | 主要源码 | 部署对应提交 |
| --- | --- | --- |
| TickFlow 兼容 SDK | [Python 入口][sdk]、[Tushare 客户端和数据映射][client] | `e5a3f9c` |
| 面板行情与财务插件 | [清单][manifest]、[Provider][provider]、[财务][financial]、[全市场分钟][market-minutes]、[五档][depth] | `e5a3f9c` |
| 同花顺概念和行业采集 | [清单][ths-manifest]、[采集器注册][collector]、[成分采集和校验][collect]、[面板同步脚本][sync] | `c12e26b` |

## 面板如何加载数据源

插件 ZIP 的 `plugin.yaml` 声明 Python 入口、可接管的数据集和兼容版本。以下为已部署清单的字段摘录。 [完整清单][manifest]

```yaml
name: simai_flow
version: 0.6.1
plugin_api_version: 1
runtime: python
entry: provider:Provider
check: provider:availability
datasets: [daily, adj_factor, minute, realtime, financial, full_minute, depth5]
api_key_env: TUSHARE_API_KEY
requires_app: ">=0.5.3,<0.6"
requires_python: ">=3.11"
```

面板加载 `provider.py` 的 `Provider`。优先读取面板保存的 `simai_flow_api_key`，再读取容器环境变量 `TUSHARE_API_KEY`。该值由运行时读取，示例只保留配置名。以下是凭据读取和客户端节流的实际实现。 [完整 Provider][provider]

```python
KEY_ENV = "TUSHARE_API_KEY"
KEY_FIELD = "simai_flow_api_key"


def get_api_key():
    return secrets_store.get_env_backed_secret(KEY_FIELD, KEY_ENV)


class PacedTushare(Tushare):
    def __init__(self, token, timeout):
        super().__init__(token, timeout)
        self._request_lock = Lock()
        self._next_request = 0.0

    def query(self, api_name, **kwargs):
        with self._request_lock:
            sleep(max(0, self._next_request - monotonic()))
            self._next_request = monotonic() + 0.25
            return super().query(api_name, **kwargs)
```

## 行情与财务如何取数

SDK 负责选择上游接口和转换字段。面板插件写入原价日线，复权单独取单次除权事件因子。日内时间按北京时间处理。以下为 SDK 内的日线和复权接口映射。 [完整 Tushare 客户端][client]

```python
DAILY_APIS = {"stock": "daily", "index": "index_daily", "etf": "fund_daily"}
FACTOR_APIS = {"stock": "adj_factor", "etf": "fund_adj"}
```

| 面板能力 | 代码实现与数据口径 |
| --- | --- |
| 日线和复权 | 股票、境内指数和 ETF 通过显式资产类型路由到各自的日线接口。当前复权事件支持股票和 ETF。 [Provider][provider] · [Tushare 客户端][client] |
| 个股分钟和分时 | A 股历史分钟走 `stk_mins`，当日分时走 `rt_min_daily`。跨日请求按北京时间午夜分段。 [K 线路由][provider] |
| A 股实时 | 使用 `rt_k`，后台路径过滤跨日和未来报价，保留上游源时间。盘中按 A 股样本验证过自动轮询。 [报价接口][client] · [后台过滤][provider] |
| 全市场分钟 | `rt_min` 每批最多 250 只，快照至少间隔 15 秒。缺口用 `rt_min_daily` 分批补，每轮补拉最多 24 只。路由已接入，本机全市场自动刷新保持关闭。 [批取和补拉代码][market-minutes] |
| 五档盘口 | 新浪财经提供买卖各五档。委托量从股换算为手并保留零碎手，实时路径检查时间。 [盘口代码][depth] |
| 财务 | 利润表、资产负债表、现金流量表、财务指标保留实际公告日。股本由 `daily_basic` 的股本变更记录生成，公告日留空。 [财务字段映射][financial] |

五项财务能力均通过贵州茅台单股试拉。历史全量同步只成功写入利润表和股本，其余三张表的全量任务仍待修复。

## 同花顺成分如何接到扩展表

后端扩展单独注册两个采集器。`ths_index` 取板块目录，`ths_member` 分页取成分。概念使用 `885`、`886`，行业使用 `881`、`884` 的扁平分类。两张表既有字段、名称和分号分隔格式沿用原口径。全量达到校验条件后才替换当前快照。 [采集和校验代码][collect]

```python
def setup(registrar):
    registrar.register_ext_collector("simai_flow.ths.concept", THSSnapshot("N"))
    registrar.register_ext_collector("simai_flow.ths.industry", THSSnapshot("I"))
```

| 原有扩展表 | 字段 | 拉取采集器 |
| --- | --- | --- |
| `ext_gn_ths` | `所属概念` | `simai_flow.ths.concept` |
| `ext_hy_ths` | `所属同花顺行业` | `simai_flow.ths.industry` |

两个采集器只提供当前成分。本机两个每日计划已启用，首轮自动同步成功。贵州茅台归属和 12 个交易日的 RPS 轮动已在当前面板复核。面板现用的标签解析会额外按空格和斜杠切分三个概念名，扩展表仍保存原名。 [完整采集器][collector]

## 按当前版本重建两个 ZIP

首次取得源码时，在准备存放源码的父目录执行下列命令。需要私有仓库的读取权限。已有 `simai_flow` 克隆时，直接进入该目录并核对工作区，再从 `git fetch` 开始。两个打包脚本只封装源码和清单。 [行情打包脚本][build-provider] · [采集扩展打包脚本][build-ths]

```bash
gh repo clone Finley1991/simai_flow simai_flow
cd simai_flow
git fetch origin codex/ths-dimensions
git switch --detach c12e26bc2448b541bd832d20a00372ba809c1353
mkdir -p dist
python3 integration/build_panel_plugin.py dist/simai_flow-tsp-0.6.1.zip
python3 integration/build_ths_extension.py dist/simai_flow-ths-0.1.0.zip
```

在新面板的「设置 → 导入与备份」导入两个 ZIP。数据源插件安装后，先配置或复用已有凭据，逐项试拉，再选择接管的能力。后端采集扩展在服务重启后注册，然后在两张表的「拉取」设置里选择对应采集器。迁移现有整份 `data/` 时，已安装版本、路由和采集计划跟随数据目录恢复。 [数据源插件安装](./external-data-source-packages.md) · [后端扩展包](./extension-packages.md) · [本机部署手册](./fork-deployment.md)

[sdk]: https://github.com/Finley1991/simai_flow/blob/e5a3f9cf3910de8d008c86e62121d860b8e8934b/simai_flow/__init__.py
[client]: https://github.com/Finley1991/simai_flow/blob/e5a3f9cf3910de8d008c86e62121d860b8e8934b/simai_flow/tushare.py
[manifest]: https://github.com/Finley1991/simai_flow/blob/e5a3f9cf3910de8d008c86e62121d860b8e8934b/integration/panel_plugin/plugin.yaml
[provider]: https://github.com/Finley1991/simai_flow/blob/e5a3f9cf3910de8d008c86e62121d860b8e8934b/integration/panel_plugin/provider.py
[financial]: https://github.com/Finley1991/simai_flow/blob/e5a3f9cf3910de8d008c86e62121d860b8e8934b/integration/panel_plugin/financial.py
[market-minutes]: https://github.com/Finley1991/simai_flow/blob/e5a3f9cf3910de8d008c86e62121d860b8e8934b/integration/panel_plugin/market_minutes.py
[depth]: https://github.com/Finley1991/simai_flow/blob/e5a3f9cf3910de8d008c86e62121d860b8e8934b/integration/panel_plugin/depth.py
[build-provider]: https://github.com/Finley1991/simai_flow/blob/e5a3f9cf3910de8d008c86e62121d860b8e8934b/integration/build_panel_plugin.py
[ths-manifest]: https://github.com/Finley1991/simai_flow/blob/c12e26bc2448b541bd832d20a00372ba809c1353/integration/ths_extension/extension.yaml
[collector]: https://github.com/Finley1991/simai_flow/blob/c12e26bc2448b541bd832d20a00372ba809c1353/integration/ths_extension/collector.py
[collect]: https://github.com/Finley1991/simai_flow/blob/c12e26bc2448b541bd832d20a00372ba809c1353/integration/ths_extension/collect.py
[sync]: https://github.com/Finley1991/simai_flow/blob/c12e26bc2448b541bd832d20a00372ba809c1353/integration/sync_ths_dimensions.py
[build-ths]: https://github.com/Finley1991/simai_flow/blob/c12e26bc2448b541bd832d20a00372ba809c1353/integration/build_ths_extension.py
