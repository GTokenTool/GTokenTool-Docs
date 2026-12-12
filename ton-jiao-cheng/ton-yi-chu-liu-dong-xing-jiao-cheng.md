---
description: 从 STON.fi 池子撤出流动性，按 LP 份额赎回两种资产。
---

# TON移除流动性教程

**[打开工具](https://ton.gtokentool.com/fluidity/remove)** <!-- tool-cta -->

移除流动性工具用于从 STON.fi 池子撤出流动性：选择钱包里持有的 LP 仓位，设置撤出比例，确认后池子会按你的 LP 份额退回基础代币和报价代币。支持单个钱包操作，也支持导入多个钱包批量撤池。

平台服务费为 **2 TON/钱包操作**，链上 Gas 另付。

## 准备事项

1. 持有 LP 的钱包，或准备导入的私钥/助记词。
2. 确认要撤出的池子和 LP 数量；LP 可以在代币列表或 STON.fi 查看。
3. 平台服务费 2 TON/钱包操作，链上 Gas 另付。
4. 撤池会按链上执行时的池子状态退回两种资产，实际数量可能与预览略有差异。

## 操作步骤

### 1. 打开移除流动性页

打开页面：[https://ton.gtokentool.com/fluidity/remove](https://ton.gtokentool.com/fluidity/remove)

页面顶部可以选择操作模式：

* **钱包操作**：使用已连接的钱包，一个钱包每一步签一次名；
* **私钥操作**：导入私钥或助记词，在本地签名，适合多个钱包批量撤池。

<figure><img src="../.gitbook/assets/ton-liq-remove-open-2026-12.png" alt="移除流动性"><figcaption><p>移除流动性页面</p></figcaption></figure>

### 2. 找到 LP 仓位并选择

连接钱包或导入钱包后，点「刷新」，页面会在「我的流动性」里列出地址持有的池子、LP 余额、LP 占比和估值。核对池子后点「选择」。

<figure><img src="../.gitbook/assets/ton-liq-remove-list-2026-12.png" alt="LP 仓位"><figcaption><p>红框：选择要撤出的 LP 仓位</p></figcaption></figure>

### 3. 设置撤出比例

可以选择 **25%、50%、75%、100%**，也可以输入自定义 LP 数量。页面会显示预计退回的基础代币和报价代币数量。

<figure><img src="../.gitbook/assets/ton-liq-remove-percent-2026-12.png" alt="撤出比例"><figcaption><p>红框：选择 100% 或输入自定义比例</p></figcaption></figure>

### 4. 签名并核对

点击「从 N 个钱包撤池」，在钱包里确认交易。完成后检查钱包里的两种代币余额，并到 TON 区块浏览器核对交易结果。

<figure><img src="../.gitbook/assets/ton-liq-remove-submit-2026-12.png" alt="撤池按钮"><figcaption><p>红框：核对后点「从 1 个钱包撤池」</p></figcaption></figure>

## 结果与注意事项

* 钱包确认后，LP 被销毁，池子按当前储备和你的 LP 份额退回两种资产，即表示撤池完成。
* 平台服务费 2 TON/钱包操作，链上 Gas 另付；多个钱包分别签名、分别计费。
* 实际退回数量由链上执行时的池子状态决定，可能与预览略有差异，包含无常损失因素。
* 撤池不可撤销；签名前核对池子、LP 数量和撤出比例。

## 常见问题

### Q: 撤池会把两种代币都退回吗？

**A:** 会。销毁 LP 后，池子按当前储备和你的 LP 份额退回基础代币和报价代币，实际数量以链上执行结果为准。

### Q: 撤池有额外价格风险吗？

**A:** 有。池子比例会随交易变化，撤出时按当时比例结算，可能包含无常损失；预览只是估算。

### Q: 多个钱包怎么撤池？

**A:** 切到「私钥操作」，导入多个钱包的私钥或助记词，选择撤出比例后逐个签名；每个钱包单独计算服务费。

### Q: 撤池收多少服务费？

**A:** 平台服务费 2 TON/钱包操作，链上 Gas 另付，以钱包确认页显示的金额为准。

## 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 Gitbook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> 风险提示与免责声明
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
