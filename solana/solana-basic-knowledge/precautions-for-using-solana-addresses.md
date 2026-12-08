---
description: Solana 地址几乎没有校验和，转账前必须完整核对，防止转到「黑洞地址」。
icon: circle-info
---

# Solana地址使用注意事项

Solana 钱包地址经 Base58 编码，长度常见为 43 或 44 个字符，两种长度都可以是合法地址。

与部分带强校验的链不同：Solana 地址**很难靠格式发现「少复制了一位」**——改动后的字符串往往仍是「合法形态」，但与原私钥无关，资产转入后通常**无法找回**（等同黑洞）。

## 操作建议

1. 转账前对比首尾各 4–6 位，或使用钱包的地址本。
2. 先小额试转，再转大额。
3. 从交易所提现时仔细选 **Solana** 网络与地址。
4. 不要手动增删地址字符来「修正」长度。

## 常见问题

### Q: 43 位和 44 位哪个才对？

**A:** 都可能正确，取决于具体地址编码结果；以钱包展示的完整地址为准，不要自行补位或删位。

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
