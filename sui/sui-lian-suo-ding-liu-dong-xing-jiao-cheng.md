---
description: Sui 链锁定流动性：把 LP 代币发送到黑洞地址永久锁定。
icon: lock
---

# Sui链锁定流动性教程

锁定流动性的做法是把流动性池的 LP 代币发送到黑洞地址，让任何人事后都无法取回，从而向社区证明流动性不会被撤走。本教程以钱包直接发送为例，操作前请确保网络正确、钱包余额足够支付 Gas。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装好 Sui 钱包并完成备份：[Suiet钱包安装](suiet-qian-bao-an-zhuang-jiao-cheng.md)、[Sui Wallet钱包安装](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 钱包内持有要锁定的 LP 代币（添加流动性后收到的新代币）。
3. 钱包内准备足够的 SUI 支付 Gas。
4. 确认黑洞地址：`0x0000000000000000000000000000000000000000000000000000000000000000`

## 操作步骤

### 1. 打开钱包并选择发送

打开钱包，点击 `send`，找到添加流动性后收到的 LP 代币。

<figure><img src="../.gitbook/assets/image (342).png" alt=""><figcaption></figcaption></figure>

### 2. 选择要发送的 LP 代币

选择要锁定的 LP 代币，点击 `Next Step`。

<figure><img src="../.gitbook/assets/image (343).png" alt=""><figcaption></figcaption></figure>

### 3. 填写黑洞地址

在发送对象地址中填入黑洞地址（见准备事项），点击 `Next Step`。

<figure><img src="../.gitbook/assets/image (344).png" alt=""><figcaption></figcaption></figure>

### 4. 选择数量并确认

选择要发送的数量（即锁定的流动性比例），点击 `confirm`，在钱包中确认交易。

<figure><img src="../.gitbook/assets/image (346).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**注意：此操作无法撤销。** 发送到黑洞地址的 LP 代币永久无法取回。
{% endhint %}

## 结果与注意事项

* 交易确认后，LP 代币进入黑洞地址，流动性即被永久锁定。
* 锁定**不可撤销**，请确认代币与数量后再签名。
* 黑洞地址为全 0 地址，任何私钥都无法控制；请核对地址无误。
* 锁定只影响 LP 代币的归属，不改变池子的交易功能。

## 常见问题

### Q: 锁定后还能解锁吗？

**A:** 不能。黑洞地址没有对应私钥，发送后永久无法取回。

### Q: 锁定的比例怎么控制？

**A:** 按发送数量控制，发送全部 LP 代币即为 100% 锁定，发送一部分则锁定对应比例。

### Q: 锁定后池子还能交易吗？

**A:** 可以。锁定只限制 LP 代币的赎回，不影响池子的正常兑换。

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
