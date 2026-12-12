---
description: 把自动冻结的提醒发送到 Telegram 群。
---

# 设置自动冻结播报教程

**[打开工具](https://sol.gtokentool.com/zh-CN/market/autoFreeze)** <!-- tool-cta -->

自动冻结可以把监控到的情况发到你指定的 Telegram 群，便于确认后再处理，也可以配合自动冻结一起使用。要使用这个功能，需要先取得群 ID，把播报机器人拉进群，再回到自动冻结页面打开通知并填写群 ID。

## 准备事项

1. 一个可用的 Telegram 账号，以及一个用于接收提醒的群（建议先用测试群）。
2. 群 ID。可以用机器人获取，方法见下方步骤。超级群的群 ID 通常以 `-100` 开头。
3. 已经打开自动冻结页面，准备填写「群 ID」。设置方法见 [Solana自动冻结教程](solana-auto-freeze-tutorial.md)。

## 操作步骤

### 1. 获取 Telegram 群 ID

在群里邀请 <mark style="color:purple;">@raw\_data\_bot</mark>，然后发送 `/start`。它会返回群的完整信息，其中包含群 ID。请把群 ID 记下来，后面要填到自动冻结页面。

示例（数字是占位，请换成你自己的群 ID）：

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` 就是要填写的群 ID。如果是超级群，群 ID 一般以 `-100` 开头。

### 2. 邀请自动冻结播报机器人

在同一个群里邀请 <mark style="color:purple;">@OfflineTxBot</mark>。邀请完成后，还需要在自动冻结页面打开「Telegram 通知」并填写群 ID，提醒才会生效。

### 3. 在自动冻结页面打开通知并填写群 ID

打开自动冻结页面：[https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

在「监控设置」中打开「高级设置」（选填，默认收起）。本页的「Telegram 通知」默认是关闭的，需要手动打开，然后在「群 ID」中填入上一步复制的群 ID，占位提示为「输入你的电报群 ID」。

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="打开 Telegram 通知并填写群 ID"><figcaption><p>自动冻结页默认关闭 Telegram 通知，打开后填写「群 ID」</p></figcaption></figure>

自动冻结和 Telegram 提醒是两个独立开关：可以只发送提醒、只开启自动冻结，或两者同时打开。填写后请保持页面打开。下图是旧的播报格式示例，仅供对照消息结构，不是本次操作的结果。

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Telegram 自动冻结提醒示例"><figcaption><p>电报提醒格式示例（非本次操作结果）</p></figcaption></figure>

## 结果与注意事项

* 群 ID 填错、没有邀请 <mark style="color:purple;">@OfflineTxBot</mark>，或没有打开「Telegram 通知」，都可能导致收不到消息。
* 自动冻结页面的 Telegram 通知默认关闭，和跟卖页面（默认打开）不一样，需要先打开开关再填写群 ID。
* 自动冻结运行期间请保持自动冻结页面打开，否则监控和提醒可能中断。
* 请不要把真实的个人 ID 或群 ID 发到公开场合。

## 常见问题

### Q: 为什么还是收不到提醒？

**A:** 请依次确认：已经邀请 <mark style="color:purple;">@OfflineTxBot</mark> 进群；自动冻结页面已打开「高级设置」，并打开了「Telegram 通知」、填写了正确的群 ID；监控已经启动，并且页面仍保持打开。

### Q: 不开启自动冻结，只开 Telegram 通知可以吗？

**A:** 可以。页面说明自动冻结和 Telegram 提醒是两个独立开关，可以只发送提醒，也可以两者同时打开。

### Q: 自动冻结页面在哪里填写群 ID？

**A:** 在 [Solana自动冻结教程](solana-auto-freeze-tutorial.md) 对应的页面中，打开「高级设置」，使用「Telegram 通知」和「群 ID」。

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
