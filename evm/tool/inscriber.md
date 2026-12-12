---
description: 把文本或十六进制数据写进交易 calldata，单钱包铭刻或多钱包批量。
---

# EVM 铭文铭刻：把字符串写进交易数据

**[打开工具](https://www.gtokentool.com/tool/inscriber?chainId=56)** <!-- tool-cta -->

铭刻不调用铸造合约，而是把一段 UTF-8 文本或十六进制数据原样放进交易的 calldata，发送给当前钱包自己、附带 0 原生币。交易成功只代表数据已经上链；铭文是否有效，由对应协议的 Indexer 判断。

## 准备事项

1. 打开铭刻工具：[https://www.gtokentool.com/tool/inscriber?chainId=56](https://www.gtokentool.com/tool/inscriber?chainId=56)，顶栏切到要落数据的网络。
2. 准备要写入的内容：普通文本、BSC-20 风格的 JSON，或直接是十六进制 calldata。单条上限 64 KB，内容越长约消耗越多 Gas。
3. 单钱包铭刻连接钱包即可；多钱包批量需要先用本机钱包保险箱导入或生成钱包。费用只有链上 Gas，不收平台服务费。

## 操作步骤

### 1. 选模板或直接输入内容

「铭文数据」卡片右上角切换 `文本模式` / `十六进制`，`铭文模板` 里可选「通用文本 · Raw」「BSC-20 Mint 模板」「自定义 JSON」，点 `填入模板` 会写进内容框，再按需改。输入框下方实时显示字节数，例如 `59 bytes · 单条上限 64 KB`。

<figure><img src="../../.gitbook/assets/tool-ins-data.png" alt=""><figcaption><p>填入模板或手写内容，下方显示字节数</p></figcaption></figure>

页面按 UTF-8 原样编码，不改写 JSON 顺序，也不自动补字符——内容长什么样，上链就是什么样。

### 2. 核对交易预览

右侧「交易预览」列出签名前的全部关键信息：发送钱包、接收地址（当前钱包自己）、附带金额 `0 BNB`、钱包余额、预计 Gas 与 Gas 用量，以及最终 Calldata 和内容哈希。

<figure><img src="../../.gitbook/assets/tool-ins-preview.png" alt=""><figcaption><p>签名前核对最终 calldata 与预计 Gas</p></figcaption></figure>

点 Calldata 右上角的 `复制` 可以留一份存档；内容哈希要和你在别处核对的数据一致。

### 3. 按需展开高级设置

「高级设置」里可以填 `Gas Price（Gwei）`（留空自动）、`Gas Limit`（留空自动估算）、`执行次数`（每个钱包 1–50 次）、最小 / 最大延迟（秒）；批量模式还能选 `并发钱包数`（1 到 5，默认 1 为顺序执行）。

<figure><img src="../../.gitbook/assets/tool-ins-advanced.png" alt=""><figcaption><p>高级设置：Gas、执行次数、延迟与并发</p></figcaption></figure>

### 4. 检查并铭刻

点 `检查并铭刻`，弹出「确认铭文交易」窗口：钱包、链、接收地址、附带金额、数据大小和将要写入的完整数据都在这里。核对无误点 `签名并发送`，在钱包里确认。

<figure><img src="../../.gitbook/assets/tool-ins-confirm.png" alt=""><figcaption><p>确认窗口列出钱包、链、数据大小与完整内容</p></figcaption></figure>

## 结果与注意事项

* 交易确认后，数据就在这笔交易的 calldata 里；「本地执行记录」会记下哈希和状态，可以点 `复制记录` 导出核对。
* 铭刻成功不等于 Mint 成功。Ticker 是否首次出现、总量和持有人余额，都要由对应协议的 Indexer 计算，页面不冒充这个状态。
* 同一钱包会先读取 pending nonce，再按 nonce + 1 连续广播，全部发完再统一等回执；同一浏览器里另一个标签页正在铭刻时，页面会拦住第二次执行。
* 多钱包批量用本机加密保险箱里的钱包逐个签名，私钥不上传；勾选「失败后继续执行其他钱包」可以跳过失败的钱包继续跑。
* 内容上链后改不了，提交前把 Calldata 和哈希对一遍。

## 常见问题

### Q: 为什么接收地址是「当前钱包自己」？

**A:** 这类铭文没有铸造合约，数据本身就是交易内容。发给自己的交易不带转账，只把 calldata 写进链上。

### Q: 铭刻要填合约地址吗？

**A:** 不用。工具构造的是一笔普通 EVM 交易，所以只需要内容、钱包和网络。

### Q: 多钱包批量要一个个点钱包确认吗？

**A:** 不用。批量模式用保险箱里的钱包在本地签名，按顺序（或选择的并发数）逐笔发送；私钥只在本地，不会上传。

### Q: 一条铭文最大能写多少？

**A:** 单条上限 64 KB。内容越大 calldata 越大，Gas 越高，超过上限会在输入框下方直接提示。

## 连接 GTokenTool

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 GitBook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/GTokenTool/GTokenTool-Docs)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> **风险提示与免责声明**
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
