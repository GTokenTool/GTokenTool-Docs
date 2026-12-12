---
description: "Raydium / PumpSwap / Meteora gibi doğrudan havuzlardan likiditeyi çekin; hizmet ücreti işlem başına 0.005 SOL."
---

# Solana likidite kaldırma rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/liquidityManagement/remove)** <!-- tool-cta -->

GTokenTool’un **likidite kaldırma** aracı, “token sözleşmesi + karşı token + havuz türü” bilgisiyle doğrudan pozisyonlarınızı bulur ve imzadan sonra ilgili SOL ile tokenları cüzdanınıza geri aktarır.

Platformun hizmet ücreti **0.005 SOL / işlem**’dir (sayfada: `Ücret 0.005 SOL`). Ağ ücreti ayrıca ödenir.

Desteklenenler: **Raydium AMM V4, CPMM, CLMM, PumpSwap, Meteora DAMM V2**.

## Önkoşullar

1. Pozisyonu elinde tutan Solana cüzdanı ([Phantom kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), ağ **Solana Mainnet**.
2. **0.005 SOL** + ağ ücreti için bakiye ayırın.
3. Havuzu açarken kullandığınız havuz türü ve karşı token (SOL / USDT / USDC).

## Adımlar

### 1. Likidite kaldırma sayfasını açın ve cüzdanı bağlayın

Sayfayı açın: [https://sol.gtokentool.com/zh-CN/liquidityManagement/remove](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove)

<figure><img src="../../.gitbook/assets/en-solliq-remove-liquidity.png" alt="Likidite kaldırma boş formu"><figcaption><p>Solana likidite kaldırma (bağlantı yok / ücret 0.005 SOL)</p></figcaption></figure>

### 2. Tokenı, karşı tokenı ve havuz türünü girin

Havuzu açarken kullandığınız türle aynı olan **V4 / CP / CL / PS / D2** seçeneğini işaretleyin, token sözleşmesini ve karşı tokenı girin. Araç yalnızca türü eşleşen doğrudan havuzları dikkate alır.

### 3. Pozisyonu görüntüleyin ve çekilecek miktarı ayarlayın

Havuz ID’si, toplam LP ve sizin LP bakiyeniz göründükten sonra:

* AMM / CPMM / PumpSwap: **LP miktarı** üzerinden çekilir, %25/50/75/100 kısayolları kullanılabilir.
* CLMM / DAMM V2: **%0–100** oranında çekilir; %100 seçilirse pozisyon NFT’si kapatılır.

### 4. İmzalayarak onaylayın

**0.005 SOL** ücretini onaylayıp imzalayın. Çekilen varlıklar bağlı cüzdana döner. Sayfa işlem öncesi net tutar tahmini vermez; zincir üstü sonuç geçerlidir.

## Sonuç ve önemli notlar

* Pozisyon bulunamıyorsa: çoğunlukla karşı token veya havuz türü yanlış seçilmiştir ya da pozisyon başka bir DEX’tedir.
* Havuzdan çekme hakkını kalıcı olarak bırakmak istiyorsanız [likidite yakma](burn-liquidity.md) aracını kullanın.
* PumpSwap’de birden çok pozisyon varsa [toplu kaldırma](batch-remove-liquidity.md) kullanılabilir.

## Sıkça sorulan sorular

### S: Havuzdan çekmeden önce ne kadar geri alacağımı görebilir miyim?

**C:** Sayfa havuz ve LP bilgilerini gösterir; gerçek miktar işlem anındaki havuz oranlarına göre hesaplanır.

### S: 0.005 SOL dışında ne ödenir?

**C:** Bağlı cüzdan tarafından ödenen Solana ağ ücreti ve öncelik ücreti.

## GTokenTool ile bağlantıda kalın

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeleri takip edin](https://x.com/gtokentool)
* **Resmi dokümanlar**: [GitBook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberleri**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve sorumluluk reddi**
>
> GTokenTool bu duyuruyu önceden haber vermeksizin, dilediği gerekçeyle tamamen kendi takdirine bağlı olarak değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgilendirme amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük dalgalanma gösterir; sanal varlık alım satımı ciddi risk taşır. **Lütfen dikkatli yatırım yapın.**
