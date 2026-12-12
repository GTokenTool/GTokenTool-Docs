---
description: 在创建 PancakeSwap V2 流动性池的同时，用多个钱包完成首笔买入：建池与买入打包进同一个区块。
---

# 建池同时抢买（仅 BNB）

**[打开工具](https://www.gtokentool.com/createLiquidityAndBuy?chainId=56)** <!-- tool-cta -->

代币发出来没有价格，是因为还没有交易对——价格只存在于流动性池里。**建池同时抢买**把「创建 V2 流动性池」和「多个钱包首笔买入」编成一批交易，建池那笔和各钱包的买入尽量落在同一个区块里，减少机器人插队的时间差。

整个过程**不需要连接浏览器钱包**：建池和平台费由你填写的创建钱包私钥发起，买入钱包也通过导入私钥或生成来添加，私钥只在本地签名。

## 准备事项

1. 一台电脑或者一部手机。
2. BSC 钱包（[小狐狸 MetaMask 安装教程](../fu-zhu-xin-xi/metamask-installation.md)）。
3. 创建钱包私钥：负责建池、支付平台费和 Gas。
4. TokenA（计价币）和 TokenB（项目代币）的地址与加池数量。
5. 参与首买的钱包私钥和各自的买入金额。
6. 平台服务费 0.005 BNB/地址，由创建钱包统一支付；每个买入钱包再预留约 0.001 BNB Gas。

## 操作步骤

### 1. 打开页面并确认网络

进入 [https://www.gtokentool.com/createLiquidityAndBuy?chainId=56](https://www.gtokentool.com/createLiquidityAndBuy?chainId=56)，确认右上角网络是 **BNB Chain**。

页面不需要连接钱包，建池钱包通过第 2 步的私钥导入。

<figure><img src="../.gitbook/assets/kunbang-liqbuy-01.png" alt=""><figcaption><p>建池同时抢买：建池与多钱包首买同区块完成</p></figcaption></figure>

### 2. 输入创建钱包私钥

在「创建流动性钱包私钥」里填入私钥（64 位十六进制，可带 0x）。

下方会显示这个私钥对应的**钱包地址**和 **BNB 余额**。建池、平台费和创建钱包自己的买入 Gas 都从这笔钱里出，余额要充足。

{% hint style="danger" %}
请使用全新的建池钱包，不要用长期存放资产的钱包；私钥只在本地签名，不上传、不落盘。
{% endhint %}

<figure><img src="../.gitbook/assets/kunbang-liqbuy-02.png" alt=""><figcaption><p>输入创建钱包私钥，页面显示地址和 BNB 余额</p></figcaption></figure>

### 3. 填写流动性参数

* **TokenA**：计价币，默认 WBNB，可从下拉选常用币，或直接粘贴 ERC-20 合约地址。
* **TokenA 数量**：建池要放入的计价币数量。
* **TokenB 地址**：你发行的代币合约地址。
* **TokenB 数量**：建池要放入的项目代币数量。

两个数量决定开盘价格：`TokenA 数量 ÷ TokenB 数量` 就是初始价格。填好后页面会显示代币简称、精度和钱包余额。

<figure><img src="../.gitbook/assets/kunbang-liqbuy-03.png" alt=""><figcaption><p>填写 TokenA / TokenB 的地址和加池数量</p></figcaption></figure>

### 4. 设置交易开关（可选）

如果 TokenB 合约有「开启交易」之类的无参方法（例如 `openTrading`），可以勾选「交易开关」，填入方法名。建池后会调用这个方法，避免建池后还需要手动去开交易。

不确定 TokenB 有没有这个方法时，保持不勾选。

<figure><img src="../.gitbook/assets/kunbang-liqbuy-03b.png" alt=""><figcaption><p>交易开关：建池后调用 TokenB 的无参方法开启兑换</p></figcaption></figure>

### 5. 导入或生成买入钱包

在「买入参数设置 · 工具箱」里点「生成钱包」或「导入钱包」：

* 每个钱包的买入金额直接填在表格的「买入金额」列里，每一行都要填；
* 数量相同可用「统一买入金额」+「应用到全部」；
* 每个钱包预留约 0.001 BNB 作为 Gas；
* 平台服务费和建池费用由上面的创建钱包统一支付，表格里的钱包只负责自己那一笔买入和 Gas。

<figure><img src="../.gitbook/assets/kunbang-liqbuy-04.png" alt=""><figcaption><p>生成 3 个买入钱包，逐行填写买入金额</p></figcaption></figure>

### 6. 点击「确认」

确认「服务费总计」（0.005 BNB/地址）和买入合计后点「确认」。

页面会先整束模拟，任一笔不通过就停下，不花钱；模拟通过后本地签名并提交：

1. 平台服务费；
2. 授权 TokenB（如需要）；
3. 创建 V2 流动性池；
4. 各钱包首笔买入。

成功后「状态」显示 **已上链**，下方列出这一束的每一笔交易（以 3 个钱包为例共 6 笔），哈希可点「区块浏览器」查看。

<figure><img src="../.gitbook/assets/kunbang-liqbuy-05.png" alt=""><figcaption><p>建池与买入成功：平台费、建池和各钱包买入已同区块打包</p></figcaption></figure>

## 结果与注意事项

* 建池与各钱包首笔买入尽量落在同一个区块，拿到较早的买入位；这是降低时间差，不是保证买到最低价。
* 平台服务费 0.005 BNB/地址，由创建钱包统一支付；每个买入钱包另留 Gas。
* 建池前会整束模拟，任一笔不通过就停下、不花钱；模拟通过后才提交。
* 私钥只在本地签名，不上传服务器。建议使用全新钱包，完成后及时更换。
* 页面支持 BNB Chain 主网和测试网，但测试网没有真实的同区块打包服务，正式发币请以主网为准。

## 常见问题

### Q: 为什么建池同时抢买会失败？

**A:** 常见原因是创建钱包的 BNB 不够覆盖平台费、建池和 Gas，或某个买入钱包的 BNB 不足。页面会指出是第几笔没过；模拟阶段不会花钱。

### Q: 服务费怎么算？

**A:** 平台服务费 0.005 BNB/地址，由创建钱包统一支付；建池 Gas 和各买入钱包自己的 Gas 另计。最多支持 46 个钱包。

### Q: 加池数量有比例要求吗？

**A:** 没有强制限制。TokenA 数量 ÷ TokenB 数量 就是初始价格，按你的经济模型和预期开盘价设置即可。

### Q: 交易开关一定要填吗？

**A:** 只有 TokenB 合约里有「开启交易」类的无参方法时才需要；没有就留空，不影响建池和买入。

### Q: 这个页面支持测试网吗？

**A:** 页面支持 BNB Chain 主网和测试网，但正式发币请以主网为准；测试网没有真实的同区块打包服务，实际表现可能不同。

### Q: 私钥安全吗？

**A:** 私钥只在本地签名，不上传服务器。请使用专门的新钱包，建池完成后及时更换。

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
