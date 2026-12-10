---
description: CFX 一键发币流程拆解
icon: coins
---

# CFX链一键发币教程

GTokenTool 的 CFX 一键发币工具用于在 Conflux 的 EVM 兼容空间 eSpace 上部署标准代币（ERC-20 兼容）：填写名称、符号、精度和总量，用钱包签名一次完成部署，不需要写代码。

Conflux 的 eSpace 是以太坊兼容空间，可以用同一套 EVM 工具发币，Gas 用 CFX 支付。注意别把网络选成 Conflux 原生空间。

Conflux 有原生空间和 eSpace 两个环境，本教程用的是 EVM 兼容的 eSpace，Gas 用 CFX 支付。本教程只讲标准代币；需要税费、分红等玩法，可以在同一页的其他代币类型里选，操作步骤类似。

## 准备事项

1. 一个 EVM 钱包：MetaMask（小狐狸）或任意支持 Conflux eSpace 的浏览器钱包。安装教程见 [小狐狸钱包安装教程](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)。
2. 费用：平台部署服务费 **200 CFX**，链上 Gas 另付，最终金额以钱包确认页为准。钱包里准备 CFX 支付平台费，再留一点 CFX 支付 Gas。
3. 代币信息：全称、符号、精度（0–18，默认 18）和发行总量。精度和总量上链后不能改。
4. 所有者地址：默认自动填当前连接的钱包，也可以改成别的地址；这个地址会成为代币的所有者。
5. 合约地址：部署前页面就会显示默认合约地址；想要更好记的地址，可以在部署前换成靓号地址。

## 操作步骤

### 1. 选择网络并连接钱包

打开发币页：[https://www.gtokentool.com/tokenfactory?chainId=1030](https://www.gtokentool.com/tokenfactory?chainId=1030)

先在页面顶部确认当前网络是 **Conflux eSpace**；不是的话，点顶部网络名，在列表里选中它。

然后点击右上角「连接钱包」，弹窗里选 **Injected**（浏览器扩展钱包，如 MetaMask），回到钱包里确认连接。连接成功后，右上角会显示钱包地址。

<figure><img src="../.gitbook/assets/cfx-network-2026-12.png" alt=""><figcaption><p>在顶部网络菜单里选择 Conflux eSpace</p></figcaption></figure>

<figure><img src="../.gitbook/assets/cfx-connect-2026-12.png" alt=""><figcaption><p>连接钱包时选择 Injected</p></figcaption></figure>

### 2. 选择代币类型并填写信息

在「选择代币类型」里点 **标准代币**，然后填写基础信息：

* **代币名称**：全称，例如 `GToken 示例`，钱包和区块浏览器里显示的名称。
* **代币符号**：简称，例如 `GTD`，通常 3–5 个大写字母。
* **精度**：小数位数，默认 18；填 18 兼容性最好。
* **发行总量**：部署时一次性铸造给所有者地址的数量。
* **所有者地址**：默认是当前连接的钱包，也可以填其他地址。

<figure><img src="../.gitbook/assets/cfx-form-2026-12.png" alt=""><figcaption><p>填写代币信息</p></figcaption></figure>

### 3. 核对费用并部署

页面往下到「部署」区域：

* **合约地址**默认已经生成，可以直接用；想要更好记的地址，点「想要靓号地址？」再换。
* 确认 **本次平台部署服务费** 是 200 CFX，钱包网络手续费另计，以签名时为准。

点「创建代币」，在你的钱包里核对网络（Conflux eSpace）、平台费和 Gas，确认交易后等待上链。还没连接钱包时，按钮处会提示先连接。

<figure><img src="../.gitbook/assets/cfx-fee-2026-12.png" alt=""><figcaption><p>核对平台费后点「创建代币」</p></figcaption></figure>

### 4. 部署完成后

交易确认后，页面会给出新代币的合约地址，以及「代币管理」入口，之后的改名、增发等管理操作都在那里。

复制合约地址，到 ConfluxScan（eSpace） 搜索，就能看到这个代币和部署交易。新代币不会自动出现在钱包资产列表里，需要在钱包里手动「添加代币 / 导入代币」，粘贴合约地址。

## 结果与注意事项

* 页面给出合约地址，并且能在 ConfluxScan（eSpace） 查到，即表示部署完成。
* 平台服务费 200 CFX，链上 Gas 另付；具体金额以钱包确认页为准。
* 名称、符号、精度、总量和合约地址上链后都不能改，填写前确认好。
* 部署失败不扣平台费：参数有问题会在钱包签名前提示，不会发起交易。
* 发币只是第一步，代币要能买卖，还需要自己建池、添加流动性。

## 常见问题

### Q: 在 CFX 上发一个币要多少钱？

**A:** 平台部署服务费 200 CFX，另外支付 CFX 的链上 Gas，金额以钱包确认页显示的为准。

### Q: 精度和总量怎么填？

**A:** 精度默认 18，兼容钱包、DEX 和交易所；总量没有固定限制，但上链后不能改，常用 10 亿、100 亿这类整数。

### Q: 部署失败会扣平台费吗？

**A:** 不会。参数有问题会在钱包签名前提示，不会发起交易。

### Q: 创建完就能交易吗？

**A:** 不能。代币只是合约，买卖需要你到建池工具里添加流动性（建池）。

### Q: 钱包里看不到新代币怎么办？

**A:** 复制合约地址，在钱包里手动添加代币即可。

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
