---
description: 一键卖出总览：FOUR.MEME、PancakeSwap V2、PancakeSwap V3 怎么选，费用与私钥安全。
---

# 一键卖出（FOUR / V2 / V3）

**[打开工具](https://www.gtokentool.com/FourSell?chainId=56)** <!-- tool-cta -->

一键卖出是同一个入口，DEX 可选 **FOUR.MEME 内盘**、**SWAP(V2)** 和 **SWAP(V3)**：导入多个钱包后，每个钱包单独填写卖出数量，授权、卖出和服务费一起提交，尽量落在同一个区块里，避免单笔大额卖出砸盘。

选哪一档，取决于代币现在的流动性在哪里。具体步骤按 DEX 分开写在下面三篇里：

* [FOUR 一键卖出教程](../kun-bang-zhuan-qu/four-sell.md)：代币还在 FOUR.MEME 内盘。
* [PancakeSwap V2 一键卖出教程](../kun-bang-zhuan-qu/pancakeswap-v2-sell.md)：代币在 V2 标准池。
* [PancakeSwap V3 一键卖出教程](../kun-bang-zhuan-qu/pancakeswap-v3-sell.md)：代币在 V3 集中流动性池，需要选 Fee Tier。

## 准备事项

1. 一台电脑或者一部手机。
2. BSC 钱包（[小狐狸 MetaMask 安装教程](../fu-zhu-xin-xi/metamask-installation.md)）。
3. 要卖出的代币地址，以及它所在的 DEX：FOUR、V2 或 V3。
4. V2/V3 需要确认底池币；V3 还要确认费率档（0.01% / 0.05% / 0.25% / 1%）。
5. 要卖出代币的钱包私钥，以及每个钱包预留约 0.001 BNB Gas。
6. 服务费：10 个及以下地址 0.008 BNB/地址，超过 10 个全部按 0.005 BNB/地址，由第 1 个钱包统一支付。

## 操作步骤

### 1. 先确认代币在哪个池子

* 还在 FOUR.MEME 内盘：用 FOUR 一键卖出。
* 已经毕业到 PancakeSwap V2：用 SWAP(V2)。
* 在 V3 集中流动性池：用 SWAP(V3)，并确认 Fee Tier。

选错 DEX 会读不到报价。

### 2. 打开一键卖出页面，选择 DEX

打开 [https://www.gtokentool.com/FourSell?chainId=56](https://www.gtokentool.com/FourSell?chainId=56)，确认右上角网络是 **BNB Chain**。页面不需要连接钱包。

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>一键卖出页面：右上角确认 BNB Chain</p></figcaption></figure>

在「DEX 选择」里点对应档位：FOUR.MEME、SWAP(V2) 或 SWAP(V3)。

### 3. 填写代币、底池币与滑点

* 填代币合约地址，确认名称、简称和精度。
* V2/V3 选择底池币；V3 再选 Fee Tier。
* 设置滑点：按每个钱包实际卖出数量的报价打折，作为最低成交额。滑点太小容易失败，太大可能接受较差价格。

### 4. 导入或生成钱包

点「生成钱包」或「导入钱包」：

* **生成钱包**：填数量后生成，钱包加密保存在本机浏览器；生成后立刻导出私钥备份。
* **导入钱包**：每个私钥一行粘贴。

每个钱包至少保留 0.001 BNB 作为 Gas。

### 5. 逐行填写卖出数量

在「卖出数量」列里为每个钱包填写数量：

* 数量相同：在「统一卖出数量」里填一个数，点「应用到全部」。
* 全部卖完：点该行「最大」。
* 每一行都要填，留空会点名提示。

### 6. 点击「一键卖出」

页面会依次取报价 → 取 nonce → 模拟整批交易 → 本地签名 → 提交 bundle → 等待打包。任一笔模拟不过都会在签名前停下，不花钱。

成功后状态显示 **已上链**，下方列出每个钱包的授权、卖出和服务费，哈希可点「区块浏览器」查看。

## 结果与注意事项

* 多地址同区块卖出，降低单笔大额卖出对价格的冲击；这是降低冲击，不保证卖在最高价。
* 服务费按地址阶梯收，由第 1 个钱包统一支付；每个钱包另留 Gas。
* 私钥只在本地签名，不上传服务器；请使用专门的新钱包，卖完及时更换。
* 模拟不通过时不会上链、不扣服务费；先按页面提示修正余额、授权或报价问题。
* 最多支持 46 个钱包；页面支持主网和测试网，正式操作以主网为准。

## 常见问题

### Q: FOUR、V2、V3 怎么选？

**A:** 看代币的流动性在哪里：还在 FOUR 内盘选 FOUR；已毕业到 PancakeSwap V2 选 SWAP(V2)；V3 集中流动性池选 SWAP(V3)。

### Q: V3 的 Fee Tier 怎么确定？

**A:** 去 PancakeSwap 打开这个代币的池子，看手续费率（0.01% / 0.05% / 0.25% / 1%），在页面里选同一档。选错通常表现为「报价读不出来」。

### Q: 服务费怎么算？

**A:** 10 个及以下地址 0.008 BNB/地址，超过 10 个全部按 0.005 BNB/地址，由第 1 个钱包统一支付；每个钱包另留约 0.001 BNB Gas。

### Q: 私钥安全吗？

**A:** 私钥只在本地签名，不上传服务器。建议使用专门的新钱包，卖完及时更换。

### Q: 为什么有授权交易？

**A:** 钱包之前没把代币授权给对应路由时，系统会先自动授权，再卖出；授权和卖出都会出现在结果列表里。

## 连接 GTokenTool

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 GitBook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/GTokenTool/GTokenTool-Docs)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> **风险提示与免责声明**
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
