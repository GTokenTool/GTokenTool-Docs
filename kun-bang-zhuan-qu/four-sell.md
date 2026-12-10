---
description: 通过多个地址同步卖出持有的 FOUR.MEME 内盘代币，每个地址单独设定卖出数量，一次性打包进同一个区块，避免单笔大额卖出砸盘。
icon: upload
---

# FOUR一键卖出教程

**GTokenTool 一键卖出**把多个钱包里的代币放到同一批交易里卖出：每个钱包单独填写卖出数量，授权、卖出和服务费一起提交，尽量落在同一个区块里。本文以 FOUR.MEME 内盘代币为例；已经毕业到 PancakeSwap 的代币，请改用 [PancakeSwap V2 一键卖出教程](pancakeswap-v2-sell.md) 或 [PancakeSwap V3 一键卖出教程](pancakeswap-v3-sell.md)。

## 核心摘要

* **入口**：`https://www.gtokentool.com/FourSell`，DEX 选择 **FOUR.MEME**。
* **多钱包同区块**：最多支持 46 个钱包；每个钱包的卖出数量单独填写。
* **自动授权**：没有授权过的代币会先自动发一笔授权交易，再发卖出交易。
* **本地签名**：私钥只在本机签名，不上传、不落盘。
* **收费**：0.008 BNB/地址（10 个及以下），超过 10 个全部按 0.005 BNB/地址，由第 1 个钱包统一支付。

{% hint style="success" %}
**FOUR 一键卖出 | 多地址同区块打包 | 每条哈希可查**

[立即体验>>>](https://www.gtokentool.com/FourSell)
{% endhint %}

## 准备事项

1. 一台电脑或者一部手机。
2. BSC 钱包（[小狐狸 MetaMask 钱包安装教程](../fu-zhu-xin-xi/metamask-installation.md)）。
3. 要卖出的 FOUR.MEME 代币地址，且代币仍在内盘交易。
4. 要卖出代币的钱包私钥，以及每个钱包预留的 BNB Gas。

## FOUR一键卖出具体流程

### 第1步，打开页面并确认网络

进入 `https://www.gtokentool.com/FourSell`，确认右上角网络是 **BNB Chain**。

这个页面**不需要连接钱包**：后面的钱包通过导入私钥或直接生成来添加，私钥只在本机使用。

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>一键卖出页面：右上角确认 BNB Chain</p></figcaption></figure>

### 第2步，填写代币地址并选择 FOUR.MEME

在「代币地址」里填入要卖的代币合约地址。读到合约后，下方会显示**代币名称、代币简称和精度**，用来确认填的是不是你要卖的那个币。

然后在「DEX 选择」里点 **FOUR.MEME**。页面会检查这个代币在 FOUR.MEME 上有没有仍在交易的内盘池子；看到「FOUR.MEME 上已找到这个代币的池子」才说明路线可用。

如果提示「这个代币已经从 FOUR.MEME 毕业」，说明内盘已经关闭，请改选 **SWAP(V2)** 或 **SWAP(V3)**。

<figure><img src="../.gitbook/assets/kunbang-four-sell-01.png" alt=""><figcaption><p>填写代币地址、选择 FOUR.MEME 并确认池子可用</p></figcaption></figure>

### 第3步，设置滑点

「滑点设置」默认 10%，它决定每个钱包最低能接受多少成交额：系统按报价打折后的金额作为最低成交额，低于这个数就不成交。

Meme 币价格波动大，滑点太小容易失败；但也不要为了成交把滑点拉到接近 100%，否则可能按很差的价格成交。

### 第4步，导入或生成钱包

点「生成钱包」或「导入钱包」打开钱包管理。

* **生成钱包**：填数量后点「生成」，新钱包会加密保存在本机浏览器里。生成后请立刻「导出私钥」并备份，清缓存、换设备或重装浏览器后无法找回。
* **导入钱包**：每个私钥一行，粘贴到「导入私钥」框里。

导入完成后关掉弹窗，钱包会出现在下方表格里。每个钱包都要保留一点 BNB 作为 Gas，建议至少 0.001 BNB。

<figure><img src="../.gitbook/assets/kunbang-four-sell-02.png" alt=""><figcaption><p>钱包管理：可以导入私钥，也可以直接生成新钱包</p></figcaption></figure>

### 第5步，逐行填写卖出数量

在表格的「卖出数量（代币简称）」列里，为每个钱包单独填写要卖的数量。

* 数量相同时，可以在「统一卖出数量」里填一个数，再点「应用到全部」。
* 想把某个钱包全部卖完，点该行的「最大」，会按当前代币余额填入。
* 每一行都要填；留空的那一行会点名提示是哪个钱包没填。

表格上方的「卖出合计」会汇总所有钱包的数量，确认总数量没有填错。

<figure><img src="../.gitbook/assets/kunbang-four-sell-03.png" alt=""><figcaption><p>三个钱包分别填写卖出数量，服务费按阶梯价汇总</p></figcaption></figure>

### 第6步，点击「一键卖出」

点「一键卖出」后，页面会按顺序执行：

1. **取报价**：读取每个钱包卖出数量的当前报价，作为最低成交额；
2. **取 nonce**：读取每个钱包的下一笔 nonce；
3. **模拟整批交易**：先模拟一遍，任一笔不通过就停下，不花钱；
4. **本地签名**：在本机给每笔交易签名；
5. **提交 bundle / 等待打包**：把整批交易交给捆绑节点，等待进块。

成功后「状态」会变成 **已上链**，下方会列出这一束的每一笔交易（每个钱包的授权、卖出，以及第 1 个钱包支付的服务费），每条哈希都可以点「区块浏览器」查看。

<figure><img src="../.gitbook/assets/kunbang-four-sell-04.png" alt=""><figcaption><p>卖出成功：授权、卖出和服务费都已打包上链</p></figcaption></figure>

## 常见问题 FAQ

### Q: 需要先连接钱包吗？

**A:** 不需要。一键卖出用的是导入的私钥（或在本机生成的钱包），不依赖浏览器钱包连接。

### Q: 为什么成功列表里还有「授权交易」？

**A:** 如果某个钱包之前没有把该代币授权给卖出合约，系统会先自动发一笔授权，再发卖出交易。授权和卖出都会列在结果里，这是正常流程。

### Q: 服务费怎么算？

**A:** 10 个及以下地址 0.008 BNB/地址，超过 10 个全部按 0.005 BNB/地址，由第 1 个钱包统一支付。每个钱包还要自己留 0.001 BNB 左右的 Gas。

### Q: 私钥安全吗？

**A:** 私钥只在浏览器本地签名，不上传服务器。仍建议使用专门的新钱包，卖完及时更换，不要在长期存放资产的钱包上操作。

### Q: 提示「报价读不出来」怎么办？

**A:** 先确认 DEX 选对了：还在内盘的 FOUR 代币用 **FOUR.MEME**，已毕业的用 **SWAP(V2)/(V3)**。如果 DEX 没错，多半是池子太薄或节点暂时读不到，稍后重试。

### Q: 最多支持多少个钱包？

**A:** 最多 46 个钱包。数量越多，一次打包的交易笔数越多，建议先小批量试一笔。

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
