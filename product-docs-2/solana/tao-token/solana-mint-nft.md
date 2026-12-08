---
description: Hướng dẫn từng bước tạo NFT trên Solana.
icon: hexagon-vertical-nft
---

# Cách tạo NFT trên Solana

This guide walks through GTokenTool’s Solana create-token page in order: connect a wallet, choose NFT mode, upload an image, fill metadata, set authorities, and confirm. Each step includes a UI screenshot for first-time users.

This is the same feature as [Hướng dẫn tạo NFT Solana](mint-nft.md), which also includes a video walkthrough.

## Before you start

1. A Solana wallet ([Phantom wallet installation](https://docs.gtokentool.com/en/solana/extra-guides/phantom-wallet-installation)).
2. Platform service fee is 0.05 SOL. With account rent and network fees, the wallet needs more than 0.05 SOL — trust the amount shown before you submit.
3. A working VPN/accelerator so the network stays reliable.
4. The NFT image (uploaded as the Logo) and related metadata.
5. On mobile, use Phantom or OKX Web3 wallet — not TokenPocket. TP cannot upload a Logo.

## Các bước

### 1. Connect Phantom

Open the create-token page: [https://sol.gtokentool.com/vi/Token/createToken](https://sol.gtokentool.com/vi/Token/createToken), click **Connect wallet**, and select **Main** (mainnet). Screenshots may show a test network; use Main for a real mint.

After you click **Connect wallet**, pick **Phantom** and approve in the wallet. The wallet needs enough SOL for the 0.05 SOL service fee plus rent and network fees — use the amount shown before submit.

When connected, your wallet address appears in the top-right corner.

### 2. Choose NFT mode

Open the **Token mode** dropdown and select **NFT**. The form switches to NFT fields.

### 3. Upload the NFT image

Click the Logo area and choose the image. Recommended size is 1000×1000 pixels; png, jpg, and gif are supported. If upload fails, switch networks and retry. After a successful upload, the image and filename appear in the upload area.

### 4. Fill NFT details

**NFT name**: up to 32 characters.

**NFT symbol**: up to 10 characters.

**NFT description**: a short intro for this NFT.

### 5. Optional fields

All of the following are optional — leave blank if you do not need them:

**Website**: project site URL.

**Telegram**: Telegram link.

**Twitter**: Twitter (X) link.

**Discord**: Discord link.

**Tags**: up to 5. Enter a tag and click **Add**; remove any tag you do not want.

### 6. Advanced options (optional)

Turn on **Advanced options** to decide whether to revoke authorities at creation:

**Revoke update authority**: after revoke you cannot change NFT metadata (name, symbol, image, and so on).

**Revoke freeze authority**: after revoke you cannot freeze holders’ token accounts.

### 7. Click Confirm to finish

Review everything, click **Confirm**, and approve payment in the wallet popup. On success, a **Token created successfully** dialog shows the mint address — copy it if needed.

## Kết quảs and notes

* The success dialog with a mint address means the NFT was created. Look it up on [Solscan](https://solscan.io).
* Revoked authorities cannot be restored — decide before you create.
* If the wallet does not show the image or name yet, metadata is often delayed; check a block explorer first.

## Connect with GTokenTool <a href="#connect-gtokentool" id="connect-gtokentool"></a>

* **Telegram community**: [Join the official group](https://t.me/gtokentool)
* **Twitter (X)**: [Follow the latest updates](https://x.com/gtokentool)
* **Official docs**: [Browse the GitBook docs](https://docs.gtokentool.com/)
* **Open source**: [Visit the GitHub repo](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video tutorials**: [Subscribe on YouTube](https://www.youtube.com/@GTokenTool)

<figure><img src="../../.gitbook/assets/vi-cRbPihsMw9XvavVNBGSk-snip.png" alt=""><figcaption><p>点击连接钱包并选择网络</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-gKjmpbHvI8fbjJsWkc1p-snip.png" alt=""><figcaption><p>选择幻影钱包</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-dytbdseDabQevKWQbAhv-snip.png" alt=""><figcaption><p>右上角显示钱包地址</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-zAlpw7rDpKRSm0iQdYdz-snip.png" alt=""><figcaption><p>选择NFT模式</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-wrMmMClitzUZ1pAs0Kh7-snip.png" alt=""><figcaption><p>上传NFT图片</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-y69TkTOGYnVhd6lrv95M-snip.png" alt=""><figcaption><p>填写NFT信息</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-vxx2lmk7SbG7gLA4c937-snip.png" alt=""><figcaption><p>填写选填信息</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-dWrgCZsTwhsugUuSLrbl-snip.png" alt=""><figcaption><p>高级选项</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/vi-4yzBgpgyzv6qlZgq9Ele-snip.png" alt=""><figcaption><p>创建成功，显示合约地址</p></figcaption></figure>

## Kết nối GTokenTool

* **Telegram**: [Tham gia nhóm](https://t.me/gtokentool)
* **Twitter (X)**: [Theo dõi](https://x.com/gtokentool)
* **Tài liệu**: [docs.gtokentool.com](https://docs.gtokentool.com/)
* **YouTube**: [Kênh GTokenTool](https://www.youtube.com/@GTokenTool)

> **Tuyên bố rủi ro**
>
> Thông tin chỉ mang tính tham khảo. GTokenTool không khuyến nghị hay bảo đảm bất kỳ tài sản nào. Giá biến động mạnh — hãy đầu tư thận trọng.
