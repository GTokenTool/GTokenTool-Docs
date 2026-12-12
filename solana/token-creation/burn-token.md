---
description: 从当前钱包销毁指定数量的代币，减少代币总供应量。燃烧不可撤销。
---

# Solana代币燃烧教程

**[打开工具](https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token)** <!-- tool-cta -->

GTokenTool 的代币燃烧工具用于销毁你钱包中的代币：燃烧后，这部分代币从当前钱包永久移除，代币总供应量随之减少。不需要编写合约，选好代币、填好数量并在钱包中确认即可。

项目方常用它执行通缩计划或销毁活动，向社区表明长期承诺。需要注意，燃烧本身不保证价格上涨。

## 准备事项

1. Solana 钱包，如 Phantom（[幻影钱包Phantom安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
2. 钱包内准备足够的 SOL。燃烧费用为 0.01 SOL；链上网络费由当前连接的钱包另行支付。
3. 要燃烧的代币合约地址，以及计划燃烧的数量。代币需要在当前连接的钱包中。

## 操作步骤

### 1. 连接钱包

打开 [GTokenTool](https://www.gtokentool.com) 代币燃烧页面：[https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token](https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token)

点击右上角连接钱包，选择 Phantom 钱包，并在网络节点中选择 **Main**（主网）。下图使用测试网演示，实际操作请选择 Main。

<figure><img src="../../.gitbook/assets/image (522).png" alt=""><figcaption><p>连接钱包并选择网络</p></figcaption></figure>

### 2. 输入要燃烧的代币

在代币地址输入框中填入要燃烧的代币地址。加载完成后，页面会显示该代币的相关信息，请确认是你要操作的代币。

<figure><img src="../../.gitbook/assets/image (523).png" alt=""><figcaption><p>输入代币并加载信息</p></figcaption></figure>

### 3. 设置燃烧数量

在“燃烧数量”中直接输入数量，或点击 25%、50%、75%、全部，按比例自动填入。输入框下方会显示当前钱包的可燃烧余额，可据此核对。

{% hint style="warning" %}
燃烧操作不可撤销，销毁的代币将永久退出流通，无法恢复。
{% endhint %}

<figure><img src="../../.gitbook/assets/image (525).png" alt=""><figcaption><p>输入或选择燃烧数量</p></figcaption></figure>

### 4. 提交燃烧

再次核对数量后，点击“`确认燃烧`”，并在弹出的钱包窗口中确认交易。交易完成后，页面会提示燃烧成功。

<figure><img src="../../.gitbook/assets/image (526).png" alt=""><figcaption><p>钱包确认</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (527).png" alt=""><figcaption><p>燃烧成功提示</p></figcaption></figure>

## 结果与注意事项

* 页面提示燃烧成功后，钱包中的代币余额和代币总供应量都会相应减少。
* 燃烧前请确认你完全理解燃烧的目的，以及它对项目经济模型的影响。
* 燃烧不可逆，一旦执行，被燃烧的代币将永久从流通中移除。提交前务必仔细检查数量，数量填错可能造成意外的经济损失。

## 常见问题

### Q: 关闭账户是什么意思？

**A:** 你每收到一种新代币，Solana 都会自动在你的地址下开设一个对应的代币存储账户。“关闭账户”就是把这个账户里的代币全部销毁，并把账户关掉。关闭账户不影响你的钱包本身，不用担心。

### Q: NFT 可以销毁吗？

**A:** 这里指加池子获得的 LP 凭证。在 Orca 加池子获得的是 NFT，暂不支持销毁（烧池）；目前可以销毁的是 Raydium 和 Meteora 的 LP。

### Q: 烧池后还能撤回流动性吗？

**A:** 不能。烧池后将永久无法撤出流动性。

### Q: 燃烧操作可以撤销吗？

**A:** 不可以。燃烧后代币被永久移除，无法恢复。

### Q: 燃烧会直接拉升价格吗？

**A:** 燃烧本身不保证价格上涨，但减少供应可能产生稀缺效应。

## 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
