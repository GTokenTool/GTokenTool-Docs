# 多籤錢包建立教程

## 什麼是多籤錢包： <a href="#shen-me-shi-duo-qian-qian-bao" id="shen-me-shi-duo-qian-qian-bao"></a>

與多籤錢包對應的是單籤錢包，我們要往區塊鏈上傳送一筆轉賬操作，需要用錢包生成一個簽名，我們自己簽好名把交易傳送出去，這就是典型的單籤錢包，也是我們平時常用的錢包。

多籤錢包，顧名思義，就是需要多個人去簽名執行某個操作的錢包。使用多籤錢包進行轉賬，往往需要 >= 1 個人去簽名傳送交易，轉賬操作才可以完成。使用多籤錢包時，我們可以指定 m/n 的簽名模式，就是 n 個人裡面有 m 個人簽名即可完成操作。比如 2/3 簽名模式，就是 3 個人裡面有兩個人簽名就可以。

ETH/ERC20 (包括 BSC/BEP20 等EVM鏈）的多籤採用輕量智慧合約（smart contract）方式。

## **適用場景：**

1\. 用於需要多人管理資產，避免資產被個人挪用；

2\. 通過多籤對資產進行多地址簽名管理，增強資產安全性；

3.其他安全應用場景。

## 多籤錢包建立： <a href="#duo-qian-qian-bao-chuang-jian" id="duo-qian-qian-bao-chuang-jian"></a>

1、開啟TokenPocket，首次使用點選【我沒有錢包】，選擇【多籤錢包】進行建立。已經使用TokenPocket建立或匯入過的使用者也可以開啟錢包後點擊右上角第一個圖示，新增多籤錢包。

![](https://help.tokenpocket.pro/~gitbook/image?url=https%3A%2F%2F261497644-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F-MMF2k4MCaxErpZyah2d%252Fuploads%252FZrnFkTeeiVZIWkIqp46v%252Fimage.png%3Falt%3Dmedia%26token%3D497787db-cdcf-480f-9c2a-ab8c8e904228\&width=768\&dpr=4\&quality=100\&sign=60753d22\&sv=2)

2、在多籤網路中選擇需要建立多籤的網路，例如這裡選擇幣安智慧鏈，請認真閱讀【多籤建立流程】中的提示內容，閱讀完成後點選下一步。

![](https://help.tokenpocket.pro/~gitbook/image?url=https%3A%2F%2F261497644-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F-MMF2k4MCaxErpZyah2d%252Fuploads%252F9SfzlCBOMAFOvFx8KW2F%252F2%2520%25E6%258B%25B7%25E8%25B4%259D.png%3Falt%3Dmedia%26token%3Ded5c1126-cf63-400f-a39c-06af87eb69c7\&width=768\&dpr=4\&quality=100\&sign=a003a8c0\&sv=2)

3、多籤錢包建立的步驟是最核心的內容，下圖中將每一個型別的內容進行了展示，內容如下:

【多籤錢包名】和日常建立錢包名一樣，可以自定義設定，並不會上鍊。

【設定管理錢包】設定多籤錢包的管理錢包，多籤錢包由管理錢包共同進行管理和控制，最多支援30個管理錢包設定。管理錢包可以靈活設定，適用於企業或團隊資產管理或個人的多元化使用。

【最少確認簽名數】設定錢包最低簽名數，當滿足最低簽名數時，即可發起轉賬、合約互動等鏈上操作。最小確認簽名數建議設定大於2以上的數值，可以兼顧安全與便捷。

【費用資訊】該費用屬於在鏈上執行多籤錢包建立的網路費用，TokenPocket不會收取任何費用。

【支付錢包】這裡可以點選選擇錢包中匯入的錢包地址進行建立Gas（礦工費）費用的支付。

當一切設定妥當後，點選【確認】即可看到多籤錢包建立中的提示，介面中可以點選跳轉到BSC區塊鏈瀏覽器上檢視相關建立資訊。

![](https://help.tokenpocket.pro/~gitbook/image?url=https%3A%2F%2F261497644-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F-MMF2k4MCaxErpZyah2d%252Fuploads%252F6LYCpsVCIcnxl8OG972J%252Fimage.png%3Falt%3Dmedia%26token%3D9e6568f2-e9c6-48ae-9fd1-71af6be2c03e\&width=768\&dpr=4\&quality=100\&sign=59ce1c5b\&sv=2)

4、耐心等待合約部署成功後就完成了多籤錢包的建立。點選錢包左上角選單，在錢包列表中可以非常直觀的分辨出多籤錢包和單籤錢包的區別，在錢包切換中會更加的方便。

![](https://help.tokenpocket.pro/~gitbook/image?url=https%3A%2F%2F261497644-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F-MMF2k4MCaxErpZyah2d%252Fuploads%252Fs0fqIgkrq4KDDStxsgZg%252F4%2520%25E6%258B%25B7%25E8%25B4%259D.png%3Falt%3Dmedia%26token%3Dd377d387-be1c-4018-bdb2-bfa48105ad53\&width=768\&dpr=4\&quality=100\&sign=c270db8a\&sv=2)

5、多籤錢包建立成功後，點選藍色區域右上角【詳情】在這裡可以檢視詳情資訊，主要有【多籤佇列】和【多籤管理】兩個分類。

![](https://help.tokenpocket.pro/~gitbook/image?url=https%3A%2F%2F261497644-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F-MMF2k4MCaxErpZyah2d%252Fuploads%252FPtfm6oRddkGpwlZtjSD3%252F5%2520%25E6%258B%25B7%25E8%25B4%259D.png%3Falt%3Dmedia%26token%3Dbbaeede9-aa1e-421e-a849-e159241b26a1\&width=768\&dpr=4\&quality=100\&sign=f9e067f2\&sv=2)

6、多籤佇列中會顯示生成的多簽訂單，可以點選並完成訂單；多籤管理中可以檢視【最小確認簽名數】、【鏈上最新Nonce】和【關聯錢包】等資訊，其中關聯錢包就是管理地址，如果有未匯入的地址，可以通過點選【匯入該錢包】使用私鑰或助記詞匯入，關聯錢包的是否匯入會影響後續的轉賬或DApp的使用的呼叫方式。

![](https://help.tokenpocket.pro/~gitbook/image?url=https%3A%2F%2F261497644-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F-MMF2k4MCaxErpZyah2d%252Fuploads%252FL2DVEx0uHaMxzsMpUN7g%252Fimage.png%3Falt%3Dmedia%26token%3Dd8e41b55-4bf5-4d3d-bd11-66def7b97745\&width=768\&dpr=4\&quality=100\&sign=64e31881\&sv=2)

總結一下，EVM鏈上的多籤錢包就是一個智慧合約，建立多籤錢包不需要備份助記詞或私鑰、不需要設定密碼、不需要複雜的程式碼。建立多籤錢包的重點是【管理錢包】和【最小確認簽名數】的合理設定，只有經過合理的設定才能發揮多籤錢包最大程度的安全和便捷。一般常用的多簽有 2/3 、3/5等方式， 需根據個人情況進行選擇。

如有不明白或者不清楚的地方，請加入官方電報群：[**https://t.me/gtokentool**](https://t.me/gtokentool)
