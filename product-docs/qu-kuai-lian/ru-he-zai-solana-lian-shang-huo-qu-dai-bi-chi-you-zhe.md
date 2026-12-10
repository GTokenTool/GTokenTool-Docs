---
description: 我們將介紹如何獲取可替代代幣（例如 USDC）的所有持有者。這在您想要追蹤代幣持有者或用空投獎勵持有者的情況下非常有用。
---

# 如何在 Solana鏈上獲取代幣持有者

## 概述

讓我們首先看看代幣（尤其是非同質化代幣）在 Solana 上是如何運作的。當開發人員建立代幣時，他們使用代幣程式建立一個鑄幣賬戶。這個鑄幣賬戶包含有關特定代幣的資訊，例如名稱、代幣地址和影像。一旦建立了鑄幣賬戶，就可以鑄造代幣並將其儲存在代幣賬戶中。代幣賬戶是一個包含有關特定地址擁有的特定代幣的資訊的賬戶。這將包括鑄幣地址、所有者地址和賬戶中特定代幣的數量等詳細資訊。例如，持有一些 USDC（SPL 代幣）的地址將有一個 USDC 的代幣賬戶。

我們瞭解了代幣和代幣賬戶的工作原理，我們可以看看如何獲​​取給定代幣的所有代幣持有者。每個持有特定代幣的錢包都會有一個該代幣的代幣賬戶。這意味著此代幣將與持有該代幣的所有錢包的代幣賬戶相關聯。這就是我們找出所有持有者的方法。如果我們能找到一種方法來獲取與代幣相關聯的所有代幣賬戶，然後獲取這些賬戶的所有者，我們就會得到所有持有者的名單！

## getTokenAccounts 方法

幸運的是，Helius getTokenAccounts API 方法允許我們精確地做到這一點。我們能夠在 API 呼叫引數中包含任何代幣的鑄幣地址，我們將獲得為該代幣建立的所有代幣帳戶的列表。除此之外，API 還返回每個代幣帳戶的所有者；這個所有者就是我們通常所說的代幣持有者。需要注意的一件小事是，一個帳戶可以有多個針對同一代幣的代幣帳戶。這不是什麼大問題；我們只需要設定一些邏輯來處理共享所有者的代幣帳戶。

## 執行

現在讓我們深入研究一些程式碼，看看我們實際上如何做到這一點。您需要一個 Helius API 金鑰才能繼續操作。您可以前往https://dev.helius.xyz並註冊一個帳戶，免費獲取一個。首先，我們必須建立一個名為getTokenHolders.js的 Javascript 檔案。我們可以先新增我們的 Helius URL 並匯入 fs 庫，將結果儲存到JSON檔案中。

```

const url = `https://mainnet.helius-rpc.com/?api-key=`;
const fs = require("fs");

```

接下來，我們將建立一種方法來獲取與特定代幣相關聯的所有代幣帳戶。我們可以首先建立一個名為 findHolders 的方法，該方法將使用 getTokenAccounts 方法獲取所需的資料。您可以在此處閱讀有關getTokenAccounts方法的更多資訊。需要注意的一件重要事情是，每次呼叫 API 最多隻能返回 1000 個代幣帳戶。Solana 上的大多數大型代幣都有超過 100,000 個代幣帳戶。為了解決這個問題，我們將使用分頁瀏覽所有代幣帳戶並繼續進行 API 呼叫，直到我們獲取與所有現有代幣帳戶相關的資料。在該方法中，我們將在getTokenAccounts呼叫的引數中包含代幣鑄幣廠。當我們迴圈遍歷所有代幣帳戶時，我們會將每個唯一的代幣帳戶所有者新增到列表中。方法執行完成後，我們會將此列表儲存到包含所有代幣持有者的JSON檔案中。

```

