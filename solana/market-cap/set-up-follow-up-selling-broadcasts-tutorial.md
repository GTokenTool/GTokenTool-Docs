---
description: 把跟卖机器人的执行结果发送到 Telegram 群。
---

# 设置跟卖播报教程

**[打开工具](https://sol.gtokentool.com/zh-CN/market/followUpSell)** <!-- tool-cta -->

跟卖机器人可以把捕捉到的买单和卖出结果发到你指定的 Telegram 群。要使用这个功能，需要先取得群 ID，把播报机器人拉进群，再回到跟卖页面填写群 ID。

## 准备事项

1. 一个可用的 Telegram 账号，以及一个用于接收播报的群（建议先用测试群）。
2. 群 ID。可以用机器人获取，方法见下方步骤。超级群的群 ID 通常以 `-100` 开头。
3. 已经打开跟卖机器人页面，准备填写「群 ID」。设置方法见 [Solana跟卖机器人教程](solana-follow-up-robot-tutorial.md)。

## 操作步骤

### 1. 获取 Telegram 群 ID

在群里邀请 <mark style="color:purple;">@raw\_data\_bot</mark>，然后发送 `/start`。它会返回群的完整信息，其中包含群 ID。请把群 ID 记下来，后面要填到跟卖页面。

示例（数字是占位，请换成你自己的群 ID）：

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` 就是要填写的群 ID。如果是超级群，群 ID 一般以 `-100` 开头。

### 2. 邀请跟卖播报机器人

在同一个群里邀请 <mark style="color:purple;">@hdjfnmdbot</mark>。邀请完成后，还需要在跟卖页面打开通知并填写群 ID，播报才会生效。

### 3. 在跟卖页面填写群 ID

打开跟卖机器人页面：[https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

在「卖出规则」下方找到「通知与基础设施」。这是可选项，不填写也能正常监控。跟卖页面默认会打开「Telegram 通知」。在「群 ID」中填入上一步复制的群 ID，占位提示为「输入你的电报群 ID」。

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="通知与基础设施中的 Telegram 通知和群 ID"><figcaption><p>在「群 ID」中填写你的电报群 ID</p></figcaption></figure>

填写后，启动监控并保持页面打开。若配置正确，群里会收到卖出相关消息。下图是旧的播报格式示例，仅供对照消息结构，不是本次操作的结果。

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Telegram 卖出信息示例"><figcaption><p>电报播报格式示例（非本次操作结果）</p></figcaption></figure>

## 结果与注意事项

* 群 ID 填错、没有邀请 <mark style="color:purple;">@hdjfnmdbot</mark>，或没有打开「Telegram 通知」，都可能导致收不到消息。
* 「通知与基础设施」是可选项：不填写群 ID 也可以正常监控，只是不会向 Telegram 发播报。
* 跟卖运行期间请保持跟卖页面打开，否则监控和播报可能中断。
* 请不要把真实的个人 ID 或群 ID 发到公开场合。

## 常见问题

### Q: 为什么还是收不到播报？

**A:** 请依次确认：已经邀请 <mark style="color:purple;">@hdjfnmdbot</mark> 进群；跟卖页面已打开「Telegram 通知」并填写了正确的群 ID；跟卖监控已经启动，并且页面仍保持打开。

### Q: 不填群 ID 可以跟卖吗？

**A:** 可以。页面说明「可选设置，不填写也能正常监控」。群 ID 只影响是否向 Telegram 发送播报。

### Q: 跟卖页面在哪里填写群 ID？

**A:** 在 [Solana跟卖机器人教程](solana-follow-up-robot-tutorial.md) 对应的页面中，打开「通知与基础设施」，使用「Telegram 通知」和「群 ID」。

## 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
