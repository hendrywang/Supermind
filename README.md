# SuperMind API 文档

SuperMind 是同花顺旗下的量化交易平台，支持股票、期货、期权、基金等多品种的策略回测与实盘交易。

本仓库包含 SuperMind 平台的完整 API 参考文档。

## 平台特点

- **多品种支持** - 股票、期货、期权、场外基金、外汇、T+D 合约
- **多周期交易** - 支持日级别和分钟级别策略
- **完整回测框架** - 历史数据回测、滑点/手续费模拟
- **实盘对接** - 模拟盘与实盘交易支持
- **Python API** - 简洁易用的 Python 接口

## 快速开始

```python
from mindgo_api import *

def init(context):
    set_benchmark('000300.SH')  # 设置基准
    set_slippage(PriceSlippage(0.002))
    set_commission(PerShare(type='stock', cost=0.0002))
    context.symbol = '000001.SZ'

def handle_bar(context, bar_dict):
    order(context.symbol, 100)  # 买入100股
```

## 文档内容

| 分类 | 说明 |
|------|------|
| 核心函数 | `init`, `handle_bar`, `handle_tick`, `before_trading`, `after_trading` 等 |
| 定时函数 | `run_daily`, `run_weekly`, `run_monthly` |
| 配置函数 | `set_benchmark`, `set_slippage`, `set_commission` 等 |
| 数据函数 | `history`, `get_price`, `get_current`, `get_tick` 等 |
| 交易函数 | `order`, `order_value`, `order_target`, `cancel_order` 等 |
| 工具函数 | `log`, `record`, `notify_push`, `read_file`, `write_file` 等 |

## 支持的品种

- **股票** - A股、场内基金、可转债
- **股票日内** - 日内回转交易
- **期货期权** - 商品期货、金融期货、期权
- **场外基金** - LOF、ETF 等
- **外汇** - 外汇合约
- **T+D** - 贵金属延期合约

## 相关链接

- 官方平台: https://quant.10jqka.com.cn/
- 社区论坛: https://quant.10jqka.com.cn/view/community
- 技术支持: SuperMind@myhexin.com

## License

本文档仅供学习参考，版权归同花顺所有。
