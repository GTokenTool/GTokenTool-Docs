---
description: 部署 ERC-721 NFT 集合：设置名称、简称、描述、数量与封面，创建后可持续铸造。
---

# 创建 NFT

**[打开工具](https://www.gtokentool.com/nft?chainId=56)** <!-- tool-cta -->

创建 NFT 是在链上部署一个 ERC-721 集合。集合创建后可以持续向任意地址铸造，名称、简称、描述和封面之后都能在控制台修改。

这个页面只负责创建集合，不带付费发售和邀请返利。想做付费铸造，请看 [NFT 发售](nft-sale.md)。



## 准备事项

1. 一个 EVM 钱包（[小狐狸 MetaMask 安装教程](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)），钱包里准备原生币支付部署费与 Gas。
2. NFT 的名称、简称和描述。
3. 一张封面图。可以上传图片，也可以直接填 `ipfs://` 或 `https://` 链接。
4. 想好发行数量上限，页面最多支持 7000 个。

## 操作步骤

### 1. 连接钱包并选择网络

打开 [https://www.gtokentool.com/nft?chainId=56](https://www.gtokentool.com/nft?chainId=56)，连接钱包。当前网络必须已经部署 NFT 集合工厂，页面会直接提示是否支持。

<figure><img src="../.gitbook/assets/mx-nft-form.png" alt=""><figcaption><p>填写 NFT 集合信息</p></figcaption></figure>

### 2. 填写集合信息

<figure><img src="../.gitbook/assets/mx-nft-form.png" alt=""><figcaption><p>填写名称、简称、数量、所有权地址与封面</p></figcaption></figure>

* **NFT名称**：集合名称，例如 `G Token Pass`。
* **NFT简称**：集合符号，例如 `GTP`。
* **NFT描述**：会写进合约，可以留空。
* **NFT数量**：集合的最大发行数量，不能超过 7000。
* **所有权地址**：默认是当前钱包，也可以改成其他地址。
* **Logo Url**：上传封面图，或直接粘贴图片链接。

页面会提前算出部署后的合约地址，创建前可以先核对。

### 3. 创建

核对部署费用后点 `创建 NFT`，在钱包里支付费用和 Gas。创建成功后页面会显示 NFT 合约地址。

<figure><img src="../.gitbook/assets/mx2-nft-submit.png" alt=""><figcaption><p>核对部署费后点「创建 NFT」</p></figcaption></figure>

## 结果与注意事项

* 在 [我的 NFT](https://www.gtokentool.com/nft/mine?chainId=56) 可以看到自己创建过的全部集合，点「控制台」进入管理。
* 控制台里可以修改名称、封面，也可以继续向任意地址铸造。
* 如果要带价格、限购和推荐返利，使用 [NFT 发售](nft-sale.md) 单独部署一个发售合约。

## 常见问题

### Q: 创建 NFT 和 NFT 发售有什么区别？

**A:** 创建 NFT 只部署一个集合，之后可以按需铸造；NFT 发售部署的是带价格、支付币种、限购和邀请返利的发售合约，适合公开售卖。

### Q: 一个集合最多能发多少个 NFT？

**A:** 页面限制最多 7000 个。

### Q: 支持哪些图片格式？

**A:** 常见的 JPG、PNG、GIF、SVG 等图片都可以；也可以直接填 `ipfs://` 或 `https://` 链接。

### Q: 创建后能改名称和封面吗？

**A:** 可以。集合创建后，名称、简称、描述和封面都能在控制台里修改。

### Q: 创建的 NFT 在哪个链上？

**A:** 就是你当前选择的网络。切换网络后，创建的是另一条链上的合约。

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
