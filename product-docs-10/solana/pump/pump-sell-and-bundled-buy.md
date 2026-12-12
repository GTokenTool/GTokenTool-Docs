---
description: "Bir cüzdanla satın, birden fazla cüzdanla aynı Jito Bundle içinde alım yapın."
---

# Pump satış ve toplu alım (bundled buy) rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/pump/pumpSellAndBuy)** <!-- tool-cta -->

“Sat ve yeniden al”, bir cüzdanla token satmanızı ve birden fazla başka cüzdanla aynı Jito Bundle içinde alım yapmanızı sağlar; satış ve alım aynı blokta tamamlanır. Her alım cüzdanı kendi fonunu ve miktarını kullanır. Sayfadaki ücret **0.005 SOL** olarak görünür; formdaki ücret açıklaması şunu yazıyor: hizmet ücreti, işaretlenen alım cüzdanlarının her biri için **0.005 SOL**’dur (abonelikte 0.001 SOL) ve **satış cüzdanı** tarafından tek seferde ödenir; bahşiş her turda yalnızca bir kez alınır ve o da satış cüzdanı tarafından ödenir. Boş formda DEX açılır listesi yoktur.

## Önkoşullar

1. Bir bilgisayar veya telefon ve kurulu bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](../auxiliary-tutorial/phantom-wallet-installation "relative-link")).
2. Token sözleşme adresi; tokenı elinde tutan bir satış cüzdanı; SOL’u olan bir veya daha fazla alım cüzdanı.
3. Satış cüzdanında yeterli pay kalmalı: toplam hizmet ücreti, bu turun bahşişi ve ağ ücreti.
4. **Ücretler**: altta “ücret 0.005 SOL”. Formun metni: hizmet ücreti işaretlenen alım cüzdanlarına göre alınır, her biri 0.005 SOL (abonelikte 0.001 SOL), toplamı satış cüzdanı tek seferde öder; bahşiş her turda yalnızca bir kez alınır ve satış cüzdanı öder, kaç alım cüzdanı işaretlendiğinden bağımsızdır; ağ ücreti her işlem için ayrı kesilir. Kılavuz ayrıca şunu yazıyor: hizmet ücreti 0.005 SOL × alım adresi sayısı (VIP 0.001), satış cüzdanı tarafından tek seferde ödenir. Bahşiş kademeleri **0.0001 / 0.0003 / 0.0008** SOL.

## Adımlar

### 1. Sat ve yeniden al sayfasını açın

