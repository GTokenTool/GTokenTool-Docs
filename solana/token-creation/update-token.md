---
description: 在保留更新权限的前提下，修改代币的名称、简称、Logo、简介和社交链接。
---

# Solana更改代币信息教程

**[打开工具](https://sol.gtokentool.com/zh-CN/Token/management/actions/update)** <!-- tool-cta -->

本教程说明如何修改已发行代币的链上展示信息（元数据），包括代币名称、简称、Logo、简介、官网和社交媒体链接。常见用途是项目品牌升级、更换 Logo，或修正创建时填错的信息。

能否修改取决于更新权限（Update Authority）：只有创建代币时没有放弃更新权限，并且当前连接的钱包持有该权限，才能修改。权限一旦放弃，信息就不能再改。

## 视频教程

{% embed url="https://youtu.be/6J1c61mLBfI" %}

## 准备事项

1. 持有该代币更新权限的 Solana 钱包。
2. 钱包内准备足够支付手续费的 SOL：更新代币信息需要 0.05 SOL。
3. 要修改的代币地址，以及新的名称、简称、Logo 等资料。

## 操作步骤

### 1. 进入代币更新页面并连接钱包

打开代币更新页面：[https://sol.gtokentool.com/zh-CN/Token/management/actions/update](https://sol.gtokentool.com/zh-CN/Token/management/actions/update)

连接钱包，并在网络节点中选择 **Main**（主网）。

<figure><img src="../../.gitbook/assets/image (446).png" alt=""><figcaption><p>连接钱包并选择主网</p></figcaption></figure>

### 2. 输入代币，确认是否有更新权限

输入代币地址，页面会加载并显示该代币当前的信息。

<figure><img src="../../.gitbook/assets/image (451).png" alt=""><figcaption><p>输入代币加载代币信息</p></figcaption></figure>

如果当前钱包没有更新权限，页面下方会显示无法修改。这时请换成持有更新权限的钱包；如果更新权限已经放弃，则该代币的信息无法再修改。

<figure><img src="../../.gitbook/assets/image (454).png" alt=""><figcaption><p>没有权限的效果</p></figcaption></figure>

### 3. 填写新的代币资料

确认拥有更新权限后，按需要填写更新后的信息：

**代币名称**：代币的名称（如 GTEST），支持英文、中文或中英文混合，最多 32 个字符。

**代币简称**：代币的简称（如 GTT），支持英文、中文或中英文混合，最多 10 个字符。

**Logo**：代币头像，会在钱包等处显示，图片大小不超过 2M。

以下为选填信息：

**简介（选填）**：代币的简介。

**官网**：项目官网链接。

**电报**：Telegram 链接。

**推特**：Twitter（X）链接。

**Discord**：Discord 链接。

### 4. 点击“确定”，提交修改

核对信息后点击“确定”，钱包弹出交易确认时，点击“`Confirm`”。

<figure><img src="../../.gitbook/assets/image (455).png" alt=""><figcaption><p>钱包确认</p></figcaption></figure>

{% hint style="warning" %}
一般来说，扣费成功就说明信息已修改成功。如果钱包已扣费，但页面提示修改失败，请不要重复点击，先去 Solana 浏览器搜索合约地址，确认信息是否已经修改。
{% endhint %}

### 5. 查看是否修改成功

可以在钱包中查看代币信息，也可以在 [Solana 浏览器](https://solscan.io/) 中搜索代币地址查看。

<figure><img src="../../.gitbook/assets/image (460).png" alt=""><figcaption><p>链上信息对比</p></figcaption></figure>

## 结果与注意事项

* Solana 浏览器中显示的是新信息，即表示修改成功。链上数据会立即更新，钱包内的显示需要等钱包重新采集数据。
* 只要不放弃更新权限，理论上可以无限次修改信息。但为了项目的长期运行，建议谨慎操作。

## 常见问题

### Q: 可以通过 GTokenTool 更新哪些代币信息？

**A:** 支持修改代币全称、代币简称、Logo、简介及相关链接等元数据。

### Q: 更新代币信息需要多少手续费？

**A:** 更新代币信息需要 0.05 SOL。

### Q: 更新代币信息会立即生效吗？

**A:** 会。链上数据即时更新，钱包内的数据需要等待钱包重新采集后才会变化。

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
