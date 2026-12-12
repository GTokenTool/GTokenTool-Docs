---
description: 锁定 DEX 流动性凭证（LP 代币），公开流动性承诺，到期解锁取回。
---

# 锁定流动性（LP Lock）

**[打开工具](https://www.gtokentool.com/lplock?chainId=56)** <!-- tool-cta -->

锁定流动性锁的是 DEX 的 LP 代币（流动性凭证）。LP 代币被锁住后，任何人都不能在解锁前撤池，项目方可以借此向社区公开流动性承诺。

锁定的是 LP 代币本身，不是池子里的两种资产；锁仓期间用户仍然可以正常买卖，只是流动性无法被撤走。



## 准备事项

1. 一个 EVM 钱包（[小狐狸 MetaMask 安装教程](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)），钱包里准备原生币支付 Gas。
2. 已经创建好的流动性池，以及对应的 LP 代币。
3. 一个将来的解锁时间。

{% hint style="warning" %}
如果代币带有转账税、分红（包括 LP 分红）或单地址最大持币限制，请先把当前网络的锁仓合约地址加入白名单或排除名单。否则锁仓转账可能被扣税、分红可能异常，或者因为超过单地址持仓上限导致锁仓失败。
{% endhint %}

## 操作步骤

### 1. 连接钱包并选择网络

打开 [https://www.gtokentool.com/lplock?chainId=56](https://www.gtokentool.com/lplock?chainId=56)，连接钱包并选择网络。

如果你是从代币控制台的流动性入口进来的，页面会自动预填当前池子的 LP 代币地址，可以直接跳到第 3 步。

<figure><img src="../.gitbook/assets/lock2-connect-2026-12.png" alt=""><figcaption><p>连接钱包时选择 Injected</p></figcaption></figure>

<figure><img src="../.gitbook/assets/mx-lplock-form.png" alt=""><figcaption><p>选择交易对并解析 LP 代币地址</p></figcaption></figure>

### 2. 解析 LP 代币地址

* **DEX 路由**：选择创建流动性时用的 DEX，例如 PancakeSwap V2。
* **代币地址 / 交易对代币地址**：填入交易对的两个代币。可以直接选常用底池币，也可以粘贴任意代币地址。
* 点 `解析 LP 地址`，页面会从所选 DEX 的 factory 推导出 LP 代币地址，并显示名称与精度。

也可以切到手动模式，直接填 LP 代币合约地址。

### 3. 填写锁定参数

* **锁定量（LP 代币）**：要锁定的 LP 代币数量，不能超过钱包余额。
* **解锁时间**：必须是将来的时间。
* **锁名称**：会写进合约，可留空，例如「流动性锁定 2 年」。

<figure><img src="../.gitbook/assets/lock2-lp-form-2026-12.png" alt=""><figcaption><p>选择交易对、解析 LP 地址并填写锁定参数</p></figcaption></figure>

### 4. 提交

首次锁定需要先授权 LP 代币给锁仓合约；授权额度足够时会跳过授权。

点 `确认锁定流动性`，在钱包里完成授权和锁定交易。成功后可以在 [我的锁定记录](https://www.gtokentool.com/lockrecords?chainId=56) 看到这条 LP 锁。

<figure><img src="../.gitbook/assets/lock2-lp-submit-2026-12.png" alt=""><figcaption><p>核对无误后点「提交」，在钱包里授权并锁定</p></figcaption></figure>

## 结果与注意事项

* 在 [我的锁定记录](https://www.gtokentool.com/lockrecords?chainId=56) 里，代币锁和 LP 锁会一起列出，可以查看锁定量、已解锁数量、解锁时间和状态。
* 到期后点 `解锁` 取回 LP 代币。
* 未到期时可以 `增加锁的时长` 或 `加锁量`；合约不支持减少锁定量。
* 锁仓不影响交易，用户仍可正常买卖，只是池子的流动性在解锁前无法被撤走。

<figure><img src="../.gitbook/assets/lock2-records-2026-12.png" alt=""><figcaption><p>创建后可在「我的锁定记录」查看</p></figcaption></figure>

## 常见问题

### Q: 锁的是代币还是 BNB？

**A:** 锁的是 LP 代币。LP 代币代表你在池子里的份额，锁住它就等于锁住对应比例的流动性。

### Q: 锁流动性会影响用户交易吗？

**A:** 不会。用户仍然可以正常买卖，只是项目方在解锁前无法撤走被锁的那部分流动性。

### Q: 能提前解锁吗？

**A:** 不能。解锁时间写在合约里，到期前无法提前取出。

### Q: 锁仓时间能改吗？

**A:** 可以延长，不能提前。在「我的锁定记录」里点「增加锁的时长」即可。

### Q: 为什么解析不出 LP 地址？

**A:** 先确认 DEX 选对了，两个代币地址正确，并且这个交易对确实在该 DEX 上创建过流动性。解析失败时也可以改为手动填写 LP 代币地址。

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
