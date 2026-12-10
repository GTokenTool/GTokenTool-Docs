---
description: 從官網安裝 MetaMask 小狐狸錢包，建立或匯入錢包，備份助記詞，並新增 BNB Chain 網路。
---

# 小狐狸 MetaMask 錢包安裝教程

MetaMask（小狐狸）是一款瀏覽器外掛錢包，支援 Chrome、Edge、Brave、Firefox，也有手機 App。私鑰和助記詞只儲存在你自己的裝置上，GTokenTool 不會也不能替你保管。

本文按桌面瀏覽器從頭安裝，裝好後新增 **BNB Chain** 網路；手機 App 的注意事項放在文末。

## 影片教程

{% embed url="https://youtu.be/LWRh4G8Bxkc" %}

## 準備事項

1. 一臺電腦，安裝 Chrome、Edge、Brave 或 Firefox 瀏覽器。
2. 10 分鐘左右時間，以及一個**離線**記錄助記詞的地方（紙筆即可）。
3. 一點 BNB 作為後續鏈上操作的 Gas（裝錢包本身不需要付費）。

{% hint style="warning" %}
只從官網 `metamask.io` 或瀏覽器的官方應用商店安裝。搜尋結果裡可能混入同名假外掛，安裝前認準釋出者 **metamask.io**。
{% endhint %}

## 操作步驟

### 1. 安裝瀏覽器擴充套件

開啟 [MetaMask 官網下載頁](https://metamask.io/download/)，選擇你的瀏覽器；也可以直接在 Chrome 應用商店搜尋 **MetaMask**。

認準小狐狸圖示和釋出者 `metamask.io`，點「Add to Chrome」→「新增擴充套件程式」，安裝完成後在瀏覽器工具欄把圖示固定住，方便下次開啟。

<figure><img src="../.gitbook/assets/1 (4).png" alt=""><figcaption><p>在 Chrome 應用商店搜尋 MetaMask，認準釋出者 metamask.io</p></figcaption></figure>

<figure><img src="../.gitbook/assets/2 (1).png" alt=""><figcaption><p>點「Add to Chrome」安裝擴充套件</p></figcaption></figure>

<figure><img src="../.gitbook/assets/3 (1).png" alt=""><figcaption><p>在瀏覽器彈窗裡點「新增擴充套件程式」</p></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (1).png" alt=""><figcaption><p>安裝完成後，把 MetaMask 圖示固定在工具欄</p></figcaption></figure>

### 2. 建立新錢包或匯入已有錢包

首次開啟 MetaMask，選擇：

* **建立新錢包**：生成一個全新的錢包，適合第一次使用。
* **匯入錢包**：已經有助記詞或私鑰時選這個，按提示輸入 12 個助記詞即可恢復原錢包。

建立新錢包時需要設定一個**登入密碼**。這個密碼只用於解鎖本機上的 MetaMask，不是助記詞，也不是鏈上密碼；忘記密碼可以用助記詞重新匯入。

### 3. 備份助記詞

建立錢包後，MetaMask 會顯示 12 個英文單詞，這就是**助記詞（Secret Recovery Phrase）**。它是錢包的唯一憑證：

* 按順序抄在紙上，放在只有你能拿到的地方；
* 不要截圖、不要存網盤、不要發到聊天工具裡；
* 任何人拿到這 12 個詞，都能轉走錢包裡的全部資產；
* 按提示依次點選單詞完成確認，再進入錢包首頁。

{% hint style="danger" %}
助記詞一旦丟失，錢包和資產無法找回；洩露則等於把錢包交給別人。GTokenTool 客服不會向你索要助記詞或私鑰。
{% endhint %}

### 4. 新增 BNB Chain 網路

MetaMask 預設顯示以太坊網路。點錢包頂部的網路選擇器，在列表裡找到 **Binance Smart Chain / BNB Chain**：

* 如果顯示「新增」，點它，再在錢包彈窗裡點「批准」；
* 如果已經啟用，直接選中即可。

新增成功後切到 BNB Chain，錢包地址不變，餘額單位會變成 BNB。

<figure><img src="../.gitbook/assets/5 (30).png" alt=""><figcaption><p>點錢包頂部的網路選擇器</p></figcaption></figure>

<figure><img src="../.gitbook/assets/6 (29).png" alt=""><figcaption><p>在列表裡找到 Binance Smart Chain，點「新增」</p></figcaption></figure>

<figure><img src="../.gitbook/assets/7 (22).png" alt=""><figcaption><p>在錢包彈窗裡核對網路資訊並點「批准」</p></figcaption></figure>

<figure><img src="../.gitbook/assets/8 (17).png" alt=""><figcaption><p>切到 Binance Smart Chain</p></figcaption></figure>

<figure><img src="../.gitbook/assets/9 (15).png" alt=""><figcaption><p>切換後地址不變，餘額顯示為 BNB</p></figcaption></figure>

{% hint style="info" %}
如果網路列表裡沒有 BNB Chain，可以點「新增自定義網路」，填寫：

* 網路名稱：BNB Chain
* RPC URL：`https://bsc-dataseed.binance.org/`
* Chain ID：`56`
* 貨幣符號：`BNB`
* 區塊瀏覽器：`https://bscscan.com`

儲存後切到該網路即可。
{% endhint %}

### 5. 手機 App（可選）

手機端在 App Store 或 Google Play 搜尋 **MetaMask**，認準發行方；也可以在官網下載頁掃碼。

手機和電腦可以共用同一個錢包：在手機上選「匯入錢包」，輸入同一組 12 個助記詞即可看到相同地址和資產。不要在別人的手機或不信任的裝置上匯入助記詞。

## 結果與注意事項

* 瀏覽器工具欄出現小狐狸圖示，網路已切到 **BNB Chain**，地址以 `0x` 開頭。
* 從交易所提 BNB 到這個地址時，網路要選 **BNB Chain（BEP-20）**，選錯網路資產可能不到賬。
* 助記詞只離線儲存；懷疑洩露時，立刻新建錢包並把資產轉過去。
* 安裝錢包免費，鏈上操作才需要 BNB 作為 Gas。

## 常見問題

### Q: 安裝後找不到小狐狸圖示？

**A:** 點瀏覽器右上角的擴充套件程式圖示，在列表裡找到 MetaMask，點旁邊的固定按鈕。也可以開啟 `chrome://extensions` 確認擴充套件已啟用。

### Q: 忘記登入密碼怎麼辦？

**A:** 登入密碼只用於本機解鎖。在 MetaMask 登入頁選擇「忘記密碼」，用助記詞重新匯入錢包並設定新密碼即可。

### Q: 助記詞丟了還能找回嗎？

**A:** 不能。助記詞是錢包的唯一憑證，MetaMask 和 GTokenTool 都無法找回。請務必在建立時離線備份。

### Q: 為什麼錢包裡顯示 0 BNB？

**A:** 新錢包沒有餘額是正常的。從交易所或別的錢包轉入 BNB 後才會顯示；轉賬時網路要選 BNB Chain。

### Q: 一定要新增 BNB Chain 嗎？

**A:** 使用 GTokenTool 的 BSC 工具時需要。新版 MetaMask 可能已經把 BNB Chain 放在網路列表裡，選中或點「新增」即可。

### Q: 電腦和手機是同一個錢包嗎？

**A:** 用同一組助記詞匯入，就是同一個錢包、同一個地址；不匯入則是兩個獨立錢包。

## 連線 GTokenTool <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
