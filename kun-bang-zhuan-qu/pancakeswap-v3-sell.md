---
description: 通过多个地址同步卖出 PancakeSwap V3 集中流动性池里的代币，每个地址单独设定卖出数量，一次性打包进同一个区块，避免单笔大额卖出砸盘。
icon: upload
---

# PancakeSwap V3一键卖出教程

**GTokenTool 一键卖出**支持 PancakeSwap V3 集中流动性池：导入多个钱包后，每个钱包单独填写卖出数量，授权、卖出和服务费一起提交，尽量落在同一个区块里。

V3 和 V2 的区别是**同一个代币对会有多个费率档**（0.01%、0.05%、0.25%、1%），卖出时要选和实际池子一致的 Fee Tier，否则读不到报价。还在 FOUR.MEME 内盘的代币请用 [FOUR一键卖出教程](four-sell.md)；V2 标准池请用 [PancakeSwap V2一键卖出教程](pancakeswap-v2-sell.md)。

## 核心摘要

* **入口**：`https://www.gtokentool.com/FourSell`，DEX 选择 **SWAP(V3)**。
* **要选 Fee Tier**：0.01% / 0.05% / 0.25% / 1%，必须和代币实际所在的 V3 池子一致。
* **底池币可选**：默认 WBNB，也可以选常用币或粘贴底池币地址。
* **多钱包同区块**：最多支持 46 个钱包，每个钱包单独填写数量。
* **收费**：0.008 BNB/地址（10 个及以下），超过 10 个全部按 0.005 BNB/地址，由第 1 个钱包统一支付。

{% hint style="success" %}
**PancakeSwap V3 一键卖出 | 多地址同区块打包 | 每条哈希可查**

[立即体验>>>](https://www.gtokentool.com/FourSell)
{% endhint %}

## 准备事项

1. 一台电脑或者一部手机。
2. BSC 钱包（[小狐狸 MetaMask 钱包安装教程](../fu-zhu-xin-xi/metamask-installation.md)）。
3. 要卖出的代币地址、对应的底池币，以及代币所在 V3 池子的费率档。
4. 要卖出代币的钱包私钥，以及每个钱包预留的 BNB Gas。

## PancakeSwap V3一键卖出具体流程

### 第1步，打开页面并确认网络

进入 `https://www.gtokentool.com/FourSell`，确认右上角网络是 **BNB Chain**。这个页面不需要连接钱包。

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>一键卖出页面：右上角确认 BNB Chain</p></figcaption></figure>

### 第2步，填写代币地址，选择 SWAP(V3)

填入代币合约地址，确认代币名称、简称和精度；在「DEX 选择」里点 **SWAP(V3)**。

<figure><img src="../.gitbook/assets/kunbang-v3-sell-01.png" alt=""><figcaption><p>选择 SWAP(V3)，选择底池币和 Fee Tier</p></figcaption></figure>

### 第3步，选择底池币

「选择底池币」默认 WBNB，也可以从下拉里选常用币，或直接粘贴底池币地址。

底池币要和代币实际所在的 V3 池子一致；选错时页面会提示读不到报价。

### 第4步，选择 Fee Tier

在「Fee Tier」里选池子的费率档：**0.01% / 0.05% / 0.25% / 1%**。

同一个代币对可能在不同费率档都有池子，但流动性通常集中在其中一档。选错档会读不到报价；页面看到「SWAP(V3) 上已找到这个代币的池子」才说明路线可用。

不确定费率档时，去 PancakeSwap 的代币页面看池子的手续费率。

### 第5步，设置滑点

「滑点设置」默认 10%，按每个钱包实际卖出数量的报价打折，作为最低成交额。V3 集中流动性池的价格变化可能更快，薄池建议适当放宽，但不要为了成交把滑点拉到极高。

### 第6步，导入或生成钱包

点「生成钱包」或「导入钱包」：

* **生成钱包**：填数量后点「生成」，钱包加密保存在本机，生成后立刻导出私钥备份；
* **导入钱包**：每个私钥一行。

每个钱包至少保留 0.001 BNB 作为 Gas。

<figure><img src="../.gitbook/assets/kunbang-v3-sell-02.png" alt=""><figcaption><p>钱包管理：导入私钥或生成新钱包</p></figcaption></figure>

### 第7步，逐行填写卖出数量

在「卖出数量（代币简称）」列里为每个钱包填写数量；数量相同可「应用到全部」，想全部卖完可点该行「最大」。每一行都要填。

<figure><img src="../.gitbook/assets/kunbang-v3-sell-03.png" alt=""><figcaption><p>三个钱包分别填写卖出数量，服务费按阶梯价汇总</p></figcaption></figure>

### 第8步，点击「一键卖出」

点击后页面依次**取报价 → 取 nonce → 模拟整批交易 → 本地签名 → 提交 bundle → 等待打包**。模拟不过会在签名前停下，不花钱。

成功后「状态」显示 **已上链**，下方列出每个钱包的授权、卖出和第 1 个钱包支付的服务费。

<figure><img src="../.gitbook/assets/kunbang-v3-sell-04.png" alt=""><figcaption><p>卖出成功：授权、卖出和服务费都已打包上链</p></figcaption></figure>

## 常见问题 FAQ

### Q: Fee Tier 怎么确定？

**A:** 去 PancakeSwap 打开这个代币的池子页面，看它的手续费率（0.01%、0.05%、0.25% 或 1%），在页面里选同一档。选错档通常表现为「报价读不出来」。

### Q: V3 和 V2 怎么选？

**A:** 看代币的流动性在哪种池子里。V3 是集中流动性池、按费率档区分；V2 是固定费率的标准池。选错 DEX 会读不到报价。

### Q: 为什么有授权交易？

**A:** 钱包之前没把代币授权给 V3 路由时，系统会先自动授权，再卖出；授权和卖出都会出现在结果列表里。

### Q: 服务费怎么算？

**A:** 10 个及以下地址 0.008 BNB/地址，超过 10 个全部按 0.005 BNB/地址，由第 1 个钱包统一支付；每个钱包另留约 0.001 BNB Gas。

### Q: 私钥安全吗？

**A:** 私钥只在本地签名，不上传服务器。建议使用专门的新钱包，卖完及时更换。

## 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 Gitbook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> 风险提示与免责声明
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