Şunu açın: [https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy](https://sol.gtokentool.com/zh-CN/pump/pumpSellAndBuy)

Sayfa başlığı “Sat ve yeniden al”. Bağlantı yokken ana işlem **Connect**’tir. Boş formda DEX seçici yoktur.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/KQQZRWeUWTVAEiPiqi10/pump-sellbuy-01-full.png" alt="Sat ve yeniden al, bağlantı yokken tam sayfa"><figcaption><p>Bağlantı yokken tam sayfa: token adresi, satış cüzdanı, alım cüzdanları ve hızlandırma bahşişi; ana işlem Connect</p></figcaption></figure>

### 2. Token adresini girin

“01 Token adresi” bölümünde “lütfen token adresini seçin veya girin” metnine göre doldurun.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/SJGMG3AHJVlJa5PQI5ey/pump-sellbuy-02-token.png" alt="Token adresi boş giriş"><figcaption><p>Satılıp yeniden alınacak token adresini girin</p></figcaption></figure>

### 3. İsteğe bağlı: belirtilen adrese alım

Gerekirse “alınacak tokenı belirtilen adrese gönder (isteğe bağlı)” alanını açın veya doldurun. Boş bırakılırsa sayfanın varsayılan mantığıyla her alım cüzdanına alım yapılır.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/mzGYbIeOUukin014wlXk/pump-sellbuy-03-recv.png" alt="Belirtilen adrese alım, isteğe bağlı"><figcaption><p>İsteğe bağlı “alınacak tokenı belirtilen adrese gönder (isteğe bağlı)”</p></figcaption></figure>

### 4. Satış cüzdanını yapılandırın

“Satış cüzdanı ayarları”nda satış cüzdanının “özel anahtar”ını ve “satış miktarı / TOKEN” alanını doldurun (MAX kullanılabilir). Boş durumda cüzdan adresi ve bakiye boştur.

{% hint style="warning" %}
Özel anahtarı yalnızca resmi sayfaya girin. Satış cüzdanı bu turun hizmet ücretini ve bahşişini de ödeyeceği için yeterli SOL bırakın.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/aruElbJKthW7q9DsqqQe/pump-sellbuy-04-sell-wallet-empty.png" alt="Satış cüzdanı boş form"><figcaption><p>Satış cüzdanı özel anahtarı ve satış miktarı; doldurulmadığında bakiye boş</p></figcaption></figure>

### 5. Alım cüzdanlarını içe aktarın

“02 Alım cüzdanı ayarları”nda “Cüzdanı içe aktar”a tıklayın. “Cüzdanları yenile”, “Tümünü sil”, “Transfer”, “Topla” da kullanılabilir. Boş durum ipucu: henüz içe aktarılmış cüzdan yok, eklemek için “Cüzdanı içe aktar”a tıklayın. Tabloda işaretleme, adres, SOL bakiyesi ve alım miktarı gibi sütunlar bulunur.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/xrJTcqPam4YaE6p0RnfR/pump-sellbuy-05-buy-wallets-empty.png" alt="Alım cüzdanı boş listesi"><figcaption><p>Alım cüzdanı listesi boşken “Cüzdanı içe aktar”a tıklayarak ekleyin ve alım miktarını girin</p></figcaption></figure>

### 6. Ücretleri ve hızlandırma bahşişini kontrol edin

Formdaki ücret açıklaması (alıntı):

* Hizmet ücreti: işaretlenen alım cüzdanlarına göre alınır, her biri 0.005 SOL (abonelikte 0.001 SOL); toplamı satış cüzdanı tek seferde öder.
* Bahşiş: her turda yalnızca bir kez alınır, satış cüzdanı öder ve kaç alım cüzdanı işaretlendiğinden bağımsızdır.
* Ağ ücreti: her işlem için ayrı kesilir; işlemi kim gönderiyorsa ondan kesilir.

“03 Hızlandırma bahşişi”nde kademe seçin veya özel girin. Bağlantı yokken ana işlem **Connect**’tir; alttaki ücret **0.005 SOL**.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/tBU9A72QOpY4xXF6J7W3/pump-sellbuy-06-tip-fee.png" alt="Ücret açıklaması ve hızlandırma bahşişi"><figcaption><p>Hizmet ücreti ve bahşiş açıklamalarını kontrol edip hızlandırma bahşişini seçin; bağlantı yokken Connect, ücret 0.005 SOL</p></figcaption></figure>

## Sonuç ve önemli notlar

* Satış ve alım aynı Jito Bundle’da gönderilir; paket bütün olarak başarılı ya da başarısız olur.
* Hizmet ücreti **işaretlenen alım cüzdanlarına** göre hesaplanır ve satış cüzdanı öder; satış cüzdanında yeterli SOL olduğundan emin olun.
* Boş formda DEX açılır listesi yoktur.
* Bu rehber imzalanmış veya gönderilmiş sonuçları göstermez.

## Sıkça sorulan sorular (SSS)

### Q: Hizmet ücreti kime göre hesaplanır, kim öder?

**A:** İşaretlenen alım cüzdanlarının her biri için 0.005 SOL (abonelikte 0.001) alınır ve satış cüzdanı tek seferde öder; bahşiş her turda bir kez alınır ve onu da satış cüzdanı öder. Kılavuz “0.005 SOL × alım adresi sayısı (VIP 0.001), satış cüzdanı tarafından tek seferde ödenir” diyor.

### Q: Boş formda DEX açılır listesi var mı?

**A:** Yok.

### Q: “alınacak tokenı belirtilen adrese gönder” zorunlu mu?

**A:** Hayır, isteğe bağlı olarak işaretlenmiştir.

## GTokenTool’a bağlanın <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeleri takip edin](https://x.com/gtokentool)
* **Resmi belgeler**: [GitBook belgelerini görüntüleyin](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberleri**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu önceden haber vermeden, dilediği zaman ve tamamen kendi takdirine bağlı olarak değiştirme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük dalgalanmalar gösterir; sanal varlıklarda işlem yapmak yüksek risk taşır. **Lütfen dikkatli yatırım yapın.**
