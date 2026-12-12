---
description: 无需编写代码，在 Solana 上一键创建 SPL 代币，支持生成靓号合约地址。
---

# Solana一键发币教程（可生成靓号）

**[打开工具](https://sol.gtokentool.com/zh-CN/Token/createToken)** <!-- tool-cta -->

GTokenTool 的一键发币工具把 SPL 代币的创建过程做成了可视化表单：填写名称、简称、精度、供应量并上传 Logo，确认后即可在 Solana 上发行代币，不需要编写代码。工具还支持生成“靓号”合约地址，并可在创建时选择是否放弃更新、冻结、增发权限。

本篇介绍标准 SPL 代币。如需带转账手续费的代币，请看 [Solana SPL Token 2022手续费代币创建教程](token-2022-creation.md)。

## 视频教程

{% embed url="https://youtu.be/mn9crkzC3vs?si=t8B6hd5b8YZ32Qix" %}

## 准备事项

1. Solana 钱包（[幻影钱包Phantom安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
2. 平台服务费为 0.05 SOL。加上账户租金、网络费等杂项后，钱包实际要准备的会多于 0.05 SOL，可能需要约 0.07 SOL 或更多，具体以页面提交前显示为准。
3. 准备好翻墙软件（VPN/加速器），保证网络通畅。
4. 代币 Logo 和相关信息（名称、简称、供应量、简介、社交链接等）。
5. 在手机上发币时，请使用 Phantom 钱包或欧易 Web3 钱包，不要使用 TP 钱包：TP 钱包无法上传 Logo。

## 操作步骤

### 1. 连接幻影钱包 Phantom

打开发币页面：[https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

点击“连接钱包”，在钱包中确认连接，并在网络节点中选择 **Main**（主网）。连接成功后，页面右上角会显示你的钱包地址。下图使用测试网演示，实际发币请选择 Main。

<figure><img src="../../.gitbook/assets/image (228).png" alt=""><figcaption><p>连接钱包</p></figcaption></figure>

### 2. 选择发币模式，填写代币信息并上传 Logo

先在“代币模式”中选择发币模式（本篇创建标准 SPL 代币，选择“标准代币”），然后按下列说明填写代币信息：

<figure><img src="../../.gitbook/assets/image (255).png" alt=""><figcaption><p>填写代币信息</p></figcaption></figure>

**代币全称**：代币的名称（如 GTokenTool），支持英文、中文或中英文混合，最多 32 个字符。

**代币简称**：代币的简称，也就是代币符号（如 GTT），支持英文、中文或中英文混合，最多 10 个字符。

**代币精度**：决定代币最小可以分割到多小的单位。SPL 代币的最大精度是 9；常见设置是 6（实用型代币）和 9（高精度应用），0 精度通常用于 NFT。可参考下表设置：

<figure><img src="https://docs.slerf.tools/~gitbook/image?url=https%3A%2F%2F4224157678-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F4xjUClsdH3VznI0Aws3J%252Fuploads%252F60ZDrvO0VnA1jOtAwlvi%252Fimage.png%3Falt%3Dmedia%26token%3D6ea135ca-037f-4519-8741-7e33c7a8f773&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f0232ea0&#x26;sv=2" alt=""><figcaption><p>精度参数参考</p></figcaption></figure>

**总供应量**：代币的发行总量，上限与精度有关：精度为 9 时不能超过 100 亿，精度为 8 时不能超过 1000 亿，以此类推。

**简介（选填）**：代币的简介。

**Logo**：代币头像，会在钱包等处显示，图片大小不超过 2M。

### 3. 添加联系方式（选填）

如需展示项目的社交链接，打开“`添加联系方式`”开关，填写需要的项目即可，不需要的可以留空。

<figure><img src="../../.gitbook/assets/image (277).png" alt=""><figcaption><p>添加联系方式</p></figcaption></figure>

**官网**：项目官网链接。

**电报**：Telegram 链接。

**推特**：Twitter（X）链接。

**Discord**：Discord 链接。

### 4. 高级选项设置（选填）

**靓号合约**：如果想自定义代币合约地址的样式，可以使用靓号合约功能生成地址，再用它创建代币。

<figure><img src="../../.gitbook/assets/image (278).png" alt=""><figcaption><p>靓号合约生成</p></figcaption></figure>

**权限设置**：在这里决定创建时是否放弃代币的更新、冻结、增发权限，以及是否把代币铸造到其他地址。

* **放弃更新权限**：放弃后将无法再修改代币元数据（名称、简称、Logo 等）。
* **放弃冻结权限**：放弃后将无法冻结持有者钱包中的代币。
* **放弃增发权限**：放弃后将无法再铸造新的代币，总供应量就此固定。放弃增发通常能让投资者更放心。
* **铸造到指定地址**：代币会铸造到你填写的地址，而不是发币钱包地址。

<figure><img src="../../.gitbook/assets/image (284).png" alt=""><figcaption><p>高级设置</p></figcaption></figure>

{% hint style="warning" %}
放弃权限无法撤销。如果之后打算在 Raydium 添加流动性，需要放弃冻结权限和增发（铸币）权限；更新权限可以自行决定，放弃后就不能再修改元数据。
{% endhint %}

### 5. 点击“Confirm”，创建代币

核对所有信息后，点击“`Confirm`”按钮。钱包会弹出交易确认，在钱包中点击“`Confirm`”支付费用，即可完成创建。

<figure><img src="../../.gitbook/assets/image (286).png" alt=""><figcaption><p>钱包确认</p></figcaption></figure>

### 6. 查看代币信息

创建成功后，页面会弹出提示框并显示代币地址，请复制保存。你也可以在 Solana 区块链浏览器 [https://solscan.io](https://solscan.io) 中搜索该地址查看代币信息。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-08-47.png" alt=""><figcaption><p>区块链浏览器代币信息显示</p></figcaption></figure>

## 结果与注意事项

* 页面弹出代币地址、并能在 Solscan 查到该代币，即表示创建完成。之后可以按需创建流动性池，代币就能交易了。
* 钱包里暂时显示“未知代币”或没有 Logo 是常见情况，通常是钱包信息更新有延迟，详见下方常见问题。
* 放弃更新、冻结、增发权限后都无法恢复。如果还需要增发，请在创建时保留增发权限。

## 常见问题

### Q: Solana 发币需要合约开源吗？

**A:** 不需要。Solana 上的代币是通过官方已发布的合约创建出来的账户，所有 SPL 代币用的都是同一个合约。

### Q: 为什么发币之后钱包显示未知代币，或不显示 Logo？

**A:** Phantom 钱包的信息有时会延迟，需要一段时间才能显示 Logo 和代币名称。可以先在 Solana 浏览器中搜索代币地址查看。

### Q: 什么情况下需要放弃权限？

**A:** 需要在 Raydium 添加流动性的代币，要放弃冻结和铸币（增发）权限。元数据修改权限可以自行选择是否放弃，放弃后将不能修改元数据。

### Q: 上传 Logo 需要收费吗？

**A:** 不需要。平台使用 IPFS 存储，上传免费。

### Q: 代币 Logo 不见了怎么办？

**A:** 可能是代币不符合钱包的展示要求。要让用户看到 Logo，代币需要在 CoinGecko 或 Birdeye.so 上列出。Phantom 钱包出于效率和资源考虑，并非所有代币都会显示 Logo，新代币、TVL 较低或市值较低的代币尤其如此。

### Q: 代币符号是什么？

**A:** 代币符号是代币的简短标识，通常由几个大写字母组成，例如 SOL 或 USDC，对应创建页面中的“代币简称”。

### Q: 代币精度是什么，怎么填写？

**A:** 精度定义了代币可以分割到多小的单位。SPL 代币的最大精度是 9，常见设置是 6（实用型代币）和 9（高精度应用），0 精度通常用于 NFT。

### Q: 为什么要放弃元数据修改权？

**A:** 放弃后，代币的基本属性（名称、符号、图像等）将无法再更改。这通常用于增强项目透明度，表明项目方不会再改动代币信息。

### Q: 什么是放弃冻结权？

**A:** 放弃冻结权后，创建者无法再冻结或解冻任何持有者的代币，用户对代币的信任度也会更高。

### Q: 什么是放弃铸币权？

**A:** 放弃铸币权后，代币发行完成就无法再增发，供应量被固定，可以防止通货膨胀。

### Q: 如何保证我创建的代币的安全？

**A:** GTokenTool 的代币创建工具遵循 Solana 网络的标准安全实践。保护好你的私钥、不要分享给不可信的第三方，是保证代币安全的关键。

### Q: 创建代币需要多长时间？

**A:** 通常只需几分钟。提交全部信息并支付费用后，代币几乎可以立即在 Solana 网络上生效。

### Q: 可以增发 Solana SPL 代币吗？

**A:** 可以，前提是创建时保留了增发权限。如果已放弃该权限，将无法再增发。

### Q: Gas 费不足怎么办？

**A:** 平台服务费为 0.05 SOL。创建代币和相关账户还需要支付账户租金、网络费等杂项，合计可能约 0.13 SOL，请确保钱包余额充足。这不是固定总价，具体以页面提交前显示为准。

### Q: 代币无法转账怎么办？

**A:** 接收方需要先创建关联的 Token Account（可通过 `spl-token create-account` 创建）。

### Q: 不小心放弃了权限怎么办？

**A:** 权限放弃后无法恢复。例如误销毁增发权限（mint authority）后就无法再增发代币，所以请在操作前规划好。

### Q: 想在 CoinMarketCap 等平台展示图标和信息，需要做什么？

**A:** 需要通过 Metaplex 上传代币元数据。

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
