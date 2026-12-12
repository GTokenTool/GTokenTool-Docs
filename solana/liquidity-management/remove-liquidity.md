---
description: 从 Raydium / PumpSwap / Meteora 等直连池撤出流动性，服务费 0.005 SOL / 次。
---

# Solana移除流动性教程

**[打开工具](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)** <!-- tool-cta -->

GTokenTool 的**移除流动性**工具按「代币合约 + 报价代币 + 池类型」查找你的直连仓位，签名后把对应 SOL 与代币撤回钱包。

平台服务费为 **0.005 SOL / 次**（页面：`费用 0.005 SOL`）。网络费另付。

支持：**Raydium AMM V4、CPMM、CLMM、PumpSwap、Meteora DAMM V2**。

## 准备事项

1. 持有该仓位的 Solana 钱包（[Phantom 安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)），网络 **Solana Mainnet**。
2. 预留 **0.005 SOL** + 网络费。
3. 加池时使用的池类型与报价币（SOL / USDT / USDC）。

## 操作步骤

### 1. 打开移除流动性页面并连接钱包

打开页面：[https://sol.gtokentool.com/zh-CN/liquidityManagement/remove](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)

<figure><img src="../../.gitbook/assets/liq-04-remove-form.png" alt="移除流动性空态表单"><figcaption><p>Solana移除流动性（未连接 / 费用 0.005 SOL）</p></figcaption></figure>

### 2. 填写代币、报价币与池类型

选择与加池时一致的 **V4 / CP / CL / PS / D2**，输入代币合约与报价币。工具只认类型一致的直连池。

### 3. 查看仓位并设置移除数量

显示池子 ID、LP 总量与你的 LP 余额后：

* AMM / CPMM / PumpSwap：按 **LP 数量** 撤出，可用 25/50/75/100% 快捷键。
* CLMM / DAMM V2：按 **0–100%** 比例撤出；100% 会关闭 position NFT。

### 4. 签名确认

确认费用 **0.005 SOL** 后签名。撤出的资产回到当前连接钱包。页面不提前给出精确到账预估，以链上结算为准。

## 结果与注意事项

* 查不到仓位：多半是报价币或池类型选错，或仓位在别的 DEX。
* 若要永久放弃撤池，请改用[燃烧流动性](burn-liquidity.md)。
* PumpSwap 多仓位可改用[批量移除](batch-remove-liquidity.md)。

## 常见问题

### Q: 撤池前能看到拿回多少吗？

**A:** 页面展示池与 LP 信息；实际数量按成交时池内比例结算。

### Q: 除了 0.005 SOL 还要付什么？

**A:** Solana 网络费与优先费，由连接钱包支付。

## 连接 GTokenTool

* **Telegram 社群**：[加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 GitBook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> **风险提示与免责声明**
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