const findHolders = async () => {
  // Pagination logic
  let page = 1;
 	// allOwners will store all the addresses that hold the token
  let allOwners = new Set();

  while (true) {
    const response = await fetch(url, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        jsonrpc: "2.0",
        method: "getTokenAccounts",
        id: "helius-test",
        params: {
          page: page,
          limit: 1000,
          displayOptions: {},
					//mint address for the token we are interested in
          mint: "CKfatsPMUf8SkiURsDXs7eK6GWb4Jsd6UDbs7twMCWxo",
        },
      }),
    });

		// Check if any error in the response
      if (!response.ok) {
        console.log(
          `Error: ${response.status}, ${response.statusText}`
        );
        break;
      }

    const data = await response.json();
  	// Pagination logic. 
    if (!data.result || data.result.token_accounts.length === 0) {
      console.log(`No more results. Total pages: ${page - 1}`);
      break;
    }
    console.log(`Processing results from page ${page}`);
 		// Adding unique owners to a list of token owners. 
    data.result.token_accounts.forEach((account) =>
      allOwners.add(account.owner)
    );
    page++;
  }

  fs.writeFileSync(
    "output.json",
    JSON.stringify(Array.from(allOwners), null, 2)
  );
};


```

在上面的示例中，在分頁瀏覽所有代幣賬戶時，多次呼叫getTokenAccounts方法。API 響應將為每個代幣賬戶提供以下資料：

“地址”：“CVMR1nbxTcQ7Jpa1p137t5TyKFii3Y7Vazt9fFct3tk9”，

“薄荷”：“SHDWyBxihqiCj6YekG2GUr7wqKLeLAMK1gHZck9pL6y”，

“所有者”：“CckxW6C1CjsxYcXSiDbk7NYfPLhfqAm3kSB5LEZunnSE”，

“金額”：100000000，

“委託金額”：0，

“凍結”：錯誤

}，

我們從這些代幣賬戶中提取了所有者，並將其新增到我們的列表中。如果我們願意，我們還可以儲存每個代幣賬戶持有的代幣數量，以找出最大的持有者。

一旦完成，我們需要做的就是呼叫該方法：

```
findHolders();
```

我們的getTokenHolders.js檔案中的完整程式碼應如下所示：

```
const url = `https://mainnet.helius-rpc.com/?api-key=`;
const fs = require("fs");


const findHolders = async () => {
  let page = 1;
  let allOwners = new Set();

  while (true) {
    const response = await fetch(url, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        jsonrpc: "2.0",
        method: "getTokenAccounts",
        id: "helius-test",
        params: {
          page: page,
          limit: 1000,
          displayOptions: {},
          mint: "DezXAZ8z7PnrnRJjz3wXBoRgixCa6xjnB7YaB1pPB263",
        },
      }),
    });

		// Check if any error in the response
      if (!response.ok) {
        console.log(
          `Error: ${response.status}, ${response.statusText}`
        );
        break;
      }

    const data = await response.json();

    if (!data.result || data.result.token_accounts.length === 0) {
      console.log(`No more results. Total pages: ${page - 1}`);

      break;
    }
    console.log(`Processing results from page ${page}`);
    data.result.token_accounts.forEach((account) =>
      allOwners.add(account.owner)
    );
    page++;
  }

  fs.writeFileSync(
    "output.json",
    JSON.stringify(Array.from(allOwners), null, 2)
  );
};

findHolders();

```

## 輸出

我們的程式碼的輸出將是所有持有者的列表，看起來類似於：

\[

“111An9SVxuPpgjnuXW9Ub7hcVmZpYNrYZF4edsGwJEW”，

“11Mmng3DoMsq2Roq8LBcqdz6d4kw9oSD8oka9Pwfbj”，

“112uNfcC8iwX9P2TkRdJKyPatg6a4GNcr9NC5mTc2z3”，

“113uswn5HNgEfBUKfK4gVBmd2GpZYbxd1N6h1uUWReg”，

“11CyvpdYTqFmCVWbJJeKFNX8F8RSjNSYW5VVUi8eX4P”，

“11MANeaiHEy9S9pRQNu3nqKa2gpajzX2wrRJqWrf8dQ”，

…

]

## 結論

在本指南的最後，我們成功介紹了通過 Helius getTokenAccounts API識別 Solana 代幣持有者的過程。

如有不明白或者不清楚的地方，請加入官方電報群：[**https://t.me/gtokentool**](https://t.me/gtokentool)
