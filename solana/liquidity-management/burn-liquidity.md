---
description: 销毁 Raydium / PumpSwap / Meteora 等池的 LP 或仓位 NFT，永久放弃撤池权益；服务费 0.01 SOL。
---

# Solana燃烧流动性池教程

**[打开工具](https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken)** <!-- tool-cta -->

GTokenTool 的**燃烧流动性**工具用于在支持的池中销毁 LP 代币或仓位 NFT，永久移除对应流动性权益。池子储备仍留在池内供交易，但被销毁的份额之后无法再撤出。

平台服务费为 **0.01 SOL**（页面：`费用 0.01 SOL`）。另付 Solana 网络费。

支持池类型：**Raydium AMM V4、CPMM、CLMM、PumpSwap、Meteora DAMM V2**。

## 准备事项

1. Solana 钱包（[幻影钱包 Phantom 安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)），且钱包内持有要燃烧的 LP / 仓位。
2. 预留 **0.01 SOL** 服务费 + 网络费。
3. 知道当初加池使用的**池类型**与**报价代币**（SOL / USDT / USDC）。
4. 确认你真的要永久放弃撤池——操作不可撤销。

## 操作步骤

### 1. 打开燃烧流动性页面并连接钱包

打开页面：[https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken](https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken)

确认中文与 **Solana Mainnet**，点击「Connect」。

<figure><img src="../../.gitbook/assets/liq-03-burn-form.png" alt="燃烧流动性空态表单"><figcaption><p>燃烧流动性（未连接 / 费用 0.01 SOL）</p></figcaption></figure>

### 2. 填写代币并选择报价币与池类型

* 输入**代币合约**（也可输入 LP 或池地址，页面支持自动识别）。
* 选择报价代币：**SOL / USDT / USDC**。
* 选择池类型：**V4 / CP / CL / PS / D2**（须与加池时一致）。

### 3. 核对仓位详情

匹配成功后会显示池子 ID、LP 相关信息与你的余额。若提示无仓位，请检查类型与报价币是否选错。

### 4. 设置燃烧数量并确认

* AMM V4 / CPMM / PumpSwap：可输入不超过余额的 LP 数量，或用 **25% / 50% / 75% / 100%** 快捷键。
* CLMM / DAMM V2：仓位为 NFT，按**整仓**燃烧，不提供部分数量框。

确认费用 **0.01 SOL** 后提交，在钱包签名。

{% hint style="danger" %}
燃烧不可撤销：LP 被销毁或仓位 NFT 转入销毁地址后，对应流动性无法再取回，也不再享有手续费收益。
{% endhint %}

## 结果与注意事项

* 燃烧≠撤池：储备留在池中，市场价格曲线不变；消失的是你的 LP 权益。
* 若只是想取回代币，请用[移除流动性](remove-liquidity.md)，不要燃烧。

## 常见问题

### Q: 燃烧和移除有什么区别？

**A:** 移除会把 SOL/代币按比例退回钱包；燃烧销毁 LP 权益且不退本金，用于证明流动性「撤不走」。

### Q: 可以只燃烧一部分吗？

**A:** 可替代 LP 池可以；CLMM / DAMM V2 只能整仓。

### Q: 费用多少？

**A:** 每次 **0.01 SOL** 服务费 + 网络费。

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
