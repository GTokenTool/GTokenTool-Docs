---
description: 一键在 Solana 链发行你的 SPL 代币，让发币变得更简单、快速和安全!
---

# 🪙 Solana一键发币教程（可生成靓号）

## 📌 核心摘要

* **功能定位**：Solana链上**零代码一键发币工具**。通过GTokenTool工具集，将复杂的智能合约部署转化为可视化操作，让用户无需任何编程知识即可发行代币。
* **核心卖点（解决痛点）**：
  * **极低门槛**：完全**可视化操作**，无需编写代码或理解复杂的合约逻辑。
  * **特色功能**：支持**生成靓号**，满足用户对代币地址美观度的个性化需求。
  * **高效廉价**：流程极简，宣称**1分钟**即可完成创建，且服务费用仅为 0.05 **SOL**。
* **适用场景**：
  * 适合想要尝试在Solana链上发行属于自己的代币，但受限于技术门槛的普通用户。
  * 适合追求快速部署和低成本试错的项目方。

## Solana发币视频演示

{% embed url="https://youtu.be/mn9crkzC3vs?si=t8B6hd5b8YZ32Qix" %}

## Solana发币准备事项

1.Solana 钱包（[幻影钱包Phantom安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）

2.钱包内最少准备0.07个SOL

3.准备好翻墙软件（VPN/加速器），保证网络通畅

4.发币Logo和相关信息

5.手机Solana发币也使用Phantom钱包或欧易web3钱包，不要用TP钱包，TP不能传logo

## Solana发币教程步骤

### 1.连接幻影钱包Phantom

打开Solana发币链接地址：[https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

点击连接钱包，并选择 Main 网络节点，这里使用测试网演示。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-20-20.png" alt=""><figcaption><p>连接钱包并选择网络</p></figcaption></figure>

### 2.填写Solana发币相关信息并上传LOGO文件

完成钱包连接之后，先选择发币模式，接下来就是填写Solana发币信息，具体如下：

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-22-44.png" alt=""><figcaption><p>填写代币信息</p></figcaption></figure>

**代币全称：**&#x53D1;币的名称信息（如GTokenTool），支持英文、中文以及中英文混合，最多32个字符。

**代币简称：**&#x53D1;币的简称信息（如GTT），支持英文、中文以及中英文混合，最多10个字符。

**代币精度：**&#x4EE3;币精度定义了代币可以分割到多小的单位。 SPL代币的最大精度是9，常见的精度设置是6（实用代币）和9（高精度应用），0精度通常用于NFT。可参考以下数值设置：

<figure><img src="https://docs.slerf.tools/~gitbook/image?url=https%3A%2F%2F4224157678-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F4xjUClsdH3VznI0Aws3J%252Fuploads%252F60ZDrvO0VnA1jOtAwlvi%252Fimage.png%3Falt%3Dmedia%26token%3D6ea135ca-037f-4519-8741-7e33c7a8f773&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f0232ea0&#x26;sv=2" alt=""><figcaption><p>参数参考</p></figcaption></figure>

**总供应量：**&#x53D1;币的总供应量，当精度为9时，总供应量不能超过100亿；当精度为8时，总供应量不能超过1000亿，以此类推。

**简介（选填）：**&#x586B;写你的代币简介。

**Logo：**&#x53;olana发币的头像，可在钱包中显示logo代币图片（上传图片大小最大不超过2M）。

### 3.添加联系方式（选填）

如果你想添加联系方式等，可以点击打开“`添加联系方式`”按钮，选择需要填写的内容进行填写。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-23-45.png" alt=""><figcaption><p>添加联系方式</p></figcaption></figure>

**官网：**&#x5B98;网链接地址。

**电报：**&#x7535;报（Telegram）链接地址。

**推特：**&#x63A8;特（Twitter）链接地址。

**Discord:** Discord链接地址。

### 4.高级选项设置（选填）

如果您想要自定义代币合约，可以使用靓号合约功能创建代币。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-24-43.png" alt=""><figcaption><p>靓号合约生成</p></figcaption></figure>

代币更新权限、冻结权限、增发权限设置。

* **放弃更新权限：**“放弃更新权限”意味着您将无法修改令牌元数据。
* **放弃冻结权限：**&#x5982;果您放弃冻结权限，则意味着您将无法冻结持有者钱包中的代币。
* **放弃增发权限：**“放弃增发权限”对于让投资者感到更加安全和作为代币的成功是必要的。如果您放弃铸币权，则意味着您将无法铸造更多代币供应。

**使用jito：**&#x5F53;网络节点卡顿的时候，可以使用jito，可以大大提高发币的成功率。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-25-31.png" alt=""><figcaption><p>权限设置</p></figcaption></figure>

### 5.点击"Confirm"，创建Solana发币

确认信息之后，点击"`Confirm`"按钮，之后会跳出钱包提示，点击"`Confirm`"支付费用，即可完成创建。

<figure><img src="../../.gitbook/assets/Snipaste_2026-04-20_11-36-05.png" alt=""><figcaption><p>钱包确认</p></figcaption></figure>

### 6.查看Solana发币的信息

创建成功后会弹出一个提示框提示创建成功，并展示你的发币的地址。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-27-53.png" alt=""><figcaption><p>代币合约地址显示</p></figcaption></figure>

创建成功后可以前往`管理代币`，在标准代币列表下可以找到刚才创建的代币，可以进行进一步的Solana发币管理。或者直接在上方的搜索框内输入代币地址进行查找。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-29-27.png" alt=""><figcaption><p>代币列表</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-23_15-31-18.png" alt=""><figcaption><p>查询代币结果</p></figcaption></figure>

或者前往SOL区块链浏览器（[https://solscan.io](https://solscan.io)）去查看发币信息。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-08-47.png" alt=""><figcaption><p>区块链浏览器代币信息显示</p></figcaption></figure>

此时，Solana发币的流程就算是基本创建完成了，大家可以根据需求去做池子，然后就能交易了。

## ❓常见问题 FAQ

### Q: Solana发币需要合约开源吗？

**A:** 不需要。Solana上的代币是通过官方发布好的合约创建出来的账户，所有的SPL代币用的都是一个合约。

### Q: 为什么发币之后钱包显示未知代币/不显示logo?

**A:** Phantom钱包有时候信息有延迟，需要一段时间才能显示logo和代币名称等信息。可以在Solana浏览器上搜索代币信息进行查看。

### Q: 什么情况下丢弃权限？

**A:** 如果需要在 Raydium 添加的代币需要放弃冻结和铸币权限，元数据修改权限可以自行选择丢弃，丢弃之后将不能修改元数据信息。

### Q: 上传logo需要收费吗？

**A:** 不需要，平台采用的是IPFS存储方案，免费上传。

### Q: 如果你发现代币Logo不见了,可能是由于代币不符合要求

**A:** 要让用户看到Logo必须在coingecko或Birdeye.so上列出令牌。Phantom钱包会优先考虑效率和资源管理,因此并非所有代币都会显示其logo,尤其是如果代币是新代币，或TVL较低或资本化较低的话。

### Q: 代币符号是什么？

**A:** 代币符号是代币的简短标识，通常由几个大写字母组成，例如 SOL 或 USDC。

### Q: 代币精度是什么，怎么填写？

**A:** 代币精度定义了代币可以分割到多小的单位。SPL代币的最大精度是9，常见的精度设置是6（实用代币）和9（高精度应用），0精度通常用于NFT。

### Q: 为什么要放弃元数据修改权？

**A:** 放弃元数据修改权意味着一旦设置，代币的基本属性（如名称、符号、图像等）将无法更改。这通常用于增强项目的透明度和信任，显示项目方对代币和其未来计划的承诺。

### Q: 什么是放弃冻结权？

**A:** 放弃冻结权表明创建者无法随意冻结或解冻代币，增强了代币网络的去中心化特性和用户对代币的信任。

### Q: 什么是放弃铸币权？

**A:** 放弃铸币权意味着一旦代币发行完成，将无法增发新的代币。这通常用于限制供应量，防止通货膨胀，确保代币的稀缺性和价值。

### Q: 如何保证我创建的代币的安全？

**A:** GTokenTool 提供的代币创建工具遵循 Solana 网络的标准安全实践。确保您的私钥安全，避免共享给不可信的第三方，是保护您代币安全的关键。

### Q: 在 GTokenTool 上创建代币需要多长时间？

**A:** 创建过程本身通常很快，只需要几分钟。一旦您提交了所有必需的信息并支付了相关费用，代币几乎可以立即在 Solana 网络上生效。

### Q: 可以增发 Solana SPL 代币吗？

**A:** 可以，但需要您在创建代币时保留增发权限。如果您选择放弃这一权限，那么将无法对该代币进行后续增发。

### Q: Gas 费不足?

**A:** 创建代币和账户需少量0.13 SOL，确保钱包余额充足。

### Q: 代币无法转账?

**A:** 接收方需先创建关联的 Token Account（通过 spl-token create-account）。

### Q: 权限管理失误?

**A:** 错误地销毁 mint authority 可能导致无法增发代币，需提前规划。

### Q: 元数据问题?

**A:** 若需添加代币图标或信息（如 CoinMarketCap 展示），需通过 Metaplex 上传元数据。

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
