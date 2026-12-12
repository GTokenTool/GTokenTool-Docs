---
description: 把 LP 代币发送到黑洞地址，永久销毁这部分流动性。
---

# TON销毁流动性教程

**[打开工具](https://ton.gtokentool.com/fluidity/burn)** <!-- tool-cta -->

销毁流动性工具用于把钱包里的 STON.fi LP 代币发送到黑洞地址，从流通中永久移除。销毁后没人能再赎回这些 LP，池中对应的流动性会永久锁定；这是**不可逆**操作。

平台服务费为 **2 TON/钱包操作**，链上 Gas 另付；支持连接钱包，也支持导入私钥或助记词在本地签名。

## 准备事项

1. 持有 LP 的钱包，或准备导入的私钥/助记词。
2. 确认这部分 LP 不再需要赎回；销毁后无法恢复。
3. 平台服务费 2 TON/钱包操作，链上 Gas 另付。
4. 建议先用少量 LP 试一笔，确认操作和页面提示无误。

## 操作步骤

### 1. 打开销毁流动性页

打开页面：[https://ton.gtokentool.com/fluidity/burn](https://ton.gtokentool.com/fluidity/burn)

页面顶部可以选择操作模式：

* **钱包操作**：使用已连接的钱包，每一步签一次名；
* **私钥操作**：导入私钥或助记词，在本地签名。

<figure><img src="../.gitbook/assets/ton-liq-burn-open-2026-12.png" alt="销毁流动性"><figcaption><p>销毁流动性页面</p></figcaption></figure>

### 2. 找到 LP 仓位并选择

连接钱包或导入钱包后，点「刷新」，页面会在「我的流动性」里列出地址持有的池子、LP 余额和占比。核对池子后点「选择」。

<figure><img src="../.gitbook/assets/ton-liq-burn-list-2026-12.png" alt="LP 仓位"><figcaption><p>红框：选择要销毁的 LP 仓位</p></figcaption></figure>

### 3. 输入销毁数量并确认不可逆

选择 25%、50%、75%、100%，或输入自定义 LP 数量。页面会显示待销毁的 LP、永久锁定的价值，以及「销毁会把 LP 转到黑洞地址，没人能再取回」的提示。

<figure><img src="../.gitbook/assets/ton-liq-burn-percent-2026-12.png" alt="销毁数量"><figcaption><p>红框：选择 100% 或输入数量；下方是不可逆提示</p></figcaption></figure>

### 4. 签名销毁

核对池子、LP 数量和无常损失提示后，点击「从 N 个钱包销毁 LP」，在钱包里确认交易。完成后到 TON 区块浏览器核对，LP 余额会减少。

<figure><img src="../.gitbook/assets/ton-liq-burn-submit-2026-12.png" alt="销毁按钮"><figcaption><p>红框：核对后点「从 1 个钱包销毁 LP」</p></figcaption></figure>

## 结果与注意事项

* 交易成功后，LP 代币被发送到黑洞地址，这部分流动性永久留在池子里，无法再赎回。
* 平台服务费 2 TON/钱包操作，链上 Gas 另付；多个钱包分别签名、分别计费。
* 销毁不会烧掉池子里的代币，只会销毁对应的 LP 凭证；池子里的资产仍然存在，但这份份额的控制权永久放弃。
* 销毁不可逆，签名前确认池子、LP 数量和对项目的影响。

## 常见问题

### Q: 销毁 LP 会烧掉池子里的代币吗？

**A:** 不会。代币仍在池中，但对应份额的 LP 凭证被永久销毁，因此这部分流动性无法再被赎回。

### Q: 销毁后还能恢复吗？

**A:** 不能。LP 会转到黑洞地址，没有任何人能取回，操作不可逆。

### Q: 销毁和移除流动性有什么区别？

**A:** 移除流动性会销毁 LP 并赎回两侧资产；销毁流动性只销毁 LP，把对应的流动性永久锁在池子里。

### Q: 销毁收多少服务费？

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
