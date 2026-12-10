---
description: 可同时从一个地址向多个接收者发送代币。支持导入 CSV 文件。在单笔交易中完成多次转账，节省高达 90% 的 Gas 费用。
---

# 批量发送NFT

**GTokenTool**的 **批量发送NFT工具**是一款高效的链上分发利器，旨在解决 NFT 大规模转账的繁琐操作。该工具支持**多地址一键导入、自动化批量执行、发送状态实时追踪**等特点。其优势在于大幅节省 Gas 费与操作时间，确保资产精准送达。特别适用于需进行空投营销、社群激励的 **NFT 项目方、数字艺术家及社区运营者**，是提升用户互动与品牌推广效率的高性能利器。

## 准备事项

* 连接钱包并确认网络，钱包里准备原生币付 Gas。
* 准备 NFT 合约地址。
* 整理接收地址和 tokenId，一行一条。
* 确认当前钱包持有这些 NFT。

## 操作步骤

### 1. 连接钱包并填写 NFT 合约

打开 [批量发送 NFT](https://gtokentool.com/sendernft?chainId=56)，连接钱包，填入要发送的 ERC-721 合约地址。

<figure><img src="../.gitbook/assets/batch2-nft-contract.png" alt=""><figcaption><p>填写 NFT 合约地址</p></figcaption></figure>

### 2. 授权并填写接收地址

先把该 NFT 合约的转账权限授权给批量工具合约（只需一次），再按「接收地址,TokenID」逐行填写，一批最多 200 条。

<figure><img src="../.gitbook/assets/batch2-nft-list.png" alt=""><figcaption><p>填写接收地址与 TokenID</p></figcaption></figure>

### 3. 核对并发送

核对服务费后点发送，在钱包里确认交易。

<figure><img src="../.gitbook/assets/batch2-nft-submit.png" alt=""><figcaption><p>核对后发送</p></figcaption></figure>

## 结果与注意事项

* 批量发送 NFT 不收平台费，只付 Gas。
* 每个 tokenId 只能转一次，地址和 tokenId 数量要对应。
* 发送前先小额试跑，确认合约和 tokenId 无误。

## 常见问题

### Q: 手续费怎么算？

**A:** 免费使用，只需支付 Gas。

### Q: 转错能撤回吗？

**A:** 链上交易不可撤回，核对后再发。

### Q: 发送失败会退回吗？

**A:** 失败 NFT 自动退回原钱包。

### 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 Gitbook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/GTokenTool/GTokenTool-Docs)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> 风险提示与免责声明
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
