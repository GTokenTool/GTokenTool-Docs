---
description: 将多个钱包地址中的 BNB 或 BEP20 代币，一键批量汇总到指定主地址，高效统一管理资产。
---

# 批量归集

**GTokenTool**的 **批量归集工具**是一款强大的资金整合利器，旨在实现多个钱包资产的一键快速汇总。该工具支持**专项资产归集、多地址私钥导入、全自动化执行**等特点，能将分散资产瞬间集中。其优势在于简化资金管理，大幅提升整合效率且操作门槛极低。特别适用于拥有海量小号的 **Web3 投资者、空投专业户及资管团队**，是优化钱包矩阵、高效回收资金的必备神器。

## 视频教程

{% embed url="https://youtu.be/56z-yi6AK6I" %}

## 准备事项

* 准备要归集的来源钱包私钥，一行一个。
* 准备收款地址和要归集的资产。
* 每个来源钱包留少量原生币付 Gas。

## 操作步骤

### 1. 填写归集设置

打开 [批量归集](https://gtokentool.com/collection?chainId=56)，代币地址留空就是归集原生币；填「归集到」的目标地址，「每个钱包转多少」留空表示留够 Gas 后全部转走。

<figure><img src="../.gitbook/assets/batch2-col-settings.png" alt=""><figcaption><p>代币地址、归集目标与每个钱包的数量</p></figcaption></figure>

### 2. 导入来源钱包

每个钱包一行私钥，或逗号/空格分隔。私钥只在页面内存里用于本地签名，不上传、不落盘；导入后会列出识别到的钱包和余额。

<figure><img src="../.gitbook/assets/batch2-col-wallets.png" alt=""><figcaption><p>导入后显示识别到的钱包与余额</p></figcaption></figure>

### 3. 开始归集并在钱包确认

核对目标地址和钱包数量，点「开始归集」；每个钱包自己付 Gas，余额不够的会被跳过并说明原因。

<figure><img src="../.gitbook/assets/batch2-col-submit.png" alt=""><figcaption><p>核对后开始归集</p></figcaption></figure>

## 结果与注意事项

* 工具会把多个来源钱包的资产集中到一个收款地址。
* 私钥只在本地签名；请使用归集专用的小号，不要用长期资产钱包。
* 归集前先小额试跑，确认资产和地址无误。

## 常见问题

### Q: 批量归集支持哪些资产？

**A:** 支持归集 BSC 链上的 BNB，以及任意 BEP20 标准代币，单次只能选择一种资产进行归集。

### Q: 地址填错了资产能找回吗？

**A:** 链上交易不可逆，地址一旦提交上链无法撤回或篡改，使用前务必仔细核对接收地址。

### Q: 手续费是多少？

**A:** EVM 站（BNB Chain、Ethereum、Base 等）的批量归集目前不收平台服务费，只付每个钱包的链上 Gas，所以每个钱包要留一点原生币，否则交易会失败。Solana、TON、Sui、Tron 站点的归集按各自标准收费，见 [服务费用](../fu-wu-fei-yong.md)。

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

