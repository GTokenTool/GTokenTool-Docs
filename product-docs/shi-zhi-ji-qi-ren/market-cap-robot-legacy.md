---
description: 市值機器人（老版）：舊版介面與流程
---

# 市值機器人（老版）

> 這是市值機器人老版教程。新版已上線，介面和功能見 [市值機器人](market-cap-robot.md)。

## 市值機器人影片教程

{% embed url="https://www.youtube.com/watch?v=vPbpNPzt8qs" %}

## 市值機器人支援以下鏈及Swap

* ETH: Uniswap V2、Uniswap V3
* BSC: PancakeSwap V2、PancakeSwap V3、PancakeSwap V4(CLAMM)、FOUR、Flap
* ARB: Uniswap V2、Uniswap V3
* BASE: Uniswap V2、Uniswap V3
* Polygon: QuickSwap V2、Uniswap V2、Uniswap V3
* X Layer: PotatoSwap V2
* Robinhood: Uniswap V2、Uniswap V3、Flap

## 市值機器人具體操作流程

### 1. 連線錢包

市值機器人：[https://robotv2.gtokentool.com/#/marketbot](https://robotv2.gtokentool.com/#/marketbot)

進入市值機器人頁面，點選右上角連線錢包（選擇小狐狸錢包），然後選擇公鏈，我用 BSC 測試網演示。注意連線錢包內的網路要與選擇的公鏈一致，以免出現不必要的損失。

<mark style="color:purple;">非會員費用：0.0001 BNB/ 筆交易，不同鏈收費不同，以實際標註為準。</mark>點選”`解鎖會員權益`“可跳轉至會員開通頁面。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_15-55-01.png" alt=""><figcaption><p>連線錢包</p></figcaption></figure>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_15-56-14.png" alt=""><figcaption><p>選擇公鏈</p></figcaption></figure>

### 2. 基礎配置

選擇交易所，輸入代幣地址，並選擇或輸入對應的池子型別。選擇 PancakeSwap V3 還需要選擇對應的池子費用級別。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-01-29.png" alt=""><figcaption><p>配置代幣資訊</p></figcaption></figure>

配置好後，點選“`查池子`”，確認池子資訊是否正確。若查池子失敗，請檢查池子資訊是否有誤。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-04-32.png" alt=""><figcaption><p>查池子</p></figcaption></figure>

### 3. 選擇交易模式並配置引數

這裡有四種模式可以選擇：拉盤、砸盤、刷交易量、高拋低吸。

#### 拉盤模式：

* **買入計算方式：**&#x91D1;額、數量（兩邊輸入一樣數值就是固定值）
* **時間間隔：**&#x9ED8;認 8\~15 秒，可自行修改
* **滑點：**&#x5FC5;填，根據自己的需求設定
* **進階設定：**&#x975E;必填
* **錢包使用方式：**&#x987A;序、隨機
* **目標價格：**&#x8FBE;到目標價格時停止程式（<mark style="color:purple;">拉盤模式目標價格必須大於當前價格</mark>）
* **gasLimit**_**gasPrice**_**錢包同時交易：**&#x591A;錢包同時買入賣出（<mark style="color:purple;">拉盤模式只支援一鍵買入，買入計算方式必須選擇金額</mark>），可設定執行次數（預設一次）

若使用錢包同時交易，需先點選”`授權`“，再點選“`一鍵買入`”。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-28-52.png" alt=""><figcaption><p>拉盤模式引數配置</p></figcaption></figure>

#### 砸盤模式 ：

* **賣出計算方式：**&#x767E;分比、金額、數量（兩邊輸入一樣數值就是固定值）
* **時間間隔：**&#x9ED8;認 8\~15 秒，可自行修改
* **滑點：**&#x5FC5;填，根據自己的需求設定
* **進階設定：**&#x975E;必填
* **錢包使用方式：**&#x987A;序、隨機
* **目標價格：**&#x8FBE;到目標價格時停止程式（<mark style="color:purple;">砸盤模式目標價格必須小於當前價格</mark>）
* **gasLimit**_**gasPrice**_**錢包同時交易：**&#x591A;錢包同時買入賣出（<mark style="color:purple;">砸盤模式只支援一鍵賣出，賣出計算方式必須選擇數量或百分比</mark>），可設定執行次數（預設一次）

若使用錢包同時交易，需先點選”`授權`“，再點選“`一鍵賣出`”。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-36-20.png" alt=""><figcaption><p>砸盤模式引數配置</p></figcaption></figure>

#### 刷交易量模式：

* **買入機率：**&#x8F93;入後賣出機率自動算出（買入機率為40%，賣出機率就是60%）
* **買入計算方式：**&#x91D1;額、數量（兩邊輸入一樣數值就是固定值）
* **賣出計算方式：**&#x767E;分比、金額、數量（兩邊輸入一樣數值就是固定值）
* **時間間隔：**&#x9ED8;認 8\~15 秒，可自行修改
* **最低價格：**&#x5728;執行過程中，當前價格比最低價格低，停止執行，預設是0（非必填）
* **最高價格：**&#x5728;執行過程中，當前價格比最高價格高，停止執行，預設無窮大（非必填）
* **滑點：**&#x5FC5;填，根據自己的需求設定
* **進階設定：**&#x975E;必填
* **錢包使用方式：**&#x987A;序、隨機
* **gasLimit**_**gasPrice**_**錢包同時交易：**&#x591A;錢包同時買入賣出（<mark style="color:purple;">刷交易量模式不支援</mark>），可設定執行次數（預設一次）

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_16-45-58.png" alt=""><figcaption><p>刷交易量模式引數配置</p></figcaption></figure>

#### 高拋低吸模式：

* **買入計算方式：**&#x91D1;額、數量（兩邊輸入一樣數值就是固定值）
* **賣出計算方式：**&#x767E;分比、金額、數量（兩邊輸入一樣數值就是固定值）
* **時間間隔：**&#x9ED8;認 8\~15 秒，可自行修改
* **最低價格：**&#x4F4E;於某個價格開始吸貨買入，用於市值管理價格托底
* **最高價格：**&#x9AD8;於某個價格開始拋售，用於市值管理最高價格限制
* **滑點：**&#x5FC5;填，根據自己的需求設定
* **進階設定：**&#x975E;必填
* **錢包使用方式：**&#x987A;序、隨機
* **gasLimit**_**gasPrice**_**錢包同時交易：**&#x591A;錢包同時買入賣出（<mark style="color:purple;">高拋低吸模式不支援</mark>），可設定執行次數（預設一次）

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-07-57.png" alt=""><figcaption><p>高拋低吸模式引數配置</p></figcaption></figure>

### 4. 匯入錢包

點選“`匯入錢包`”，輸入錢包私鑰，點選“`匯入`”。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-12-47.png" alt=""><figcaption><p>匯入錢包</p></figcaption></figure>

匯入成功後，下方會顯示錢包餘額、底池代幣餘額以及代幣餘額。若沒有顯示，點選“重新整理”獲取最近錢包餘額。<mark style="color:purple;">建議每次交易之前重新整理一次，以免因餘額不足導致交易失敗。</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-16-03.png" alt=""><figcaption><p>匯入錢包成功</p></figcaption></figure>

### 5. 開始交易

點選“`開始`”，開始執行交易。沒有設定目標價格或者開啟錢包同時交易，需要自己手動點選“`停止`”去停止交易。交易成功後，會顯示交易雜湊。點選雜湊可以跳轉到對應的區塊鏈瀏覽器，檢視具體的交易情況。

#### 拉盤模式：

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-23-16.png" alt=""><figcaption><p>拉盤模式交易日誌</p></figcaption></figure>

點選“`重新整理`”，可以檢視是否買入成功。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-29-57.png" alt=""><figcaption><p>拉盤模式交易結果</p></figcaption></figure>

#### 砸盤模式：

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-31-34.png" alt=""><figcaption><p>砸盤模式交易日誌</p></figcaption></figure>

點選“`重新整理`”，可以檢視是否賣出成功。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-32-22.png" alt=""><figcaption><p>砸盤模式交易結果</p></figcaption></figure>

#### 刷交易量模式：

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-52-06.png" alt=""><figcaption><p>刷交易量模式交易日誌</p></figcaption></figure>

點選“`重新整理`”，可以檢視是否交易成功。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-41-33.png" alt=""><figcaption><p>刷交易量模式交易結果</p></figcaption></figure>

#### 高拋低吸模式：

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-42.png" alt=""><figcaption><p>高拋低吸模式交易日誌</p></figcaption></figure>

點選“`重新整理`”，可以檢視是否交易成功。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_18-56-57.png" alt=""><figcaption><p>高拋低吸模式交易結果</p></figcaption></figure>

### 6. 其他功能

#### 生成錢包：

點選“`生成錢包`”，輸入生成錢包數量，點選“`確定`”。<mark style="color:purple;">注意：生成錢包會覆蓋已存在的錢包，並無法找回。請務必儲存好已存在的錢包私鑰。</mark><mark style="color:purple;background-color:purple;">免費使用。</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-00-32.png" alt=""><figcaption><p>生成錢包</p></figcaption></figure>

生成成功後，點選“`匯出私鑰`"。<mark style="color:purple;">請務必確認錢包資訊是否下載完整，以免造成不必要的損失。</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-08-04.png" alt=""><figcaption><p>匯出私鑰</p></figcaption></figure>

#### 轉賬：

點選對應代幣邊上的`轉賬`按鈕，可以連線錢包內的代幣轉給每個錢包。<mark style="color:purple;">每次轉賬費用0.02 BNB，由連線錢包支付，會員減半。</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-10-37.png" alt=""><figcaption><p>批次轉賬</p></figcaption></figure>

轉賬成功後會彈出成功提示，也可以點選”`重新整理`“檢視轉賬情況。

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-15-05.png" alt=""><figcaption><p>批次轉賬成功</p></figcaption></figure>

#### 單錢包賣出：

點選對應錢包後的`賣出`按鈕，可以單獨賣出錢包內的所有代幣。<mark style="color:purple;">費用與砸盤模式一致，</mark><mark style="color:purple;background-color:purple;">會員免費。</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-17-41.png" alt=""><figcaption><p>單錢包賣出</p></figcaption></figure>

#### 一鍵清倉：

點選”`一鍵清倉`“，可以賣出所有錢包內的代幣。<mark style="color:purple;">費用與砸盤模式一致，</mark><mark style="color:purple;background-color:purple;">會員免費。</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-20-45.png" alt=""><figcaption><p>一鍵清倉</p></figcaption></figure>

#### 歸集：

點選對應代幣邊上的歸集按鈕，可以將所有錢包內的代幣歸集到指定錢包。<mark style="color:purple;background-color:purple;">免費使用。</mark>

<figure><img src="../.gitbook/assets/Snipaste_2025-11-19_19-23-01.png" alt=""><figcaption><p>批次歸集</p></figcaption></figure>

## 常見問題 FAQ

### Q: 批次買入/賣出的錢包，會被識別為夾子或者機器人嗎？

**A:** 不會，夾子以及機器人利用的是搶跑區塊的原理，很容易判斷。而市值管理系統的所有買賣都是正常的交易，不會被識別為機器人。

### Q: 平臺會拿到你的私鑰嗎？

**A:** 絕對不可能，你的私鑰不會儲存在平臺上，所有操作都是基於前端執行的，請放心使用。

### Q: 最多可以匯入多少錢包？

**A:** 為了確保操作的穩定性和流暢性，一次性匯入的錢包數量最好低於100個。

### Q: 不同鏈轉賬費用（會員減半）?

**A:** 不同公鏈轉賬費用不同，以頁面標註為準。

* Ethereum: 0.002 ETH
* BSC: 0.02 BNB
* Arbitrum: 0.002 ETH
* Base: 0.002 BSAE
* Polygon: 0 POL
* X Layer: 0.05 OKB
* Robinhood: 0.002 ETH

### Q: 不同鏈非會員費用？

**A:** 不同公鏈非會員費用不同，以頁面標註為準。

* Ethereum: 0.00003 ETH
* BSC: 0.0001 BNB
* Arbitrum: 0.00003 ETH
* Base: 0.00003 BSAE
* Polygon: 0.2 POL
* X Layer: 0.001 OKB
* Robinhood: 0.00003 ETH

### Q: 有哪些常見報錯？

* 有Gas但底池代幣不足

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-08-38.png" alt=""><figcaption></figcaption></figure>

* 底池代幣充足但Gas不足

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-13-20.png" alt=""><figcaption></figcaption></figure>

* Gas 和底池代幣均不足

<figure><img src="../.gitbook/assets/Snipaste_2025-11-24_10-10-19.png" alt=""><figcaption></figcaption></figure>

### 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **官方文件**：[檢視 Gitbook 文件](https://docs.gtokentool.com/tw/)
* **開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> 風險提示與免責宣告
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
