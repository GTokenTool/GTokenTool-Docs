# 如何設定 Solana Telegram 機器人

Solana 區塊鏈上每秒大約發生 400 筆交易。這些交易包括代幣轉移、NFT 銷售、代幣交換、競標、DAO 投票、投注等等。但是面對如此多的資料，您如何跟蹤您關心的變化？這就是 webhook 的作用所在。Webhook 允許您跟蹤這些變化並隨時瞭解您關心的事情。本指南將向您展示如何設定 Telegram 機器人，以便使用 Cloudflare 工作器將鏈上更新直接傳送給使用者或頻道 。

<figure><img src="../.gitbook/assets/TD8P.png" alt=""><figcaption></figcaption></figure>

## 設定 Telegram 機器人的步驟 <a href="#steps-to-set-up-a-telegram-bot" id="steps-to-set-up-a-telegram-bot"></a>

1. 設定 Telegram 頻道和 Telegram 機器人。
2. 建立一個 Cloudflare 工作器，作為傳送更新的 webhook 和 Telegram 機器人之間的連線。
3. 建立 Helius webhook。
4. 通過 Helius Webhook API 編輯 webhook 跟蹤的地址。此步驟僅適用於跟蹤整個 NFT 集合。

## **設定 Telegram 機器人** <a href="#set-up-a-telegram-bot" id="set-up-a-telegram-bot"></a>

Telegram 機器人是自動執行某些任務（尤其是更新）的好方法。以下是設定步驟。

1. **與 BotFather 開始對話：**&#x5728; Telegram 搜尋欄中搜索“BotFather”，然後單擊它即可開始對話。
2. **建立新機器人：**&#x8F93;入併發送“/newbot”。BotFather 現在將指導您命名機器人併為其指定使用者名稱。
3. **訪問令牌：**&#x5B8C;成後，BotFather 將提供訪問令牌。請安全地記下它，因為我們稍後將在本教程中使用它。

對於頻道更新：

1. **建立電報頻道：**&#x8F6C;到選單（）並選擇“新頻道”。
2. **邀請機器人：**&#x8BBE;置好頻道後，點選頻道名稱，選擇“管理員”，然後新增您的機器人。
3. 查詢聊天 ID：
4. 要確定您頻道的聊天 ID，請按以下步驟操作：
5. **傳送訊息：**&#x9996;先，向您建立的頻道傳送訊息。
6. **使用 Telegram API**：在瀏覽器中導航到**https://api.telegram.org/bot\<YOUR\_BOT\_TOKEN> /getUpdates，將\<YOUR\_BOT\_TOKEN>**&#x66FF;換為您從 BotFather 收到的令牌。
7. **找到聊天 ID：**&#x5728;返回的資料中，您會發現一個名為聊天的欄位，裡面有一個id，它是您頻道的聊天 ID。
8. 請記住安全地記下此聊天 ID，因為您將需要它進行進一步的配置。

## **建立 Cloudflare 工作器** <a href="#create-a-cloudflare-worker" id="create-a-cloudflare-worker"></a>

Cloudflare 工作者允許您部署線上託管且將永久執行的程式碼，以便不斷警惕來自您的 Web 掛鉤的更新。

1. **登入 Cloudflare：**&#x9996;先登入您的 Cloudflare 帳戶。如果您還沒有帳戶，可以免費註冊。
2. **訪問 Workers 部分：**&#x4ECE; Cloudflare 儀表板，導航到“Workers”選項卡。
3. **建立新的 Worker：**&#x70B9;擊“建立 Worker”按鈕。這將帶您進入 Worker 編輯器。

<figure><img src="../.gitbook/assets/52424.gif" alt=""><figcaption></figcaption></figure>

1. \*\*編輯工人程式碼：\*\*2. 在編輯器中，您將看到一個指令碼模板。將預設程式碼替換為您的 Telegram 機器人提供的 Cloudflare 程式碼。
2. 在程式碼中找到BOT\_TOKEN和CHAT\_ID的變數。這些是佔位符，將用於通過您的機器人將訊息傳送到正確的聊天。
3. \*\*配置環境變數：\*\*5. 在 Cloudflare Workers 儀表板中，導航到您的工作器的“設定”選項卡。
4. 在這裡，您可以新增機器人的令牌、聊天令牌和 Helius API 金鑰作為環境變數。這有助於將敏感資料排除在主程式碼之外並確保其安全。
5. 確保正確命名這些環境變數以匹配程式碼中的預期（例如，BOT\_TOKEN，CHAT\_ID等）。
6. **部署 Worker：**&#x786E;保程式碼和環境變數設定正確後，點選“儲存並部署”按鈕。您的 Worker 將被部署並分配一個唯一的公共 URL。
7. **記下公共 URL：**&#x90E8;署後，請務必記下分配給您的工作人員的公共 URL。您將使用此 URL 作為 Telegram 機器人的 webhook 端點。

## **Cloudflare Worker 程式碼：**\`\`\`

