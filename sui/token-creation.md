---
description: Sui 链一键发币：连接钱包填写参数，签名即可发行。
icon: coins
---

# Sui链代币创建教程

GTokenTool 的 Sui 发币工具无需写代码：连接钱包、填写名称与符号、上传 Logo，签名一次即可把代币发到 Sui 链上。名称、符号与精度会写进链上元数据，发行后无法修改；发行总量决定首次铸币的数量。

平台服务费为 **10 SUI / 笔**，网络 Gas 另付。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装 Sui Wallet 钱包（现名 Slush）：[Sui Wallet 钱包安装使用教程](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 没有安装这两个钱包时，欧易 Web3 钱包也支持。
3. 钱包内至少准备 **11 SUI**：服务费 10 SUI，另需覆盖网络 Gas；余额不足会导致发行失败。
4. 手机发币建议使用欧易 Web3 钱包，不要用 TP 钱包，TP 不能传 Logo。

## 操作步骤

### 1、打开创建代币页并连接钱包

创建代币：[https://sui.gtokentool.com/zh-CN/Token/createToken](https://sui.gtokentool.com/zh-CN/Token/createToken)

进入页面后，右上角确认网络为 **主网**，点击「连接钱包」，在弹出的钱包插件里授权。连接成功后，右上角会显示你的钱包地址。

<figure><img src="../.gitbook/assets/token-step1.png" alt="右上角连接钱包"><figcaption><p>右上角确认主网并点击「连接钱包」</p></figcaption></figure>

### 2、填写基础信息

页面「基础信息」区需要填四项：

* **代币名称：**&#x6700;多 32 个字符，只能用英文、数字与英文标点。
* **代币符号：**&#x38; 个字符以内，且首字符不能是数字。
* **代币精度：**&#x63A8;荐 9；精度 9 时总量上限 10,000,000,000。
* **发行总量：**&#x53EA;填整数，全部铸到当前连接的钱包。

<figure><img src="../.gitbook/assets/token-step2.png" alt="填写基础信息"><figcaption><p>基础信息：名称、符号、精度、发行总量</p></figcaption></figure>

### 3、上传 Logo 与简介（可选）

* **代币 Logo（必填）：**&#x652F;持 PNG / JPG / GIF / WebP，可上传图片或直接粘贴图片链接；建议使用正方形图（1000×1000）。
* **代币简介（可选）：**&#x5199;一段项目介绍，最多 320 个字符，会连同 Logo 一起写进元数据。

### 4、选择功能选项

「功能选项」会改变链上合约的能力，发行之后不能追加，请按需要选择：

* **开启黑名单：**&#x53D1;行后可在「代币管理 → 拉黑」里把指定地址加入黑名单。
* **自定义尾号：**&#x5C3E;号会作为模块名的一部分写进合约，只能用小写字母。

<figure><img src="../.gitbook/assets/token-step4.png" alt="功能选项"><figcaption><p>功能选项：黑名单、自定义尾号</p></figcaption></figure>

### 5、确认发行并签名

核对「部署费用：**10 SUI**」（网络 Gas 另付），点击「发行」，在钱包中确认授权并支付费用：

<figure><img src="../.gitbook/assets/token-step5.png" alt="发行按钮与费用"><figcaption><p>发行区：部署费用 10 SUI</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-32-18.png" alt="钱包确认交易"><figcaption><p>在钱包中确认交易</p></figcaption></figure>

签名成功后，页面会显示交易哈希，说明代币已经发行上链：

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-32-47.png" alt="创建成功"><figcaption><p>发行成功，页面显示交易哈希</p></figcaption></figure>

点击哈希可以在 [Sui 浏览器](https://suiscan.xyz/) 查看交易与代币信息：

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-44-43.png" alt=""><figcaption><p>Suiscan 中的代币页面</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-44-26.png" alt="" width="497"><figcaption><p>Suiscan 中的代币信息</p></figcaption></figure>

## 结果与注意事项

* 页面显示交易哈希，且能在 Suiscan 查到该笔交易，即表示发行成功。
* 服务费为 **10 SUI / 笔**，网络 Gas 另付；余额不足会直接失败。
* 名称、符号、精度与功能选项会写进链上合约，**发行后无法修改或追加**，提交前请仔细核对。
* 初始总量会全部铸到当前连接的钱包；发行完成后可在「代币管理」里增发或修改元数据。
* 首次发行建议先用少量参数测试，确认无误后再正式发行。

## 常见问题

### Q: 代币发行后还能修改名称、符号或总量吗？

**A:** 名称、符号与精度不能修改；初始总量由发行时决定。后续可通过「代币管理 → 铸造代币」增发，但需要持有增发权限。

### Q: 为什么必须上传 Logo？

**A:** Logo 会随元数据写入链上，钱包与区块浏览器会读取它来显示代币图标；留空会导致发行失败。

### Q: 开启黑名单和自定义尾号有什么用？

**A:** 黑名单让代币具备拉黑能力，发行后可在「代币管理 → 拉黑」里操作；自定义尾号会写进模块名，方便在浏览器里辨认。两者发行后都不能追加。

### Q: 创建代币收多少服务费？

**A:** 当前为 **10 SUI / 笔**，另付网络 Gas，具体以页面「部署费用」显示为准。

## 连接 GTokenTool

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
