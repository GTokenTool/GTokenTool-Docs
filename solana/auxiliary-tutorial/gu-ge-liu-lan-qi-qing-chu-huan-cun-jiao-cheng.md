---
description: 清除 Chrome 中单个网站的站点数据，排查 GTokenTool 或钱包扩展的缓存异常。
icon: broom
---

# 谷歌浏览器清除缓存教程

页面空白、旧 UI、连接钱包异常时，可先清除 **sol.gtokentool.com**（或对应站点）的网站数据，再硬刷新。无需清空浏览器全部历史。

## 准备事项

1. 使用 Google Chrome（Edge 步骤类似）。
2. 确认要清理的站点域名（例如 `sol.gtokentool.com`）。
3. 清理前如有未保存的表单内容先备份；扩展钱包本身数据通常不受「单个网站数据」清理影响，但请先确认钱包已备份。

## 操作步骤

### 1. 打开设置 → 隐私和安全

Chrome 菜单 → **设置** → **隐私和安全**。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-27-55.png" alt="" width="238"><figcaption></figcaption></figure>

### 2. 进入网站设置 / Cookie

打开 **网站设置**（或「Cookie 及网站数据」）。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-29-29.png" alt="" width="218"><figcaption></figcaption></figure>

### 3. 查看各网站的权限及数据

进入「查看各网站的权限和存储在您设备上的数据」列表。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-30-53.png" alt=""><figcaption></figcaption></figure>

### 4. 搜索并删除目标网站

搜索 `gtokentool` 或具体域名 → 打开该站点 → **删除数据** / 清除。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-32-31.png" alt=""><figcaption></figcaption></figure>

### 5. 回到站点硬刷新

重新打开 GTokenTool，使用 `Ctrl+Shift+R`（macOS：`Cmd+Shift+R`）强制刷新，再连接钱包重试。

<figure><img src="../../.gitbook/assets/Snipaste_2025-05-15_13-34-53.png" alt=""><figcaption></figcaption></figure>

## 结果与注意事项

* 也可在地址栏锁头图标 → 网站设置 → 清除数据，路径因 Chrome 版本略有差异。
* 若问题出在钱包扩展，到 `chrome://extensions` 确认 Phantom 已启用且为官方扩展；必要时仅重置该站点授权，不要随便「重置钱包」。

## 常见问题

### Q: 清缓存会丢掉助记词吗？

**A:** 清除网站 Cookie/本地存储一般不会删除 Phantom 扩展内的钱包；助记词仍以你的离线备份为准。若曾用浏览器同步，请另行评估同步风险。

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