const TELEGRAM\_BOT\_TOKEN = BOT\_TOKEN; const TELEGRAM\_CHAT\_ID = CHAT\_ID; const HELIUS\_API\_KEY=API\_KEY; const HELIUS\_RPC\_URL = `https://mainnet.helius-rpc.com/?api-key=${HELIUS_API_KEY}`;

addEventListener('fetch', event => { event.respondWith(handleRequest(event.request)) })

async function handleRequest(request) { if (request.method === 'POST') { const requestBody = await request.json(); console.log('Received POST request with body:', requestBody);

```
//THIS IS FOR NFT UPDATES (comment this section out if you are doing something else)
// Extract transaction description, timestamp, signature, and mint address
  // const NFTdescription = requestBody[0].description;
  // const NFTtimestamp = new Date(requestBody[0].timestamp * 1000).toLocaleString(); // Convert Unix timestamp to readable date-time
  // const NFTsignature = `https://solscan.io/tx/${requestBody[0].signature}`
  // const NFTmintAddress = requestBody[0].events.nft.nfts[0].mint;
  // const NFTimageUrl = await getAssetImageUrl(NFTmintAddress);// Get NFT image URL
  // // Construct the message
  // const messageToSendNFT = 
  // `----NEW UPDATE---\n`+
  // `Description:\n${NFTdescription}\n` +
  // `Mint Address:\n${NFTmintAddress}\n` +
  // `Signature:\n${NFTsignature}\n` +
  // `Timestamp:\n${NFTtimestamp}`;
  // await sendToTelegramNFT(messageToSendNFT, NFTimageUrl); // Send to Telegram


//THIS IS FOR TRANSFER UPDATES (comment this section out if you are doing something else)
// Extract transaction description, timestamp, signature
  const Transferdescription = requestBody[0].description;
  const Transfertimestamp = new Date(requestBody[0].timestamp * 1000).toLocaleString(); // Convert Unix timestamp to readable date-time
  const Transfersignature = `https://xray.helius.xyz/tx/${requestBody[0].signature}`
  // Construct the message
  const messageToSendTransfer = 
  `----NEW UPDATE---\n`+
  `Description:\n${Transferdescription}\n` +
  `Signature:\n${Transfersignature}\n` +
  `Timestamp:\n${Transfertimestamp}`;
  await sendToTelegramTransfer(messageToSendTransfer); // Send to Telegram



return new Response('Logged POST request body.', {status: 200});
```

} else { return new Response('Method not allowed.', {status: 405}); } }

// This function is used to send NFT Updates to the bot async function sendToTelegramNFT(message, imageUrl) { const telegramUrl = `https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/sendPhoto`; const response = await fetch(telegramUrl, { method: 'POST', headers: { 'Content-Type': 'application/json', }, body: JSON.stringify({ chat\_id: TELEGRAM\_CHAT\_ID, photo: imageUrl, caption: message, parse\_mode: "HTML" }), }); const responseData = await response.json();

if (!response.ok) { console.error('Failed to send photo to Telegram:', responseData); } }

//This function is used to send Transfer Updates to the Bot async function sendToTelegramTransfer(message) { const telegramUrl = `https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/sendMessage`; const response = await fetch(telegramUrl, { method: 'POST', headers: { 'Content-Type': 'application/json', }, body: JSON.stringify({ chat\_id: TELEGRAM\_CHAT\_ID, text: message, parse\_mode: "HTML" }), }); const responseData = await response.json();

if (!response.ok) { console.error('Failed to send message to Telegram:', responseData); } }

//This function gets images associated to NFTs that are features in updates. async function getAssetImageUrl(mintAddress) { const response = await fetch(HELIUS\_RPC\_URL, { method: 'POST', headers: { 'Content-Type': 'application/json', }, body: JSON.stringify({ jsonrpc: '2.0', id: 'my-id', method: 'getAsset', params: { id: mintAddress, }, }), }); const { result } = await response.json(); return result.content.links.image; }

```

## **設定 Helius Webhook**<a href="#set-up-a-helius-webhook" id="set-up-a-helius-webhook"></a>

Helius webhook 彌補了 Solana 區塊鏈和 Telegram 頻道之間的差異。在此示例中，我將設定一個 webhook 來跟蹤某個錢包進行的所有交易。

1. **註冊：**&#x8BBF;問dashboard.helius.dev並建立一個免費帳戶。
2. **建立 Webhook：**&#x5728;您的儀表板中，選擇建立一個新的 webhook。您可以選擇決定其型別 - 原始、增強、Discord 或帳戶。對於特定分類的更新，建議使用“增強”。選擇此項時，請指定您感興趣的更新，例如NFT\_SALES或NFT\_LISTING。
3. **提供 Worker 連結和 Solana 地址：**&#x786E;保您提供已部署 Cloudflare Worker 的連結。此外，請提及您希望監控的特定 Solana 帳戶地址（可以是使用者的錢包或集合中的鑄幣列表）。

<figure><img src="/files/16gknbf9laTS0YuRXiSD" alt=""><figcaption></figcaption></figure>

如有不明白或者不清楚的地方，請加入官方電報群：[https://t.me/gtokentool](https://t.me/gtokentool)
```
