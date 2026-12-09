---
description: Sui 链拉黑与解除拉黑：把地址加入或移出代币黑名单。
icon: lock
---

# Sui链拉黑&解除拉黑教程

GTokenTool 的拉黑工具用于把指定地址加入代币黑名单，或把地址移出黑名单；也支持全局拉黑。被拉黑的地址无法转入或转出该代币，移出后恢复正常。前提是代币在发行时开启了黑名单功能，且管理钱包持有对应的冻结权限。

平台服务费为 **1 SUI / 笔**，网络 Gas 另付。

## 视频教程

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 准备事项

1. 安装好 Suiet 钱包或 Sui Wallet 插件：[Suiet钱包安装](suiet-qian-bao-an-zhuang-jiao-cheng.md)、[Suiwallet钱包安装](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md)。
2. 没有安装这两个钱包时，欧易 Web3 钱包也支持。
3. 钱包内至少准备 **2 SUI**：服务费 1 SUI，另需覆盖网络 Gas。
4. 代币必须在发行时开启「黑名单」功能，且当前钱包持有冻结权限。

## 操作步骤

### 1. 连接钱包

拉黑：[https://sui.gtokentool.com/zh-CN/Token/block](https://sui.gtokentool.com/zh-CN/Token/block)

进入拉黑页面，右上角确认网络为「主网」，点击「连接钱包」，建议使用 Suiet 钱包。

<figure><img src="../.gitbook/assets/sui-block.png" alt=""><figcaption><p>连接钱包（右上角确认主网）</p></figcaption></figure>

### 2. 选择代币

点击下拉框选择代币；若没有找到代币，点击「重新加载代币」。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-04_10-27-44.png" alt=""><figcaption><p>选择代币</p></figcaption></figure>

### 3. 输入要拉黑的地址

<figure><img src="../.gitbook/assets/Snipaste_2025-11-04_10-29-38.png" alt=""><figcaption><p>输入拉黑地址</p></figcaption></figure>

### 4. 点击「拉黑」

弹出钱包后，点击确认。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-04_11-28-20.png" alt=""><figcaption><p>钱包确认交易</p></figcaption></figure>

操作成功会显示交易哈希，点击哈希可以跳转浏览器查看交易情况：

<figure><img src="../.gitbook/assets/Snipaste_2025-11-04_11-29-01.png" alt=""><figcaption><p>拉黑成功</p></figcaption></figure>

### 5. 解除拉黑

打开「解除拉黑」开关，下方按钮会变成「解除拉黑」。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-04_11-32-41.png" alt=""><figcaption><p>切换到解除拉黑</p></figcaption></figure>

点击「解除拉黑」，弹出钱包后确认：

<figure><img src="../.gitbook/assets/Snipaste_2025-11-04_11-33-28.png" alt=""><figcaption><p>钱包确认</p></figcaption></figure>

操作成功会显示交易哈希：

<figure><img src="../.gitbook/assets/Snipaste_2025-11-04_11-33-54.png" alt=""><figcaption><p>解除拉黑成功</p></figcaption></figure>

### 6. 全局拉黑与解除

选择代币后，点击「全局拉黑」，弹出钱包后确认：

<figure><img src="../.gitbook/assets/Snipaste_2025-11-04_11-37-17.png" alt=""><figcaption><p>全局拉黑钱包确认</p></figcaption></figure>

操作成功会显示交易哈希：

<figure><img src="../.gitbook/assets/Snipaste_2025-11-04_11-37-40.png" alt=""><figcaption><p>全局拉黑成功</p></figcaption></figure>

想解除全局拉黑，点击「解除全局拉黑」：

<figure><img src="../.gitbook/assets/Snipaste_2025-11-04_11-40-03.png" alt=""><figcaption><p>解除全局拉黑钱包确认</p></figcaption></figure>

操作成功会显示交易哈希：

<figure><img src="../.gitbook/assets/Snipaste_2025-11-04_11-41-35.png" alt=""><figcaption><p>解除全局拉黑成功</p></figcaption></figure>

## 结果与注意事项

* 操作成功会显示交易哈希，且能在 Suiscan 查到对应交易。
* 被拉黑的地址无法转入或转出该代币；移出黑名单后恢复正常。
* 只有发行时开启黑名单、且管理钱包持有冻结权限的代币才能执行。
* 服务费为 **1 SUI / 笔**，网络 Gas 另付；全局拉黑与普通拉黑分别计费。

## 常见问题

### Q: 为什么提示不能拉黑？

**A:** 代币必须在发行时开启「黑名单」功能，且当前钱包要持有冻结权限；两者缺一不可。

### Q: 拉黑后还能恢复吗？

**A:** 可以。按步骤 5 打开「解除拉黑」开关，再提交一次即可。

### Q: 全局拉黑有什么用？

**A:** 全局拉黑会一次限制该代币的全部转账，适合紧急止损；解除后恢复正常。执行前请确认影响范围。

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
