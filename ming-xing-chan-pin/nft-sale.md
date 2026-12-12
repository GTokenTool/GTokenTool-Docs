---
description: 部署带付费铸造与最多 8 级邀请返利的 NFT 发售合约，设置价格、支付币种与单地址限额。
---

# NFT 发售

**[打开工具](https://www.gtokentool.com/nft/sale?chainId=56)** <!-- tool-cta -->

NFT 发售是在链上部署一个带付费铸造的合约：用户按你设定的价格和支付币种铸造 NFT，推荐人按层级拿返利。价格、支付币种、最大数量和单地址限额都在创建时设置，创建后能在控制台继续调整。

如果只是想要一个可以持续铸造的 NFT 集合，不需要价格和返利，用 [创建 NFT](nft-minting.md) 即可。



## 准备事项

1. 一个 EVM 钱包（[小狐狸 MetaMask 安装教程](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)），钱包里准备原生币支付部署费与 Gas。
2. 发售名称、简称和描述。
3. 一张 NFT 图片，可以上传或填 `ipfs://` / `https://` 链接。
4. 想好铸造价格、支付币种、最大铸造数量和单地址上限。
5. 如果要开邀请返利，先规划好最多 8 级的比例。

## 操作步骤

### 1. 连接钱包并选择网络

打开 [https://www.gtokentool.com/nft/sale?chainId=56](https://www.gtokentool.com/nft/sale?chainId=56)，连接钱包。页面会检查当前网络是否部署了 NFT 发售工厂。

<figure><img src="../.gitbook/assets/mx-nft-sale-form.png" alt=""><figcaption><p>填写 NFT 发售参数</p></figcaption></figure>

### 2. 填写基础信息

<figure><img src="../.gitbook/assets/mx-nft-sale-form.png" alt=""><figcaption><p>填写发售名称、NFT 合约与支付币种</p></figcaption></figure>

* **发售名称**：例如 `G Token Pass`。
* **发售简称**：例如 `GTP`。
* **发售描述**：会展示在铸造页上。

### 3. 填展示素材

<figure><img src="../.gitbook/assets/mx2-sale-1.png" alt=""><figcaption><p>上传封面与展示素材</p></figcaption></figure>

* **NFT图片**：铸造页展示的图片，可以上传或粘贴链接。
* **群链接**：Telegram 群链接，例如 `https://t.me/gtoken`，会展示给参与者。

### 4. 设置发售规则

<figure><img src="../.gitbook/assets/mx2-sale-2.png" alt=""><figcaption><p>设置价格、限购与时间</p></figcaption></figure>

* **铸造价格**：用户铸造一个 NFT 要支付多少。
* **支付币种**：可以选择该链常用支付币，也可以手动填 ERC-20 地址。
* **最大铸造数量**：这一期最多发售多少个。
* **收款地址**：用户支付的资金实时进入这里，默认当前钱包。
* **单地址铸造上限**：每个地址最多铸造多少个；留空表示不限制。

### 5. 设置邀请返利（可选）

最多 8 级，每级按铸造金额的百分比返给对应层级的推荐人。点 `新增一级` 可以继续加，点右侧 `✕` 删除。

### 6. 核对费用并创建

页面底部会显示：

* **部署服务费**：按当前链计价，以页面显示为准。
* **平台手续费**：按 NFT 销售额收取 2%。

确认后点 `创建 NFT 发售`，在钱包里支付费用和 Gas。创建成功后页面会显示发售合约地址。

<figure><img src="../.gitbook/assets/mx2-sale-submit.png" alt=""><figcaption><p>核对费用后创建发售</p></figcaption></figure>

## 结果与注意事项

* 在 [我的 NFT 发售](https://www.gtokentool.com/nft/sales?chainId=56) 可以看到自己创建过的全部发售合约，点「控制台」进入管理。
* 控制台里可以修改铸造价格、邀请返利、铸造额度，也可以继续铸造。
* 把发售链接发给用户，用户即可按你设定的规则参与铸造。

## 常见问题

### Q: NFT 发售和创建 NFT 有什么区别？

**A:** 创建 NFT 只是部署一个集合；NFT 发售部署的是带价格、支付币种、限购和邀请返利的发售合约，适合公开售卖。

### Q: 可以用自己的代币收款吗？

**A:** 可以。支付币种支持该链常用币，也可以手动填任意 ERC-20 代币地址。

### Q: 返利最多几级？

**A:** 最多 8 级，每级按铸造金额的百分比返给对应层级的推荐人。

### Q: 创建后还能改价格和限额吗？

**A:** 可以。铸造价格、邀请返利和铸造额度都能在控制台里继续调整。

### Q: 平台手续费怎么收？

**A:** 按 NFT 销售额收取 2%，在用户铸造付款时结算；部署时另外收一笔部署服务费。

## 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 GitBook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> 风险提示与免责声明
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
