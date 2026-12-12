---
description: 把 ERC-20 代币锁定到指定时间，到期解锁取回；支持延期与追加锁定量。
---

# 创建代币锁

**[打开工具](https://www.gtokentool.com/lockrecords?chainId=56)** <!-- tool-cta -->

代币锁是把指定数量的代币放进锁仓合约，在解锁时间之前任何人都不能提前取出。常用于团队份额、社区金库、投资者额度等需要公开承诺的场景。

锁定记录会写在链上，社区可以在区块浏览器上核对。到期后回到 [我的锁定记录](https://www.gtokentool.com/lockrecords?chainId=56) 解锁即可取回。



## 准备事项

1. 一个 EVM 钱包（[小狐狸 MetaMask 安装教程](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)），钱包里准备原生币支付 Gas。
2. 要锁定的 ERC-20 代币，以及足够支付锁定量的余额。
3. 一个将来的解锁时间。

{% hint style="warning" %}
如果代币带有转账税、分红（包括 LP 分红）或单地址最大持币限制，请先把当前网络的锁仓合约地址加入白名单或排除名单。否则锁仓转账可能被扣税、分红可能异常，或者因为超过单地址持仓上限导致锁仓失败。
{% endhint %}

页面会显示当前网络的锁仓合约地址，不同网络地址不同。

## 操作步骤

### 1. 连接钱包并选择网络

打开 [https://www.gtokentool.com/tokenlock?chainId=56](https://www.gtokentool.com/tokenlock?chainId=56)，连接钱包并选择网络。

<figure><img src="../.gitbook/assets/lock2-connect-2026-12.png" alt=""><figcaption><p>连接钱包时选择 Injected</p></figcaption></figure>

<figure><img src="../.gitbook/assets/mx-tokenlock-form.png" alt=""><figcaption><p>填写代币锁参数</p></figcaption></figure>

### 2. 填写锁定信息

* **代币地址**：要锁定的 ERC-20 代币合约地址。填入后会读取代币名称、简称、精度和钱包余额。
* **锁定量**：要锁定的代币数量，不能超过钱包余额。旁边的 `最大` 可以一键填入全部余额。
* **解锁时间**：必须是将来的时间，到期后才能解锁。
* **锁名称**：会写进合约，可留空，例如「团队锁仓」，最多 200 字。

<figure><img src="../.gitbook/assets/lock2-token-form-2026-12.png" alt=""><figcaption><p>填写代币地址、锁定量、解锁时间和锁名称</p></figcaption></figure>

### 3. 提交

首次锁定需要先授权代币给锁仓合约；授权额度足够时会跳过授权，直接锁定。

<figure><img src="../.gitbook/assets/lock2-token-submit-2026-12.png" alt=""><figcaption><p>点「确认锁定」，在钱包里完成授权和锁定</p></figcaption></figure>

点 `确认锁定`，在钱包里完成授权和锁定交易。成功后可以在 [我的锁定记录](https://www.gtokentool.com/lockrecords?chainId=56) 看到这条锁。

## 结果与注意事项

* 在 [我的锁定记录](https://www.gtokentool.com/lockrecords?chainId=56) 里可以查看锁定中、可解锁、已解锁的数量和解锁时间。
* 到期后点 `解锁` 取回代币。
* 未到期时还能：
  * `增加锁的时长`：把解锁时间改到更晚；
  * `加锁量`：追加代币。合约只支持增加锁定量，不支持减少。

更完整的操作说明见 [我的锁定记录：解锁、延期与加锁](lock-records.md)。

<figure><img src="../.gitbook/assets/lock2-records-2026-12.png" alt=""><figcaption><p>创建后可在「我的锁定记录」查看</p></figcaption></figure>

## 常见问题

### Q: 锁仓后能提前解锁吗？

**A:** 不能。解锁时间写在锁仓合约里，到期前任何人都无法提前取出——这正是锁仓对社区有说服力的原因。

### Q: 锁仓时间能改吗？

**A:** 可以延长，不能提前。在「我的锁定记录」里点「增加锁的时长」，选一个更晚的时间即可。

### Q: 可以分多次锁吗？

**A:** 可以。每次锁定会生成一条独立记录；也可以在已有记录上点「加锁量」追加数量。

### Q: 锁仓数据公开吗？

**A:** 公开。锁仓合约地址、解锁时间和数量都写在链上，社区可以在区块浏览器上核对。

### Q: 为什么提示代币带税或分红要先加白名单？

**A:** 因为锁仓合约会被当作一个普通地址接收代币。如果代币在转账时扣税、分红或限制单地址持仓，锁仓可能被扣税、分红异常或直接失败。把锁仓合约加入白名单或排除名单后再锁。

### Q: 忘记解锁时间怎么办？

**A:** 连接当时锁仓的钱包，打开 [我的锁定记录](https://www.gtokentool.com/lockrecords?chainId=56)，每条记录都会显示解锁时间和当前状态。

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
