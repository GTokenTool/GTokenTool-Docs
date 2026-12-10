# 多籤錢包轉賬教程

多籤錢包的建立和匯入過程我們已經掌握，那麼使用多籤錢包進行轉賬操作需要哪些注意事項呢，下面帶大家一起了解多籤錢包轉賬的教程。

1、開啟TokenPocket多籤錢包，點選需要轉出的代幣，例如這裡的BNB。（NFT同樣也支援多籤轉賬等操作）

情況一：收款地址使用了多籤錢包地址，在這裡可以看到會有紅色文字提示轉入的為合約地址，請謹慎操作。

![](https://help.tokenpocket.pro/~gitbook/image?url=https%3A%2F%2F261497644-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F-MMF2k4MCaxErpZyah2d%252Fuploads%252FCz9MJAz452HslTTbKQ68%252F1%2520%25E6%258B%25B7%25E8%25B4%259D.png%3Falt%3Dmedia%26token%3D7e05ac83-83bc-4982-8110-2666e10bf5e1\&width=768\&dpr=4\&quality=100\&sign=9eca18d9\&sv=2)

情況二：使用普通地址作為收款地址，會看到【請勿向交易所地址轉賬】的提示。

![](https://help.tokenpocket.pro/~gitbook/image?url=https%3A%2F%2F261497644-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F-MMF2k4MCaxErpZyah2d%252Fuploads%252FXE0DMMTlXWKS8l1dJqhs%252F000.jpg%3Falt%3Dmedia%26token%3De28d52e7-4921-465d-83c0-8b8df53ac061\&width=768\&dpr=4\&quality=100\&sign=aefdc3e\&sv=2)

**在這裡需要說明的是，建立的多籤錢包地址如果作為收款地址，那麼可以正常的收到轉賬的資產；如果使用多籤錢包充值代幣到交易所地址，那麼就會導致無法到賬，這是因為交易所不支援合約地址直接充值，他們需要手工處理，所以這一點要特別注意。**

2、TokenPocket內建了合約地址檢測功能，所以在這裡還會看到一層安全提示內容，再確認安全後點擊【知曉並繼續】。接下來跳轉到了交易介面中，在這裡有一個【進階設定】它是使用者自定義nonce值的作用。

![](https://help.tokenpocket.pro/~gitbook/image?url=https%3A%2F%2F261497644-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F-MMF2k4MCaxErpZyah2d%252Fuploads%252FK9gbzUl2hYwUYaxNlk9w%252F2%2520%25E6%258B%25B7%25E8%25B4%259D.png%3Falt%3Dmedia%26token%3D8bf4a361-65d5-4b0f-905a-48f5cabea7e9\&width=768\&dpr=4\&quality=100\&sign=dc281c82\&sv=2)

小知識：nonce值就是記錄每次交易的順序，每發起一筆交易，nonce就會+1，而最終的執行順序需要按照nonce的順序進行例如：0 1 2 3 4的順序。

現在是多籤錢包第一個版本，所以暫時多籤佇列裡的訂單暫時無法刪除，這時如果已經建立了多個未執行的訂單，但是我們需要新建一個訂單並讓其先執行，那麼這裡會有兩種方法操作。

情況一：把多籤佇列中的訂單按照nonce低的先執行的順序都執行完畢；

情況二：用自定義nonce為0來進行建立和執行，當執行成功後所有nonce為0的多簽訂單便會從列表中消失。

![](https://help.tokenpocket.pro/~gitbook/image?url=https%3A%2F%2F261497644-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F-MMF2k4MCaxErpZyah2d%252Fuploads%252FBsk0e6xaMFNCAObCiXZ4%252F5%2520%25E6%258B%25B7%25E8%25B4%259D.png%3Falt%3Dmedia%26token%3Db0ce1bce-8895-4af4-a68f-5348e4566256\&width=768\&dpr=4\&quality=100\&sign=a31eca2f\&sv=2)

3、情景一：多籤管理地址未匯入錢包。

轉賬訂單確認後，點選【確認支付】會彈出選擇簽名錢包的提示，如果多籤管理地址全部都沒有匯入錢包，那麼會預設選擇【手工傳送】簽名的方式，點選確認後會跳轉到多籤詳情介面，這裡會根據自己設定的多籤簽名地址數量來分配待簽名的數量，點選【確認簽名】後可以分享給簽名管理地址進行簽名。

![](https://help.tokenpocket.pro/~gitbook/image?url=https%3A%2F%2F261497644-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F-MMF2k4MCaxErpZyah2d%252Fuploads%252FFLfDGJMEqYx0z01mB341%252F3%2520%25E6%258B%25B7%25E8%25B4%259D.png%3Falt%3Dmedia%26token%3D7e190a4e-c10f-4024-926e-b97c5c1d02a7\&width=768\&dpr=4\&quality=100\&sign=45e95dc4\&sv=2)

情景二：多籤管理地址匯入到錢包。

多籤錢包建立轉賬時，如果簽名管理地址匯入了錢包中，那麼會提供選擇簽名的地址，點選確認後會看到【多簽發起成功】的提示，只需要點選前往管理到多籤詳情介面進行剩餘簽名。

![](https://help.tokenpocket.pro/~gitbook/image?url=https%3A%2F%2F261497644-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F-MMF2k4MCaxErpZyah2d%252Fuploads%252FT3nDMJ5w0BOkPafROYZP%252F4%2520%25E6%258B%25B7%25E8%25B4%259D.png%3Falt%3Dmedia%26token%3De8d74a22-4a24-4363-b5ca-e5e156d02547\&width=768\&dpr=4\&quality=100\&sign=7c1ecec7\&sv=2)

因為已經使用簽名管理地址進行過確認，所以這裡看到的確認簽名其中之一已經完成了簽名，剩餘的簽名只需要點選確認錢包來呼叫匯入錢包中剩餘的簽名管理地址進行錢包即可。

![](https://help.tokenpocket.pro/~gitbook/image?url=https%3A%2F%2F261497644-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F-MMF2k4MCaxErpZyah2d%252Fuploads%252F3PqERDw71LaGK5b99tNt%252F6%2520%25E6%258B%25B7%25E8%25B4%259D.png%3Falt%3Dmedia%26token%3D43d2fd4d-dcd1-4e4c-aa99-2ba3cff33a1f\&width=768\&dpr=4\&quality=100\&sign=b748aa10\&sv=2)

情景三：多籤管理地址部分匯入錢包。

如果剩餘簽名地址未匯入錢包，就需要手工傳送方式進行簽名，利用多籤交易二維碼分享功能，通過微信、QQ等方式傳送給其他裝置或管理者通過錢包中的掃一掃載入多籤二維碼並完成簽名，然後在多籤詳情中可以看到完成簽名的提示，到這裡點選【執行】選單來進行最後的上鍊操作。

![](https://help.tokenpocket.pro/~gitbook/image?url=https%3A%2F%2F261497644-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F-MMF2k4MCaxErpZyah2d%252Fuploads%252F4BmtbvjZYJeW9y3O9eZQ%252F7%2520%25E6%258B%25B7%25E8%25B4%259D.png%3Falt%3Dmedia%26token%3D121625a4-a194-422f-a594-e407fdf05f44\&width=768\&dpr=4\&quality=100\&sign=a83d950f\&sv=2)

4、完成所有的簽名後，最後的上鍊過程中會呼叫錢包中已經匯入的bsc錢包列表任選一個有足夠Gas（礦工費）的地址進行上鍊費用的支付，同樣可以在交易詳情中來自定義Gas費用，點選確認支付並輸入密碼後即可完成多籤錢包轉賬的所有執行操作。

![](https://help.tokenpocket.pro/~gitbook/image?url=https%3A%2F%2F261497644-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F-MMF2k4MCaxErpZyah2d%252Fuploads%252FbWDxWm7VmmYbFXBzm7lm%252F8%2520%25E6%258B%25B7%25E8%25B4%259D.png%3Falt%3Dmedia%26token%3D019b5306-9a91-4d1a-8ad0-1702c0c66eb7\&width=768\&dpr=4\&quality=100\&sign=b8233d69\&sv=2)

小知識：

如果使用冷錢包進行簽名，那麼如何進行多籤的簽名？

按照上面的步驟分享二維碼後，使用冷錢包對應的觀察錢包的【掃一掃】功能識別後進行簽名，然後會生成一個二維碼，這時使用冷錢包進行掃碼識別，會在冷錢包裝置中生成另一個二維碼，再次使用觀察錢包進行識別後就可以完成最終的簽名操作。

如有不明白或者不清楚的地方，請加入官方電報群：[https://t.me/gtokentool](https://t.me/gtokentool)
