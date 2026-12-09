---
description: 在 GoDaddy 购买域名并解析到 IDO 站点
icon: globe
---

# 域名解析教程

这篇分两部分：先在 GoDaddy 购买域名，再把域名解析到 GTokenTool 的 IDO 站点，最后在 IDO 控制台绑定域名。

## 准备事项

1. 一个 GoDaddy 账号和可用的付款方式。
2. 已经创建好的 IDO 项目（控制台里能打开「域名设置」）。
3. 想好的域名，例如 `你的品牌.com`。

## 一、在 GoDaddy 购买域名

### 1. 打开 GoDaddy 官网，注册账号

[点击进入 GoDaddy 官网](https://www.godaddy.com/)

### 2. 拉到最底部，选择付款方式

<figure><img src=".gitbook/assets/image (384).png" alt=""><figcaption><p>选择付款方式</p></figcaption></figure>

### 3. 选择想要的域名，加入购物车

<figure><img src=".gitbook/assets/image (383).png" alt=""><figcaption><p>选择域名</p></figcaption></figure>

### 4. 点击继续，进入购物车

<figure><img src=".gitbook/assets/image (385).png" alt=""><figcaption><p>进入购物车</p></figcaption></figure>

### 5. 点击「我已准备好支付」

<figure><img src=".gitbook/assets/image (388).png" alt=""><figcaption><p>准备支付</p></figcaption></figure>

### 6. 完成付款

按页面提示完成付款，域名会出现在「我的产品」里。

## 二、把域名解析到 IDO 站点

### 1. 打开「我的产品」页面

[点击进入我的产品页面](https://account.godaddy.com/products?go_redirect=disabled)

<figure><img src=".gitbook/assets/image (389).png" alt=""><figcaption><p>我的产品</p></figcaption></figure>

### 2. 选择刚购买的域名，点击 DNS

<figure><img src=".gitbook/assets/image (390).png" alt=""><figcaption><p>进入 DNS 设置</p></figcaption></figure>

### 3. 点击「添加新记录」

<figure><img src=".gitbook/assets/image (391).png" alt=""><figcaption><p>添加新记录</p></figcaption></figure>

### 4. 按图填写记录，点击保存

* 类型：`CNAME`
* 姓名：`ido`
* 值：`dns.gtokentool.com`

<figure><img src=".gitbook/assets/image (393).png" alt=""><figcaption><p>填写 CNAME 记录</p></figcaption></figure>

### 5. 在 IDO 控制台绑定域名

打开 IDO 控制台的「域名设置」，输入 `ido.你的域名`（例如 `ido.example.com`），点击确认。

<figure><img src=".gitbook/assets/image (394).png" alt=""><figcaption><p>控制台绑定域名</p></figcaption></figure>

### 6. 等待解析生效

新买的域名可能需要约 1 小时生效，一般 10 分钟左右。生效后打开 `ido.你的域名` 就能访问 IDO 站点。

## 结果与注意事项

* 解析记录类型用 `CNAME`，不要填成 A 记录；值固定是 `dns.gtokentool.com`。
* 记录名只填 `ido`，不要带域名后缀；控制台绑定的是完整地址 `ido.你的域名`。
* 新域名解析需要时间，10 分钟到 1 小时都正常；期间打不开不用反复改记录。
* 超过 1 小时仍打不开，先检查 CNAME 是否保存成功，再到官方 Telegram 社群反馈。

## 常见问题

### Q: 域名解析多久生效？

**A:** 一般 10 分钟左右，新域名最长可能需要 1 小时。

### Q: CNAME 的值填什么？

**A:** 固定填 `dns.gtokentool.com`；记录名填 `ido`。

### Q: 为什么绑定后还是打不开？

**A:** 先等 DNS 生效，再确认控制台里绑定的是 `ido.你的域名`，以及 CNAME 记录没有被其他记录覆盖。

## 连接 GTokenTool

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 Gitbook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> **风险提示与免责声明**
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
