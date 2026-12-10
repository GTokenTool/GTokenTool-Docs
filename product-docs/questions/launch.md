---
description: 上 logo、加池、鎖倉、市值運營，以及上線後常見問題
---

# 上幣與流通

上 logo、加池、鎖倉、市值運營，以及上線後常見問題。詳細操作見各功能教程。

## 相關教程

- [流動性與建池](../evm/liquidity/README.md)
- [鎖](../evm/lock/README.md)
- [市值機器人](../evm/market/README.md)

代幣發行後需要流通才能產生價值，並非 “建立完成即結束”，後續的代幣管理、交易支援、問題排查，直接決定專案能否順暢執行 —— 這正是本部分的核心價值。

### 1. 發幣後代幣在什麼地方？

* 所有代幣會進入 “建立代幣時連線的錢包地址”。

### 2. 為什麼錢包裡沒有看到代幣？

* 有些錢包不會直接顯示代幣，需要通過自定義新增代幣的方式手動新增一下。

<figure><img src=".gitbook/assets/image (6) (1).png" alt=""><figcaption></figcaption></figure>

### 3. 發幣後如何才能開源？驗證合約程式碼？

* 不同區塊鏈對合約驗證要求不同：
* EVM 系鏈（BSC、ETH、Base 等），預設開源，無需操作；
* X Layer 區塊鏈需要您手動開源（[開源教程](https://docs.gtokentool.com/tw/fu-zhu-xin-xi/x-layer-dai-bi-kai-yuan-yan-zheng-jiao-cheng)）；
* Solana 鏈、Sui、Ton 鏈暫時無需開源；
* 波場鏈 TRON 需要手動開源（[開源教程](https://docs.gtokentool.com/tw/tron/dai-bi-kai-yuan)）。

### 4. 發幣後如何才能交易？

* 需要為代幣建立一個流動性資金池，代幣才能進行交易。不同區塊鏈、不同交易平臺，加池方式又有不同，可以詳細閱讀以下教程：
* [Solana 鏈 Raydium AMM 建立流動性（加池子）教程](https://docs.gtokentool.com/tw/solana/liquidity-management/raydium-amm-create-liquidity)
* [Solana 鏈 Raydium CPMM 建立流動性（加池子）教程](https://docs.gtokentool.com/tw/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Solana 鏈新增穩定幣（CLMM）流動性教程](https://docs.gtokentool.com/tw/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Solana 鏈 PumpSwap 建立流動性並買入教程](https://docs.gtokentool.com/tw/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Solana 鏈 Meteora DLMM 建立流動性教程](https://docs.gtokentool.com/tw/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [幣安鏈（BSC）建立流動性並100%提前買入教程](https://docs.gtokentool.com/tw/kun-bang-zhuan-qu/create-liquidity-and-buy)
* [Sui 鏈建立 Cetus 穩定池教程](https://docs.gtokentool.com/tw/sui/create-cetus-stable-pool)

### 5. 不加池子可以轉賬嗎？

* 可以，代幣間的轉賬功能並不依賴是否有資金池，隨時都能轉賬。

### 6. 為什麼代幣檢測到有高風險？

* 標準代幣是不會有任何風險的。許多風控或託管平臺基於合約許可權、資金池規模、持幣分佈等多種規則判斷風險，不同檢測平臺的檢測邏輯不一樣，複雜功能（如增發、黑名單）更容易被標記。例如，同一個代幣，OKX 檢測沒問題，幣安檢測就有問題。所以，如果大家比較在意風險的話，建議直接建立**標準代幣**就可以。

### 7. 為什麼代幣看不到頭像 Logo?

* 不同錢包、區塊鏈、平臺的顯示規則不同：
* **付費顯示：**&#x90E8;分平臺（如 Ave、TP 錢包）需付費才能顯示；
* **自動顯示：**&#x90E8;分平臺（如 OKX 錢包）可能會預設顯示 Solana 鏈頭像；
* **手動上傳：**&#x90E8;分割槽塊鏈（如 BSC、ETH）需手動上傳頭像，並提供官網、社交媒體等資料稽核；
* **資料接入：**&#x90E8;分平臺（如 PancakeSwap、Trust 錢包）會接入 CMC、CG 資料。
* 上頭像請找群管理員[@xuxugege](https://t.me/xuxugege)

<figure><img src=".gitbook/assets/image (7) (1).png" alt="" width="291"><figcaption></figcaption></figure>

### 8. 為什麼代幣沒有價格？

* 價格顯示由平臺決定：
* 支援顯示：建立資金池並交易後，Ave、Dextool、GMGN 等平臺可顯示價格；OKX 錢包可能顯示價格；
* 不支援顯示：TP 錢包等平臺需滿足 “高交易熱度、多持幣人數、大資金池” 才可能顯示，無統一標準。

### 9. 要為代幣制作官網、白皮書嗎？

* 建議製作（若資金、技術允許）。成熟的代幣專案需包含：官網、白皮書、Telegram 交流群、推特賬號、Medium 部落格、Discord。
* 進階建議：
* 聯絡審計公司獲取代幣審計報告；
* 申請 CMC（CoinMarketCap）收錄；
* 申請 CG（CoinGecko）收錄。

### 10. 我發的幣，可以與線下的產業、公司或者 APP 結合起來嗎？

* 具體得看結合的複雜度，總體來說不太可能。需要有專門的技術負責對接，同時代幣本身也要合規才行。

### 11. 我發的幣，可以在其他區塊鏈使用嗎？

* 從技術上來說，可以實現，但需要構建一個跨鏈橋。通過跨鏈橋將代幣從一條鏈跨到多個區塊鏈上。如果沒有跨鏈橋支援，那是不行的。

### 12. 我發幣後，沒有錢加池子、上頭像，可以先預售嗎？

* 可以，預售本身就是用你的代幣提前聚攏一部分資金，再通過這些資金去營銷宣傳代幣。
* [符文預售](https://www.gtokentool.com/createInscription)、[IDO 私募預售](https://www.gtokentool.com/idov2?chainId=56)。

### 13. 誰可以建立資金池？

* 理論上，任何有代幣的地址都可以建立，但一般來說是專案方自己建立。如果你啟用了“手動開啟交易”這個功能，那麼除了專案方，別人無法建立。

### 14. **我建立了資金池之後，使用者怎麼交易呢？在哪裡交易？**\* 一般來說，您在哪裡建立的，使用者去哪裡交易。比如，BSC 鏈的可以在 PancakeSwap交易。ETH 鏈的可以在 Uniswap 交易。Solana 鏈的可以在 Raydium 交易等等。

### 15. **代幣可以直接在OKX Web3錢包或者TP錢包的閃兌交易嗎？**\* 不一定，錢包使用的是聚合 DEX，僅支援符合其要求的代幣（例：TP 閃兌、Phantom 內建 Swap 對代幣有明確要求）。如果您的代幣無法在某些錢包交易，可以諮詢一下錢包客服。

### 16. **建立資金池需要投入多少資金？有沒有最低標準？**\* 首次建立流動性資金池時，並不存在一個全網統一的“最低門檻”——理論上你可以只放很少的錢。具體要放多少資金（如 USDT、BNB、ETH 等），完全取決於你的預算和專案目標，沒有強制標準。

### 17. **那我投入的資金多或者少，有什麼影響和區別嗎？**\* 總的來說，投入的資金越多，可交易的代幣數量就越多。

* 投入 100 USDT，使用者單次可買 100\~200 USDT 的代幣；
* 投入 10 USDT，使用者單次僅可買 10 USDT 的代幣。

### 18. 有沒有一種方式，投入資金少，但使用者可以買的多呢？

* 正常情況下，池子內需要有對等金額的 USDT，使用者才能買入。但這種模式，在穩定池也可以實現。
* 如果是 Solana 區塊鏈，可以通過[建立 CLMM 穩定池](https://docs.gtokentool.com/tw/solana/liquidity-management/raydium-clmm-create-liquidity)的方式。只需通過“單幣加池”的方式，新增您發行的土狗幣，無需 USDT 這種價值幣，也能讓使用者買入，這就實現了“小池子，大金額”的交易方式。

### 19. **建立資金池需要將代幣加完嗎？能不能預留？**\* 當然可以，假如您第一次建立流動性的時候，可以向流動性資金池內加入任意數量的代幣（不能超過代幣總量），無需全部進入流動性內。預留多少，完全憑自己的想法而定。

### 20. **池子裡面的幣會被買完嗎？買完了怎麼辦？**\* 從資金池的合約邏輯來看，“池子裡的幣被買完”的情況不會出現。池子裡的代幣會隨著買入減少，但價格會逐步升高。於是，池子裡的代幣無限趨近於0，代幣價格不斷上漲，趨近於無窮大。所以，池子代幣數量不會完全變成0，只是會慢慢減少。而且隨著代幣價格越來越高，能買到的代幣數量也會越來越少。如果想增加池子裡的代幣數量，可以通過增加流動性的方式實現。

* <mark style="color:blue;">重要提醒：</mark>不可直接向池子地址轉賬代幣，否則會導致資金池內 USDT 被掏空。

### 21. **投入資金池的錢能不能取回來？**\* 建立流動性池時，你會獲得一個 LP（流動性憑證）代幣，代表你在池中的份額。 只要你沒有銷燬這個 LP 代幣，就可以隨時將資金池內的代幣撤出。但具體能撤出多少，取決於當前池子內有多少幣。

### 22. **別人買我的代幣，錢去了哪裡？是直接到我的地址嗎？**\* 不是。別人購買你的代幣，是把錢放到資金池裡。然後資金池給他代幣。如果是賣幣，就是把幣放到資金池裡，資金池給他錢。所以，整個流程是依託於資金池執行的。如果你想獲得使用者買幣的錢，將資金池撤了就可以。

* 使用者買幣：將錢轉入資金池，資金池向用戶發放代幣；
* 使用者賣幣：將幣轉入資金池，資金池向用戶發放錢；
* 專案方收款：需撤出資金池才能獲得使用者買幣的資金。

### 23. **別人買我的代幣後，我能凍結讓他不能賣嗎？**\* 如果你發行的代幣擁有黑名單功能，就可以實現。但是這種功能具有較高的危險性，擁有該功能的代幣可能會被檢測為高風險代幣。

### 24. **代幣價格是怎麼定的？**\* 代幣初始價格，由第一次加池的比例決定。如果你加100 U和100個幣，那麼代幣的上線價格就是1 U。如果你加100 U和10000個幣，代幣的上線價格就是0.01 U，以此類推。

* 加 100 USDT + 100 個幣，初始價格 = 1 USDT / 個；
* 加 100 USDT + 10000 個幣，初始價格 = 0.01 USDT / 個。
* 價格漲跌只與買賣有關。當買盤大於賣盤，價格上漲，反之下跌。簡單來說，買的越多價格越漲，賣的越多價格越跌。

### 25. **那代幣價格能固定嗎？**\* 通過建立穩定池，可以讓代幣的價格在一個較小的範圍內波動，從而實現價格的相對穩定。

* [Solana 鏈建立 CLMM 穩定池教程](https://docs.gtokentool.com/tw/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Solana 鏈 Meteora DLMM 建立流動性教程](https://docs.gtokentool.com/tw/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [Sui 鏈建立 Cetus 穩定池教程](https://docs.gtokentool.com/tw/sui/create-cetus-stable-pool)

### 26. **聽說 Solana 建立資金池需要市場ID？是這樣嗎？**\* 不完全是這樣。Solana區塊鏈上面平臺提供六種資金池型別，分別是AMM、AMM V4、CPMM、CLMM、PumpSwap 和 DLMM 穩定池。這六個，僅 AMM 需要市場 ID（建立 AMM 前需先建立市場 ID，且需支付成本）如果你不想出這個費用，可以選擇其他型別建立，可以參考下面的教程：

* [Solana 鏈 Raydium AMM 建立流動性（加池子）教程](https://docs.gtokentool.com/tw/solana/liquidity-management/raydium-amm-create-liquidity)
* [Solana 鏈 Raydium CPMM 建立流動性（加池子）教程](https://docs.gtokentool.com/tw/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Solana 鏈新增穩定幣（CLMM）流動性教程](https://docs.gtokentool.com/tw/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Solana 鏈 PumpSwap 建立流動性並買入教程](https://docs.gtokentool.com/tw/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Solana 鏈 Meteora DLMM 建立流動性教程](https://docs.gtokentool.com/tw/solana/liquidity-management/meteora-dlmm-create-liquidity)

### 27. **那到底什麼是市場ID呢？**\* Openbook Market ID是一個獨特的ID，允許您的代幣在defi平臺上進行交易。通過這個ID，各大交易平臺可以識別到你的流動性，所以一個ID只能用來對應一個交易對（如USDT/SOL）。屬於歷史產品，非必需操作。

* [建立市場 ID 工具](https://sol.gtokentool.com/zh-CN/liquidityManagement/createMarket)、[建立市場 ID 教程](https://docs.gtokentool.com/tw/solana/liquidity-management/openbook-marketplace-id-creation)。

### 28. **為什麼我已經建立了資金池，但是交易代幣的時候還提示流動性不足？**\* 通常來說，流動性不足有兩個原因：

* DEX 不支援該流動性（例：OKX 錢包聚合 DEX 不支援部分池子）；
* 交易數量大於資金池內代幣數量，需增加流動性或降低交易金額。

### 29. 我建立的流動性是 BNB 交易對，可以用 USDT 購買嗎？

* 沒有問題，流動性資金池會自動將 USDT 換成 BNB 存在資金池裡面的，所以無需擔心，隨意兌換。
