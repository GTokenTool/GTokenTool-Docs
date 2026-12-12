---
description: 无需编写代码，创建带转账手续费的 Token-2022 代币，可自定义费率、费用上限和提现地址。
---

# Solana SPL Token 2022手续费代币创建教程

**[打开工具](https://sol.gtokentool.com/zh-CN/Token/createToken)** <!-- tool-cta -->

Token-2022 是 Solana 的新一代代币标准。和普通 SPL 代币不同，它可以在合约层面设置“转账手续费”：每次代币转账时，都会按你设定的费率自动扣除一部分手续费，之后由提现地址提取，可用于项目分红、回购或营销等用途。GTokenTool 把这些配置做成了可视化表单，不需要编写代码。

如果只需要不带手续费的普通代币，请看 [Solana一键发币教程](token-creation.md)；手续费的提取方法见 [Solana SPL Token 2022税费提取教程](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md)。

## 视频教程

{% embed url="https://youtu.be/_uG2YfnkbbM?si=LS8sMWPd410f9K1-" %}

## 准备事项

1. 一台电脑或手机。
2. Solana 钱包（[幻影钱包Phantom安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
3. 平台服务费为 0.05 SOL。加上账户租金、网络费等杂项后，钱包实际要准备的会多于 0.05 SOL，可能需要约 0.07 SOL，具体以页面提交前显示为准。
4. 准备好翻墙软件（VPN/加速器），保证网络通畅。

## 操作步骤

### 1. 连接幻影钱包 Phantom

打开发币页面：[https://sol.gtokentool.com/zh-CN/Token/createToken](https://sol.gtokentool.com/zh-CN/Token/createToken)

点击“连接钱包”，在钱包中确认连接，并在网络节点中选择 **Main**（主网）。下图使用测试网演示，实际创建请选择 Main。

<figure><img src="../../.gitbook/assets/image (297).png" alt=""><figcaption><p>选择钱包并连接主网</p></figcaption></figure>

### 2. 选择代币模式，填写代币信息和手续费设置

先在“代币模式”中选择“手续费代币”，然后填写代币基础信息：

<figure><img src="../../.gitbook/assets/image (302).png" alt=""><figcaption><p>填写代币信息</p></figcaption></figure>

**代币名称**：代币的名称（如 GTOKENTOOL），支持英文、中文或中英文混合，最多 32 个字符。

**代币简称**：代币的简称（如 GTOKEN），支持英文、中文或中英文混合，最多 10 个字符。

**代币精度**：代币的小数位数，默认为 9。精度决定了总供应量的上限。

**总供应量**：代币的发行总量。精度为 9 时不能超过 100 亿，精度为 8 时不能超过 1000 亿，以此类推。

<figure><img src="../../.gitbook/assets/image (500).png" alt=""><figcaption><p>参数参考</p></figcaption></figure>

**简介（选填）**：代币的简介。

**Logo**：代币头像，会在钱包等处显示，图片大小不超过 2M。

接着填写手续费相关设置：

<figure><img src="../../.gitbook/assets/image (352).png" alt=""><figcaption><p>转账费率设置</p></figcaption></figure>

**转账费率**：每次交易或转账收取的手续费比例，单位为百分比。

**最高费用**：单笔转账或交易收取手续费的上限。不填时默认为供应量。

**所有权地址**：控制该代币全部权限的地址，默认为当前连接的钱包地址。

**提现钱包地址**：有权提取代币所产生手续费的地址，默认为当前连接的钱包地址。

### 3. 添加联系方式（选填）

如需展示项目的社交链接，打开“`添加联系方式`”开关，填写需要的项目即可。

<figure><img src="../../.gitbook/assets/image (360).png" alt=""><figcaption><p>添加联系方式</p></figcaption></figure>

**官网**：项目官网链接。

**电报**：Telegram 链接。

**推特**：Twitter（X）链接。

**Discord**：Discord 链接。

### 4. 高级设置（选填）

{% hint style="warning" %}
如果不了解以下高级功能，请不要填写或修改，保持默认即可。
{% endhint %}

<figure><img src="../../.gitbook/assets/image (361).png" alt=""><figcaption><p>高级设置</p></figcaption></figure>

**权限委托**：把代币权限委托给另一个地址，该地址将可以燃烧或转移任意数量的代币。

**计息利率%（0.00 - 100）**：为代币设定利率，模仿债券等现实世界资产，持有期间可获得利息。需要先设置交易费率。

**不可转账（灵魂绑定代币）**：默认关闭。开启后代币不能转让给其他地址，通常用于成就证明等类型的项目。

### 5. 高级选项：靓号合约和权限设置（选填）

**靓号合约**：如果想自定义代币合约地址的样式，可以使用靓号合约功能生成地址，再用它创建代币。

<figure><img src="../../.gitbook/assets/image (364).png" alt=""><figcaption><p>靓号合约生成</p></figcaption></figure>

**权限设置**：决定创建时是否放弃以下权限：

* **放弃更新权限**：放弃后将无法再修改代币元数据（名称、简称、Logo 等）。
* **放弃冻结权限**：放弃后将无法冻结持有者钱包中的代币。
* **放弃增发权限**：放弃后将无法再铸造新的代币，总供应量就此固定。放弃增发通常能让投资者更放心。

<figure><img src="../../.gitbook/assets/image (362).png" alt=""><figcaption><p>权限设置</p></figcaption></figure>

### 6. 点击“确定”，创建代币

核对所有信息后，点击“`确定`”按钮。钱包会弹出交易确认，在钱包中点击“`Confirm`”支付费用，即可完成创建。

<figure><img src="../../.gitbook/assets/image (373).png" alt=""><figcaption><p>钱包确认</p></figcaption></figure>

### 7. 查看代币

创建成功后，页面会弹出提示框，显示代币地址和交易哈希，请复制保存。

<figure><img src="../../.gitbook/assets/image (375).png" alt=""><figcaption><p>合约地址显示以及哈希显示</p></figcaption></figure>

你也可以在 Solana 区块链浏览器 [https://solscan.io](https://solscan.io) 中搜索该地址查看代币信息。

<figure><img src="../../.gitbook/assets/Snipaste_2025-08-25_11-02-03.png" alt=""><figcaption><p>区块链浏览器代币信息显示</p></figcaption></figure>

## 结果与注意事项

* 页面弹出代币地址、并能在 Solscan 查到该代币，即表示创建完成。
* 转账产生的手续费不会自动到账，需要由提现钱包地址提取，方法见 [Solana SPL Token 2022税费提取教程](solana-spl-token-2022-shui-fei-ti-qu-jiao-cheng.md)。
* 放弃更新、冻结、增发权限后都无法恢复，请在创建前想清楚。
* 如有不明白的地方，请加入官方电报群：[https://t.me/gtokentool](https://t.me/gtokentool)

## 常见问题

### Q: Solana 上发币需要合约开源吗？

**A:** 不需要。Solana 上的代币是通过官方已发布的合约创建出来的账户，所有 SPL 代币用的都是同一个合约。

### Q: 为什么发币之后钱包显示未知代币，或不显示 Logo？

**A:** Phantom 钱包的信息有时会延迟，需要一段时间才能显示 Logo 和代币名称。可以先在 Solana 浏览器中搜索代币地址查看。

### Q: 上传 Logo 需要收费吗？

**A:** 不需要。平台使用 IPFS 存储，上传免费。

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
