---
description: Sui 链批量归集：多个钱包的资产归集到一个地址。
---

# Sui链批量归集教程

**[打开工具](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne)** <!-- tool-cta -->

GTokenTool 批量分发的「多转一」模式用于把**多个钱包**里的资产归集到**一个目标地址**。导入源钱包私钥、填写归集接收地址即可批量执行，适合收回分散在各钱包中的 SUI 或代币。

平台服务费为 **0.1 SUI / 源钱包**，网络 Gas 另付。每个源钱包至少需要 0.102 SUI（0.1 服务费 + 0.002 Gas 预留），低于该余额的钱包会被跳过。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装 Sui Wallet 钱包（现名 Slush）：[Sui Wallet 钱包安装使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 待归集钱包的私钥（每行一个）。
3. 归集接收地址（所有源钱包的资产都会发送到这里）。
4. 每个源钱包预留少量 SUI 支付 Gas 与服务费。

## 操作步骤

### 1. 打开多转一页面

批量归集：[https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne)

右上角确认网络为「主网」，也可以在右侧「本模块」从其他模式切换过来。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角连接钱包"><figcaption><p>右上角确认主网并点击「连接钱包」</p></figcaption></figure>

### 2. 选择代币并填写归集接收地址

* **代币**：选择要归集的 SUI 或具体代币；
* **归集接收地址**：所有钱包归集的代币都会发送到这里；
* **每个钱包归集数量**：不填默认全部；留空时原生 SUI 会先扣掉 Gas。

<figure><img src="../.gitbook/assets/batch-collect-settings.png" alt="归集设置"><figcaption><p>归集设置：代币、接收地址、每个钱包数量</p></figcaption></figure>

### 3. 确认服务费

服务费按源钱包收取（0.1 SUI / 个），并随该钱包的归集交易一起支付。页面会显示预计服务费总额；余额不足、被跳过或失败的钱包不收费。

<figure><img src="../.gitbook/assets/batch-collect-fee.png" alt="服务费"><figcaption><p>服务费：0.1 SUI / 源钱包</p></figcaption></figure>

### 4. 导入来源钱包

在「导入来源钱包」中每行粘贴一个私钥，或上传文件；支持 `suiprivkey…`、Base64 或 Hex 格式。私钥只在本地内存中用于签名，不上传、不写入浏览器存储。

<figure><img src="../.gitbook/assets/batch-collect-import.png" alt="导入来源钱包"><figcaption><p>导入来源钱包：私钥仅本地签名</p></figcaption></figure>

### 5. 开始归集

点击「开始归集」，逐批在本地签名并发送；页面会显示识别到的钱包数量与执行结果。

## 结果与注意事项

* 归集成功后，接收地址余额增加，并能在 Suiscan 查到对应交易。
* 服务费为 **0.1 SUI / 源钱包**；每个源钱包至少需要 0.102 SUI，低于该余额会被跳过。
* 原生 SUI 会模拟真实 Gas 并精确扣除，目标是把源钱包余额扫到 0。
* 只有成功发起归集交易的钱包才收费；余额不足、被跳过或失败的钱包不收费。
* 私钥仅本地使用，仍建议使用专门的临时钱包，先小额试跑再批量操作。

## 常见问题

### Q: 归集后源钱包余额是 0 吗？

**A:** 归集原生 SUI 时会模拟 Gas 并精确扣除，目标是把源钱包余额扫到 0。

### Q: 为什么有些钱包被跳过？

**A:** 源钱包余额低于 0.102 SUI（服务费 + Gas 预留）时会被跳过；补齐余额后重试即可。

### Q: 私钥会上传吗？

**A:** 不会。私钥只在本页内存中用于本地签名，不上传、不写入浏览器存储。

## 连接 GTokenTool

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
