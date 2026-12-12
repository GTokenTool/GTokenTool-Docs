---
description: 创建 NFT 质押矿池：用户质押指定 NFT 集合，按秒挖奖励，支持锁仓期与推荐返利。
---

# 创建质押 NFT 挖矿

**[打开工具](https://www.gtokentool.com/pledgeNFT?chainId=56)** <!-- tool-cta -->

质押 NFT 挖矿是把 NFT 放进矿池，按时间持续产出奖励代币。用户一次可以质押多个 NFT，奖励按秒累计、随时领取，解押时拿回同一批 NFT。

创建流程和 [创建质押挖矿](create-mining.md) 基本一致，区别是质押物从 ERC-20 换成了 NFT 集合。



## 准备事项

1. 一个 EVM 钱包（[小狐狸 MetaMask 安装教程](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)），钱包里准备原生币支付部署费与 Gas。
2. 要接受的 **NFT 合约地址**。矿池只接受这一个集合里的 NFT，质押前用户需要先授权 NFT。
3. **奖励代币**：用户挖到的奖励，由创建者钱包发放。按「每日奖励 × 天数」准备足额奖励代币。
4. 决定是否设置锁仓期与推荐返利。

## 操作步骤

### 1. 连接钱包并选择网络

打开 [https://www.gtokentool.com/pledgeNFT?chainId=56](https://www.gtokentool.com/pledgeNFT?chainId=56)，连接钱包并选择网络。

<figure><img src="../.gitbook/assets/mx-pledge-nft-form.png" alt=""><figcaption><p>填写质押 NFT 挖矿参数</p></figcaption></figure>

### 2. 填写挖矿参数

<figure><img src="../.gitbook/assets/mx-pledge-nft-form.png" alt=""><figcaption><p>填写 NFT 合约、奖励代币与每日奖励</p></figcaption></figure>

* **开始时间**：到点才开始计息。
* **挖矿时长（天）**：矿池运行多少天。
* **NFT 合约地址**：只接受这个集合里的 NFT。
* **奖励代币**：用户挖到的奖励代币地址。
* **所有者地址**：矿池管理员，可以修改项目资料与锁仓时长，默认当前钱包。
* **每日奖励**：每天发放多少奖励代币，支持小数。

### 3. 可选限制

<figure><img src="../.gitbook/assets/mx2-staking-1.png" alt=""><figcaption><p>设置锁仓期与单地址上限等可选限制</p></figcaption></figure>

打开对应的开关后可以设置：

* **最大质押 / 最小质押**：限制每个地址的质押数量。
* **推荐返利（%）**：邀请人可以从下级的挖矿收益里分成。
* **锁仓期（天）**：质押后要等这么多天才能解押；填 0 表示不锁仓。

页面会实时计算总奖励数量，提交前核对奖励代币余额。

### 4. 核对费用并创建

确认参数后点 `确认创建质押 NFT`，在钱包里完成奖励代币授权并支付部署费和 Gas。部署成功后矿池会立即出现在 [质押 NFT 列表](https://www.gtokentool.com/miningListnft)。

<figure><img src="../.gitbook/assets/mx2-staking-submit.png" alt=""><figcaption><p>核对费用后确认创建质押 NFT</p></figcaption></figure>

## 结果与注意事项

* 用户在 [质押 NFT 列表](https://www.gtokentool.com/miningListnft) 找到矿池，进入后可以一次质押多个 NFT、解押和领取收益。
* 矿池页会展示参与人数、总质押量、起止时间、总发放量、锁仓时长，以及接受的 NFT 集合和奖励代币。
* 所有者在 [矿池管理](https://www.gtokentool.com/mining/info?chainId=56) 里可以修改项目名称、简介、社媒链接和锁仓时长；奖励、时长、额度等参数创建后不可修改。
* 质押期间 NFT 由矿池保管，解押时返回同一批 tokenId。

## 常见问题

### Q: 哪些 NFT 能质押？

**A:** 只能是矿池部署时指定的那个集合。矿池页会显示集合地址，质押前先核对。

### Q: 一次可以质押几个 NFT？

**A:** 可以一次选多个。页面上限取决于你持有的该集合 NFT 数量；每个地址仍受最大/最小质押设置限制。

### Q: 拿回来的还是原来那批 NFT 吗？

**A:** 是。质押期间 NFT 由矿池合约保管，解押时返回同一批 tokenId。

### Q: 锁仓期内能解押吗？

**A:** 不能。锁仓期从最后一次质押开始计算，到期后才能解押；锁仓期内仍可领取已产出的奖励。

### Q: 奖励池空了会怎样？

**A:** 还能质押，但不再产生新的收益，需要项目方补充奖励代币后才会继续发放。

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
