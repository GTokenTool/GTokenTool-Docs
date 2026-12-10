---
description: 在 Four 专区给代币设置 Logo：直接上传图片，或粘贴 Four.meme 返回的 static 图片链接。
---

# FOUR.MEME 上传 Logo 教程

在 GTokenTool 的 Four 专区创建代币时，Logo 有两种填法：直接上传本地图片，或者粘贴一个可公开访问的图片链接。Four.meme 创建页返回的 `https://static.four.meme/...` 链接也可以直接用。

一般优先用「上传图片」，少一步，也不受第三方页面改版影响。下面把两种方式都写清楚。

## 准备事项

1. 一张 Logo 图片：JPG / PNG / GIF / SVG，建议不超过 1 MB。
2. BSC 钱包（[小狐狸 MetaMask 安装教程](../fu-zhu-xin-xi/metamask-installation.md)）。
3. 打开 GTokenTool Four 专区：[https://www.gtokentool.com/bundle](https://www.gtokentool.com/bundle)。
4. 如果要用 Four.meme 的 static 链接，另开 Four.meme 创建页操作。

## 操作步骤

### 1. 打开 Four 专区并确认网络

进入 [https://www.gtokentool.com/bundle](https://www.gtokentool.com/bundle)，确认右上角网络是 **BNB Chain**。Four 专区只在 BNB Chain 主网可用。

<figure><img src="../.gitbook/assets/kunbang-logo-04.png" alt=""><figcaption><p>在 Four 专区的「Logo URL」里上传图片或粘贴链接</p></figcaption></figure>

### 2. 直接上传图片（推荐）

在「代币信息 → Logo URL」里点「上传图片」，选择本地图片。上传完成后左侧会显示预览，确认图片正常显示再继续。

### 3. 或使用 Four.meme 的 static 链接

如果图片已经在 Four.meme 上传过，可以复制它的 `https://static.four.meme/...` 链接，粘贴到「粘贴图片链接」框。

在 Four.meme 创建页上传图片后，按 F12 打开浏览器开发者工具，切到 Network（网络）面板，筛选 `static.four.meme`，就能看到上传后返回的图片地址。

<figure><img src="../.gitbook/assets/image (432).png" alt=""><figcaption><p>在 Four.meme 上传图片后，从 Network 面板找 static.four.meme 链接</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (433).png" alt=""><figcaption><p>复制图片链接</p></figcaption></figure>

Four.meme 页面可能改版，找不到 Network 里的图片地址时，直接用第 2 步的「上传图片」即可。

### 4. 确认预览并继续创建

粘贴链接后，确认左侧预览图正常显示，再填写代币名称、简称和描述。后面的创建和多钱包首买步骤见 [FOUR 创建代币并捆绑买入教程](four-create-and-buy.md)。

## 结果与注意事项

* 推荐直接用「上传图片」，不依赖 Four.meme 页面结构，也不会因为第三方链接失效导致 Logo 空白。
* 粘贴的链接必须是公开可访问的 `https://` 地址；`blob:`、本地文件路径或需要登录的链接都不行。
* 图片建议不超过 1 MB，格式支持 JPG / PNG / GIF / SVG。
* Logo 会写进创建参数，提交前再核对一次预览；创建后修改 Logo 可能受 Four.meme 规则限制。
* 页面截图里的图片和链接仅作演示，操作时换成你自己的 Logo。

## 常见问题

### Q: 必须用 Four.meme 上传拿链接吗？

**A:** 不需要。GTokenTool Four 专区支持直接上传图片，推荐用这个方式。

### Q: 粘贴 static.four.meme 链接后预览不显示？

**A:** 先确认链接能在无痕窗口直接打开、不是 `blob:` 或本地路径；打不开就重新上传，或改用直接上传。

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
