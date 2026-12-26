<div align="center">

<img src="images/logo.svg" width="96" alt="TickSim">

# TickSim

**A 股模拟券商：按交易所规则用真实行情撮合，你的 Python 程序通过 SDK 或 REST 下单。**

[![PyPI server](https://img.shields.io/pypi/v/ticksim-server?label=server)](https://pypi.org/project/ticksim-server/)
[![PyPI SDK](https://img.shields.io/pypi/v/ticksim?label=sdk)](https://pypi.org/project/ticksim/)
![Python](https://img.shields.io/badge/python-3.9%2B-blue)
![Platforms](https://img.shields.io/badge/platform-linux%20%7C%20macos%20%7C%20windows-lightgrey)

[官网](https://ticksim.cn) · [文档](https://ticksim.cn/docs) · [快速开始](https://ticksim.cn/docs/quickstart) · [安装](https://ticksim.cn/docs/install) · [Python SDK](https://ticksim.cn/docs/reference/sdk) · [更新记录](https://ticksim.cn/docs/changelog)

</div>

> **公测中**：接口和数据格式可能还会调整，稳定后开放源码（MIT）。

![交易页：当日委托和成交，每笔成交写着用到的盘口](images/trade-dark.webp)

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="images/account-dark.webp" width="100%" alt="账户：收益走势和分析"><br>
      <b>账户</b>：收益走势、回撤、夏普比率，和沪深300 等基准对比
    </td>
    <td width="50%" valign="top">
      <img src="images/market-dark.webp" width="100%" alt="行情：全市场排行"><br>
      <b>行情</b>：沪深京 A 股、ETF、可转债、指数的实时排行
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="images/runs-dark.webp" width="100%" alt="运行：常驻和定时"><br>
      <b>运行</b>：策略包绑定账户，常驻或每个交易日定时运行
    </td>
    <td width="50%" valign="top">
      <img src="images/quote-dark.webp" width="100%" alt="个股：分时、K 线和五档"><br>
      <b>个股</b>：分时、K 线和五档盘口，旁边直接买卖
    </td>
  </tr>
</table>

<p align="center">
  <img src="images/mobile-trade-dark.webp" width="260" alt="手机上下单"><br>
  <b>手机</b>：控制台在手机上也能看盘、下单
</p>

<p align="center"><a href="screenshots/README.md">更多截图 →</a></p>

你的程序通过 Python SDK 或 REST 接口下单，TickSim 跟着盘中实时行情按交易所规则撮合、结算、记账，不连真实券商。程序可以在你自己的电脑上跑，也可以交给 TickSim 每个交易日定时或盘中常驻运行。可以直接用 TickSim Cloud，也可以把服务端部署在自己的机器上。

## 特点

- **按交易所规则撮合**：集合竞价、涨跌停与封板排队、价格笼子、T+1、申报数量、佣金 / 印花税 / 过户费、分红送转、日终结算。
- **盘口逐档成交**：市价单和穿价的限价单逐档吃盘口，每笔成交记下依据和用到的盘口；拿不准时宁可少成交。
- **普通 Python 脚本**：`def main()` 里下单，不继承任何框架；内置 9 个模板（定时调仓、均线择时、网格、止盈止损、条件单……）。
- **按时运行**：绑定一个账户后常驻（崩溃自动重启、交易日盘前拉起）或每个交易日定时跑一次；程序拿到的令牌只能操作绑定的账户。
- **本地行情**（自部署）：每天收盘后增量更新到本机，`ts.local` 读全市场 K 线、复权因子、标的信息，不限额。
- **给人也给 AI 用**：网页控制台（手机上可用）、OpenAPI、WebSocket 推送，每页文档都有 Markdown 版本和说明书 [`llms.txt`](https://ticksim.cn/llms.txt)。

TickSim 不做回测，不接真实券商，只有 A 股（沪深京股票、ETF、LOF、可转债）。

## 快速开始

两种用法，撮合规则、接口和 SDK 都一样，换地址和令牌就能互相切换。

| | TickSim Cloud | 自部署 |
|---|---|---|
| 开始 | 打开 [ticksim.cn](https://ticksim.cn) 注册 | `uvx ticksim-server serve` |
| 实时行情 | 平台提供 | 自己的 easytick API Key，实时撮合最低要旗舰版 |
| 本地行情（`ts.local`） | 没有 | 有，不限额 |
| 程序在哪运行 | 你的电脑；托管运行是专业版功能 | 你的电脑或服务器 |

### TickSim Cloud

打开 [ticksim.cn](https://ticksim.cn)，点「注册」用邮箱注册，有免费版。登录后在控制台新建一个模拟账户和一个 API 令牌，然后：

```bash
pip install --pre ticksim        # 或 uv add ticksim；版本号带 .dev，pip 要加 --pre
export TICKSIM_URL=https://app.ticksim.cn TICKSIM_TOKEN=<令牌>   # 令牌在 TickSim Cloud 控制台新建
```

```python
from ticksim import TickSim
acc = TickSim().account("<账户 id>")                                        # 控制台里新建的模拟账户（10 位数字）
print(acc.buy("510300.SH", 1000, price=acc.quote("510300.SH")["last"]))   # 按最新价限价买 1000 份沪深300ETF
```

### 自部署

服务端 `ticksim-server` 是一个二进制，网页、接口和文档都在里面，数据存在本机。预编译的有 Linux x86_64 / aarch64、macOS（Apple 芯片 / Intel）和 Windows x86_64。

```bash
uvx ticksim-server serve             # 不装，直接启动；或 pip install --pre ticksim-server 之后 ticksim-server serve
```

第一次运行在 `~/.ticksim` 建好配置和数据目录，打印一个打开就登录的地址。

撮合要实时行情：把 easytick 的 API Key 写进 `~/.ticksim/ticksim.yaml` 的 `easytick.api_key`，重启服务。Key 在 [easytick 官网](https://easytick.cn) 注册获取，实时撮合要用到推送，最低需要旗舰版。没有 Key 也能开户、下单、导入演示数据，只是委托不会成交。

```bash
pip install --pre ticksim
export TICKSIM_TOKEN=$(uvx ticksim-server token) # 地址默认 http://127.0.0.1:8600
```

```python
from ticksim import TickSim

ts = TickSim()
acc = ts.account(ts.accounts.create("演示"))      # 开户，账户 id 由系统生成（10 位数字）
q = acc.quote("510300.SH")                       # 最新价、涨跌停、是否停牌
print(acc.buy("510300.SH", 1000, price=q["last"]))
```

安装、配置和国内镜像见 [安装](https://ticksim.cn/docs/install)。

两种用法下，交易时段内都按盘口成交。废单（比如休市时下的单）不抛异常：返回的委托 `status` 是 `rejected`，`reject_reason` 写了原因和改法。打开网页的「交易」页能看到这笔委托和成交。

SDK 只依赖标准库，Python 3.9 及以上。国内下载慢时加 `-i https://pypi.tuna.tsinghua.edu.cn/simple`（清华）或 `-i https://mirrors.cloud.tencent.com/pypi/simple`（腾讯云）。

### 交给 TickSim 运行

```bash
uv tool install ticksim              # 策略包命令
ticksim new my_bot -t rebalance      # 从模板生成策略包；ticksim new --list 看全部模板
ticksim deploy my_bot --at 14:50     # 新开一个账户，每个交易日 14:50 跑一次；--daemon 改成常驻
ticksim runs my_bot --log            # 最近一次运行的输出
```

自部署时程序跑在你自己的机器上（要装 [uv](https://docs.astral.sh/uv/)）；TickSim Cloud 上这是专业版的托管运行，见 [定价](https://ticksim.cn/pricing)。

### 用 AI 助手接入

让 Claude Code、Cursor、Codex 或网页版 AI 帮你写程序、下单：见 [用 AI 助手接入](https://ticksim.cn/docs/tutorials/ai)（复制给 AI 的提示词、各工具的配法）。

## 文档

- [TickSim 是什么](https://ticksim.cn/docs) · [快速开始](https://ticksim.cn/docs/quickstart) · [安装](https://ticksim.cn/docs/install) · [用 AI 助手接入](https://ticksim.cn/docs/tutorials/ai) · [策略模板](https://ticksim.cn/docs/guides/templates)
- [撮合规则](https://ticksim.cn/docs/rules/matching) · [交易规则](https://ticksim.cn/docs/rules/trading) · [费用](https://ticksim.cn/docs/rules/fees) · [和实盘差多少](https://ticksim.cn/docs/guides/faq)
- [Python SDK](https://ticksim.cn/docs/reference/sdk) · [错误码](https://ticksim.cn/docs/reference/errors) · [更新记录](https://ticksim.cn/docs/changelog) · [说明书 llms.txt](https://ticksim.cn/llms.txt)

## 公测

- 公测版的 `ticksim-server` 二进制可以免费使用；稳定后在这个仓库以 MIT 协议开放源码。
- 接口、SDK 和数据格式可能还会调整；不兼容的改动都写进 [更新记录](https://ticksim.cn/docs/changelog)，写明怎么改。
- 升级时自动迁移本地数据，账户、委托、成交和策略包都保留。

## 反馈

使用问题、规则疑问、功能建议都可以来 QQ 交流群聊，用手机 QQ 扫码加入：

<img src="https://ticksim.cn/brand/qq-group.webp" alt="TickSim QQ 交流群二维码" width="200">

欢迎提 [issue](https://github.com/ticksim-org/ticksim/issues/new/choose)：安装问题、bug、撮合或交易规则和实盘对不上、想要的功能、文档哪里没写清楚都可以。公测期间暂不接受 PR。安全问题请不要公开提 issue，发邮件到 support@ticksim.cn。

模拟结果不代表实盘收益，也不构成投资建议。
