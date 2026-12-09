---
icon: coins
---

# Sui链代币创建教程

Sui 是主打对象模型与并行执行的公链，发币门槛低、确认快。GTokenTool 的 Sui 发币工具无需写代码：连接钱包、填写参数、上传 Logo，签名一次即可把代币发到链上。

## 准备事项

1. 安装好 Suiet 钱包或 Sui Wallet 插件：[Suiet钱包安装](suiet-qian-bao-an-zhuang-jiao-cheng.md)、[Suiwallet钱包安装](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 没有安装这两个钱包时，欧易 Web3 钱包也支持。
3. 钱包内至少准备 **11 SUI**：服务费 10 SUI，另需覆盖网络 Gas；余额不足会导致发行失败。
4. 手机发币建议使用欧易 Web3 钱包，不要用 TP 钱包，TP 不能传 Logo。

## Sui链发币流程

### 1、打开创建代币页并连接钱包

创建代币：[https://sui.gtokentool.com/zh-CN/Token/createToken](https://sui.gtokentool.com/zh-CN/Token/createToken)

进入页面后，右上角确认网络为 **主网**，点击「连接钱包」，在弹出的钱包插件里授权。连接成功后，右上角会显示你的钱包地址。

<figure><img src="../.gitbook/assets/sui-create-token-form.png" alt="SUI 创建代币页（未连接）"><figcaption><p>创建代币页：右上角选择主网并连接钱包</p></figcaption></figure>

### 2、填写基础信息

页面「基础信息」区需要填四项，名称、符号与精度会写进链上元数据，发行后无法修改：

* **代币名称：**&#x6700;多 32 个字符，只能用英文、数字与英文标点。
* **代币符号：**&#x38; 个字符以内，且首字符不能是数字。
* **代币精度：**&#x63A8;荐 9；精度 9 时总量上限 10,000,000,000。
* **发行总量：**&#x53EA;填整数，全部铸到当前连接的钱包。

<figure><img src="../.gitbook/assets/sui-create-token-filled.png" alt="填写基础信息与代币标识"><figcaption><p>填写名称、符号、精度、总量并上传 Logo</p></figcaption></figure>

### 3、上传 Logo 与简介（可选）

* **代币 Logo（必填）：**&#x652F;持 PNG / JPG / GIF / WebP，可上传图片或直接粘贴图片链接；建议使用正方形图（1000×1000），Logo 会显示在钱包与区块浏览器里。
* **代币简介（可选）：**&#x5199;一段项目介绍，最多 320 个字符，会连同 Logo 一起写进元数据。

### 4、选择功能选项

「功能选项」会改变链上合约的能力，发行之后不能追加，请按需要选择：

* **开启黑名单：**&#x53D1;行后可在「代币管理 → 拉黑」里把指定地址加入黑名单。
* **自定义尾号：**&#x5C3E;号会作为模块名的一部分写进合约，方便在浏览器里辨认，只能用小写字母。

<figure><img src="../.gitbook/assets/sui-create-token-options.png" alt="功能选项与发行区"><figcaption><p>功能选项、部署费用与发行按钮</p></figcaption></figure>

### 5、确认发行并签名

核对「部署费用：**10 SUI**」（网络 Gas 另付），点击「发行」，在钱包中确认授权并支付费用：

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-32-18.png" alt="Suiet 钱包确认"><figcaption><p>在 Suiet 钱包中确认交易</p></figcaption></figure>

签名成功后，页面会显示交易哈希，说明代币已经发行上链：

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-32-47.png" alt="创建成功"><figcaption><p>发行成功，页面显示交易哈希</p></figcaption></figure>

点击哈希可以在 [Sui 浏览器](https://suiscan.xyz/) 查看交易与代币信息：

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-44-43.png" alt=""><figcaption><p>Suiscan 中的代币页面</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-09-08_11-44-26.png" alt="" width="497"><figcaption><p>Suiscan 中的代币信息</p></figcaption></figure>

此时打开 Suiet 或 Sui Wallet，也能看到代币的 Logo。发行完成后，可以在「代币管理」里继续增发或修改元数据。

至此，整个 Sui 链发币流程就完成了。

## **常见问题 FAQ**### **Q: 代币部署后如何验证？A:** 使用 Sui Explorer（如 [Suiscan](https://suiscan.xyz/)）查询交易哈希或模块地址。通过命令行工具 `sui client object <ID>` 查看代币元数据。

### **Q: 为什么无法转账代币？A:** 可能原因：

* 未正确导入代币模块（需在接收方钱包注册代币类型）。
* Gas 不足或权限错误（如未授权 `public_transfer`）。

### **Q: 如何限制代币增发？A:** 将 `TreasuryCap` 存储在安全模块中，仅允许特定地址调用 `mint` 函数。

### **Q: Sui 代币与 EVM 链（如以太坊）有何不同？A:** Sui 代币是原生对象，无需预编译合约，但需遵循 Move 的安全模式（如显式权限控制）。

### 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
