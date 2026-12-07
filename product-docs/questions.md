---
description: 如果你是第一次接觸「發幣」這個概念，請放輕鬆——看完這篇，你就能從「幣圈小白」變成「發幣專家」。
icon: circle-question
---

# 新人發幣100問：打破壁壘，避開坑

區塊鏈的世界看似複雜：各種術語、不同公鏈、費用機制、權限設置……

但其實，發幣這件事並不神秘。藉助像 **GTokenTool** 這樣的智能一鍵發幣平臺，你無需會代碼，也不用擔心安全與部署問題，只要幾分鐘，就能完成。

為幫新人打破資訊壁壘，我們整理了《新人發幣100問》：從基礎認知到實操細節，從風險規避到合規要點，逐一拆解核心問題。不管你是想摸清發幣邏輯，還是針對性解決難題，這份指引都能給你清晰答案。

## 一、基礎認知篇：先搞懂「是什麼」再動手

本板塊聚焦發幣的核心概念與底層邏輯，幫新人建立正確認知，避免因概念混淆踩坑。核心問題包括：

### 1. 我們常說的「發幣」具體指什麼？

* **發幣：**&#x5C31;是在某條區塊鏈上創建一個Token，這個代幣的名稱、數量全部由你來定義，你就是這個幣的創始人。

### 2. 新手適合在哪種鏈上發幣？

* **新手技術適配：**&#x4ECE;技術門檻、成本看，**幣安智能鏈（BSC）、Solana 鏈** 更適合新手試水，GTokenTool 支持多條主流鏈。

### 3. 如何才能發幣？

* 正常情況下，發幣需要一個程式設計師寫代碼，然後將代碼部署到區塊鏈上。如果你不會寫代碼，就可以藉助像 GTokenTool 這樣的一鍵發幣平臺來完成。只需支付少量的服務費用，即可建立代幣。

### 4. 發幣平臺有沒有後門？

* 發幣平臺賺的是服務費，即創建費用。每次建立代幣 GTokenTool 都會收取相應的費用。GTokenTool 的代碼都是開源的，本地化運行。若有擔憂，可自行審計合約代碼。

### 5. 發幣要支付多少服務費？

