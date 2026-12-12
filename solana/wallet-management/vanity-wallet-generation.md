---
description: 本地生成带自定义前缀或后缀的 Solana 靓号钱包地址，不收取服务费。
---

# Solana靓号钱包生成教程

**[打开工具](https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao)** <!-- tool-cta -->

GTokenTool 的**靓号地址生成**工具在本地碰撞生成带指定前缀和/或后缀的 Solana 地址。可设置是否区分大小写与线程数，适合品牌收款地址或高辨识度展示地址。

平台服务费为**无**。字符集为 Base58（共 58 个字符），**不含** `0`、`O`、`I`、`l`。

## 视频教程

{% embed url="https://youtu.be/2a9Cm-SX23U" %}

## 准备事项

1. 一台电脑（建议桌面浏览器；线程数越高，占用算力越大）。
2. 可选：Solana 钱包（[幻影钱包 Phantom 安装教程](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)），用于稍后导入生成的私钥。
3. 本工具**无需连接钱包**。网络选择 **Solana Mainnet** 即可。
4. 前缀/后缀建议控制在较短位数，位数越长耗时呈指数上升。

## 操作步骤

### 1. 打开靓号生成页面

打开页面：[https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao](https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao)

确认右上角为中文与 **Solana Mainnet**。

<figure><img src="../../.gitbook/assets/02-vanity-header.png" alt="靓号地址生成页面"><figcaption><p>靓号地址生成（Base58，58 个字符）</p></figcaption></figure>

### 2. 填写前缀、后缀与选项

* **靓号前缀** / **靓号后缀**：按需填写；可只填其一，也可同时填写（同时填写时需前后缀都匹配）。
* **是否区分大小写**：默认「否」；需要精确大小写时切换为「是」。
* **线程数**：可选 1 / 4 / 8 / 16，默认 1。机器性能允许时可提高以加快碰撞。

<figure><img src="../../.gitbook/assets/02-vanity-pattern.png" alt="前缀与后缀"><figcaption><p>填写靓号前缀与后缀</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/02-vanity-wallet-case-sensitive.png" alt="开启区分大小写"><figcaption><p>将「是否区分大小写」设为「是」</p></figcaption></figure>

{% hint style="warning" %}
请勿使用 Base58 禁用字符：`0`、`O`、`I`、`l`。自定义位数过长可能导致长时间无法命中。
{% endhint %}

### 3. 生成并保存私钥

点击「生成」，页面会显示已生成数量、速度、难度与预估时间。命中后**立即保存私钥**，再导入 Phantom 等钱包。需要中止时点「停止」。

<figure><img src="../../.gitbook/assets/02-vanity-generate.png" alt="生成与停止"><figcaption><p>线程数与「生成 / 停止」</p></figcaption></figure>

{% hint style="danger" %}
私钥等同资产控制权。请离线备份，勿截图发到聊天软件；丢失无法找回。靓号地址更显眼，更需严保管。
{% endhint %}

## 结果与注意事项

* 命中后出现目标地址与私钥，即表示生成成功。
* 服务费为无；导入钱包后的链上操作仍需自备 SOL。
* 底层安全与普通钱包相同，但靓号更易成为钓鱼/社工目标。

## 常见问题

### Q: 靓号和普通钱包安全一样吗？

**A:** 加密算法相同。靓号更显眼，请更严格保管私钥。

### Q: 收费吗？

**A:** GTokenTool 本地生成不收取服务费。警惕「秒出靓号」类代生成骗局。

### Q: 可以自定义任意字符吗？

**A:** 不可以。须符合 Base58，且不能使用 `0`、`O`、`I`、`l`。

### Q: 私钥丢了能找回吗？

**A:** 不能。无中心化服务保存你的私钥，丢失即永久丢失。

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
