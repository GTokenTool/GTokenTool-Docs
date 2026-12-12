---
description: 在浏览器本地扫私钥，生成尾号 8888 这类好记的普通 EVM 钱包。
---

# 靓号钱包

**[打开工具](https://www.gtokentool.com/wallet/vanity?chainId=56)** <!-- tool-cta -->

靓号钱包会不断生成私钥、推地址、比对，直到地址带上前缀或后缀（尾号 8888 最常见）就停下。生成的是一个普通 EVM 钱包，没有额外权限，可以直接导入 MetaMask 使用。

## 准备事项

1. 一个 EVM 钱包工具页面：[https://www.gtokentool.com/wallet/vanity?chainId=56](https://www.gtokentool.com/wallet/vanity?chainId=56)。
2. 想好的前缀或后缀。十六进制只有 `0-9` 和 `a-f`，例如 `8888`、`6666`、`abcd`。
3. 位数越多扫描越慢：3 位约几秒，4 位约半分钟，5 位可能要十几分钟。

## 操作步骤

### 1. 填前缀或后缀

打开页面，在「后缀」里填入要的字符；需要前缀就填「前缀（可选）」，不含 `0x`。

<figure><img src="../../.gitbook/assets/wallet-vanity-form.png" alt=""><figcaption><p>填写前缀 / 后缀后开始扫描</p></figcaption></figure>

### 2. 开始扫描

点 `开始扫描`，浏览器会在本机不停生成私钥并比对地址。扫描期间可以让它自己跑，不要关页面。

### 3. 保存地址和私钥

命中的地址带上前缀/后缀时会停下，页面显示地址和私钥。点 `复制私钥` 或 `下载备份`，立刻离线保存。

<figure><img src="../../.gitbook/assets/wallet-vanity-result.png" alt=""><figcaption><p>命中后显示地址和私钥</p></figcaption></figure>

## 结果与注意事项

* 靓号钱包是普通 EVM 钱包，没有额外权限；只是地址好记、好认。
* 私钥只在本机生成，不上传服务器；但存在这台设备上就等于存在这台设备上。
* 不要发私钥到聊天工具；公用电脑用完清理浏览器数据。
* 靓号一般用作机器人钱包或燃烧钱包，长期资金放大额硬件钱包。

## 常见问题

### Q: 靓号钱包安全吗？

**A:** 私钥在本机生成，和你自己生成的钱包一样；导出后离线保存，当热钱包用。

### Q: 4 位后缀要扫多久？

**A:** 看字符组合，可能几秒到几十分钟。启动后让它自己扫，不要反复刷新。

### Q: 能当主钱包用吗？

**A:** 可以，但靓号一般用于机器人钱包或小额钱包，长期资金建议放硬件钱包。

### Q: 能一次生成多个吗？

**A:** 能，用「批量生成钱包」一次生成一批地址与私钥。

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
