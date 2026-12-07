---
description: 输入已有代币的合约地址，自动读取其信息，修改后一键创建一个新的独立代币。
icon: copy
---

# Solana代币克隆教程

GTokenTool 的代币克隆工具会读取一个现有 Solana 代币的参数（名称、简称、精度、总供应量、简介、Logo 等），自动填进创建表单。你可以在此基础上修改，再一键创建一个新代币，不需要编写代码，也省去了逐项手动填写可能带来的错误。

克隆出来的是一个全新的、独立的代币，合约地址与原代币不同，两者在链上没有任何关联。适合需要快速发布同类型代币、做原型或测试的项目方和开发者。

## 视频教程

{% embed url="https://youtu.be/MtE9KJR7yBw" %}

## 准备事项

1. 一台电脑或手机。
2. Solana 钱包（[幻影钱包Phantom安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
3. 平台服务费为 0.05 SOL。加上账户租金、网络费等杂项后，钱包实际要准备的会多于 0.05 SOL，可能需要约 0.15 SOL，具体以页面提交前显示为准。
4. 要克隆的代币合约地址（一个有效的 Solana 代币地址）。
5. 网络连接稳定。如遇操作失败，建议换一个更稳定的网络，或开启 VPN 全局模式。

## 操作步骤

### 1. 连接钱包

打开代币克隆页面：[https://sol.gtokentool.com/zh-CN/Token/cloneToken](https://sol.gtokentool.com/zh-CN/Token/cloneToken)

页面右上角可以切换语言。选择 **Main** 网络节点，然后点击连接钱包并在钱包中确认。下图使用测试网演示，实际操作请选择 Main。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_14-42-10.png" alt=""><figcaption><p>连接钱包并选择网络</p></figcaption></figure>

### 2. 输入要克隆的代币合约地址

在输入框中粘贴要克隆的代币合约地址。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_14-53-51.png" alt=""><figcaption><p>输入代币地址</p></figcaption></figure>

如果还不知道合约地址，可以在第三方行情平台或链上查找。以下是几个常用平台中合约地址的位置：

AVE（[https://ave.ai](https://ave.ai)）：

<figure><img src="../../.gitbook/assets/1 (49).png" alt=""><figcaption><p>AVE页面</p></figcaption></figure>

Dexscreener（[https://dexscreener.com](https://dexscreener.com)）：

<figure><img src="../../.gitbook/assets/2 (42).png" alt=""><figcaption><p>Dexscreener页面</p></figcaption></figure>

GMGN（[https://gmgn.ai](https://gmgn.ai)）：

<figure><img src="../../.gitbook/assets/3 (38).png" alt=""><figcaption><p>GMGN页面</p></figcaption></figure>

PUMP（[https://pump.fun](https://pump.fun)）：

<figure><img src="../../.gitbook/assets/4 (32).png" alt=""><figcaption><p>PUMP页面</p></figcaption></figure>

### 3. 查看读取到的代币信息

输入地址后，工具会读取原代币的信息并自动填入表单，包括代币全称、代币简称、代币精度、总供应量、简介和 Logo。请先核对读取结果，确认是你要克隆的代币。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_14-55-03.png" alt=""><figcaption><p>查看代币信息</p></figcaption></figure>

### 4. 修改克隆信息和权限配置

按需要修改各项信息，例如更换代币全称或上传新的 Logo（建议尺寸 1000×1000 像素，支持 png、jpg、gif；如果无法上传图片，请切换网络）。不需要改的项目保持原样即可。

然后在权限配置中决定是否放弃更新、冻结、增发等权限。各项权限的含义与普通发币相同，可参考 [Solana一键发币教程](token-creation.md) 中的“高级选项设置”。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_14-56-29.png" alt=""><figcaption><p>修改代币信息</p></figcaption></figure>

### 5. 提交，完成克隆

确认信息无误后提交。钱包弹出交易确认时，点击“`Confirm`”。完成后页面会弹窗显示新代币的地址。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_14-57-53.png" alt=""><figcaption><p>钱包确认</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_14-58-22.png" alt=""><figcaption><p>代币合约地址显示</p></figcaption></figure>

创建成功后，可以在“管理代币”页面看到这个代币，也可以在该页面直接输入代币地址搜索。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_15-01-28.png" alt=""><figcaption><p>代币列表</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_15-01-45.png" alt=""><figcaption><p>查询代币结果</p></figcaption></figure>

## 结果与注意事项

* 弹窗显示新代币地址、并能在“管理代币”页面找到它，即表示克隆完成。
* 新代币的合约地址与原代币不同，是一个完全独立的代币。
* 放弃权限后无法恢复，请在提交前确认权限配置。

## 常见问题

### Q: 克隆出来的代币合约地址（CA）会一样吗？

**A:** 不一样。在 Solana 上，每个代币的合约地址（Mint Address）都基于特定密钥对生成，具有唯一性。即使元数据完全相同，克隆出的新代币也会有一个全新的合约地址，它是一个独立的项目，与原代币在链上没有任何资产关联。

### Q: 克隆代币需要多少费用？

**A:** 收费标准与普通代币创建一致：平台服务费为 0.05 SOL。此外还需要支付少量 Solana 网络费和账户租金，所以钱包实际要准备的会多于 0.05 SOL，具体以页面提交前显示为准。

### Q: 可以克隆 Token-2022 的代币吗？

**A:** 可以。克隆工具主要复制 SPL 代币的元数据，Token-2022 代币同样支持。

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
