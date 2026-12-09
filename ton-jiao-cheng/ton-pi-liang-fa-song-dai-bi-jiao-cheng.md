---
description: TON 批量转账完整步骤
icon: paper-plane
---

# TON批量发送代币教程

用批量发送工具，一次给多个地址发 TON 主币或 Jetton 代币。每批最多 100 个地址，平台服务费 0.02 TON/地址，链上 Gas 另付。

## TON批量发送代币视频教程

{% embed url="https://youtu.be/4CttLC6Gg10" %}

## TON批量发送代币具体流程

### 1. 连接钱包

打开批量发送页面 [https://ton.gtokentool.com/send](https://ton.gtokentool.com/send)，点击右上角「连接钱包」，选择 Tonkeeper 并确认连接。

<figure><img src="../.gitbook/assets/ton-connect-wallet-2026-12.png" alt=""><figcaption><p>点击右上角「连接钱包」</p></figcaption></figure>

### 2. 选择发送对象

* 发 **TON 主币**：代币地址留空。
* 发 **其他代币（Jetton）**：填入代币的主合约地址，页面会自动读取名称、简称和精度。

<figure><img src="../.gitbook/assets/ton-send-object-2026-12.png" alt=""><figcaption><p>代币地址留空即发送 TON 主币</p></figcaption></figure>

### 3. 填写接收地址

支持三种方式，任选一种：

* **直接粘贴：** 每行一个地址，也支持用逗号或空格分隔。
* **上传名单：** 支持 CSV / TXT / XLSX，两列「地址、金额」，可以点「下载模板」。
* **先贴地址后补金额：** 地址多的时候先只填地址，再用右侧「统一金额」一次性补齐。

每批最多 100 个地址，超过会自动分批。

### 4. 填写金额

地址和金额逐行对应，数量必须相同：

* **统一金额：** 整批发同一个数，填好后点「应用到全部」。
* **区间随机：** 填最小值和最大值，随机生成每个地址的金额。

两栏顶部会显示有效条数；格式不对的地址、没有填金额的行会标红，改完再继续。

<figure><img src="../.gitbook/assets/ton-send-list-2026-12.png" alt=""><figcaption><p>地址、金额逐行对应，下方预览配对结果</p></figcaption></figure>

### 5. 核对预览并发送

「配对预览」会逐行列出地址、金额和状态。签名前核对：

* 有效地址数和总金额是否正确；
* 服务费是否和地址数对得上（0.02 TON/地址）。

确认后点击「发送」，在钱包里逐批确认：

* 发 TON：每批一次确认，直接发送。
* 发 Jetton：每批两次确认，先授权批量合约使用本批额度，再发起分发。

批量合约会预留 Gas，未用完的部分会自动退回。

### 6. 费用说明

* **平台服务费：** 0.02 TON/地址。
* **链上 Gas：** 以钱包确认页显示的金额为准。
* **示例：** 100 个地址 = 2 TON 服务费（不含 Gas），会自动分成一批发送。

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
