---
description: 创建官网：填项目信息、选模板、自动生成文案、质检后发布
---

# 创建官网

**[打开工具](https://www.gtokentool.com/site/new?chainId=56)** <!-- tool-cta -->

在 [创建官网](https://www.gtokentool.com/site/new?chainId=56) 页面左边填项目信息，右边实时预览。填了合约地址会自动读取代币名称、简称和精度；文案先自动生成一版，改到满意、质检全绿后点发布，就能拿到 `{前缀}.gtokensite.com` 的独立官网。

目前发布免费，自定义域名要自己购买并配置解析。

## 准备事项

1. 一个浏览器钱包：MetaMask 或任意 EVM 钱包。官网按钱包地址归属，保存草稿、发布和删除都要签名；观察钱包签不了名。
2. 项目信息：项目名称（最多 6 个字）和一句话介绍；介绍留空时会按链上数据自动补一段。
3. 合约地址（可选）：填了会自动读取代币名称、简称和精度；不填也能先建站点，只是页面上不显示代币数据。
4. 域名前缀：只能用英文字母、数字和连字符，先到先得；默认访问地址是 `{前缀}.gtokensite.com`。自定义域名要自己买，并在 DNS 里加一条 CNAME：主机记录 `www`，记录值 `sites.gtokentool.com`。
5. 模板与主题：3 套模板（Coral Chain、Cartoon Token、Field Journal），每套有 3 种主题；Logo 可选，不填时用项目名首字母生成占位方块。

## 操作步骤

### 1. 连接钱包

打开发布页并连接钱包；右上角显示钱包地址后，「归属钱包」会显示这个地址，之后所有保存和发布都用它签名。

<figure><img src="../../.gitbook/assets/site-form-2026-12.png" alt=""><figcaption><p>左边填信息，右边实时预览</p></figcaption></figure>

### 2. 填写项目信息

依次填写项目名称、合约地址（可选）、网络、项目类型和一句话介绍，再填域名前缀或点「按项目名称填入」，需要时上传 Logo。

### 3. 选择模板与主题

在「模板」里点一套模板，再在「主题」里挑配色。右侧的质检清单会同步检查模板、文案、项目名称、合规和 SEO。

<figure><img src="../../.gitbook/assets/site-templates-2026-12.png" alt=""><figcaption><p>3 套模板、3 种主题，点一下就能换</p></figcaption></figure>

### 4. 微调文案、SEO 和联系方式

「文案」「SEO」「联系方式」默认已自动生成，点开可以改；联系方式留空也能发布，填了会显示在官网页脚。合规检查会拦住承诺收益一类的风险词。

### 5. 填域名并发布

在「发布」里确认子域名前缀；想用自有域名就填自定义域名，并按提示去域名商加 CNAME。

点「发布官网」（或先「保存草稿」），在钱包里签名。质检全绿才建议发布，发布后地址就是 `{前缀}.gtokensite.com`。

<figure><img src="../../.gitbook/assets/site-publish-2026-12.png" alt=""><figcaption><p>子域名、自定义域名和发布按钮</p></figcaption></figure>

## 结果与注意事项

* 默认地址是 `{前缀}.gtokensite.com`；自定义域名要等 DNS 解析生效，一般 10 分钟，新注册的域名最长约 1 小时。
* 改了草稿再重新发布，线上站点会从同一个项目更新，不用重新建站。
* 站点按钱包归属，换钱包就看不到别人的站点；删除同样要钱包签名。
* 发布本身免费，自定义域名和续费由你自己处理。
* 文案里不要写承诺收益、保本一类的内容，合规检查会拦。

## 常见问题

### Q: 需要会写网页吗？

**A:** 不用。选模板、填项目信息，页面自动生成，文案可以自己改。

### Q: 页面内容从哪来？

**A:** 名称、简称、总量和合约地址都从链上读，页面不会跟合约对不上。

### Q: 搜索引擎会收录吗？

**A:** 会。页面输出真实 HTML、带自己的元信息，发布前还会跑 SEO 检查。

### Q: 发布之后还能改吗？

**A:** 能。改草稿再重新发布，线上站点从同一个项目更新。

### Q: 自定义域名怎么配？

**A:** 自己购买域名，在 DNS 里加 CNAME：主机记录 `www`，记录值 `sites.gtokentool.com`；解析生效后这个域名才会打开官网。

## 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 Gitbook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> 风险提示与免责声明
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**
