# SVMBNB一鍵發幣教程

[_<mark style="color:orange;">GTokenTool-SVMBNB工具集</mark>_](https://sol.gtokentool.com)

S鏈上近期熱度持續高升，很多使用者都想嘗試在 Solana 鏈上發行屬於自己的代幣，但是發幣需要了解相關程式碼邏輯，門檻較高。[GTokenTool](https://www.gtokentool.com)實現了視覺化的操作頁面，支援使用者在 Solana上輕鬆建立和管理代幣。本文將詳細介紹如何在 GTokenTool 上1分鐘建立您的專屬SOL發幣流程。

## Solana發幣影片演示

{% embed url="https://youtu.be/10d8ZWXfUro" %}

## Solana發幣準備事項

1.安裝好幻影（Phantom）錢包外掛，安裝教程（[https://docs.gtokentool.com/tw/solana/auxiliary-tutorial/phantom-wallet-installation](https://docs.gtokentool.com/tw/solana/auxiliary-tutorial/phantom-wallet-installation)）

2.錢包內最少準備0.13個SOL

3.準備好翻牆軟體（VPN/加速器），保證網路通暢

4.發幣Logo和相關資訊

5.手機Solana發幣也使用Phantom錢包或歐易web3錢包，不要用TP錢包，TP不能傳logo

## Solana發幣教程步驟

### 1.連線幻影錢包Phantom

開啟Solana發幣連結地址：[https://sol.gtokentool.com](https://sol.gtokentool.com) 點選連線錢包，並選擇你的節點。

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_18-41-37 (1).png" alt=""><figcaption></figcaption></figure>

點選"連線錢包"後會彈出錢包選擇頁面，點選幻影錢包（Phantom），即可連線錢包錢包裡面需要有0.03SOL用作支付。

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_18-45-31 (1).png" alt=""><figcaption></figcaption></figure>

連線後可以看到右上角顯示的錢包地址。

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_18-46-59 (1).png" alt=""><figcaption></figcaption></figure>

### 2.填寫Solana發幣相關資訊並上傳LOGO檔案

完成錢包連線之後，先選擇發幣模式，接下來就是填寫Solana發幣資訊，具體如下：

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_18-50-37 (1).png" alt=""><figcaption></figcaption></figure>

**代幣全稱：**&#x53D1;幣的名稱資訊（如GT），支援英文、中文以及中英文混合，最多32個字元。

**代幣簡稱：**&#x53D1;幣的簡稱資訊（如G），支援英文、中文以及中英文混合，最多10個字元。

**代幣精度：**&#x4EE3;幣精度定義了代幣可以分割到多小的單位。 SPL代幣的最大精度是9，常見的精度設定是6（實用代幣）和9（高精度應用），0精度通常用於NFT。可參考以下數值設定：

<figure><img src="https://docs.slerf.tools/~gitbook/image?url=https%3A%2F%2F4224157678-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F4xjUClsdH3VznI0Aws3J%252Fuploads%252F60ZDrvO0VnA1jOtAwlvi%252Fimage.png%3Falt%3Dmedia%26token%3D6ea135ca-037f-4519-8741-7e33c7a8f773&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=f0232ea0&#x26;sv=2" alt=""><figcaption></figcaption></figure>

**總供應量：**&#x53D1;幣的總供應量，當精度為9時，總供應量不能超過100億；當精度為8時，總供應量不能超過1000億，以此類推。

**Logo：**&#x53;olana發幣的頭像，可在錢包中顯示logo代幣圖片（上傳圖片大小最大不超過2M）。

### 3.新增選填內容

如果你想新增聯絡方式等，可以點選選填內容按鈕，展開選填內容模組。

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_18-52-19 (1).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_18-52-51 (1).png" alt=""><figcaption></figcaption></figure>

**官網：**&#x5B98;網連結地址。

**電報：**&#x7535;報（Telegram）連結地址。

**推特：**&#x63A8;特（Twitter）連結地址。

**Discord:** Discord連結地址。

**簡介：**&#x586B;寫你的代幣簡介。

**標籤：**&#x6700;多新增5個標籤，通過輸入後點擊"新增"按鈕來進行新增標籤，覺得不合適的標籤也可以刪除。

### 4.設定靚號（非必須）

如果您想要自定義代幣合約，建立靚號代幣。

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_19-05-37.png" alt=""><figcaption></figcaption></figure>

### 5.許可權設定（非必須）

代幣後設資料修改許可權、凍結許可權、鑄幣許可權設定。

* **後設資料更改權：**“放棄所有權”意味著您將無法修改令牌後設資料。
* **凍結權：**&#x5982;果您放棄凍結許可權，則意味著您將無法凍結持有者錢包中的代幣。
* **鑄幣權：**“放棄鑄幣權”對於讓投資者感到更加安全和作為代幣的成功是必要的。如果您放棄鑄幣權，則意味著您將無法鑄造更多代幣供應。

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_19-08-20.png" alt=""><figcaption></figcaption></figure>

### 6.使用jito（非必須）

當網路節點卡頓的時候，可以使用jito，可以大大提高發幣的成功率。

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_19-10-02.png" alt=""><figcaption></figcaption></figure>

### 7.點選"確認建立"，建立Solana發幣

確認資訊之後，點選"確認建立"按鈕，之後會跳出錢包提示，點選去"確認"支付費用，即可完成建立。

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_19-11-24.png" alt="" width="389"><figcaption></figcaption></figure>

### 8.檢視Solana發幣的資訊

建立成功後會彈出一個提示框提示建立成功，並展示你的發幣的地址。

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_19-13-20.png" alt=""><figcaption></figcaption></figure>

點選確認後會前往管理代幣列表，可以進行進一步的Solana發幣管理。

<figure><img src="../../.gitbook/assets/Snipaste_2025-03-08_19-14-57.png" alt=""><figcaption></figcaption></figure>

或者前往SOL區塊鏈瀏覽器（[https://solscan.io](https://solscan.io)）去檢視發幣資訊。

<figure><img src="../../.gitbook/assets/image (253).png" alt=""><figcaption></figcaption></figure>

此時，Solana發幣的流程就算是基本建立完成了，大家可以根據需求去做池子，然後就能交易了。

* Raydium加池教程：[https://docs.gtokentool.com/tw/solana/raydium-v2-jia-chi-zi-jiao-cheng](https://docs.gtokentool.com/tw/solana/raydium-v2-jia-chi-zi-jiao-cheng)
* Orca加池教程：[https://docs.gtokentool.com/tw/solana/orca-jia-chi-zi-jiao-cheng](https://docs.gtokentool.com/tw/solana/orca-jia-chi-zi-jiao-cheng)
* Meteora加池教程：[https://docs.gtokentool.com/tw/solana/meteora-jia-chi-zi-jiao-cheng](https://docs.gtokentool.com/tw/solana/meteora-jia-chi-zi-jiao-cheng)

推薦產品：

[<mark style="color:orange;">**建立 OpenBook 市場 ID**</mark>](https://sol.gtokentool.com/#/liquidityManagement)　　[<mark style="color:orange;">**建立流動性池**</mark>](https://sol.gtokentool.com/#/liquidityManagement/CreatePool)　　[<mark style="color:orange;">**批次轉賬**</mark>](https://sol.gtokentool.com/#/batchTool/batchTransfer/SOL)

## Solana發幣常見問題 FAQ

### Q: Solana發幣需要合約開源嗎？

**A:** 不需要。Solana上的代幣是通過官方釋出好的合約創建出來的賬戶，所有的SPL代幣用的都是一個合約。

### Q: 為什麼發幣之後錢包顯示未知代幣/不顯示logo?

**A:** Phantom錢包有時候資訊有延遲，需要一段時間才能顯示logo和代幣名稱等資訊。可以在Solana瀏覽器上搜索代幣資訊進行檢視。

### Q: 什麼情況下丟棄許可權？

**A:** 如果需要在 Raydium 新增的代幣需要放棄凍結和鑄幣許可權，後設資料修改許可權可以自行選擇丟棄，丟棄之後將不能修改後設資料資訊。

### Q: 上傳logo需要收費嗎？

**A:** 不需要，平臺採用的是IPFS儲存方案，免費上傳。

### Q: 如果你發現代幣Logo不見了,可能是由於代幣不符合要求

**A:** 要讓使用者看到Logo必須在coingecko或Birdeye.so上列出令牌。Phantom錢包會優先考慮效率和資源管理,因此並非所有代幣都會顯示其logo,尤其是如果代幣是新代幣，或TVL較低或資本化較低的話。

### Q: 代幣符號是什麼？

**A:** 代幣符號是代幣的簡短標識，通常由幾個大寫字母組成，例如 SOL 或 USDC。

### Q: 代幣精度是什麼，怎麼填寫？

**A:** 代幣精度定義了代幣可以分割到多小的單位。SPL代幣的最大精度是9，常見的精度設定是6（實用代幣）和9（高精度應用），0精度通常用於NFT。

### Q: 為什麼要放棄後設資料修改權？

**A:** 放棄後設資料修改權意味著一旦設定，代幣的基本屬性（如名稱、符號、影像等）將無法更改。這通常用於增強專案的透明度和信任，顯示專案方對代幣和其未來計劃的承諾。

### Q: 什麼是放棄凍結權？

**A:** 放棄凍結權表明建立者無法隨意凍結或解凍代幣，增強了代幣網路的去中心化特性和使用者對代幣的信任。

### Q: 什麼是放棄鑄幣權？

**A:** 放棄鑄幣權意味著一旦代幣發行完成，將無法增發新的代幣。這通常用於限制供應量，防止通貨膨脹，確保代幣的稀缺性和價值。

### Q: 如何保證我建立的代幣的安全？

**A:** GTokenTool 提供的代幣建立工具遵循 Solana 網路的標準安全實踐。確保您的私鑰安全，避免共享給不可信的第三方，是保護您代幣安全的關鍵。

### Q: 在 GTokenTool 上建立代幣需要多長時間？

**A:** 建立過程本身通常很快，只需要幾分鐘。一旦您提交了所有必需的資訊並支付了相關費用，代幣幾乎可以立即在 Solana 網路上生效。

### Q: 可以增發 Solana SPL 代幣嗎？

**A:** 可以，但需要您在建立代幣時保留增發許可權。如果您選擇放棄這一許可權，那麼將無法對該代幣進行後續增發。

### 🤝 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **💬 Telegram社群**：[點選加入官方群組](https://t.me/gtokentool)
* **🐦 Twitter (X)**：[關注我們獲取最新動態](https://x.com/gtokentool)
* **📚 官方文件**：[檢視 Gitbook 文件](https://docs.gtokentool.com/tw/)
* **💻 開原始碼**：[訪問 GitHub 倉庫](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **📺 影片教程**：[訂閱 YouTube 頻道](https://www.youtube.com/@GTokenTool)

> ⚠️ 風險提示與免責宣告
>
> GTokenTool 保留隨時全權酌情因任何理由修改、變更或取消此公告的權利，無需事先通知。
>
> 以上資訊內容僅供參考，GTokenTool 對本平臺上的任何虛擬資產、產品或促銷活動不做任何推薦或保證。虛擬資產的價格波動很大，投資交易虛擬資產將面臨巨大風險。**請謹慎投資。**
