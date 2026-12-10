# solana鏈如何發幣

## 1. 安裝Solana CLI和Spl Token CLI <a href="#id-3e0a" id="id-3e0a"></a>

首先，你需要安裝Solana CLI和Spl Token CLI。這些工具可以幫助你與Solana區塊鏈進行互動，並建立代幣。

### 安裝Solana CLI <a href="#id-4e5a" id="id-4e5a"></a>

按照Solana官方文件中的步驟安裝Solana CLI。

`sh -c "$(curl -sSfL https://release.solana.com/v1.10.33/install)"`

### 安裝Spl Token CLI <a href="#id-2325" id="id-2325"></a>

Spl Token CLI是一個與Solana SPL（Solana Program Library）代幣標準互動的工具。

`cargo install spl-token-cli`

## 2. 配置Solana CLI <a href="#id-87a5" id="id-87a5"></a>

配置Solana CLI以連線到測試網或主網。

solana 配置集 - url [https://api.testnet.solana.com](https://api.testnet.solana.com/)

或

solana 配置集 — url [https://api.mainnet-beta.solana.com](https://api.mainnet-beta.solana.com/)

建立一個Solana錢包（或使用現有的錢包）。

solana-keygen new — 輸出檔案 \~/.config/solana/id.json

solana 空投 1

## 3.建立專案 <a href="#id-45de" id="id-45de"></a>

使用Spl Token CLI建立新的代幣。

spl-token 建立令牌

我們將返回一個紀念地址，例如：

建立令牌 A1b2C3d4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0

## 4.建立帳戶 <a href="#f7e0" id="f7e0"></a>

為你的錢包掏錢以該錢。

spl-token 建立賬戶 A1b2C3d4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0

希望返回一個新的紀念賬戶地址，例如：

建立帳戶 B1c2D3e4F5G6H7I8J9K0L1M2N3O4P5Q6R7S8T9U0

向你的代幣價值中鑄造新的代幣。

spl代幣鑄造A1b2C3d4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0 1000 B1c2D3e4F5G6H7I8J9K0L1M2N3O4P5Q6R7S8T9U0

我會鑄造1000個代幣到你的賬戶。

## 6.驗證餘額 <a href="#d83a" id="d83a"></a>

驗證你的代幣賬戶中的餘額。

spl-token 賬戶

您應該會看到類似以下的結果，顯示您的目標餘額：

```
代幣餘額
--------------------------------------------------------------
 A1b2C3d4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0 1000
```

## 7. 傳送郵件 <a href="#c227" id="c227"></a>

請將代幣授予其他Solana地址。

spl-token 轉移 — 資金接收者 A1b2C3d4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0 100 RecipientTokenAddress

如有其他問題，加入社群：[https://t.me/gtokentool](http://twitter.com/gtokentool)

[\
](https://medium.com/@ylmskj11?source=post_page-----d146bfb82ef0--------------------------------)
