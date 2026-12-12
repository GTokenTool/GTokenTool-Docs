---
description: "SOL ile WSOL arasında 1:1 dönüşüm yapın; sayfada süreli olarak ücretsiz, çözme yalnızca tam tutar için geçerli."
---

# WSOL takas rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/walletManagement/WSOL)** <!-- tool-cta -->

GTokenTool’un **WSOL takas** aracı yerel SOL ile Wrapped SOL (WSOL) arasında dönüşüm yapar: **1 SOL = 1 WSOL**, AMM kullanılmaz ve kayma (slippage) olmaz. WSOL’ü DeFi’de, piyasa yapıcılığında veya toplu işlemlerde kullanmanız gereken durumlar için uygundur.

Sayfadaki ücret bilgisi **süreli olarak ücretsiz**dir (hizmet ücreti yok). SOL’u ilk kez WSOL’e sararken otomatik olarak WSOL token hesabı açılır ve yaklaşık **0.00204 SOL** kira kilitlenir; çözme ve hesabı kapatma sırasında bu kira geri alınır. Mekanizmanın kısıtı nedeniyle **WSOL → SOL yalnızca tam tutarla yapılabilir**.

## Önkoşullar

1. Bir Solana cüzdanı ([Phantom cüzdan kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Sararken yeterli SOL bulundurun (sarılacak tutar, kira ve ağ ücreti); çözerken cüzdanda WSOL olmalıdır.
3. Ağ olarak **Solana Mainnet** seçilmelidir. Ekran görüntülerinde “Connect” görünse de cüzdan bağlı olmayabilir; gerçek işlemde cüzdanı bağlayın ve ana ağı seçin.

## Adımlar

### 1. WSOL takası açın ve cüzdanı bağlayın

Sayfayı açın: [https://sol.gtokentool.com/zh-CN/walletManagement/WSOL](https://sol.gtokentool.com/zh-CN/walletManagement/WSOL)

Varsayılan yön **SOL → WSOL**’dur.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-top.png" alt="WSOL sarma formu"><figcaption><p>Sarma yönü: üstte SOL, altta WSOL</p></figcaption></figure>

### 2. Miktarı girin ve sarmayı onaylayın

Tutarı girin veya **%25 / %50 / %75 / MAX** düğmelerini kullanın. Kurun 1:1 olduğunu doğruladıktan sonra bağlan/onayla düğmesine tıklayıp cüzdanınızda imzalayın.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-bottom.png" alt="Sarmayı onaylama"><figcaption><p>1 SOL = 1 WSOL; onaydan sonra imzalayın</p></figcaption></figure>

### 3. Çözme moduna geçin (WSOL → SOL)

Ortadaki “takas” okuna tıklayarak WSOL → SOL yönüne geçin. Yüzde düğmeleri gizlenir; sayfa her zaman WSOL’ün yalnızca tam tutarla SOL’a çevrilebileceğini hatırlatır.

<figure><img src="../../.gitbook/assets/en-solwal-wsol-unwrap.png" alt="WSOL çözme yönü"><figcaption><p>WSOL → SOL’e geçiş (yalnızca tam tutar)</p></figcaption></figure>

{% hint style="warning" %}
Çözme yalnızca tam tutarla yapılabilir. WSOL’ünüzün sadece bir kısmını aktarmak istiyorsanız bunu başka bir araçta halledin veya yalnızca ihtiyacınız kadar SOL sarın.
{% endhint %}

### 4. Çözmeyi onaylayın

Onayladıktan sonra imzalayın. Çözme başarılı olur ve WSOL hesabı kapanırsa daha önce kilitlenen kira geri döner.

## Sonuç ve önemli notlar

* Cüzdandaki SOL/WSOL bakiyesi beklendiği gibi değişiyorsa işlemi [Solscan](https://solscan.io) üzerinde kontrol edebilirsiniz.
* Ücret için sayfadaki “süreli olarak ücretsiz” ibaresi geçerlidir; ağ ücreti yine zincir tarafından alınır.
* İlk sarmada kilitlenen yaklaşık 0.00204 SOL kira, WSOL hesabı kapatıldığında (tam tutarla çözme) geri döner.

## Sıkça sorulan sorular

### S: Kayma (slippage) olur mu?

**C:** Olmaz. Bu 1:1 sarma/çözme işlemidir, AMM kullanılmaz.

### S: Çözerken neden yalnızca bir kısmı çeviremiyorum?

**C:** WSOL hesabının mekanizması böyledir; sayfa tam tutarla çevirmeyi zorunlu tutar.

### S: Sararken SOL neden biraz azalıyor?

**C:** Sarılan tutarın yanı sıra ilk WSOL hesabı için yaklaşık 0.00204 SOL kira ve ağ ücreti kesilir.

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
