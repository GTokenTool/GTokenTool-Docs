---
description: Runes協議，是在比特幣網路上基於UTXO特性發行同質化代幣的協議
---

# 什麼是符文？三分鐘帶你秒懂Runes

比特幣符文是存在於比特幣區塊鏈上的獨特的、可替代的代幣。它們旨在代表具有獨特特徵後設資料的可替代資產。由 Ordinals 協議的建立者 Casey Rodamor 提案，該方案被稱為Runes。

Runes 旨在為 Ordinals、ORC-20、BRC-20 和 Stamps 等現有代幣化協議提供一種使用者友好的、基於 UTXO 的替代方案。符文是比特幣網路上一種全新型別的可替代代幣。這些代幣在幾個方面與現有替代品不同。首先，符文原生於比特幣的未花費交易輸出（UTXO）模型。這最大限度地減少了「垃圾」UTXO 的產生，從而實現更負責任的 UTXO 管理和更小的鏈上足跡。比特幣區塊鏈被設計為一個最小且高效的分類賬，用於通過比特幣交易轉移價值。

在已有協議的背景下，每個協議都有其一系列挑戰，Runes 應運而生——在複雜的景觀中獨具簡潔之光。由 Ordinals 協議背後的創新者 Casey Rodamor 構想。

Runes 旨在解決許多先前協議（尤其是 BRC-20）的低效問題。 起源：這一切源自一篇粗糙的部落格文章勾勒出的概念，Rodamor 在提出 Runes 後七小時內便已上線，也證明了加密社群的靈活性。

符文的核心願望是修復 BRC-20 的缺陷。儘管 BRC-20 被廣泛採用，但由於其依賴銘文而導致的低效問題讓其頗受影響。這導致了執行基本操作時冗長的多步交易。相比之下，Runes 試圖簡化這個過程，簡化代幣操作並提高鏈上效率。

**其他協議的優缺點**

**BRC-20：**&#x56E0;其與銘文的關聯而聞名，其設計更多地受到流行技術的驅動，而非高效工程。結果是一個效率極低的協議，執行基本操作，從發行代幣到轉移代幣，需要多個交易。

**RGB：**&#x8FD9;一協議較為複雜，它在很大程度上依賴於鏈下資料，其開發一直跳票，並且應用範圍有限。

**Omni Layer：**&#x8FD9;個協議都引入了一些操作所需的原生代幣。雖然創新，但它們也帶來了額外的複雜性，並減少了採用範圍。

**Taproot Assets：**&#x8FD9;一協議雖然先進，但在很大程度上依賴於鏈下資料，在實施和使用者體驗方面可能遇到的障礙。

**Runes 發幣協議的一些細節**

**deploy：**&#x901A;過構造 op\_return 中帶有如下資訊的交易來實現符文的部署

<figure><img src="../.gitbook/assets/1 (27).png" alt=""><figcaption></figcaption></figure>

在 Deploy 交易中，可以在 op\_return 中同時帶有如下資訊來實現部署的同時專案方預留代幣

<figure><img src="../.gitbook/assets/2 (26).png" alt=""><figcaption></figcaption></figure>

**部署的符文有 3 種啟動方式：**

term 設定為 0，帶有 Edict，代表部署的符文全部在專案方手中

term 不為 0，不帶有 Edict，代表專案方不預留符文，在滿足 deadline 和 term 兩個約束條件時可以 fair mint

term 不為 0，帶有 Edict，代表專案方預留符文，在滿足 deadline 和 term 兩個約束條件時可以 fair mint

**Mint：**&#x6EE1;足約束條件下，只需要在 op\_return 中帶有如下資訊，即可實現 mint，mint 的數量在部署的時候已經進行了限定

<figure><img src="../.gitbook/assets/3 (22).png" alt=""><figcaption></figcaption></figure>

Transfer：輸入利用帶有符文的 utxo，然後利用 op\_return 帶有 Edict 資訊，指定轉賬到哪一個 utxo。

<figure><img src="../.gitbook/assets/4 (18).png" alt=""><figcaption></figcaption></figure>

目前許多符文專案方空投的條件一般都是持有龍頭runestone，rsic還有一些指定的nft和一些質押者錢包及指定銘文持有者。



如有不明白或者不清楚的地方，請加入官方電報群：[https://t.me/gtokentool](https://t.me/gtokentool)
