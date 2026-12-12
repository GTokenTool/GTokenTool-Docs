---
description: 将当前钱包或导入钱包中的代币迁移到目标地址；服务费约 0.001 SOL/钱包。
---

# Solana迁移资产教程

**[打开工具](https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets)** <!-- tool-cta -->

GTokenTool 的**钱包资产迁移**工具用于把源钱包中的代币转移到目标接收地址。支持**单钱包**（当前连接钱包）与**多钱包**（导入后批量迁移）。适合换钱包、归集或风险隔离。

平台按页面临时显示收费：**约 0.001 SOL / 钱包**（帮助说明为每迁出一个代币账户 0.001 SOL，页面按 0.001 SOL/钱包预估）。若接收方尚无对应代币账户，发送方还需为每个账户支付约 **0.00204 SOL** 租金。本工具**不关闭**空代币账户、**不退回**租金。

## 准备事项

1. Solana 钱包（[幻影钱包 Phantom 安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)）。
2. 源钱包中有足够 SOL：覆盖服务费、网络费，以及接收方新建代币账户的租金。
3. 准确的接收地址（请反复核对，链上转账不可逆）。
4. 网络选择 **Solana Mainnet**。演示截图可能显示「Connect」而未真正连接，实际请连接钱包并选主网。

## 操作步骤

### 1. 打开迁移页面并连接钱包

打开页面：[https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets](https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets)

右上角选择 **Solana Mainnet**，点击「Connect」连接钱包。

<figure><img src="../../.gitbook/assets/03-migrate-source.png" alt="单钱包资产迁移"><figcaption><p>来源钱包：单钱包 / 多钱包</p></figcaption></figure>

### 2. 单钱包：勾选资产并填写接收地址

默认「单钱包」模式会扫描当前连接钱包。可点「刷新列表」，用「全选」或逐项勾选；需要时可打开「包含转移 SOL」。

在「请输入接收地址」中填入目标地址。底部会汇总已选中钱包数、Token 数量与预估费用。

<figure><img src="../../.gitbook/assets/03-migrate-list.png" alt="代币列表"><figcaption><p>刷新列表、勾选资产与「包含转移 SOL」</p></figcaption></figure>

### 3. 多钱包：导入后再迁移（可选）

切换到「多钱包」，点击「导入钱包」，可选：

* **本地钱包助手**
* **手动导入钱包**

手动导入时，按行粘贴私钥，或上传文件；系统会去重。也可勾选「同时保存到本地钱包助手」。

<figure><img src="../../.gitbook/assets/03-migrate-assets-multi-wallet.png" alt="多钱包模式"><figcaption><p>多钱包模式：导入钱包后批量迁移</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/03-migrate-assets-import-menu.png" alt="导入钱包菜单"><figcaption><p>导入菜单：本地钱包助手 / 手动导入钱包</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/03-migrate-assets-import-modal.png" alt="导入钱包弹窗"><figcaption><p>手动导入：每行一个私钥，可上传文件</p></figcaption></figure>

{% hint style="warning" %}
私钥仅在本地用于签名。涉及私钥的操作完成后，建议更换钱包；切勿在不可信环境粘贴私钥。
{% endhint %}

### 4. 核对费用并确认迁移

确认接收地址与勾选资产无误后，点击迁移相关按钮并在钱包中确认签名。实际网络费用可能略有波动，以链上结果为准。

<figure><img src="../../.gitbook/assets/03-migrate-receive.png" alt="接收地址与费用"><figcaption><p>接收地址、汇总与费用，Connect 后签名</p></figcaption></figure>

## 结果与注意事项

* 目标地址能在 [Solscan](https://solscan.io) 看到对应资产到账，即表示迁移成功。
* 费用以页面底部提示为准（约 0.001 SOL/钱包；接收方新建 ATA 约 0.00204 SOL/个，由发送方支付）。
* 迁移只做资产划转，不改变代币合约权限；也不会关闭空账户或退租金。若要回收租金，请使用[租金回收](rent-withdrawal.md)。

## 常见问题

### Q: 迁移会影响代币权限或空投权益吗？

**A:** 一般不会。只是把持仓转到新地址；合约与权限配置不变。只要未销毁/未卖出，持仓相关权益仍跟地址走。

### Q: 为什么预估费用和实际不一致？

**A:** 接收方缺少代币账户时会多付租金；网络费也会波动。请以交易执行后为准。

### Q: 能顺便关掉空账户拿回租金吗？

**A:** 本工具不会关闭空账户。请到租金回收页面处理。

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
