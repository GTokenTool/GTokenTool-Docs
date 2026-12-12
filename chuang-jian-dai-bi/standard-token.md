---
description: 标准代币创建流程：选网络、连接钱包、填写名称与总量、部署，合约无交易税
---

# 标准代币

**[打开工具](https://www.gtokentool.com/tokenfactory?chainId=56)** <!-- tool-cta -->

标准代币是最常用的类型：合约干净，没有交易税和额外机制，部署完成后即可在钱包、DEX 和区块浏览器中正常使用。它支持 14 条 EVM 网络，各网络的表单和步骤完全相同，区别只有代币标准和平台部署费。

## 视频教程

{% embed url="https://youtu.be/vVjm0lt3CGU" %}

需要交易税或分红玩法，先看 [代币类型对比](dai-bi-lei-xing.md)；各网络列表与费用见 [多链一键发币](../evm/start/duo-lian-zhi-chi.md)。

## 准备事项

1. 一个 EVM 钱包：MetaMask（小狐狸）或任意支持目标网络的浏览器钱包。安装步骤见 [小狐狸钱包安装教程](../fu-zhu-xin-xi/metamask-installation.md)。
2. 目标网络的原生币：用于支付平台部署费和链上 Gas。BSC 用 BNB，Ethereum / Base / Arbitrum 用 ETH，其余网络用各自原生币。
3. 代币信息：名称、符号、精度（0–18，默认 18）和发行总量。精度和总量上链后不能改。
4. 所有者地址：默认是当前连接的钱包，也可以改成其他地址，这个地址会成为代币的所有者。
5. 合约地址：部署前页面就会显示默认合约地址；想要更好记的地址，可以在部署前换成靓号地址。

## 操作步骤

### 1. 选择网络并连接钱包

打开 [创建代币页](https://www.gtokentool.com/tokenfactory?chainId=56)，在顶部网络菜单里选择要部署的网络，也可以在地址栏加 `?chainId=` 直接打开对应网络。

点击右上角「连接钱包」，弹窗里选 **Injected**（浏览器扩展钱包，如 MetaMask），并确认钱包当前网络与页面一致。

<figure><img src="../.gitbook/assets/bsc-network-2026-12.png" alt=""><figcaption><p>在顶部网络菜单里选择网络</p></figcaption></figure>

<figure><img src="../.gitbook/assets/bsc-connect-2026-12.png" alt=""><figcaption><p>连接钱包时选择 Injected</p></figcaption></figure>

### 2. 选择标准代币并填写信息

在「选择代币类型」里点 **标准代币**，然后填写基础信息：

* **代币名称**：全称，钱包和行情站显示的名称，例如 `GToken 示例`。
* **代币符号**：简称，例如 `GTD`，通常 3–5 个大写字母。
* **精度**：小数位数，默认 18；填 18 兼容性最好。
* **发行总量**：部署时一次性铸造给所有者地址的数量。
* **所有者地址**：默认是当前连接的钱包，也可以填其他地址。

<figure><img src="../.gitbook/assets/bsc-form-2026-12.png" alt=""><figcaption><p>填写代币信息</p></figcaption></figure>

### 3. 核对费用并部署

页面往下到「部署」区域：

* **合约地址**默认已经生成，可以直接用；想要更好记的地址，点「想要靓号地址？」再换。
* 确认「本次平台部署服务费」和所选网络一致，钱包网络手续费另计，以签名时为准。

点「创建代币」，在你的钱包里核对网络、平台费和 Gas，确认交易后等待上链。还没连接钱包时，按钮处会提示先连接。

<figure><img src="../.gitbook/assets/bsc-fee-2026-12.png" alt=""><figcaption><p>核对平台费后点「创建代币」</p></figcaption></figure>

### 4. 部署完成后

交易确认后，页面会给出新代币的合约地址，以及「代币管理」入口，之后的改名、增发等管理操作都在那里。

复制合约地址，到对应网络的区块浏览器搜索，就能看到这个代币和部署交易。新代币不会自动出现在钱包资产列表里，需要在钱包里手动「添加代币 / 导入代币」，粘贴合约地址。

## 结果与注意事项

* 页面给出合约地址，并且能在对应网络的区块浏览器查到，即表示部署完成。
* 平台部署费按网络和代币类型收取，链上 Gas 另付；具体金额以钱包确认页为准。
* 名称、符号、精度、总量和合约地址上链后都不能改，填写前确认好。
* 部署失败不扣平台费：参数有问题会在钱包签名前提示，不会发起交易。
* 发币只是第一步，代币要能买卖，还需要自己建池、添加流动性。

## 常见问题

### Q: 在 BSC 上发一个标准代币要多少钱？

**A:** 平台部署费 0.05 BNB，链上 Gas 另付，总额以钱包确认页为准。其他网络的费用见 [多链一键发币](../evm/start/duo-lian-zhi-chi.md)。

### Q: 精度和总量怎么填？

**A:** 绝大多数代币精度填 18，兼容钱包、DEX 和交易所；总量按计划填写，两者部署后都不能改。

### Q: 部署失败会扣平台费吗？

**A:** 不会。参数有问题会在钱包签名前提示，不会发起交易。

### Q: 创建完就能交易吗？

**A:** 不能。标准代币只是完成部署，要交易还需要在 DEX 创建流动性池。

### Q: 想上头像 logo 或开源怎么办？

**A:** 上头像见 [代币怎么上头像 logo](../dai-bi-zen-me-shang-tou-xiang-logo.md)，开源验证见 [合约开源](open-source.md)。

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

