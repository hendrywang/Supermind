# SuperMind API文档

如果您有任何意见建议或者您在使用过程中遇到说明文档中无法解答的问题，您可以:
- 📢 在 [SuperMind官方社区](https://quant.10jqka.com.cn/view/community) 发帖提问交流
- 💌 给我们发送邮件：[SuperMind@myhexin.com](mailto:SuperMind@myhexin.com)
- 新文档还在不断完善中，想暂时使用旧的版本可以查看：[旧的文档](https://quant.10jqka.com.cn/platform/html/help-api.html?t=null#7/0)

---

## 回测引擎专用API

目前，SuperMind策略API跟据标的、回测模式不同分为七种类型：
- **股票API**：用于股票、场内基金、可转债策略回测
- **股票日内API**：用于股票日内回转交易策略回测
- **期货期权API**：用于期货期权策略回测
- **股票期货API**：用户股票和期货对冲策略的回测
- **场外基金API**：用于场外基金申赎策略回测
- **外汇API**：用于回测外汇合约策略
- **T+D合约API**：用于回测延期交收合约策略

---

## [重要！！]写在最前面

若出现`'****'未定义`的情况，请先引入包，建议默认都加上，更方便：

```python
from mindgo_api import *
```

---

## 基本函数

| function | 股票 | 股票日内 | 期货期权 | 股票期货 | 场外基金 | 外汇 | T+D合约 |
|----------|------|---------|---------|---------|---------|------|--------|
| init | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| handle_bar | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| handle_tick | ✓ | ✓ | - | - | - | - | - |
| open_auction | ✓ | - | - | - | - | - | - |
| before_trading | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| after_trading | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| on_order | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| on_trade | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

❗注意事项：
- 股票策略目前仅在研究环境的回测接口中支持 `handle_tick`
- `handle_tick` 与 `handle_bar` 不能并存

---

### init - 初始化函数

👑调用方法：
```python
def init(context):
```

📚参数说明：

| 参数 | 含义 | 说明 |
|------|------|------|
| context | context对象 | 用来存放当前账户资金、持仓信息等数据 |

🔧作用：
- 初始化函数，进行策略回测与模拟交易时在最开始时执行一次 `init`，仿真交易在第一次运行策略时执行一次 `init`

👀️ 特别说明:
- 仅在策略第一次运行时执行
- 在研究环境中,使用 `research_trade` 接口执行策略时,第一次运行会在 `'./persist'` 路径下生成一个策略同名(用户可自定义传入 `research_trade` 接口)文件夹,用于持久化全局变量
- 执行此策略时,如果 `'./persist'` 下存在同名路径,则不会执行 `init`
- 如果要重新执行 `init`：
  1. 删除 `'./persist'` 下存在的同名路径；（加入回收站，再清空回收站）
  2. 或者更改 `research_trade` 函数中的策略名称

常见的报错：
- `GlobalVars' object has no attribute '****'` - 因为在init执行过后，添加了信息，所以程序无法识别。用上述方法进行修复。
- 用于初始化账户信息、回测参数、全局变量等

❗注意事项：
- 该函数用于初始化账户,任何一个策略都必须有该函数
- 在该函数下,你可以设置很多初始条件,例如：基准,交易费,滑点,合约池等等

📝示例：
```python
from mindgo_api import *
def init(context):
    #设置要交易的标的(平安银行) ,命名的时候注意不要覆盖系统变量
    context.stock = '000001.SZ'
```

---

### handle_bar - 交易频率自动调用函数入口

👑调用方法：
```python
def handle_bar(context, bar_dict):
```

📚参数说明：

| 参数 | 含义 | 说明 |
|------|------|------|
| context | context对象 | 用来存放当前账户资金、持仓信息等数据 |
| bar_dict | bar_dict对象 | 用于存放当前订阅所有合约的bar行情数据 |

🔧作用：
- 函数用来定时执行买卖条件，每个交易频率（日/分钟）自动调用一次 `handle_bar`

❗注意事项：
- 尽可能保证此函数中的代码效率，避免在此函数下查询大量数据，特别是在模拟、仿真交易中，避免出现执行时间过长，导致产生延时成本
- 此函数在非交易时间不会触发(例如1月1日至3日是非交易日，则handle_bar在1日至3日不触发，直到下一个交易日4号触发)
- 此函数的调用频率根据策略的交易频率确定
- 在该函数中，可以传入其他函数的运行结果，用来判断买卖条件

📝示例：
```python
# 每个交易频率买入100股平安银行
def handle_bar(context, bar_dict):
    order('000001.SZ', 100)
```

---

### handle_tick - tick行情数据变化时调用

👑调用方法：
```python
def handle_tick(context, tick):
```

📚参数说明：

| 参数 | 含义 | 说明 |
|------|------|------|
| context | context对象 | 用来存放当前账户资金、持仓信息等数据 |
| tick | tick对象 | 用于存放当前推送合约的tick行情数据 |

🔧作用：
- 当所订阅的股票tick行情数据发生变化时，调用一次 `handle_tick` 函数

❗注意事项：
- 尽可能保证此函数中的代码效率，避免在此函数下查询大量数据，特别是在模拟、仿真交易中，避免出现执行时间过长，导致产生延时成本
- 当同时订阅了多只股票时，遵循"时间优先，顺序优先"的规则，即首先执行时间戳靠前的股票，如果时间戳一只，则按照订阅列表中的顺序执行
- tick行情的更新会自动触发该方法的调用。策略具体逻辑可在该方法内实现，包括交易信号的产生、订单的创建等。在实时模拟交易中，该函数有tick行情则被触发一次
- 仅在T0策略、股票策略(研究环境)中有效

📝示例：
```python
# 打印当前推送tick行情的股票代码，并下单买入100股
def handle_tick(context, tick):
    log.info(tick.order_book_id)
    order(tick.order_book_id, 100)
```

---

### open_auction - 集合竞价后(9:26)调用一次

👑调用方法：
```python
def open_auction(context, bar_dict):
```

📚参数说明：

| 参数 | 含义 | 说明 |
|------|------|------|
| context | context对象 | 用来存放当前账户资金、持仓信息等数据 |
| bar_dict | bar_dict对象 | 用于存放当前订阅所有合约的bar行情数据 |

🔧作用：
- 集合竞价后(9:26)，调用一次 `open_auction` 函数

❗注意事项：
- 尽可能保证此函数中的代码效率，特别是在模拟、仿真交易中，避免出现执行时间过长
- 在回测、模拟交易中，在此阶段下单会使用集合竞价成交数据对订单进行撮合，可用于回测集合竞价策略；但在仿真交易中，此时下的订单会在9:30进行撮合
- 仅在股票策略中有效

📝示例：
```python
# 下单买入100股平安银行
def open_auction(context, bar_dict):
    order('000001.SZ', 100)
```

---

### before_trading - 开盘前半小时调用一次

👑调用方法：
```python
def before_trading(context):
```

📚参数说明：

| 参数 | 含义 | 说明 |
|------|------|------|
| context | context对象 | 用来存放当前账户资金、持仓信息等数据 |

🔧作用：
- 当天开盘前半小时调用一次 `before_trading`，常用于使用前日数据计算因子、信号；储存自定义参数、全局变量等

❗注意事项：
- 该函数在回测中的非交易日不触发
- 在该函数中，你可以自由储存自定义函数的运行结果、全局变量数据等,并在 `handle_bar` 等函数中使用

📝示例：
```python
# 每个交易日开市前，打印出目前的账户信息
def before_trading(context):
    log.info(context.portfolio)
```

---

### after_trading - 当天收盘后半小时调用一次

👑调用方法：
```python
def after_trading(context):
```

📚参数说明：

| 参数 | 含义 | 说明 |
|------|------|------|
| context | context对象 | 用来存放当前账户资金、持仓信息等数据 |

🔧作用：
- 当天收盘后半小时调用一次 `after_trading`，常用于跟据前日数据计算；储存自定义参数、全局变量等

❗注意事项：
- 该函数在回测中的非交易日不触发
- 在该函数中，你可以自由储存自定义函数的运行结果、全局变量数据等，用来总结今日的交易，并计划明天的交易

📝示例：
```python
#交易日结束后，打印组合盈亏
def after_trading(context):
    log.info(context.portfolio.pnl)
```

---

### on_order - 委托状态更新后的回调函数

👑调用方法：
```python
def on_order(context, odr):
```

📚参数说明：

| 参数 | 含义 | 说明 |
|------|------|------|
| context | context对象 | 用来存放当前账户资金、持仓信息等数据 |
| odr | order委托对象 | 委托详情 |

🔧作用：
- 委托状态更新后的回调函数

❗注意事项：
- 回测时下单后立刻触发，仿真交易时会在handle_bar执行完后触发

📝示例：
```python
#委托状态更新后，打印订单详情
def on_order(context, odr):
    log.info(odr)
```

---

### on_trade - 有成交后的回调函数

👑调用方法：
```python
def on_trade(context, trade):
```

📚参数说明：

| 参数 | 含义 | 说明 |
|------|------|------|
| context | context对象 | 用来存放当前账户资金、持仓信息等数据 |
| trade | trade成交对象 | 委托详情 |

🔧作用：
- 有成交后的回调函数

❗注意事项：
- 回测时下单后立刻触发，仿真交易时会在handle_bar执行完后触发

📝示例：
```python
#有成交后，打印成交详情
def on_trade(context, trade):
    log.info(trade)
```

---

## 自定义运行函数

### run_daily - 每日定时运行函数

👑调用方法：
```python
run_daily(func, time_rule, hours, minutes, reference_security)
```

🔧作用：
- 每日定时运行函数，如需指定时间运行，需要在分钟级策略使用该函数

📚参数说明：
- `func`：需要执行的函数
- `time_rule`：时间计算规则，可选三种传入值：`'after_open'`、`'before_close'` 和 `'every_bar'`
  - `'after_open'`：开盘后（之后的两个参数hours和minutes可设置开盘后多久运行，取值范围为1分钟至4小时）
  - `'before_close'`：收盘前（之后的两个参数hours和minutes可设置收盘前多久运行，取值范围为1分钟至4小时）
  - `'every_bar'`：每分钟都会运行（无需再额外传入hours和minutes参数）
- `hours`：运行时间(小时)
- `minutes`：运行时间(分钟)
- `reference_security`：参考标的选取，确定交易时间
  - 若参考标的为股票,例如: `reference_security='000001.SZ'`, 则交易时间为9:30-15:00
  - 若参考标的为股指期货,例如: `reference_security='IC1508'`，则交易时间分为9:15-15:15和9:30-15:00两种,以20160101划分
  - 默认为股票

❗注意事项：
- 如果在日频策略中使用该函数，不需要传入 `time_rule`, `hours`, `minutes`，默认在9点31分执行，实际和日频 `handle_bar` 效果相同
- 此函数中 `reference_security` 参数不填写，则自动默认为股票标的
- 此函数中 `reference_security` 参数，如果以股票为标的，则传入任何一个股票代码都是可以的，期货同理
- 该函数的 `time_rule` 参数，如果填写 `'every_bar'`，则不需要填写 `hours` 和 `minutes` 两个参数

📝示例：
```python
def init(context):
    # 每个交易日开盘后30分执行一次
    run_daily(func=test_day, time_rule='after_open', hours=0, minutes=30, reference_security='000856.SZ')

def test_day(context, bar_dict):
    log.info('定时运行')
```

---

### run_weekly - 每周定时运行函数

👑调用方法：
```python
run_weekly(func, date_rule, reference_security)
```

📚参数说明：

| 参数 | 含义 | 说明 |
|------|------|------|
| func | 执行的函数 | 一般为自定义函数，实现特定目标 |
| date_rule | 时间计算规则 | 正数[1,5]表示每周第几个交易日，负数[-5,-1]表示每周倒数第几个交易日 |
| reference_security | 参考标的选取 | 确定交易时间，默认为股票 |

🔧作用：
- 每周定时运行函数,指定日开盘时运行

❗注意事项：
- 该函数既可以用于分钟级策略，也可以用于日级策略
- `date_rule` 参数必须填写(取值范围为1至5或-5至-1),如果大于5,则会报错

📝示例：
```python
def init(context):
    # 每周第一个交易日执行
    run_weekly(func=test_week, date_rule=1, reference_security='000001.SZ')

def test_week(context, bar_dict):
    log.info('定时运行')
```

---

### run_monthly - 每月定时运行函数

👑调用方法：
```python
run_monthly(func, date_rule, reference_security)
```

📚参数说明：

| 参数 | 含义 | 说明 |
|------|------|------|
| func | 执行的函数 | 一般为自定义函数，实现特定目标 |
| date_rule | 时间计算规则 | 正数[1,23]表示每月第几个交易日，负数[-23,-1]表示每月倒数第几个交易日 |
| reference_security | 参考标的选取 | 确定交易时间，默认为股票 |

🔧作用：
- 每月定时运行函数,指定日开盘时运行

📝示例：
```python
def init(context):
    # 每月第5个交易日执行
    run_monthly(func=test_month, date_rule=5, reference_security='000001.SZ')

def test_month(context, bar_dict):
    log.info('定时运行')
```

---

## 设置函数

### set_benchmark - 设置基准收益

👑调用方法：
```python
set_benchmark(symbol)
```

📚参数说明：

| 参数 | 含义 | 说明 |
|------|------|------|
| symbol | 股票或其他品种代码 | 例如：沪深300：'000300.SH', 国债ETF: '511010.SH' |

🔧作用：
- 设置基准收益，不影响策略运行

❗注意事项：
- 该函数必须在 `init(context)` 函数下设置
- 只能输入一个代码字符串
- 如果没有设置，默认为沪深300指数

📝示例：
```python
def init(context):
    #初始化策略时设置基准为沪深300指数
    set_benchmark('000300.SH')
```

---

### set_slippage - 设置策略滑点

👑调用方法：
```python
set_slippage(slippage)
```

📚参数说明：
- `slippage`: PriceSlippage或FixedSlippage对象
  - `PriceSlippage`：可变滑点对象，例如 `PriceSlippage(0.1)`，表示买入价为实际价格乘1.05，卖出价为实际价格乘0.95
  - `FixedSlippage`：固定滑点对象，例如 `FixedSlippage(10)`，表示买入价为实际价格加5，卖出价为实际价格减5

🔧作用：
- 设置策略滑点，默认为0.002的可变滑点

📝示例：
```python
def init(context):
    #设置可变滑点2%，表示买入价为实际价格乘101%，卖出价为实际价格乘99%
    set_slippage(PriceSlippage(0.02))
```

---

### set_commission - 设置交易手续费

👑调用方法：
```python
set_commission(cal_style)
```

📚参数说明：
- `cal_style`: PerShare或PerTrade对象
  - `PerShare`：比例交易手续费，例如 `PerShare(type='stock',cost=0.0002)`，表示手续费为交易额的0.02%
  - `PerTrade`：固定交易手续费，例如 `PerTrade(type='future',cost=5.0)`，表示每笔交易手续费5元

🔧作用：
- 设置交易手续费，默认为交易额的0.02%

📝示例：
```python
def init(context):
    #设置股票手续费为交易额的0.01%(万一)，最低手续费为0元(免5)
    set_commission(PerShare(type='stock',cost=0.0001,min_trade_cost=0.0))
```

---

### set_holding_stocks - 设置回测策略账户初始持仓

👑调用方法：
```python
set_holding_stocks(holdings)
```

📚参数说明：
- `holdings`: dict对象，key为持仓的symbol，value为持仓的数量(必须为正整数)

🔧作用：
- 设置回测策略账户初始持仓(设置初始持仓并不会减少账户的初始资金)

❗注意事项：
- 若进行策略回测，则该函数默认使用回测开始日期的前一个交易日收盘价持有初始持仓
- 若回测起始日期小于等于所添加股票的上市日期或股票已经退市，则无法添加该股票持仓
- 该函数必须在init函数下设置

📝示例：
```python
def init(context):
    #设置策略初始持仓
    set_holding_stocks({'000001.SZ': 200,'300033.SZ': 500,'600519.SH': 700})
```

---

### set_subportfolios - 设置子账户

👑调用方法：
```python
set_subportfolios([dict_1, dict_2, ...])
```

📚参数说明：
- `dict_1`: dict对象，key为 `cash`、`type` 的字典
  - `cash`: 子账户初始资金，例如：`'cash':500000`
  - `type`: 子账户类型，例如：`'type': 'future'` 设置该子账户为期货账户

🔧作用：
- 设置子账户

❗注意事项：
- 子账户初始资金之和必须等于总的初始资金
- 如果整个策略没有该函数，则无法进行期货交易
- 该函数必须在init函数下设置

📝示例：
```python
def init(context):
    #设置子账户,股票账户50万，期货账户50万
    set_subportfolios([{'cash':500000,'type':'stock'},{'cash':500000,'type':'future'}])
```

---

### set_volume_limit - 设置最大成交比例

👑调用方法：
```python
set_volume_limit(daily, minute)
```

📚参数说明：
- `daily`: float，日线级成交量比例限制，`None`表示不做限制
- `minute`: float，分钟线级成交量比例限制，`None`表示不做限制

🔧作用：
- 设置最大成交比例，若下单数量超过当前时间周期的成交量一定比例，则按允许的最大数量成交

❗注意事项：
- 如果策略没有该函数，则默认 `daily=0.25`，`minute=0.5`

📝示例：
```python
def init(context):
    #设置最大成交比例日级成交量比例50%,分钟级成交量比例50%
    set_volume_limit(daily=0.5, minute=0.5)
```

---

### set_trade_delay - 设置下单后延迟成交时间

👑调用方法：
```python
set_trade_delay(delay_time)
```

📚参数说明：
- `delay_time`: int，延迟delay_time个bar后成交

🔧作用：
- 设置下单后延迟成交时间

❗注意事项：
- 该函数在模拟交易中无效，只能在回测环境中使用

📝示例：
```python
def init(context):
    #下单后推迟3分钟/交易日成交
    set_trade_delay(delay_time=3)
```

---

### set_log_level - 设置log输出级别

👑调用方法：
```python
set_log_level(level, is_limit=True, filename=None)
```

📚参数说明：
- `level`: str，log对应的级别（'info', 'warn', 'error'）
- `is_limit`: bool，日志数量限制，默认True为10000条
- `filename`: str，重定向日志文件路径(仅研究平台有效)

🔧作用：
- 设置log输出级别，优先级排序为：error > warn > info

📝示例：
```python
def init(context):
    #设置日志级别:warn
    set_log_level(level='warn')
```

---

### set_execution - 设置回测成交机制

👑调用方法：
```python
set_execution(str)
```

📚参数说明：
- `str`: 撮合成交机制，可选 `'close'`, `'next_open'`
  - `'close'`: 当前bar收盘价撮合
  - `'next_open'`: 下一个bar开盘价撮合

🔧作用：
- 设置回测成交机制(只在分钟回测中有效，默认next_open)

📝示例：
```python
def init(context):
    #初始化策略时设置撮合机制为下一个bar的open
    set_execution('next_open')
```

---

### enable_open_bar - 调整handle_bar运行时间

👑调用方法：
```python
enable_open_bar()
```

🔧作用：
- 在股票日级回测中，handle_bar执行时间调整为9:30
- 在分钟级回测中，handle_bar在9:30增加一次运行

📝示例：
```python
def init(context):
    enable_open_bar()

def handle_bar(context, bar_dict):
    order("300033.SZ", 100)
```

---

### set_margin_rate - 设置保证金比例

👑调用方法：
```python
set_margin_rate(symbol, long_value, short_value)
```

📚参数说明：
- `symbol`: 标的代码
- `long_value`: 做多保证金比例
- `short_value`: 做空保证金比例

📝示例：
```python
# 设置螺纹钢的保证金比例为9%
def init(context):
    set_margin_rate('RB', 0.09, 0.09)
```

---

### set_option_commission - 设置期权手续费

👑调用方法：
```python
set_option_commission(cost)
```

📚参数说明：
- `cost`: 单张期权合约的手续费(元)，默认为5元

📝示例：
```python
# 设置期权手续费为10元/张
def init(context):
    set_option_commission(10)
```

---

### set_option_slippage - 设置期权交易滑点

👑调用方法：
```python
set_option_slippage(rate)
```

📚参数说明：
- `rate`: 期权交易浮动滑点比例，默认为0.001

📝示例：
```python
# 设置期权交易滑点为双边0.004(单边0.002)
def init(context):
    set_option_slippage(0.004)
```

---

### set_discount_rate - 设置场外基金申购折扣率

👑调用方法：
```python
set_discount_rate(rate)
```

📚参数说明：
- `rate`: 基金申购折扣率，在0到1之间，默认为0.1

📝示例：
```python
def init(context):
    # 初始化策略时设置折扣率10%
    set_discount_rate(0.1)
```

---

### set_dividend_mode - 设置场外基金分红模式

👑调用方法：
```python
set_dividend_mode(mode)
```

📚参数说明：
- `mode`: 基金分红处理模式，可选 `cash`/`invest`
  - `cash`: 现金分红
  - `invest`: 红利再投资

📝示例：
```python
def init(context):
    #初始化策略时设置分红模式为红利再投资
    set_dividend_mode('invest')
```

---

## 数据函数

> 此部分数据接口仅可在策略回测以及模拟交易中调用

### subscribe - 订阅标的

👑调用方法：
```python
subscribe(id_or_symbols)
```

📚参数说明：
- `id_or_symbols`: 需要订阅的标的代码，支持单个订阅(str)或多个订阅(list)

🔧作用：
- 订阅标的，使合约池内合约增加

❗注意事项：
- 策略会根据订阅的标的所属的交易所交易时间的并集确定策略执行时间
- 在tick级回测中必须订阅合约，否则不会触发tick行情事件
- 在外汇(双向宝)策略中必须订阅合约
- 在T+D合约策略中必须订阅合约

📝示例：
```python
def init(context):
    #订阅螺纹主力合约
    subscribe('RB9999')
```

---

### unsubscribe - 取消订阅标的

👑调用方法：
```python
unsubscribe(id_or_symbols)
```

📚参数说明：
- `id_or_symbols`: 需要取消订阅的标的代码，支持单个(str)或多个(list)

📝示例：
```python
def after_trading(context):
    #取消订阅螺纹主力合约
    unsubscribe('RB9999')
```

---

### get_datetime - 获取当前bar的时间

👑调用方法：
```python
get_datetime()
```

🔧作用：
- 获取当前bar的时间

❗注意事项：
- 在tick级策略中使用时，返回当前交易日的开盘时间

📝示例：
```python
from datetime import timedelta as td
def handle_bar(context, bar_dict):
    # 获取当前bar的时间
    time = get_datetime()
    log.info(time)
    # 获取回测前一天日期
    yesterday_time = get_datetime() - td(days=1)
    yesterday_date = yesterday_time.strftime("%Y%m%d")
    log.info(yesterday_date)
```

---

### get_last_datetime - 获取上一个bar的时间

👑调用方法：
```python
get_last_datetime()
```

🔧作用：
- 获取上一个bar的时间

❗注意事项：
- 在tick级策略中使用时，返回前一交易日的收盘时间

📝示例：
```python
def handle_bar(context, bar_dict):
    # 获取上一个bar的时间
    last_datetime = get_last_datetime()
    log.info('回测前一个handle_bar调用时间：'+str(last_datetime))
```

---

### history - 获取股票历史行情

👑调用方法：
```python
history(
    symbol_list,
    fields,
    bar_count,
    fre_step,
    skip_paused=False,
    fq='pre',
)
```

📚参数说明：
- `symbol_list`: str或list，标的代码
- `bar_count`: 历史长度，例如 `bar_count=5`，表示获取过去5个时间步长的历史数据
- `fre_step`: 时间步长 'Xd'/'Xm'，X必须为正整数
- `skip_paused`: 是否跳过停牌数据
- `fq`: 复权选项
  - `None`: 不复权
  - `'pre'`: 前复权
  - `'post'`: 后复权

❗注意事项：
- 取日频历史行情时，不包含当前bar的数据；取分钟频历史行情，包含当前bar数据

📝示例：
```python
def handle_bar(context, bar_dict):
    #获取万科A与平安银行过去10日的收盘价与最高价
    price = history(['000001.SZ','000002.SZ'], ['close','high'], 10, '1d', False, 'pre')
    log.info('收盘价：'+str(price['close']))
    log.info('最高价：'+str(price['high']))
```

---

### history_future - 获取期货历史行情

👑调用方法：
```python
history_future(
    symbol_list,
    fields,
    bar_count,
    fre_step,
    is_panel=0
)
```

📚参数说明：
- `symbol_list`: str或list，标的代码
- `fields`: list，数据字段
- `bar_count`: 历史长度
- `fre_step`: 时间步长 'Xd'/'Xm'
- `is_panel`: 返回数据格式是否为panel，默认为0

📝示例：
```python
def handle_bar(context, bar_dict):
    price = history_future(context.symbol, ['close','high'], 10, '1d', is_panel=0)
    log.info(price)
```

---

### history_ticks - 获取历史tick行情快照

👑调用方法：
```python
history_ticks(
    symbol_list,
    fields,
    bar_count,
    is_panel=0
)
```

❗注意事项：
- 只能在tick级策略中使用

📝示例：
```python
def handle_tick(context, tick):
    price = history_ticks(context.symbol, ['open','prev_close'], 10, is_panel=0)
    log.info(price)
```

---

## 交易函数

### 股票交易函数

#### order - 根据数量下单

👑调用方法：
```python
order(id_or_ins, amount, price=None)
```

📚参数说明：
- `id_or_ins`: 合约代码，str
- `amount`: 下单数量，int，负数为卖出
- `price`: 限价单价格上界，float

❗注意事项：
- 下单失败可能由于：标的不存在、可用资金不足或可用持仓不足
- 买入股票时，下单数量受到当前账户可用资金的限制
- 卖出股票时，下单数量受到持仓可卖数量的影响

📝示例：
```python
def handle_bar(context, bar_dict):
    #开仓买入1手沪深300ETF
    order(g.index, 100, price=2.8)
```

---

#### order_value - 根据金额下单

👑调用方法：
```python
order_value(id_or_ins, cash_amount, price=None)
```

📚参数说明：
- `id_or_ins`: 合约代码，str
- `cash_amount`: 下单金额，float，负数为卖出
- `price`: 限价单价格上界，float

📝示例：
```python
def handle_bar(context, bar_dict):
    #开仓买入10万元沪深300ETF
    order_value(g.index, 100000, price=2.8)
```

---

#### order_percent - 根据比例下单

👑调用方法：
```python
order_percent(id_or_ins, percent, price=None)
```

📚参数说明：
- `id_or_ins`: 合约代码，str
- `percent`: 下单比例，float，负数为卖出
- `price`: 限价单价格上界，float

📝示例：
```python
def handle_bar(context, bar_dict):
    #开仓买入1成仓位的沪深300ETF
    order_percent(g.index, 0.1, price=2.8)
```

---

#### order_target - 根据目标持仓下单

👑调用方法：
```python
order_target(id_or_ins, amount, price=None)
```

📚参数说明：
- `id_or_ins`: 合约代码，str
- `amount`: 目标持仓数量，int
- `price`: 限价单价格上界，float

📝示例：
```python
def handle_bar(context, bar_dict):
    #调仓至持有1000份沪深300ETF
    order_target(g.index, 1000, price=2.8)
```

---

#### order_target_value - 根据目标持有金额下单

👑调用方法：
```python
order_target_value(id_or_ins, cash_amount, price=None)
```

📚参数说明：
- `id_or_ins`: 合约代码，str
- `cash_amount`: 目标持仓金额，float
- `price`: 限价单价格上界，float

📝示例：
```python
def handle_bar(context, bar_dict):
    #调仓至持有100000元市值沪深300ETF
    order_target_value(g.index, 100000, price=2.8)
```

---

#### order_target_percent - 根据目标持仓比例下单

👑调用方法：
```python
order_target_percent(id_or_ins, percent, price=None)
```

📚参数说明：
- `id_or_ins`: 合约代码，str
- `percent`: 目标持仓比例，float
- `price`: 限价单价格上界，float

📝示例：
```python
def handle_bar(context, bar_dict):
    #调仓至持有1成仓位沪深300ETF
    order_target_percent(g.index, 0.1, price=2.8)
```

---

#### get_orders - 获得委托详情

👑调用方法：
```python
get_orders(order_id)
```

📚参数说明：
- `order_id`: 订单编号，由下单函数返回

📝示例：
```python
def handle_bar(context, bar_dict):
    odr_id = order('000001.SZ', 200)
    log.info(get_orders(odr_id))
```

---

#### get_open_orders - 获取当日所有未完成委托详情

👑调用方法：
```python
get_open_orders(order_id)
```

📝示例：
```python
def handle_bar(context, bar_dict):
    odr_id_1 = order('000001.SZ', 200)
    odr_id_2 = order('600519.SH', 200)
    log.info(get_open_orders())
```

---

#### get_tradelogs - 获取当日所有成交详情

👑调用方法：
```python
get_tradelogs()
```

🔧作用：
- 查询函数，用于获取当日所有成交详情，返回trade成交对象的list

---

#### cancel_order - 撤销未完成委托订单

👑调用方法：
```python
cancel_order(order)
```

📚参数说明：
- `order`: 可以是order订单对象，也可以是订单id

📝示例：
```python
def handle_bar(context, bar_dict):
    id = order('000001.SZ', 1000)
    orders = get_open_orders(id)
    if len(orders) > 0:
        cancel_order(orders)
```

---

#### cancel_order_all - 撤销所有未完成委托订单

👑调用方法：
```python
cancel_order_all()
```

---

### 期货交易函数

#### order_future - 根据数量下单

👑调用方法：
```python
order_future(symbol, amount, offset_flag, order_type, limit_price=None)
```

📚参数说明：
- `symbol`: 合约代码，str
- `amount`: 委托数量（手），float
- `offset_flag`: 开平仓标识，str，'open'为开仓，'close'为平仓
- `order_type`: 多空仓标识，str，'long'为多仓，'short'为空仓
- `limit_price`: 限定价格，float，默认为None表示市价单

📝示例：
```python
def init(context):
    set_subportfolios([{'type':'FUTURE','cash':10000000}])
    context.symbol = 'RB1812'

def handle_bar(context, bar_dict):
    #下单10手螺纹钢1812合约，开多仓
    order_future(context.symbol, 10, "open", "long", limit_price=None)
```

---

#### order_close_today - 平今仓单

👑调用方法：
```python
order_close_today(symbol, amount, order_type, limit_price=None)
```

🔧作用：
- 平今仓单，仅仅能够平掉今天新开的仓位

📝示例：
```python
def handle_bar(context, bar_dict):
    #下单10手螺纹钢1812合约，开多仓
    order_future(context.symbol, 10, "open", "long")
    #平今仓5手螺纹钢1812合约
    order_close_today(context.symbol, 5, 'long', limit_price=None)
```

---

### 期权交易函数

#### order_option - 期权下单

👑调用方法：
```python
order_option(order_book_id, amount, side, position_effect, price=None)
```

📚参数说明：
- `order_book_id`: 期权代码，str
- `amount`: 委托数量（手），float
- `side`: 方向，str，'buy'为多仓，'sell'为空仓
- `position_effect`: 开平仓，str，'open'为开仓，'close'为平仓
- `price`: 限定价格，float，默认为None表示市价单

📝示例：
```python
def init(context):
    set_subportfolios([{'cash': 100000, 'type': 'option'}])
    set_option_commission(5)
    g.ins = '10001485.SH'
    g.day = 1

def handle_bar(context, bar_dict):
    if g.day == 1:
        order_option(g.ins, 10, 'buy', 'open')
    elif g.day == 2:
        order_option(g.ins, 10, 'sell', 'close')
    g.day += 1
```

---

### 场外基金交易函数

#### order_fund - 申购基金

👑调用方法：
```python
order_fund(order_book_id, value)
```

📚参数说明：
- `order_book_id`: 基金代码，str
- `value`: 下单金额，float

❗注意事项：
- 只支持金额下单
- 下单成功返回order_id，下单失败返回None

📝示例：
```python
def init(context):
    set_subportfolios([{'cash': 100000, 'type': 'fund'}, {'cash': 100000, 'type': 'future'}, {'cash': 100000, 'type': 'stock'}])
    context.ins = '000717.OF'

def handle_bar(context, bar_dict):
    order_id = order_fund(context.ins, 1000)
    log.info('申购', order_id)
```

---

#### redeem_fund - 赎回基金

👑调用方法：
```python
redeem_fund(order_book_id, amount)
```

📚参数说明：
- `order_book_id`: 基金代码，str
- `amount`: 下单份额，float

❗注意事项：
- 只支持份额下单

---

## 枚举常量

### ORDER_STATUS - 委托状态

| 枚举值 | 含义 |
|--------|------|
| PENDING_NEW | 创建中 |
| ACTIVE | 未成交 |
| FILLED | 已成交 |
| REJECTED | 废单 |
| PENDING_CANCEL | 取消中 |
| CANCELLED | 已取消 |

---

## 重要对象

### context账户对象

🔧作用：
- 全局对象，存储策略信息(context.run_info)，账户持仓数据(context.portfolio)，也可用于储存自定义全局变量。仅在策略框架内可用

❗注意事项：
- 自定义的全局变量尽可能存在 `g` 中而不是 `context`，避免系统变量被覆盖

📝示例：
```python
def init(context):
    context.fired = True
    log.info(context.run_info)
    log.info(context.portfolio)

def handle_bar(context, bar_dict):
    if context.fired:
        odr_id = order('000001.SZ', 100)
        context.fired = False
    log.info(context.portfolio.positions)
    log.info(context.portfolio.stock_account.positions)
    log.info(context.portfolio.positions['000001.SZ'])
```

---

### bar_dict数据对象

🔧作用：
- 全局对象，用于储存当前时间的bar行情数据。仅在策略框架内可用

❗注意事项：
- 使用股票API时，无需订阅
- 使用期货API时，需要使用 `subscribe` 函数订阅

---

### order订单对象

🔧作用：
- on_order函数推送,或使用get_order/get_orders/get_open_orders函数查询。仅在策略框架内可用

❗注意事项：
- 可结合委托数量、成交数量、委托状态来判断区分未成交、部分成交、全撤、部成部撤的状态

---

### trade成交对象

🔧作用：
- on_trade函数推送,或使用get_tradelogs函数查询。仅在策略框架内可用

❗注意事项：
- 有成交时就会推送，不代表订单完全成交

---

### g全局变量对象

🔧作用：
- 全局对象，用于储存全局变量。仅在策略框架内可用

❗注意事项：
- 自定义的全局变量尽可能存在 `g` 中而不是 `context`，避免系统变量被覆盖

📝示例：
```python
def init(context):
    #设置要交易的股票
    g.contract = '300033.SZ'

def handle_bar(context, bar_dict):
    order(g.contract, 1000)
```

---

## 辅助函数

### log - 日志函数

👑调用方法：
```python
log.info(content)
log.warn(content)
log.error(content)
```

📚参数说明：
- `content`: 需要打印输出的日志内容

🔧作用：
- 三种不同级别的打印函数，级别排序：error > warn > info

❗注意事项：
- `log.error` 执行后，整个策略会终止回测运行
- 研究环境中同样可以使用

📝示例：
```python
def handle_bar(context, bar_dict):
    time = get_datetime()
    log.info('目前Bar时间:' + str(time))
```

---

### record - 画图函数

👑调用方法：
```python
record(**kwargs)
```

📚参数说明：
- 可变参数：key为曲线名称，value为当前日期下曲线对应的值

📝示例：
```python
#画出平安银行的5、10、20日均线走势图
def handle_bar(context, bar_dict):
    value = history('000001.SZ', ['close'], 20, '1d', True, fq='pre')
    MA5 = value['close'].iloc[-5:].mean()
    MA10 = value['close'].iloc[-10:].mean()
    MA20 = value['close'].iloc[-20:].mean()
    record(MA5=MA5, MA10=MA10, MA20=MA20)
```

---

### enable_profile - 性能分析函数

👑调用方法：
```python
enable_profile(func_list)
```

📚参数说明：
- `func_list`: 所需分析函数的名称，不填默认分析所有函数

🔧作用：
- 获取策略中各个函数的运行时间

---

## 工具函数

### normalize_symbol - 股票代码格式转换

👑调用方法：
```python
normalize_symbol(str, type)
```

📚参数说明：
- `str`: 股票、基金代码的字符串格式
- `type`: 转换代码类型，`'stock'`代表股票，`'ota'`代表基金，默认为`'stock'`

🔧作用：
- 将其他形式的股票（基金）代码转换为SuperMind的股票（基金）代码形式

📝示例：
```python
def handle_bar(context, bar_dict):
    log.info(normalize_symbol('300033', 'stock'))
```

---

### write_file - 保存文件函数

👑调用方法：
```python
write_file(path, content, append=False)
```

📚参数说明：
- `path`: str，相对路径，研究环境路径
- `content`: 需要保存的内容，str格式或unicode格式
- `append`: bool，是否是追加模式，默认为False

📝示例：
```python
def handle_bar(context, bar_dict):
    write_file('test.txt', str(context.stocks_list))
```

---

### read_file - 读取文件函数

👑调用方法：
```python
read_file(path)
```

📚参数说明：
- `path`: str，相对路径，研究环境文件路径

📝示例：
```python
def handle_bar(context, bar_dict):
    data = read_file('test.txt')
    log.info(data)
```

---

### list_file - 查询研究环境指定路径下的文件

👑调用方法：
```python
list_file(path, isfile=None, isdir=None, abspath=True)
```

📚参数说明：
- `path`: str，研究环境文件路径
- `isfile`: bool，是否返回文件，默认为None
- `isdir`: bool，是否返回文件夹，默认为None
- `abspath`: bool，是否返回绝对路径，默认为True

---

### copy_file - 复制/剪贴文件或文件夹

👑调用方法：
```python
copy_file(src, dst, move=False)
```

📚参数说明：
- `src`: str，需要操作的文件或文件夹的路径
- `dst`: str，目标路径
- `move`: bool，是否剪贴，默认为False

❗注意事项：
- 可以利用此函数新建文件夹：`copy_file(None, 'new_folder')`

---

### remove_file - 删除文件或文件夹

👑调用方法：
```python
remove_file(path, trash=True)
```

📚参数说明：
- `path`: str，需要删除文件/文件夹的路径
- `trash`: bool，是否移入回收站，默认为True

---

### notify_push - 消息推送函数

👑调用方法：
```python
notify_push(
    content,
    channel='wxpusher',
    subject='SuperMind消息提醒',
    email_list=None,
    uids=None,
    topic_ids=None,
    group_id=None,
    url=None,
    payload=None,
)
```

📚参数说明：
- `content`: 需要推送的消息文本
- `channel`: 目前支持微信推送、webhook，参数值分别为 `"wxpusher"`、`"webhook"`
- `subject`: 消息主题
- `uids`: list，channel为wxpusher需要填写，用户的UID
- `url`: str，channel为webhook需要填写，webhook地址
- `payload`: dict，channel为webhook需要填写，消息格式

📝示例：
```python
try:
    raise
except:
    # 微信推送
    notify_push(
        '程序报错',
        channel='wxpusher',
        subject='SuperMind消息提醒',
        uids='XXXXXX',
    )
    # 钉钉webhook推送
    notify_push(
        '程序报错',
        channel='webhook',
        url='XXXXXX',
        payload={"msgtype": "text", "text": {"content": "$content"}},
    )
```

---

### custom_sector - 自选板块

👑调用方法：
```python
custom_sector(name=None, action='query', symbol=None, rename=None)
```

📚参数说明：
- `name`: str，板块名称
- `action`: str，操作类型
  - `insert`: 新建板块
  - `update`: 更新指定板块的股票列表或重命名
  - `append`: 在指定板块中新增股票
  - `pop`: 移除指定板块内的个别股票
  - `remove`: 移除指定板块
- `symbol`: list，股票列表
- `rename`: str，重命名板块名称

📝示例：
```python
custom_sector()  # 返回所有板块的dataframe
custom_sector('板块1')  # 返回板块1的属性和股票
custom_sector('板块1', 'insert', ['000001.SZ'])  # 新建板块1的股票列表
custom_sector('板块1', 'update', ['000001.SZ'], '新名字')  # 更新板块1的股票列表或名字
custom_sector('板块1', 'append', ['000001.SZ'])  # 增加板块1的股票列表
custom_sector('板块1', 'pop', ['000001.SZ'])  # 移除板块1的股票
custom_sector('板块1', 'remove')  # 删除板块1
```

---

## 通用数据接口

### 行情资金数据

#### get_price - 行情数据

👑调用方法：
```python
get_price(
    securities,
    start_date=None,
    end_date='20180101',
    fre_step='1d',
    fields=None,
    skip_paused=False,
    fq='pre',
    bar_count=0,
    is_panel=False,
)
```

📚参数说明：
- `securities`: str或list，标的代码
- `start_date`: str,int,float,datetime-like，起始时间，不能和bar_count共存
- `end_date`: str,int,float,datetime-like，结束时间
- `fre_step`: str，时间步长，支持分钟、日
  - `'xd'`: x为正整数，代表x天
  - `'xm'`: x为正整数，代表x分钟
- `fields`: list，需要获取的字段
- `skip_paused`: bool，是否跳过停牌，默认为不跳过
- `fq`: str，复权模式
  - `None`: 不复权
  - `'post'`: 后复权
  - `'pre'`: 动态前复权
- `bar_count`: int，历史长度，不为0时start_date必须为None
- `is_panel`: bool，返回数据格式，默认为False

📝示例：
```python
# 获取平安银行股票, 万科A, 贵州茅台2023年2月1日前3天的收盘价、最高价、最低价
value = get_price(['000001.SZ','000002.SZ','600519.SH'], None, '20230201', '1d', ['close', 'high', 'low'], True, None, 3, is_panel=1)
# 打印收盘价数据
print(value['close'])
```

---

#### get_current - 当前bar行情数据

👑调用方法：
```python
get_current(securities)
```

📚参数说明：
- `securities`: str或list，标的代码

🔧作用：
- 获取获取多只证券当前bar的行情数据。仅在策略框架内可用。

---

#### get_call_auction - 开盘竞价成交信息

👑调用方法：
```python
get_call_auction(symbol, dt=None)
```

📚参数说明：
- `symbol`: str，标的代码
- `date`: str,int,float,datetime-like，结束时间

📝示例：
```python
get_call_auction(['000001.SZ'], '20230613')
```

---

#### get_price_future - 期货行情数据

👑调用方法：
```python
get_price_future(
    symbol_list,
    start_date,
    end_date,
    fre_step,
    fields=None,
    bar_count=0,
    is_panel=0,
)
```

📝示例：
```python
# 获取IC2304、IF2304两个标的在2023年4月6日前3天的收盘价、最高价、最低价
value = get_price_future(
    symbol_list=['IC2304','IF2304'],
    start_date=None,
    end_date='20230406',
    fre_step='1d',
    fields=['close', 'high', 'low'],
    bar_count=3,
    is_panel=1
)
print(value['close'])
```

---

#### get_candle_stick - 蜡烛图数据

👑调用方法：
```python
get_candle_stick(
    securities,
    end_date='20180101',
    fre_step='1d',
    fields=None,
    skip_paused=False,
    fq='pre',
    bar_count=0,
    is_panel=False,
)
```

📚参数说明：
- `fre_step`: str，时间步长，支持分钟、日、周、月、年
  - 分钟：支持 '1m','5m','15m','30m','60m'
  - 日频：支持自定义天数 'nd'
  - 周：'week'
  - 月：'month'
  - 年：'year'

📝示例：
```python
# 获取600519.SH、000002.SZ两个标的在2023年8月1日前3个月线的行情数据
data = get_candle_stick(
    ['600519.SH','000002.SZ'],
    end_date='20230801',
    fre_step='month',
    fields=['open', 'close', 'high', 'low', 'volume'],
    skip_paused=False,
    fq='pre',
    bar_count=3,
    is_panel=0
)
```

---

#### get_last_tick - 获取实时行情快照数据

👑调用方法：
```python
get_last_tick(securities, fields)
```

📚参数说明：
- `securities`: str或list，标的代码
- `fields`: list，需要获取的字段

❗注意事项：
- 获取当日数据时，响应时间超过六秒会报超时错误

📝示例：
```python
from mindgo_api import *
# 获取平安银行的最新价
data = get_last_tick('000001.SZ', ['current'])
print(data)
```

---

#### get_tick - 获取历史行情快照数据

👑调用方法：
```python
get_tick(securities, start_date, end_date, fields)
```

📚参数说明：
- `securities`: str或list，标的代码
- `start_date`: str,int,float,datetime-like，起始时间
- `end_date`: str,int,float,datetime-like，结束时间
- `fields`: list，需要获取的字段

📝示例：
```python
# 获取平安银行的2023年8月1日9点23分至9点30分的成交价
data = get_tick('000001.SZ', '20230801 09:23', '20230801 09:30', ['current'])
print(data)
```

---

#### get_stats - 统计涨跌区间个股数量

👑调用方法：
```python
get_stats(date=None)
```

📚参数说明：
- `date`: str，查询日期，默认当日

🔧作用：
- 获取每日/实时行情中各个涨跌区间的个股数量

❗注意事项：
- 一共有21个涨跌幅区间：(无穷小,-9)，[-9,-8)...[-1,0),[0],(0,1]...(9,无穷大)

📝示例：
```python
# 获取2023年8月10日全市场股票的涨跌幅区间
data = get_stats('20230810')
print(data)
```

---

#### get_resistance_support - 压力支撑位数据

👑调用方法：
```python
get_resistance_support(
    symbol_list,
    start_date=None,
    end_date='20180101',
    fre_step='1d',
    fields=[],
    bar_count=0,
    is_panel=0,
)
```

📚参数说明：
- `fre_step`: str，时间步长，支持 '1d','30m','5m' 三种步长
- `fields`: list，需要获取的字段
  - 'resistance_line'：价格压力位(元)
  - 'support_line'：价格支撑位(元)

📝示例：
```python
# 000001.SZ在2023年8月1日至2023年8月10日阻力线的日数据
data = get_resistance_support(
    symbol_list='000001.SZ',
    start_date='20230801',
    end_date='20230810',
    fre_step='1d',
    fields=['resistance_line'],
    bar_count=None,
    is_panel=0
)
print(data)
```

---

#### get_extras - 获取基金净值数据

👑调用方法：
```python
get_extras(
    security_list,
    start_date=None,
    end_date='20180101',
    fields=None,
    count=None,
    is_panel=False,
)
```

📚参数说明：
- `security_list`: list，标的代码
- `fields`: list，需要获取的字段
  - 'unit_net_value'：单位净值(元/份)
  - 'acc_net_value'：累计净值(元/份)
  - 'pre_net_value'：复权净值(元/份)
- `count`: int，历史长度，不为None时start_date必须为None
- `is_panel`: bool，返回数据格式，默认为False

---

> 文档来源：https://quant.10jqka.com.cn/view/help/4
