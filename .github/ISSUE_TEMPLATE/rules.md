---
name: 规则问题
about: 撮合、费用、交易规则或结算和实盘对不上
labels: rules
---

**用的是**

<!-- TickSim Cloud（免费版 / 专业版），或自部署；SDK 版本：python -c "import ticksim; print(ticksim.__version__)" -->

**哪一笔委托或成交**

- 代码和时间：<!-- 比如 510300.SH，2026-12-24 09:30:05 -->
- 委托：<!-- 方向、价格、数量、委托类型；委托 id -->
- TickSim 的结果：<!-- 成交价、数量、费用，或废单原因（reject_reason） -->

**实盘应该是什么样**

<!-- 依据：交易所规则条文、券商的成交回报、行情软件的盘口截图等 -->

<!-- 附上委托和成交（GET /orders、GET /trades 的返回）会快很多。不要贴令牌和 API Key。 -->
