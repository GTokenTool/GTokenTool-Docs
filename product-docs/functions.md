---
description: GTokenTool 把「發幣 → 加池 → 鎖倉 → 批次分發 → 市值運營」這條鏈上運營全流程，做成了現成工具：按鏈切換、即開即用。
---

# 功能總覽

### BNB Chain（www.gtokentool.com）

| 分類      | 功能             | 一句話                                                     | 入口                                                                        |
| ------- | -------------- | ------------------------------------------------------- | ------------------------------------------------------------------------- |
| 發幣      | 一鍵發幣           | 標準 / 黑洞分紅 / 營銷回流 / 持幣分紅 / 加池 LP / 持幣生息 / NFT 分紅，共 7 種類型 | [tokenfactory](https://www.gtokentool.com/tokenfactory)                   |
| 打新      | 建立打新（符文 / 銘文）  | 固定單價、銷燬空投與限購設定                                          | [createInscription](https://www.gtokentool.com/createInscription)         |
| 打新      | 打新             | 鏈上固定單價搶新幣，即時看單價、進度與每份數量                                 | [fwlist](https://www.gtokentool.com/fwlist)                               |
| 流動性     | 新增 / 撤除 V2 流動性 | 常規加池、撤池                                                 | [addliquidity](https://www.gtokentool.com/addliquidity)                   |
| 流動性     | 建立 V3 穩定池      | 單幣建 PancakeSwap V3 窄區間池                                 | [stableSwap](https://www.gtokentool.com/stableSwap)                       |
| 流動性     | 建池同時搶買         | 建池與首筆買入同區塊完成                                            | [createLiquidityAndBuy](https://www.gtokentool.com/createLiquidityAndBuy) |
| 內盤 / 交易 | 蝴蝶內盤（Flap）     | 內盤建立與批次買入                                               | [flap](https://www.gtokentool.com/flap)                                   |
| 內盤 / 交易 | Four 專區        | Four.meme 建立並捆綁買入                                       | [bundle](https://www.gtokentool.com/bundle)                               |
| 內盤 / 交易 | 一鍵賣出           | 多地址同區塊捆綁賣出，支援 FOUR / V2 / V3                            | [FourSell](https://www.gtokentool.com/FourSell)                           |
| 批次      | 批次轉賬 / 空投      | 一次給最多 200 個地址發幣                                         | [sendertoken](https://www.gtokentool.com/sendertoken)                     |
| 批次      | 批次歸集           | 把多個錢包的資產集中到一個地址                                         | [collection](https://www.gtokentool.com/collection)                       |
| 批次      | 批次傳送 NFT       | 一次轉出多個 NFT                                              | [sendernft](https://www.gtokentool.com/sendernft)                         |
| 鎖倉      | 代幣鎖倉           | 定期 / 線性鎖自己的幣                                            | [tokenlock](https://www.gtokentool.com/tokenlock)                         |
| 鎖倉      | LP 流動性鎖定       | 鎖池，證明不跑路                                                | [lplock](https://www.gtokentool.com/lplock)                               |
| 鎖倉      | 我的鎖定記錄         | 檢視自己的鎖定記錄                                               | [lockrecords](https://www.gtokentool.com/lockrecords)                     |
| 質押挖礦    | 建立質押挖礦         | 每日獎勵、鎖倉期與推薦返利                                           | [mining](https://www.gtokentool.com/mining)                               |
| 質押挖礦    | 質押挖礦列表         | 檢視質押代幣、獎勵與參與人數                                          | [miningList](https://www.gtokentool.com/miningList)                       |
| 質押挖礦    | 建立質押 NFT       | 把 NFT 挖礦與獎勵代幣結合                                         | [pledgeNFT](https://www.gtokentool.com/pledgeNFT)                         |
| 質押挖礦    | 質押 NFT 列表      | NFT 礦池的獎勵與參與人數                                          | [miningListnft](https://www.gtokentool.com/miningListnft)                 |
| 運營      | 市值管理（市值機器人）    | 自動做成交 / 市值，會員與推薦獎勵可查                                    | [bot](https://www.gtokentool.com/bot)                                     |
| 運營      | IDO 預售         | 設定時間、額度、匯率與推薦獎勵                                         | [idov2](https://www.gtokentool.com/idov2)                                 |
| 運營      | 增加持幣地址         | 通過機制讓持幣地址增長                                             | [increaseAddr](https://www.gtokentool.com/increaseAddr)                   |
| 錢包      | 錢包工具           | 批次生成、靚號錢包、批次查餘額、隱匿轉賬                                    | [wallet](https://www.gtokentool.com/wallet)                               |
| 資產      | 代幣管理           | 管理已發行的代幣                                                | [managetokens](https://www.gtokentool.com/managetokens)                   |
| 工具      | 建立 NFT         | 一鍵發 NFT                                                 | [nft](https://www.gtokentool.com/nft)                                     |
| 工具      | 合約靚號           | 生成好記的合約地址                                               | [tool/vanity](https://www.gtokentool.com/tool/vanity)                     |

### Solana（sol.gtokentool.com）

| 分類  | 功能                              | 一句話                            | 入口                                                                                                                          |
| --- | ------------------------------- | ------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| 發幣  | 一鍵發幣                            | 標準 / Token-2022 稅幣 / 持幣分紅      | [Token/createToken](https://sol.gtokentool.com/Token/createToken)                                                           |
| 發幣  | 克隆代幣                            | 復刻一個已有代幣                       | [Token/cloneToken](https://sol.gtokentool.com/Token/cloneToken)                                                             |
| 發幣  | 許可權管理                            | 增發、更新後設資料、許可權變更、凍結、銷燬、提取費用       | [Token/management](https://sol.gtokentool.com/Token/management)                                                             |
| 發幣  | 代幣快照 / 審計                       | 持幣快照、合約審計                      | [Token/Snapshot](https://sol.gtokentool.com/Token/Snapshot) · [Token/audit](https://sol.gtokentool.com/Token/audit)         |
| NFT | NFT 鑄造                          | 一鍵鑄造 NFT                       | [nft-mint](https://sol.gtokentool.com/nft-mint)                                                                             |
| 流動性 | 建池 / 撤池                         | 建立池子、單筆或批次撤池                   | [liquidityManagement](https://sol.gtokentool.com/liquidityManagement/CreatePool)                                            |
| 鎖倉  | 建立鎖倉                            | 代幣鎖倉                           | [locks/createLock](https://sol.gtokentool.com/locks/createLock)                                                             |
| 批次  | 批次轉賬 / 歸集                       | 批次傳送、批次歸集                      | [batchTransfer](https://sol.gtokentool.com/batchTool/batchTransfer) · [gather](https://sol.gtokentool.com/batchTool/gather) |
| 錢包  | 批次建錢包 / 靚號 / 資產遷移 / 中繼轉賬 / WSOL | 多號管理與資產遷移                      | [walletManagement](https://sol.gtokentool.com/walletManagement)                                                             |
| IDO | 預售                              | 發行與認購                          | [ido](https://sol.gtokentool.com/ido)                                                                                       |
| 運營  | 市值 / 定向買入 / 跟賣 / 自動凍結           | Raydium / Pump / Jup 等處做市與交易工具 | [market](https://sol.gtokentool.com/market)                                                                                 |
| 運營  | Pump 工具集                        | 捆綁買入 / 賣出 / 遷移買入 / 微交易 / 做市買單  | [pump](https://sol.gtokentool.com/pump)                                                                                     |

### 其他公鏈（簡要）

* **以太坊 / Arbitrum / Base / Core / OKB（X Layer）/ Polygon / CFX**：用主站同一套發幣與批次工具，頂部切換網路即可。發幣直達：[以太坊](https://www.gtokentool.com/tokenfactory?chainId=1) · [Arbitrum](https://www.gtokentool.com/tokenfactory?chainId=42161) · [Base](https://www.gtokentool.com/tokenfactory?chainId=8453) · [Core](https://www.gtokentool.com/tokenfactory?chainId=1116) · [OKB（X Layer）](https://www.gtokentool.com/tokenfactory?chainId=196) · [Polygon](https://www.gtokentool.com/tokenfactory?chainId=137) · [CFX](https://www.gtokentool.com/tokenfactory?chainId=1030)&#x20;
* **TRON**（[tron.gtokentool.com](https://tron.gtokentool.com)）：[發幣（含原始碼開源）](https://tron.gtokentool.com/createToken) · [批次傳送](https://tron.gtokentool.com/batchSender) · [批次歸集](https://tron.gtokentool.com/collect) · [能量租賃](https://tron.gtokentool.com/energy)
* **TON**（[ton.gtokentool.com](https://ton.gtokentool.com)）：[發幣](https://ton.gtokentool.com/create) · [多簽發送](https://ton.gtokentool.com/send?tab=0) · [批次建錢包](https://ton.gtokentool.com/send?tab=2) · [批次歸集](https://ton.gtokentool.com/collection) · [流動性](https://ton.gtokentool.com/fluidity/create)
* **SUI**（[sui.gtokentool.com](https://sui.gtokentool.com)）：[發幣](https://sui.gtokentool.com/Token/createToken) · [增發](https://sui.gtokentool.com/Token/mint) · [許可權管理 / 棄權](https://sui.gtokentool.com/Token/management) · [燃燒](https://sui.gtokentool.com/Token/burn) · [拉黑 / 凍結](https://sui.gtokentool.com/Token/block) · [批次轉賬](https://sui.gtokentool.com/batchTool/batchTransfer) · [建池與 LP](https://sui.gtokentool.com/LiquidityManagement/createPool) · [市值機器人](https://sui.gtokentool.com/market)

### 鏈支援限制

* 主站的**玩法類工具（Flap 內盤、Four 專區、同區塊買 / 賣、市值管理、IDO、打新、挖礦等）僅在 BNB Chain 主網**提供；不支援的鏈可瀏覽，但操作按鈕會停用並提示切換。
* Solana 有**獨立的**市值 / Pump 工具集，與 BNB 那套各自獨立。
* 任意工具可用 `?chainId=` 直達指定 EVM 鏈，例如 `?chainId=56`（BNB）、`?chainId=8453`（Base）。

### 費用

見 [服務費用](https://docs.gtokentool.com/tw/fu-wu-fei-yong) 頁，實際以平臺即時顯示為準。

### 從哪開始

* BNB 發幣 → [tokenfactory](https://www.gtokentool.com/tokenfactory)
* Solana 發幣 → [Token/createToken](https://sol.gtokentool.com/Token/createToken)
* 已發幣要開盤 → [新增流動性](https://www.gtokentool.com/addliquidity)（BNB）· [建池](https://sol.gtokentool.com/liquidityManagement/CreatePool)（Solana）
