# SuperMind 量化策略交流社区

> **声明**：本仓库为**非官方**社区交流项目。API 文档来源于[同花顺 SuperMind 官方平台](https://quant.10jqka.com.cn/)，仅供学习参考。

欢迎来到 SuperMind 量化策略交流社区！这里是量化爱好者分享、学习、交流的开放空间。

## 仓库目的

这个仓库旨在为 SuperMind 量化平台的用户提供一个**开放的策略交流平台**：

- 分享你的量化策略 Jupyter Notebook (`.ipynb`)
- 学习他人的策略思路和代码实现
- 交流量化交易心得和经验
- 共同进步，共同成长

## 欢迎贡献

**我们热烈欢迎每一位量化爱好者的参与！** 无论你是量化新手还是资深玩家，你的每一份贡献都非常宝贵：

- 一个简单的均线策略？欢迎！
- 一个复杂的多因子模型？太棒了！
- 一个数据分析的小技巧？我们需要！
- 发现了文档的错误？请告诉我们！

**不要担心你的代码不够完美**——分享本身就是学习的过程。你的策略可能会启发他人，他人的反馈也会帮助你成长。

## 如何贡献

### 提交策略

1. **Fork** 本仓库
2. 在 `strategies/` 目录下创建你的 `.ipynb` 文件
3. 文件命名建议：`策略类型_简短描述.ipynb`，例如：
   - `均线策略_双均线交叉.ipynb`
   - `因子选股_市值动量.ipynb`
   - `期货套利_跨期价差.ipynb`
4. 在 notebook 开头添加简要说明：
   - 策略思路
   - 适用品种
   - 注意事项
5. 提交 **Pull Request**

### 提交规范

- 确保代码可以在 SuperMind 平台运行
- 删除敏感信息（如账户信息）
- 添加必要的中文注释，方便他人理解
- 如有引用他人策略，请注明出处

### 报告问题

发现 bug 或有建议？欢迎 [创建 Issue](../../issues/new)！

## 仓库结构

```
.
├── README.md                 # 本文件
├── CONTRIBUTING.md           # 贡献指南
├── supermind_api_doc.md      # SuperMind API 官方文档
└── strategies/               # 策略文件目录
    ├── 股票/                 # 股票策略
    ├── 期货/                 # 期货策略
    ├── 期权/                 # 期权策略
    └── 其他/                 # 其他策略
```

## SuperMind 平台简介

SuperMind 是同花顺旗下的量化交易平台，支持：

- **多品种** - 股票、期货、期权、基金、外汇、T+D
- **多周期** - 日线、分钟线、Tick 级别
- **完整回测** - 历史回测、滑点手续费模拟
- **实盘交易** - 模拟盘与实盘对接

### 快速开始示例

```python
from mindgo_api import *

def init(context):
    set_benchmark('000300.SH')  # 沪深300基准
    context.symbol = '000001.SZ'  # 平安银行

def handle_bar(context, bar_dict):
    # 简单的买入逻辑
    order(context.symbol, 100)
```

更多 API 详情请参考 [supermind_api_doc.md](./supermind_api_doc.md)

## 相关链接

- 官方平台: https://quant.10jqka.com.cn/
- 社区论坛: https://quant.10jqka.com.cn/view/community
- 官方支持: SuperMind@myhexin.com

## 行为准则

- 尊重每一位贡献者
- 友善交流，互帮互助
- 不分享可能造成市场操纵的策略
- 不分享任何非法获取的数据或代码

## 免责声明

- 本仓库所有策略仅供学习交流，不构成投资建议
- API 文档版权归同花顺所有
- 量化交易有风险，投资需谨慎

---

**一起来建设这个社区吧！** 期待你的第一个 Pull Request！
