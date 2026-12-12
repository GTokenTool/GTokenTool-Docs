---
description: 先在 Four.meme 等可公开访问的地方上传 Logo，拿到 static 链接，再填入 GTokenTool Four 专区。
---

# FOURMEME 上传 Logo 教程

**[打开工具](https://www.gtokentool.com/bundle)** <!-- tool-cta -->

GTokenTool 的 Four 专区不保存图片。Logo 需要先在 Four.meme（或其它可公开访问的图床）上传，拿到 `https://static.four.meme/...` 这类图片链接，再把链接填到 Four 专区的 Logo URL。

## 准备事项

1. 一张 Logo 图片：JPG / PNG / GIF / SVG，建议不超过 1 MB。
2. 一个能打开 Four.meme 创建页的浏览器。
3. BSC 钱包（[小狐狸 MetaMask 安装教程](../fu-zhu-xin-xi/metamask-installation.md)）。
4. GTokenTool Four 专区：[https://www.gtokentool.com/bundle](https://www.gtokentool.com/bundle)。

## 操作步骤

### 1. 在 Four.meme 上传图片，复制 static 链接

打开 Four.meme 创建页并上传 Logo，然后按 F12 打开浏览器开发者工具，切到 Network（网络）面板，筛选 `static.four.meme`，复制上传后返回的图片地址。

<figure><img src="../.gitbook/assets/image (432).png" alt=""><figcaption><p>在 Four.meme 上传图片后，从 Network 面板找 static.four.meme 链接</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (433).png" alt=""><figcaption><p>复制图片链接</p></figcaption></figure>

Four.meme 页面可能改版；只要拿到一个能在无痕窗口直接打开的图片链接即可。

### 2. 把链接粘贴到 Four 专区并继续创建

打开 [Four 专区](https://www.gtokentool.com/bundle)，在「代币信息 → Logo URL」里把链接粘贴到「粘贴图片链接」框。

确认左侧预览图正常显示后，填写代币名称、简称和描述，再按 [FOUR 创建代币并捆绑买入教程](four-create-and-buy.md) 完成创建。

<figure><img src="../.gitbook/assets/kunbang-logo-04.png" alt=""><figcaption><p>把 static.four.meme 图片链接粘贴到 Four 专区的 Logo URL</p></figcaption></figure>

## 结果与注意事项

* 图片存在 Four.meme 或你选的图床，不经过 GTokenTool；GTokenTool 只把链接带进创建参数。
* 链接必须是公开可访问的 `https://` 地址；`blob:`、本地文件路径或需要登录的链接都不行。
* `static.four.meme` 的链接最稳；用其它图床时先确认无痕窗口能直接打开。
* 图片建议不超过 1 MB，格式支持 JPG / PNG / GIF / SVG。
* 提交前再核对一次预览；创建后修改 Logo 可能受 Four.meme 规则限制。

## 常见问题

### Q: 在哪里上传 Logo？

**A:** 在 Four.meme 创建页上传，按本文第 1 步拿到 `static.four.meme` 链接；也可以在其它公开图床上传，拿到能直接打开的图片链接。

### Q: 链接是什么格式？

**A:** 推荐 `https://static.four.meme/...`；其它 `https://` 图片链接也可以，但必须公开可访问。

### Q: 粘贴链接后预览不显示？

**A:** 先确认链接能在无痕窗口直接打开、不是 `blob:` 或本地路径；打不开就重新上传再复制链接。

### Q: 图片多大合适？

**A:** 建议不超过 1 MB，正方形图片显示效果最好；格式支持 JPG / PNG / GIF / SVG。

### Q: 创建后还能换 Logo 吗？

**A:** 要看 Four.meme 的规则和代币合约是否允许更新元数据。提交前先确认预览，避免创建后再改。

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
