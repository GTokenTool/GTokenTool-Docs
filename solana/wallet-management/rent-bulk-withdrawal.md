---
icon: recycle
---

# Solana批量租金回收教程

{% hint style="success" %}
<mark style="color:green;">批量回收账户租金 | solana关闭账户</mark>

<mark style="color:blue;">在 Solana 网络，每个代币和 NFT 都有独立的账户，这些账户需存入一定数量的 SOL 作为租金才能正常使用。通过简单步骤，销毁不需要的 NFT 或代币，快速回收账户租金。</mark>

<mark style="color:green;">全网最低</mark> <mark style="color:green;">**GAS费用**</mark><mark style="color:green;">，服务费仅</mark> <mark style="color:green;">**5%**</mark><mark style="color:green;">， 分享赚钱还可获得</mark><mark style="color:green;">**30%**</mark><mark style="color:green;">服务费。</mark>
{% endhint %}

## 📌 核心摘要

* **功能定位：**&#x53;olana 生态高效的**链上空间释放与资金回笼方案**。旨在通过批量关闭（Close Account）冗余的代币账户（ATA）或销毁无价值 NFT，强制赎回锁定的 SOL 租金。
* **技术特性：**
  * **多账户并行处理：**&#x652F;持全量扫描钱包内的“僵尸账户”，实现跨资产类别的批量化一键清算。
  * **即时资产变现：**&#x901A;过原子交易指令，将散落在各合约账户中的微量租金聚合返还至主钱包。
  * **经济成本优化：**&#x7EF4;持全网最低的 GAS 消耗，服务费仅 **5%**，并配合 **30% 的邀请返佣**机制。
* **应用价值：**&#x5927;幅提升钱包的整洁度与资金周转率，将原本不可用的链上“存储押金”转化为可流动的资产，是**链上环境治理与成本回收的专业工具**。
* **目标受众：**&#x9700;处理大量空投残留账户的项目方、拥有成百上千个小额账户的资深玩家及寻求资金利用率最大化的 Solana 用户。

## 视频演示

{% embed url="https://youtu.be/gRyFP1W362k" %}

## 准备事项

1. 一台电脑或者一部手机
2. Solana 钱包（[幻影钱包Phantom安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）
3. 接收过代币的钱包
4. 需要回收租金的钱包地址私钥
5. 一些 SOL 用于支付链上 GAS费用

## Solana批量租金回收流程

### 1. 连接钱包

Solana批量租金回收：[https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery)

进入 GTokenTool 批量租金回收页面，在右上角选择 Main 网络并连接钱包。

<figure><img src="../../.gitbook/assets/Snipaste_2026-01-28_13-18-19.png" alt=""><figcaption><p>连接钱包并选择网络</p></figcaption></figure>

### 2. 导入需要执行回收的钱包

{% hint style="warning" %}
**特别说明：**

* 私钥仅在本地计算并签名交易，但Web3仍存在很多不确定因素；
* GTokenTool诚挚建议您在使用涉及私钥的功能后，及时更换钱包；
* 切勿因嫌麻烦而忽视安全问题，以免造成不必要的损失。
{% endhint %}

<mark style="color:purple;">导入钱包后，可以查看钱包地址、所有账户数量、空账户数量、预估可回收领取的 SOL 数量以及领取状态。</mark>

<figure><img src="../../.gitbook/assets/Snipaste_2026-01-28_14-06-43.png" alt=""><figcaption><p>导入要执行回收的钱包</p></figcaption></figure>

默认回收空账户，打开`关闭所有账户`后，可以回收所有账户（<mark style="color:purple;">价值币不会被回收</mark>）。

<figure><img src="../../.gitbook/assets/Snipaste_2026-01-28_13-20-52.png" alt=""><figcaption><p>关闭所有账户</p></figcaption></figure>

### 3. 选择要回收的钱包

空账户都是余额为0，没有任何用处的，请放心领取。关闭不会对钱包使用有任何的影响。<mark style="color:purple;">**非空账户回收会燃烧Token或NFT，请确保代币已无价值。**</mark>

选中钱包后，可以看到选中账户可领取的SOL。

<figure><img src="../../.gitbook/assets/Snipaste_2026-01-28_13-21-17.png" alt=""><figcaption><p>选择要回收的钱包</p></figcaption></figure>

### 4. 开启代付Gas（推荐）

导入钱包私钥，可以看到钱包地址和余额。请确保钱包内余额充足。

<figure><img src="../../.gitbook/assets/Snipaste_2026-01-28_13-22-36.png" alt=""><figcaption><p>开启代付Gas</p></figcaption></figure>

### 5. 回收SOL到指定钱包地址

<mark style="color:purple;">回收 SOL 到指定钱包地址仅需支付 1 次 GAS，回收时会自动修改为用户指定的地址接收租金，降低成本，无需浪费 GAS 二次归集。</mark>

如果不填写则默认回收租金 SOL 至对应钱包。

<figure><img src="../../.gitbook/assets/Snipaste_2026-01-28_13-23-09.png" alt=""><figcaption><p>回收SOL到指定地址</p></figcaption></figure>

### 6. 确认回收等待批量回收租金完成

<mark style="color:purple;">回收前需要确保待回收账户中有一些 SOL 用于支付链上 GAS，如无 GAS 将会回收失败。</mark>如果使用代付Gas，则无需考虑，只需确保代付钱包余额充足。

<figure><img src="../../.gitbook/assets/Snipaste_2026-01-28_13-23-32.png" alt=""><figcaption><p>回收完成提示</p></figcaption></figure>

执行完成后，可以点击`刷新钱包`查看是否回收成功。

<figure><img src="../../.gitbook/assets/Snipaste_2026-01-28_13-24-00.png" alt=""><figcaption><p>刷新钱包</p></figcaption></figure>

{% hint style="danger" %}
**提醒：**

1. 保护私钥：GTokenTool只在本地计算并用于签署交易，绝不收集或上传您的私钥或敏感信息。
2. 如果回收所有账户，所有代币都将被销毁，无法撤销。请确保代币已经没有价值!
3. 回收的SOL是通过关闭存储该代币的帐户来实现的，无论帐户持有1个还是100000个代币，回收金额都是相同的。
4. 预估可收回金额可能与实际回收的金额有所差异，请以交易执行后的实际结果为准。
5. 每个地址需0.00001 GAS，余额大于0.001 SOL才能回收，<mark style="color:red;">推荐使用代付钱包，所有GAS由代付钱包支付。</mark>
6. 接收地址，推荐地址余额必须大于0.001 SOL，否则会回收失败。
{% endhint %}

## ❓常见问题 FAQ

### Q: 可以回收哪些账户类型？

**A:** 包括 SPL Token 账户、Token-2022 账户、空余额账户，只要不再使用都可以释放对应租金（价值币不可回收）。

### Q: 是否可以将所有 SOL 统一回收到一个地址？

**A:** 可以。你可以手动设定一个回收地址，所有释放的 SOL 将集中转入该地址，便于统一管理。

### Q: 导入的钱包没有 GAS（SOL）还能回收吗？

**A:** 可以。如果开启“代付Gas功能”，系统会使用你指定的钱包为其他钱包代付手续费，实现低成本批量操作。

### Q: 是否支持批量处理多个地址的账户？

**A:** 支持。你可以批量导入多个钱包，统一执行账户扫描和回收操作。

### 🤝 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **🐦 Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **📚 官方文档**：[查看 Gitbook 文档](https://docs.gtokentool.com/)
* **💻 开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> ⚠️ 风险提示与免责声明
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
