---
description: https://www.gtokentool.com/
---

# 合约靓号工具

提示：请先安装小狐狸钱包插件，教程：[https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

## 准备事项

* 准备部署合约的钱包地址和工厂参数（以页面显示为准）。
* 想好要的地址前缀或后缀。
* 靓号扫描在本地计算，不收费。

## 操作步骤


### 1. 连接钱包

<figure><img src="../.gitbook/assets/batch-batch-vanity-1.png" alt=""><figcaption><p>填写靓号条件</p></figcaption></figure>

进入页面：[https://gtokentool.com/tool](https://gtokentool.com/tool)，点击右上角，连接小狐狸钱包，并切换到主网。

完成后，会看到 “链名称” 和 您的“钱包地址” ，如下图：

### 2. 切换页面

<figure><img src="../.gitbook/assets/batch-batch-vanity-2.png" alt=""><figcaption><p>扫描地址</p></figcaption></figure>

点击 “合约靓号工具” 切换页面。

### 3. 复制Bytecode

<figure><img src="../.gitbook/assets/batch-batch-vanity-3.png" alt=""><figcaption><p>复制结果</p></figcaption></figure>

进入这个页面：[https://remix.ethereum.org/#lang=en\&optimize=true\&runs=200\&evmVersion=null\&version=soljson-v0.8.25+commit.b61c2a91.js](https://remix.ethereum.org/#lang=en\&optimize=true\&runs=200\&evmVersion=null\&version=soljson-v0.8.25+commit.b61c2a91.js) 复制Bytecode

在此处粘贴输入，点击 “`提交`” 按钮。

### 4. 完成

点击 “`确认创建`”，在小狐狸上支付gas费点击“`确认`”，就完成了。

### 连接 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[点击加入官方群组](https://t.me/gtokentool)
* **Twitter (X)**：[关注我们获取最新动态](https://x.com/gtokentool)
* **官方文档**：[查看 Gitbook 文档](https://docs.gtokentool.com/)
* **开源代码**：[访问 GitHub 仓库](https://github.com/GTokenTool/GTokenTool-Docs)
* **视频教程**：[订阅 YouTube 频道](https://www.youtube.com/@GTokenTool)

> 风险提示与免责声明
>
> GTokenTool 保留随时全权酌情因任何理由修改、变更或取消此公告的权利，无需事先通知。
>
> 以上信息内容仅供参考，GTokenTool 对本平台上的任何虚拟资产、产品或促销活动不做任何推荐或保证。虚拟资产的价格波动很大，投资交易虚拟资产将面临巨大风险。**请谨慎投资。**

## 结果与注意事项

* 工具会扫描 CREATE2 salt，生成带指定前缀/后缀的合约地址；只影响地址，不改变合约逻辑。
* 扫描在本地计算，不收平台费；条件越长，扫描时间越久。
* 找到结果后，把 salt / 地址填回对应的合约创建页面再部署。
* 条件太长扫不到时，缩短前缀/后缀或换一组条件再试。

## 常见问题

### Q: 靓号工具收费吗？

**A:** 免费，只消耗本地计算。

### Q: 前缀和后缀都能设吗？

**A:** 以页面支持的字段为准；条件越长，扫描越久。

### Q: 生成后怎么用？

**A:** 把 salt / 地址结果填回对应的合约创建页面。

### Q: 一定能扫到吗？

**A:** 条件越长越难，扫不到可以缩短前缀/后缀或换条件。