* 不同區塊鏈的發幣費用不一樣，通常以該鏈本身代幣支付。比如，在幣安鏈發幣，我們收取 BNB。在 Solana 鏈發幣，收取 SOL作為服務費。具體每條鏈的費用可以參考[費用文檔](https://docs.gtokentool.com/fu-wu-fei-yong)。

### 6. 發幣了之後能不能交易？

* 只要為代幣創建了流動性資金池（Liquidity Pool），就能交易。

### **7. 發的幣能不能上幣安、歐易？**

* 理論上不能，需要得到交易所的支持才可以。

### 8. 發的幣能不能顯示價格？

* 部分平臺支持顯示（如 Ave、GMGN、Dextool），部分平臺不支持，具體需諮詢對應平臺客服。

### 9. 發的幣，能不能看到代幣的頭像、簡介等？

* 不同平臺、錢包的規則不同 —— 部分可直接顯示，部分需付費顯示，部分不支持顯示。

### 10. 我創建的代幣能不能上GMGN、老鷹？

* 當然可以，只要創建流動性並完成交易，GMGN、Ave、Dextool、老鷹 DexScreener 等平臺均可查詢到代幣。

### 11. 我發的幣，風險監測是不是全綠？會不會高風險？

* 不同區塊鏈、不同代幣功能的風險各有不同。如果你特別在意風險這件事，那就不要創建功能代幣，可以創建標準代幣，風險檢測全綠。因為只要帶功能，就有可能有風險。

### 12. 什麼是內盤？這個和一鍵發幣有什麼不同？

<table><thead><tr><th width="101.99996948242188">類型</th><th>資金池要求</th><th>代幣歸屬</th><th>功能機制</th><th>項目方掌控權</th></tr></thead><tbody><tr><td>內盤發幣</td><td>無需創建資金池</td><td>需購買，無初始代幣</td><td>無任何功能</td><td>基本無掌控權</td></tr><tr><td>一鍵發幣</td><td>需手動創建資金池</td><td>全部進入自己錢包</td><td>可創建多功能</td><td>掌控權更大</td></tr></tbody></table>

* 內盤發幣：發幣後不需要創建資金池，但是手裡沒有幣，需要購買。而且內盤發幣沒有任何功能機制，項目方基本上沒有掌控權。
* 一鍵發幣：發幣後代幣全部進入自己的地址，但是需要手動創建資金池。項目方掌控權更大，可以創建不同功能的代幣。

目前 GTokenTool 除了支持[一鍵發幣](https://sol.gtokentool.com/zh-CN/Token/createToken)以外，還支持 [Pump 內盤發幣](https://sol.gtokentool.com/zh-CN/pump/bundle)以及 [LetsBonk 發幣](https://sol.gtokentool.com/zh-CN/LetsBonk/createToken)，並配備了多個捆綁交易工具，讓交易更加高效。

### 13. 發的幣權限在誰手裡？怎麼修改功能？

* 有些代幣有權限，有些沒有（例如標準代幣）。假設你創建的代幣擁有權限，那麼這個權限預設就是支付發幣費用的錢包地址。通過我們的控制臺或者權限管理工具，就可以使用這些權限，或者放棄權限。
* [Solana 管理代幣](https://sol.gtokentool.com/)、[BSC 多鏈代幣控制臺](https://www.gtokentool.com/managetokens)。

<figure><img src="/broken/files/6iMSlBn4yuiKW535unWS" alt=""><figcaption></figcaption></figure>

<figure><img src="/broken/files/tHpTSgFeXnSxKubENumZ" alt=""><figcaption></figcaption></figure>

### 14. 發幣要配備什麼錢包？

* **錢包(軟體/插件)：**&#x5982;果是電腦，需要安裝谷歌瀏覽器，以及錢包插件，我們推薦小狐狸插件、OKX Web3 錢包插件。如果是手機，我們推薦 OKX 錢包軟體、TP 錢包軟體、小狐狸錢包軟體等。
* **資產(代幣)：**&#x94B1;包軟體會生成錢包地址，錢包地址裡要有相關的資產，以支付發幣費用。例如你要在 BSC 鏈發幣，錢包裡至少得有0.05個 BNB。

## 二、技術實操篇：從0到1實現發幣落地

本板塊聚焦發幣的技術流程，從公鏈選擇到代幣部署，用通俗語言拆解技術環節。核心問題包括：

### 1. 基礎參數設置

* **全稱：**&#x5C31;是這個代幣的名稱，例如 Bitcoin / 比特幣這種，可以是中文、英文或者中英結合。
* **簡稱：**&#x5C31;是這個代幣的符號，例如 BTC、ETH 這種，可以是中文、英文或者中英結合。
* **總供應量：**&#x4EE3;幣的最大數量，建議在 10 億 - 100 億這個區間調整。（數量是一次性到帳，無法分批或者挖礦產出）
* **精度：**&#x4EE3;幣的最小分割單位，直接預設即可。
* **頭像：**&#x6709;些區塊鏈可以傳頭像，如 Solana。有些區塊鏈不能傳頭像，如 BSC。即便傳了頭像之後，也並不意味著會顯示出來。

### 2. 高級功能解讀

* **增加功能：**&#x53EF;以隨意增發代幣，使得代幣數量沒有上限。
* **黑名單功能：**&#x5F53;一個地址被加入到黑名單之後，這個地址將無法轉出或者賣出代幣。
* **白名單功能：**&#x5F53;一個地址被加入到白名單之後，這個地址擁有豁免權限，例如可以豁免稅率、豁免持倉限制等。
* **銷毀手續費：**&#x4EA4;易中指定額度的代幣將會被打入黑洞地址, 變相實現通縮機制。
* **營銷手續費：**&#x4EA4;易中指定額度的代幣將會自動轉入營銷錢包中, 用於項目方做其他營銷。
* **回流手續費：**&#x4EA4;易中指定額度的代幣將會自動添加到流動池內, 保證交易始終存在流動性。
* **持幣分紅手續費：**&#x4EA4;易中指定額度的代幣, 用來購買分紅代幣, 並發送給持有者
* **加池分紅手續費：**&#x4EA4;易中指定額度的代幣, 用來購買分紅代幣, 並發送給LP持有者
* **最大持幣量：**&#x4E00;個錢包地址最多可以持有多少代幣，防止 「巨鯨」 控盤。
* **推薦返利：**&#x7528;戶通過空投可綁定上下級關係，下級交易時，上級可獲得推薦費用 。推薦返利只能新增至3級；推薦返利稅單位為 %。
* **手動開啟交易：**&#x521B;建流動性資金池後，需要手動打開此功能，代幣才能進行交易，否則無法交易。
* **增加持幣地址：**&#x7528;戶交易時, 將會向隨機地址空投最小單位代幣以增加持幣地址，不得超過10個。
* **殺機器人：**&#x5F00;啟交易時，若檢測到短時間內買入的地址，會判定為 「機器人」 並拉黑，防止機器人衝盤。
* **標準代幣：**&#x6CA1;有任何功能/稅率/權限，就是一個純粹的代幣，風險檢測全綠。
* **持幣分紅：**&#x7528;戶持有代幣，即可獲得另外一種代幣的分紅（如 USDT、BNB 等）。
* **營銷回流代幣：**&#x8BE5;模式允許設置稅率自動添加流動性, 保證流動池永不枯竭. 還可以設置營銷稅率為項目方創造額外收益。
* **LP分紅代幣：**&#x6DFB;加流動性資金池成為LP的地址，可以額外獲得代幣獎勵（一般是 USDT 或者 BNB 等）。
* **持幣複利代幣：**&#x7528;戶持有代幣，即可自動複利增發，使得餘額越來越多（前幾種分紅來源於代幣交易，複利來源於代幣增發）。
* **NFT 分紅+ LP 分紅：**&#x8981;分紅的代幣(此代幣必須存在與選擇的交易對有相對應的池子，或者與底池一樣的代幣，U 池可分 U，BNB 池分 WBNB)。
* **黑洞分紅：**&#x7528;戶將代幣轉入到黑洞地址銷毀後，即可獲得分紅資格。
* **314協議：**&#x4E00;個不通過 Swap 也能實現交易的代幣合約。
* **符文：**&#x7528;戶將 BNB 或 ETH 轉入到預售地址進行 Mint，即可獲得代幣（項目啟動前期籌集資金的一種方式）。
* **底池燃燒：**&#x6D41;動性資金池內每隔一段時間都會燃燒一部分代幣，在池子內另一種代幣（如USDT 或 BNB）不變的情況下，代幣價格會自動上漲。
* **LP挖礦：**&#x7528;戶添加流動性池成為 LP 之後，會獲得挖礦獎勵。

### 3. 不同區塊鏈功能差異

* **EVM 系鏈（BSC、ETH、Base、X Layer 等）**
  * 優勢：功能最豐富，適合實現複雜合約邏輯；
  * 劣勢：成本與操作複雜度較高；
  * 特殊規則：通常不直接支持頭像顯示。
* **Solana 鏈**
  * 優勢：熱度高；可設置頭像；支持創建價格穩定的代幣；
  * 劣勢：功能簡單，僅標準代幣、手續費代幣 (Token2022)和持幣分紅三種機制；
  * 特殊規則：有黑名單、增發、更新代幣資料等功能。
* **Sui 鏈**
  * 優勢：可以設置頭像；支持創建價格穩定的代幣；
  * 劣勢：只有一種代幣，無法設置稅率；
  * 特殊規則：有黑名單、增發、更新代幣資料等功能。
* **TRON 波場鏈**
  * 優勢：可以設置並修改頭像、簡介等；
  * 劣勢：發幣費用高；功能單一，目前只有標準代幣和純手續費代幣；
  * 特殊規則：名稱為網址、仿幣、中文幣等容易被屏蔽。
* **TON 鏈**
  * 優勢：有頭像；
  * 劣勢：功能單一，只支持一種代幣類型；
  * 特殊規則：可以增發、更新代幣資料。

## 三、上幣與流通篇：讓代幣「活」起來

代幣發行後需要流通才能產生價值，並非 「創建完成即結束」，後續的代幣管理、交易支持、問題排查，直接決定項目能否順暢運行 —— 這正是本部分的核心價值。

### 1. 發幣後代幣在什麼地方？

* 所有代幣會進入 「建立代幣時連接的錢包地址」。

### 2. 為什麼錢包裡沒有看到代幣？

* 有些錢包不會直接顯示代幣，需要通過自定義添加代幣的方式手動添加一下。

<figure><img src="/broken/files/nSF9odGXJS6U5adPHRnb" alt=""><figcaption></figcaption></figure>

### 3. 發幣後如何才能開源？驗證合約代碼？

* 不同區塊鏈對合約驗證要求不同：
  * EVM 系鏈（BSC、ETH、Base 等），預設開源，無需操作；
  * X Layer 區塊鏈需要您手動開源（[開源教程](https://docs.gtokentool.com/fu-zhu-xin-xi/x-layer-dai-bi-kai-yuan-yan-zheng-jiao-cheng)）；
  * Solana 鏈、Sui、Ton 鏈暫時無需開源；
  * 波場鏈 TRON 需要手動開源（[開源教程](https://docs.gtokentool.com/tron/dai-bi-kai-yuan)）。

### 4. 發幣後如何才能交易？

* 需要為代幣創建一個流動性資金池，代幣才能進行交易。不同區塊鏈、不同交易平臺，加池方式又有不同，可以詳細閱讀以下教程：
  * [Solana 鏈 Raydium AMM 創建流動性（加池子）教程](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
  * [Solana 鏈 Raydium CPMM 創建流動性（加池子）教程](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
  * [Solana 鏈添加穩定幣（CLMM）流動性教程](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
  * [Solana 鏈 PumpSwap 創建流動性並買入教程](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
  * [Solana 鏈 Meteora DLMM 創建流動性教程](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
  * [幣安鏈（BSC）創建流動性並100%提前買入教程](https://docs.gtokentool.com/kun-bang-zhuan-qu/create-liquidity-and-buy)
  * [Sui 鏈創建 Cetus 穩定池教程](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 5. 不加池子可以轉帳嗎？

* 可以，代幣間的轉帳功能並不依賴是否有資金池，隨時都能轉帳。

### 6. 為什麼代幣檢測到有高風險？

* 標準代幣是不會有任何風險的。許多風控或託管平臺基於合約權限、資金池規模、持幣分布等多種規則判斷風險，不同檢測平臺的檢測邏輯不一樣，複雜功能（如增發、黑名單）更容易被標記。例如，同一個代幣，OKX 檢測沒問題，幣安檢測就有問題。所以，如果大家比較在意風險的話，建議直接創建**標準代幣**就可以。

### 7. 為什麼代幣看不到頭像 Logo?

*   不同錢包、區塊鏈、平臺的顯示規則不同：

    * **付費顯示：**&#x90E8;分平臺（如 Ave、TP 錢包）需付費才能顯示；
    * **自動顯示：**&#x90E8;分平臺（如 OKX 錢包）可能會預設顯示 Solana 鏈頭像；
    * **手動上傳：**&#x90E8;分區塊鏈（如 BSC、ETH）需手動上傳頭像，並提供官網、社交媒體等資料審核；
    * **資料接入：**&#x90E8;分平臺（如 PancakeSwap、Trust 錢包）會接入 CMC、CG 資料。
    * 上頭像請找群管理員[@xuxugege](https://t.me/xuxugege)

    <figure><img src="/broken/files/tSkpiV9BgcrxoNkUQE9V" alt="" width="291"><figcaption></figcaption></figure>

### 8. 為什麼代幣沒有價格？

* 價格顯示由平臺決定：
  * 支持顯示：創建資金池並交易後，Ave、Dextool、GMGN 等平臺可顯示價格；OKX 錢包可能顯示價格；
  * 不支持顯示：TP 錢包等平臺需滿足 「高交易熱度、多持幣人數、大資金池」 才可能顯示，無統一標準。

### 9. 要為代幣製作官網、白皮書嗎？

* 建議製作（若資金、技術允許）。成熟的代幣項目需包含：官網、白皮書、Telegram 交流群、推特帳號、Medium 博客、Discord。
* 進階建議：
  * 聯繫審計公司獲取代幣審計報告；
  * 申請 CMC（CoinMarketCap）收錄；
  * 申請 CG（CoinGecko）收錄。

### 10. 我發的幣，可以與線下的產業、公司或者 APP 結合起來嗎？

* 具體得看結合的複雜度，總體來說不太可能。需要有專門的技術負責對接，同時代幣本身也要合規才行。

### 11. 我發的幣，可以在其他區塊鏈使用嗎？

* 從技術上來說，可以實現，但需要構建一個跨鏈橋。通過跨鏈橋將代幣從一條鏈跨到多個區塊鏈上。如果沒有跨鏈橋支持，那是不行的。

### 12. 我發幣後，沒有錢加池子、上頭像，可以先預售嗎？

* 可以，預售本身就是用你的代幣提前聚攏一部分資金，再通過這些資金去營銷宣傳代幣。
* [符文預售](https://www.gtokentool.com/createInscription)、[IDO 私募預售](https://www.gtokentool.com/idov2?chainId=56)。

### 13. 誰可以創建資金池？

* 理論上，任何有代幣的地址都可以創建，但一般來說是項目方自己創建。如果你啟用了「手動開啟交易」這個功能，那麼除了項目方，別人無法創建。

### 14. **我創建了資金池之後，用戶怎麼交易呢？在哪裡交易？**

* 一般來說，您在哪裡創建的，用戶去哪裡交易。比如，BSC 鏈的可以在 PancakeSwap交易。ETH 鏈的可以在 Uniswap 交易。Solana 鏈的可以在 Raydium 交易等等。

### 15. **代幣可以直接在OKX Web3錢包或者TP錢包的閃兌交易嗎？**

* 不一定，錢包使用的是聚合 DEX，僅支持符合其要求的代幣（例：TP 閃兌、Phantom 內置 Swap 對代幣有明確要求）。如果您的代幣無法在某些錢包交易，可以諮詢一下錢包客服。

### 16. **創建資金池需要投入多少資金？有沒有最低標準？**

* 首次創建流動性資金池時，並不存在一個全網統一的「最低門檻」——理論上你可以只放很少的錢。具體要放多少資金（如 USDT、BNB、ETH 等），完全取決於你的預算和項目目標，沒有強制標準。

### 17. **那我投入的資金多或者少，有什麼影響和區別嗎？**

* 總的來說，投入的資金越多，可交易的代幣數量就越多。
  * 投入 100 USDT，用戶單次可買 100\~200 USDT 的代幣；
  * 投入 10 USDT，用戶單次僅可買 10 USDT 的代幣。

### 18. 有沒有一種方式，投入資金少，但用戶可以買的多呢？

* 正常情況下，池子內需要有對等金額的 USDT，用戶才能買入。但這種模式，在穩定池也可以實現。
* 如果是 Solana 區塊鏈，可以通過[創建 CLMM 穩定池](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)的方式。只需通過「單幣加池」的方式，添加您發行的土狗幣，無需 USDT 這種價值幣，也能讓用戶買入，這就實現了「小池子，大金額」的交易方式。

### 19. **創建資金池需要將代幣加完嗎？能不能預留？**

* 當然可以，假如您第一次創建流動性的時候，可以向流動性資金池內加入任意數量的代幣（不能超過代幣總量），無需全部進入流動性內。預留多少，完全憑自己的想法而定。

### 20. **池子裡面的幣會被買完嗎？買完了怎麼辦？**

* 從資金池的合約邏輯來看，「池子裡的幣被買完」的情況不會出現。池子裡的代幣會隨著買入減少，但價格會逐步升高。於是，池子裡的代幣無限趨近於0，代幣價格不斷上漲，趨近於無窮大。所以，池子代幣數量不會完全變成0，只是會慢慢減少。而且隨著代幣價格越來越高，能買到的代幣數量也會越來越少。如果想增加池子裡的代幣數量，可以通過增加流動性的方式實現。
* <mark style="color:blue;">重要提醒：</mark>不可直接向池子地址轉帳代幣，否則會導致資金池內 USDT 被掏空。

### 21. **投入資金池的錢能不能取回來？**

* 創建流動性池時，你會獲得一個 LP（流動性憑證）代幣，代表你在池中的份額。 只要你沒有銷毀這個 LP 代幣，就可以隨時將資金池內的代幣撤出。但具體能撤出多少，取決於當前池子內有多少幣。

### 22. **別人買我的代幣，錢去了哪裡？是直接到我的地址嗎？**

* 不是。別人購買你的代幣，是把錢放到資金池裡。然後資金池給他代幣。如果是賣幣，就是把幣放到資金池裡，資金池給他錢。所以，整個流程是依託於資金池運行的。如果你想獲得用戶買幣的錢，將資金池撤了就可以。
  * 用戶買幣：將錢轉入資金池，資金池向用戶發放代幣；
  * 用戶賣幣：將幣轉入資金池，資金池向用戶發放錢；
  * 項目方收款：需撤出資金池才能獲得用戶買幣的資金。

### 23. **別人買我的代幣後，我能凍結讓他不能賣嗎？**

* 如果你發行的代幣擁有黑名單功能，就可以實現。但是這種功能具有較高的危險性，擁有該功能的代幣可能會被檢測為高風險代幣。

### 24. **代幣價格是怎麼定的？**

* 代幣初始價格，由第一次加池的比例決定。如果你加100 U和100個幣，那麼代幣的上線價格就是1 U。如果你加100 U和10000個幣，代幣的上線價格就是0.01 U，以此類推。
  * 加 100 USDT + 100 個幣，初始價格 = 1 USDT / 個；
  * 加 100 USDT + 10000 個幣，初始價格 = 0.01 USDT / 個。
* 價格漲跌只與買賣有關。當買盤大於賣盤，價格上漲，反之下跌。簡單來說，買的越多價格越漲，賣的越多價格越跌。

### 25. **那代幣價格能固定嗎？**

* 通過創建穩定池，可以讓代幣的價格在一個較小的範圍內波動，從而實現價格的相對穩定。
  * [Solana 鏈創建 CLMM 穩定池教程](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
  * [Solana 鏈 Meteora DLMM 創建流動性教程](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
  * [Sui 鏈創建 Cetus 穩定池教程](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 26. **聽說 Solana 創建資金池需要市場ID？是這樣嗎？**

* 不完全是這樣。Solana區塊鏈上面平臺提供六種資金池類型，分別是AMM、AMM V4、CPMM、CLMM、PumpSwap 和 DLMM 穩定池。這六個，僅 AMM 需要市場 ID（創建 AMM 前需先創建市場 ID，且需支付成本）如果你不想出這個費用，可以選擇其他類型創建，可以參考下面的教程：
  * [Solana 鏈 Raydium AMM 創建流動性（加池子）教程](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
  * [Solana 鏈 Raydium CPMM 創建流動性（加池子）教程](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
  * [Solana 鏈添加穩定幣（CLMM）流動性教程](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
  * [Solana 鏈 PumpSwap 創建流動性並買入教程](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
  * [Solana 鏈 Meteora DLMM 創建流動性教程](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)

### 27. **那到底什麼是市場ID呢？**

* Openbook Market ID是一個獨特的ID，允許您的代幣在defi平臺上進行交易。通過這個ID，各大交易平臺可以識別到你的流動性，所以一個ID只能用來對應一個交易對（如USDT/SOL）。屬於歷史產品，非必需操作。
* [創建市場 ID 工具](https://sol.gtokentool.com/zh-CN/liquidityManagement/createMarket)、[創建市場 ID 教程](https://docs.gtokentool.com/solana/liquidity-management/openbook-marketplace-id-creation)。

### 28. **為什麼我已經創建了資金池，但是交易代幣的時候還提示流動性不足？**

* 通常來說，流動性不足有兩個原因：
  * DEX 不支持該流動性（例：OKX 錢包聚合 DEX 不支持部分池子）；
  * 交易數量大於資金池內代幣數量，需增加流動性或降低交易金額。

### 29. 我創建的流動性是 BNB 交易對，可以用 USDT 購買嗎？

* 沒有問題，流動性資金池會自動將 USDT 換成 BNB 存在資金池裡面的，所以無需擔心，隨意兌換。

## 四、常用工具篇：讓交易更絲滑

### 1. 批量工具

* Solana：[批量轉 SOL](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/SOL) 、[批量轉代幣](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/Token) 、[多對多轉帳](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer/ManyToManyTransfer)、[批量歸集](https://sol.gtokentool.com/zh-CN/batchTool/gather)
* BSC：[批量發送代幣](https://www.gtokentool.com/sendertoken)、[批量發送 NFT](https://www.gtokentool.com/sendernft)、[批量檢查錢包餘額](https://www.gtokentool.com/batchCheckBalance)、[批量歸集](https://robotv2.gtokentool.com/#/collect)、[批量生成錢包](https://robotv2.gtokentool.com/#/createwallet)、[批量上傳圖片](https://www.gtokentool.com/uploadImage)、[增加持幣地址](https://www.gtokentool.com/increaseAddr)

### 2. 市值機器人

* Solana: [Jup 市值](https://sol.gtokentool.com/zh-CN/market/jupMarket)、[Raydium 市值](https://sol.gtokentool.com/zh-CN/market/marketManagement)、[Pump 市值](https://sol.gtokentool.com/zh-CN/market/pumpMarket)
* [BSC 等多鏈通用市值](https://robotv2.gtokentool.com/#/marketbot)

## 連接 GTokenTool

* **Telegram 社群**：[加入官方群組](https://t.me/gtokentool)
* **Twitter (X)**：[關注最新動態](https://x.com/gtokentool)
* **官方文件**：[查看 GitBook 文件](https://docs.gtokentool.com/tw)
* **開源程式碼**：[前往 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **影片教學**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> **風險提示與免責聲明**
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊僅供參考，GTokenTool 對本平台上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
