# Tron批量发送代币教程

**[打开工具](https://tron.gtokentool.com/batchSender)** <!-- tool-cta -->

GTokenTool 的批量发送工具用于从**一个钱包**向多个地址发送 TRX 或 TRC-20 代币：粘贴或上传地址与金额，核对后一次签名按批发送。适合空投、奖励分发和多地址转账。

平台服务费为 **30 TRX / 批**，每批最多 **200** 个地址，不按地址收费；网络能量另算。TRX 和任意 TRC-20 代币走同一套流程。

## 视频教程

{% embed url="https://youtu.be/DQ1YmRUB7MM" %}

## 准备事项

1. TronLink，或任意会注入波场对象的浏览器钱包。
2. 要发送的 TRX 或 TRC-20 代币，以及收款名单；名单只需两列：地址、金额。
3. 钱包里留够 TRX：每批 30 TRX 服务费，再加网络能量；名单超过 200 个地址会拆成多批。
4. 网络选择「正式网」。批量发送的合约只部署在主网，测试网上该功能关闭。

## 操作步骤

### 1. 打开批量发送并连接钱包

打开页面：[https://tron.gtokentool.com/batchSender](https://tron.gtokentool.com/batchSender)

点右上角「连接钱包」并授权 TronLink，网络保持在「正式网」。

<figure><img src="../.gitbook/assets/tron-batch-connect.png" alt="连接钱包"><figcaption><p>右上角确认网络并连接钱包</p></figcaption></figure>

### 2. 选择要空投的资产

* **代币地址留空**：发送 TRX 原生币。
* **填入 TRC-20 合约地址**：发送该代币。第一次发送时，需要先授权本批总额给批量合约，之后一次调用把你的额度逐笔转出去，不需要每个地址签一次。

<figure><img src="../.gitbook/assets/tron-batch-asset.png" alt="选择空投资产"><figcaption><p>留空发 TRX，填合约地址发 TRC-20</p></figcaption></figure>

### 3. 准备接收名单

支持两种方式：

* 直接在输入框里粘贴，一行一个地址。
* 上传 CSV、TXT 或 XLSX 文件。表格只需两列：地址、金额；老版 `.xls` 不支持，请另存为 `.xlsx` 或 CSV。

页面提供名单模板下载。计算总额前，重复地址会自动合并成一笔，并在页面上列出来。

<figure><img src="../.gitbook/assets/tron-batch-address.png" alt="准备接收名单"><figcaption><p>粘贴名单或上传 CSV / TXT / XLSX</p></figcaption></figure>

### 4. 设置金额

名单填好后设置金额，两种方式：

* **统一金额**：所有地址同一个数额，输入后点「应用到全部」。
* **区间随机**：给出最小值和最大值，按行随机分配，最多保留 6 位小数。

金额必须符合代币的小数位。

<figure><img src="../.gitbook/assets/tron-batch-amount.png" alt="设置金额"><figcaption><p>统一金额或区间随机</p></figcaption></figure>

### 5. 核对预览与费用

「配对预览」会把每一行地址和金额对应列出来，发送前逐行核对。

费用分两部分：

* **服务费**：每批最多 200 个地址，固定 30 TRX。
* **网络能量**：按链上 dry-run 逐行估算，无数据时按 32,000 能量兜底，再加 10% 余量。

名单超过 200 个地址会自动切成连续批次，每批各收 30 TRX。

<figure><img src="../.gitbook/assets/tron-batch-fee.png" alt="核对预览与费用"><figcaption><p>核对配对预览和费用后点「开始空投」</p></figcaption></figure>

### 6. 签名发送

一份名单只需要确认一次签名。点「开始空投」，在 TronLink 弹窗里确认；页面右下角会显示发送进度和交易状态，完成后可逐行核对结果。

{% hint style="info" %}
发送 TRC-20 时，只把本批总额授权给批量合约，不会动用钱包里的其他额度。
{% endhint %}

## 结果与注意事项

* 页面提示成功，并能在 [TronScan](https://tronscan.org) 用交易哈希或收款地址核对，即表示该批已上链。
* 每批最多 200 个地址；名单更长会拆成多批，每批各收 30 TRX。
* 重复地址会在计算总额前自动合并，避免同一个人被重复打款。
* 批量发送只支持主网，测试网不开放这个功能。
* 网络能量按 dry-run 估算；实际消耗以链上为准。

## 常见问题

### Q: 批量发送按地址收费吗？

**A:** 不按地址。一批最多 200 个地址收 30 TRX，另外支付这批交易的网络能量；再发一批则再收 30 TRX。

### Q: 名单里的重复地址会怎么处理？

**A:** 计算总额前会合并成一笔，并把合并结果列在页面上。

### Q: 一次最多能发多少个地址？

**A:** 单批 200 个。名单更长会自动切成连续批次，每批各自计 30 TRX。

### Q: 为什么测试网不能批量发送？

**A:** 批量合约只部署并配置在主网，测试网上这个功能是关闭的。

### Q: 需要把私钥交给平台吗？

**A:** 不需要。连接钱包后由你自己的钱包签名，平台不会保存私钥。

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
