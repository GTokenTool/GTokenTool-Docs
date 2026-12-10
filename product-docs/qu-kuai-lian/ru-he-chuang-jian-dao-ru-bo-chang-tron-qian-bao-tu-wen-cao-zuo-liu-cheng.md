# 如何建立、匯入波場TRON錢包？圖文操作流程

TRON（TRX）是一種流行的區塊鏈平臺，用於去中心化應用和智慧合約。TRON錢包用於儲存、傳送和接收TRX及其相關代幣。那麼，如何建立波場TRON錢包？下文[**GTokenTool**](https://www.gtokentool.com)將為大家手把手操作，教你快速建立TRON錢包！

## 如何建立TRON錢包？

1、開啟TokenPocket，首次使用點選\[我沒有錢包]，在列表中選擇\[波場]錢包並建立。

<figure><img src="../.gitbook/assets/2024911846258531.jpg" alt=""><figcaption></figcaption></figure>

2、建立方式分為三種，並且每個建立方式都有其特有的功能；點選\[建立錢包]，錢包名稱可以自定義，密碼最低8位，建議使用高強度的密碼組合，勾選使用者協議後點擊\[建立錢包]即可跳轉下一介面。

**冷錢包：**&#x7528;戶在離線裝置中建立或匯入使用，用來搭配相同地址的觀察錢包使用。

**觀察錢包：**&#x53EF;以使用任何的符合當前公鏈的地址匯入檢視資料，也可以配合冷錢包互動使用。

<figure><img src="../.gitbook/assets/2024911846258531 (1).jpg" alt=""><figcaption></figcaption></figure>

3、區塊鏈資產安全的核心就是私鑰、助記詞，私鑰可以在建立錢包後匯出備份。助記詞和私鑰一定要使用離線的方式備份和儲存，不要發生丟失和洩露。

備份助記詞介面底部有一個\[進階設定]這裡可以設定Passphrase。Passphrase是加強資產安全的一個附加功能，如果使用這種方式建立錢包，意味著你必須使用正確的助記詞+正確的Passphrase才可以匯入正確的錢包，從而管理鏈上的資產。丟失或匯入中使用錯誤任何一項都不能使用正確的地址。

<figure><img src="../.gitbook/assets/2024911846258531 (2).jpg" alt=""><figcaption></figcaption></figure>

4、TokenPocket提供助記詞備份和驗證功能，目的是對助記詞進行驗證保證備份助記詞的可靠性。助記詞請務必使用離線備份的方式儲存。完成助記詞驗證後即可建立錢包並完成Tron錢包的建立。

<figure><img src="../.gitbook/assets/2024911846258531 (3).jpg" alt=""><figcaption></figcaption></figure>

5、建立成功後可以先對錢包的功能進行熟悉，底部的\[發現]入口可以檢視和使用多種DApp工具。

<figure><img src="../.gitbook/assets/2024911846258531 (4).jpg" alt=""><figcaption></figcaption></figure>

## 如何匯入TRON錢包？

1、開啟TokenPocket APP，點選右上角，點選網路選擇介面中直接選擇波場網路。

<figure><img src="../.gitbook/assets/2024911846258531 (5).jpg" alt=""><figcaption></figcaption></figure>

2、匯入方式中支援多個選項，可以根據自己的實際需求使用。這裡使用助記詞匯入方式來展示，點選助記詞匯入後在\[匯入錢包]介面中可以切換私鑰選項，填入助記詞或私鑰並設定密碼後就可以匯入錢包使高階模式：可以選擇助記詞匯入型別以及Passphrase的填入。

<figure><img src="../.gitbook/assets/2024911846258531 (6).jpg" alt=""><figcaption></figcaption></figure>

3、助記詞語言可以選擇多種型別，根據實際情況填寫。Passphrase是在建立過程中設定的引數，必須使用正確的助記詞+正確的Passphrase才可以匯入正確的錢包和管理鏈上的資產。

<figure><img src="../.gitbook/assets/2024911846258531 (7).jpg" alt=""><figcaption></figcaption></figure>

## 如何建立波場多籤錢包？

**一些建議：**

閾值、管理地址、權重要認真檢查合理設定，一旦完成上鍊後是不可逆的操作；

新手穩妥起見許可權變更按照先active後owner的順序，當然這會消耗兩次的trx；

熟悉操作後，在許可權設定中將owner和active甚至新增的許可權等功能一併執行，這樣更加節約trx。

## 波場錢包許可權設定教程

1、開啟TokenPocket，點選藍色區域右上角【詳情】，開啟【許可權管理】選單。

<figure><img src="../.gitbook/assets/2024911846258531 (8).jpg" alt=""><figcaption></figcaption></figure>

2、許可權管理的介面主要分為三個大類，一類是owner許可權管理，包含了許可權替換和設定多籤， 二類是active 許可權管理，包含了許可權替換和設定多籤， 三類是增加一個active許可權，例如能量租賃的自動轉出能量的功能就是新增一個active並只授予關於能量的許可權來實現的。

2.1、點選owner的許可權設定可以看到【許可權名稱】是可以修改的，不過考慮到單獨的修改許可權名稱也需要花費100trx，所以這個極少有人會這麼設定。owner的許可權是完整許可權，具體的可以通過編輯許可權的【許可權】列表中檢視。

<figure><img src="../.gitbook/assets/2024911846258531 (9).jpg" alt=""><figcaption></figcaption></figure>

2.2、閾值（最少簽名權重和），就是管理地址的權重相加大於或等於閾值時才可以進行上鍊操作，其中閾值可設定的最大值是100；

設定管理錢包這裡預設是當前的地址，後面的1代表了當前的權重引數，後面的垃圾桶標誌表示可以刪除這個管理地址；新增管理錢包，可以通過自定義填入、錢包匯入、掃碼匯入的方式增加管理地址，增加後預設權重是1，根據實際的情況來進行設定。

owner許可權可以進行替換（單簽名）或者是設定多個管理地址（多簽名），如果設定多籤，建議合理的進行設定，例如2/3的設定方式，只需要2個管理地址進行簽名即可執行，即便是丟失一個管理地址，依然可以正常的使用。設定好owner許可權後點擊【儲存】就可以儲存設定的引數並返回到【編輯許可權】的初始介面。

<figure><img src="../.gitbook/assets/2021051314075948 (14).jpg" alt=""><figcaption></figcaption></figure>

2.3、active的許可權設定是同樣的操作，唯一不同之處是active可以靈活的設定【許可權】，只需要點選【編輯】功能，即可對執行的許可權進行設定，建議不熟悉的使用者不要貿然的刪減，不然會影響一些鏈上操作的執行。

同樣的active也可以直接替換許可權地址（單籤）也可以設定多個管理錢包(多簽名)，設定合理的閾值和管理地址及權重能更安全更靈活的管理資產。設定好active的引數後即可點選底部的【確認】儲存引數。

<figure><img src="../.gitbook/assets/2021051314075948 (15).jpg" alt=""><figcaption></figcaption></figure>

2.4、增加許可權功能只適用於active，其操作和上面的內容相同，這種功能使用的比較少，例如在TokenPocket的【能量租賃】服務中，可以增加active的自動執行能量出租的操作。

<figure><img src="../.gitbook/assets/2021051314075948 (16).jpg" alt=""><figcaption></figcaption></figure>

3、確認好owner和active等引數都設定完畢後，點選底部的【確定升級許可權】會彈出安全要點提示，重點要檢查自己設定的閾值、權重、管理地址是否正確和合理，點選【瞭解並繼續】後來到了最後的交易詳情的執行介面，在這裡依然可以在【升級詳情】中確認執行的內容是否完整和正確，核對後點擊【確定更改】並支付Gas（網路費）後就可以完成波場地址的許可權變更操作。

<figure><img src="../.gitbook/assets/2021051314075948 (17).jpg" alt=""><figcaption></figcaption></figure>

如有不明白或者不清楚的地方，請加入官方電報群：[https://t.me/gtokentool](https://t.me/gtokentool)
