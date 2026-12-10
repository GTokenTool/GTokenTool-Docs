---
description: GTokenTool 支援的 14 條 EVM 網路，以及哪些功能可以跨鏈使用
---

# 多鏈支援

GTokenTool 的建立頁和大部分工具都跟隨頁面頂部的網路切換：在 BNB Chain 上怎麼用，換到 Ethereum、Base、Arbitrum 等網路也是同一套操作。少數只在特定鏈開放的功能，下面單獨列出。

具體怎麼發幣、每一步怎麼操作，見 [標準代幣](../../chuang-jian-dai-bi/standard-token.md)。

## EVM 網路（14 條）

在頂部網路選單裡切換網路；位址列帶 `?chainId=` 也可以直接開啟對應網路。

| 網路 | chainId | 說明 |
| --- | --- | --- |
| BNB Chain（BSC） | 56 | BEP-20，發幣和絕大多數工具的主網路 |
| Ethereum | 1 | ERC-20 |
| Base | 8453 | Coinbase 的以太坊 L2 |
| Arbitrum One | 42161 | 以太坊 L2 |
| Polygon | 137 | EVM 網路 |
| opBNB | 204 | BNB Chain 的 L2 |
| Core | 1116 | EVM 相容 |
| X Layer（OKB 鏈） | 196 | OKX 的 EVM 網路 |
| Conflux eSpace | 1030 | Conflux 的 EVM 相容空間 |
| ApeChain | 33139 | EVM 網路 |
| Morph | 2818 | EVM 網路 |
| ARC | 5042 | EVM 網路 |
| Robinhood | 4663 | EVM 網路 |
| BNB Chain Testnet | 97 | 測試網，幣沒有實際價值 |

公共 Gas 用各鏈原生幣；平臺部署費按網路和代幣型別不同（標準代幣：BSC 0.05 BNB、ETH/Base/ARB 0.02 ETH、Core 1 CORE、X Layer 0.2 OKB、Conflux 200 CFX），其餘以建立頁顯示的為準。

## 哪些功能支援多鏈

跟隨頂部網路切換、換鏈後直接可用：

* 發幣與代幣管理（7 種代幣型別）
* 建池與流動性：V2 新增/移除流動性、建立流動性並買入
* 批次工具：批次傳送、多對多、批次 NFT、增加持幣地址、批次檢查餘額、批次歸集
* 鎖倉：代幣鎖、LP 鎖、鎖定記錄
* 錢包工具：批次生成、靚號錢包、餘額查詢、隱匿轉賬、資產遷移
* 鏈上工具：許可權管理、合約靚號、批次呼叫、銘刻、代幣快照、圖片上傳
* 官網、IDO、NFT、挖礦、打新

## 僅限 BNB Chain 的功能

* **V3 穩定池**：僅 BNB Chain 主網與測試網。
* **內盤與捆綁**：FOUR / Flap 的建立、捆綁買入與一鍵賣出，僅 BNB Chain 主網。
* **市值機器人、跟單交易**：機器人跟網路選單走、各鏈可用；**市值會員**只能在 BNB Chain 開通，開通後各鏈通用。

切錯鏈時頁面仍可瀏覽，但操作會被停用或提示切換。

## 常見問題

### Q: 為什麼有的功能切到其他鏈就不能用？

**A:** V3 穩定池和內盤與捆綁只在 BNB Chain 開放；市值會員需要在 BNB Chain 開通。其餘功能跟隨網路切換。

### Q: 換網路後費用一樣嗎？

**A:** 不一樣。平臺部署費按網路和代幣型別不同，鏈上 Gas 也各鏈不同，以頁面顯示和錢包確認頁為準。
