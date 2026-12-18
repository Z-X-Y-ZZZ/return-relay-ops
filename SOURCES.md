# 来源与改造边界
核对日期：2026-12-18。仅从发布者一手资料提取机制；下列网址为阅读依据，不是普遍适用的规则。
- Shopify Help，[Processing and managing returns](https://help.shopify.com/en/manual/fulfillment/managing-orders/returns/processing-returns)：退货可以分次处理，验货、库存与退款时点各有选择。设计推论：把“某件到仓”与“某笔已退”拆成两个结论。
- Shopify Help，[Refunding orders](https://help.shopify.com/en/manual/fulfillment/managing-orders/refunding-orders)：退款可部分发生，可与实物入库分开；一笔订单可对应多交易。设计推论：当前试点保守排除混合付款；同一回执跨件需人工分摊。
- [Vendure 官方 Refund 实体](https://docs.vendure.io/current/framework/reference/typescript-api/entities/refund) 与 [项目仓库](https://github.com/vendurehq/vendure)：实体把退款状态、交易标识、行、支付关联及金额分列。启发本表的凭证与状态，不使用其源码、字段代码或图标。
- 原创部分：双链队列、稳定单件键、三方转接、保守拦截、容量示例、全部合成案例与书面口径。未复制 Shopify 文档或 Vendure 仓库文件；上游名称、商标及政策不在我们的许可范围。开源不意味着可复制顾客订单或证明供应商认可。

新增仓库调研、版本与许可边界见 [上游借鉴与差距](docs/上游借鉴与差距.md)。
