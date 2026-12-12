---
description: Solana 批量归集：把多个钱包里的 SOL 或代币集中到一个收款地址。
---

# Solana批量归集教程

**[打开工具](https://sol.gtokentool.com/zh-CN/batchTool/gather)** <!-- tool-cta -->

GTokenTool 的批量归集工具用于把**多个钱包**中的 SOL 或 SPL 代币转到**同一个收款地址**。导入待归集钱包后，可按「发送全部 / 归集数量 / 保留余额」选择方式，再批量执行，减少逐个转账的操作。

平台服务费为 **0.0005 SOL / 地址**（按实际归集的地址计）。页面说明中，大约每笔交易可打包约 **8** 个 SOL 钱包，或约 **5** 个代币钱包；具体以提交前页面提示为准。

## 视频教程

{% embed url="https://youtu.be/i-dLoyQJiQg" %}

## 准备事项

1. Solana 钱包（[幻影钱包 Phantom 安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)），用于连接页面与核对结果。
2. 待归集钱包的私钥（或已保存在「本地钱包助手」中的钱包），以及最终收款地址。
3. 各发送钱包留够少量 SOL 支付网络费；服务费按归集地址收取。
4. 网络选择 **Mainnet（Main）**。演示截图可能仍显示「Connect」，实际请连接并选主网。
5. 导入私钥前建议使用金额较小、专用于归集的钱包；私钥只在前端签名，不会上传服务器，但仍请自行做好设备与环境安全。

## 操作步骤

### 1. 打开批量归集页面

打开页面：[https://sol.gtokentool.com/zh-CN/batchTool/gather](https://sol.gtokentool.com/zh-CN/batchTool/gather)

右上角选择 **Solana Mainnet**，按需点击「Connect」连接钱包。

<figure><img src="../../.gitbook/assets/02-batch-gather-form-top.png" alt="批量归集页面上部"><figcaption><p>批量归集：收款设置与钱包列表</p></figcaption></figure>

### 2. 填写收款地址与归集代币

* **收款地址**：归集后资产进入的地址，务必核对。
* **代币 Mint**：要归集的代币地址；**留空则归集 SOL**。支持 Token-2022（含手续费类代币），说明以页面提示为准。

### 3. 导入待归集钱包

在钱包列表中点击「导入钱包」。可选：

* **本地钱包助手**：使用本机已保存的钱包
* **手动导入**：粘贴或上传私钥（每行一个）

<figure><img src="../../.gitbook/assets/02-batch-gather-import-menu.png" alt="导入钱包菜单"><figcaption><p>导入钱包入口</p></figcaption></figure>

首次手动导入时，页面会弹出安全说明：私钥仅在本地用于签名，不会被平台保存；Web3 环境仍有风险，建议用专用小额钱包，并确认访问的是官方站点。

<figure><img src="../../.gitbook/assets/02-batch-gather-import-security-warning.png" alt="导入安全提示"><figcaption><p>导入前的安全提示</p></figcaption></figure>

在导入弹窗中粘贴私钥或上传文件，可选择是否同时保存到本地钱包助手，然后确认导入。

<figure><img src="../../.gitbook/assets/02-batch-gather-import-modal.png" alt="手动导入钱包弹窗"><figcaption><p>手动导入钱包</p></figcaption></figure>

导入后列表会显示地址、SOL 余额等。可用「刷新」更新余额，用删除去掉不需要的钱包。

### 4. 选择归集方式

在「选择归集方式」中任选其一（不要同时冲突设置）：

* **发送全部 / 归集全部**：尽量转出该代币（或 SOL）的全部可用余额
* **归集数量**：每个钱包转出固定数量
* **保留余额**：每个钱包留下指定数量，其余转出

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-send-all.png" alt="归集方式发送全部"><figcaption><p>归集方式：发送全部</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/02-batch-gather-mode-fixed-amount.png" alt="归集方式指定数量或保留余额"><figcaption><p>归集方式：归集数量 / 保留余额（费用 0.0005 SOL / 地址）</p></figcaption></figure>

### 5. 勾选钱包并执行归集

勾选要参与的钱包，点击「归集」。系统会再次让你确认收款地址——**链上不可逆，请仔细核对**。确认后等待执行完成；可用刷新查看余额是否已到收款地址。

{% hint style="warning" %}
请确认收款地址无误后再执行。私钥仅在前端用于签名；若担心安全，请使用新钱包、小额试跑后再批量操作。
{% endhint %}

## 结果与注意事项

* 列表余额下降、收款地址余额增加，并在 Solscan 能查到对应交易，即表示归集成功。
* 费用为 **0.0005 SOL / 地址**；打包规模约每笔 8 个 SOL 钱包或 5 个代币钱包，以页面为准。
* 发送钱包 SOL 不足付网络费时，该地址可能失败，可补 SOL 后重试失败项。

## 常见问题

### Q: 为什么部分地址归集失败？

**A:** 常见原因是该钱包 SOL 不够付网络费，或当时网络拥堵。给失败地址补少量 SOL 后刷新再试。

### Q: 私钥会不会被平台保存？

**A:** 不会。签名在前端完成，平台不存储私钥。仍建议使用专用小额钱包，并确认网址为官方站点。

### Q: 可以归集 Token-2022 吗？

**A:** 可以，页面支持 Token-2022（含手续费代币）；具体兼容说明以表单旁提示为准。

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
