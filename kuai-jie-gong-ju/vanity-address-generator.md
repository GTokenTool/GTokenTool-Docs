---
description: 合约靓号工具：扫 CREATE2 salt，让合约地址带指定前后缀，部署前查看结果
---

# 合约靓号工具

提示：请先安装小狐狸钱包插件，教程：[https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

## 准备事项

* 准备部署合约的钱包地址和工厂参数（以页面显示为准）。
* 想好要的地址前缀或后缀。
* 靓号扫描在本地计算，不收费。

## 操作步骤

### 1. 进入工具并连接钱包

打开 [合约靓号工具](https://gtokentool.com/tool/vanity?chainId=56)，连接钱包并确认网络。

<figure><img src="../.gitbook/assets/batch2-vanity-top.png" alt=""><figcaption><p>连接钱包后进入合约靓号工具</p></figcaption></figure>

### 2. 设置前后缀并扫描

填写想要的地址前缀或后缀，点开始扫描；扫描在本地计算，不收费。

<figure><img src="../.gitbook/assets/batch2-vanity-scan.png" alt=""><figcaption><p>undefined</p></figcaption></figure>

### 3. 复制 Bytecode 部署

扫到满意地址后复制页面给出的 Bytecode，到部署工具里使用（部署仍需付 Gas）。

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
