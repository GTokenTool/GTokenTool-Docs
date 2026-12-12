---
description: "Raydium / PumpSwap / Meteora gibi havuzların LP tokenlarını veya pozisyon NFT’lerini yakarak havuzdan çekme hakkını kalıcı olarak bırakın; hizmet ücreti 0.01 SOL."
---

# Solana likidite havuzu yakma rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/liquidityManagement/burnToken)** <!-- tool-cta -->

GTokenTool’un **likidite yakma** aracı, desteklenen havuzlarda LP tokenlarını veya pozisyon NFT’lerini yakarak ilgili likidite hakkını kalıcı olarak ortadan kaldırır. Havuz rezervleri işlem görmeye devam etmek üzere havuzda kalır; ancak yakılan paylar sonradan geri çekilemez.

Platformun hizmet ücreti **0.01 SOL**’dür (sayfada: `Ücret 0.01 SOL`). Ayrıca Solana ağ ücreti ödenir.

Desteklenen havuz türleri: **Raydium AMM V4, CPMM, CLMM, PumpSwap, Meteora DAMM V2**.

## Önkoşullar

1. Bir Solana cüzdanı ([Phantom cüzdan kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) ve cüzdanda yakılacak LP / pozisyon bulunması.
2. **0.01 SOL** hizmet ücreti + ağ ücreti için bakiye ayırın.
3. Havuzu açarken kullandığınız **havuz türünü** ve **karşı (quote) tokenı** (SOL / USDT / USDC) bilin.
4. Havuzdan çekme hakkını gerçekten kalıcı olarak bırakmak istediğinizden emin olun; işlem geri alınamaz.

## Adımlar

### 1. Likidite yakma sayfasını açın ve cüzdanı bağlayın

Sayfayı açın: [https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken](https://sol.gtokentool.com/zh-CN/liquidityManagement/burnToken)

Dilin Türkçe ve ağın **Solana Mainnet** olduğunu doğrulayıp “Connect”e tıklayın.

<figure><img src="../../.gitbook/assets/en-solliq-burn-liquidity.png" alt="Likidite yakma boş formu"><figcaption><p>Likidite yakma (bağlantı yok / ücret 0.01 SOL)</p></figcaption></figure>

### 2. Tokenı girin, karşı tokenı ve havuz türünü seçin

* **Token sözleşmesini** girin (LP veya havuz adresi de girilebilir; sayfa otomatik tanır).
* Karşı tokenı seçin: **SOL / USDT / USDC**.
* Havuz türünü seçin: **V4 / CP / CL / PS / D2** (havuzu açarken kullandığınız türle aynı olmalı).

### 3. Pozisyon ayrıntılarını kontrol edin

Eşleşme sağlandığında havuz ID’si, LP bilgileri ve bakiyeniz görünür. “Pozisyon yok” uyarısı alırsanız tür veya karşı tokenı yanlış seçmiş olabilirsiniz.

### 4. Yakılacak miktarı ayarlayın ve onaylayın

* AMM V4 / CPMM / PumpSwap: bakiyeyi aşmayan LP miktarı girin veya **%25 / %50 / %75 / %100** kısayollarını kullanın.
* CLMM / DAMM V2: pozisyon bir NFT’dir; **pozisyonun tamamı** yakılır, kısmi miktar alanı yoktur.

**0.01 SOL** ücretini onaylayıp gönderin ve cüzdanınızda imzalayın.

{% hint style="danger" %}
Yakma geri alınamaz: LP yakıldıktan veya pozisyon NFT’si yakma adresine gönderildikten sonra ilgili likidite geri alınamaz ve işlem ücreti geliri de sona erer.
{% endhint %}

## Sonuç ve önemli notlar

* Yakma ≠ havuzdan çekme: rezervler havuzda kalır, piyasa fiyat eğrisi değişmez; ortadan kalkan sizin LP hakkınızdır.
* Yalnızca tokenlarınızı geri almak istiyorsanız yakma yerine [likidite kaldırma](remove-liquidity.md) kullanın.

## Sıkça sorulan sorular

### S: Yakma ile kaldırma arasındaki fark ne?

**C:** Kaldırma, SOL/tokenları oranlarına göre cüzdanınıza iade eder; yakma LP hakkını yok eder ve anaparayı geri vermez. Likiditenin “çekilemez” olduğunu kanıtlamak için kullanılır.

### S: Yalnızca bir kısmını yakabilir miyim?

**C:** LP havuzlarında evet; CLMM / DAMM V2’de yalnızca pozisyonun tamamı yakılabilir.

### S: Ücret ne kadar?

**C:** Her işlemde **0.01 SOL** hizmet ücreti + ağ ücreti.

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
