---
description: "Token bilgilerini görüntüleme, transfer, ayrıca ek basım, yakma, meta veri güncelleme ve sahiplikten vazgeçme."
---

# TON token yönetimi rehberi (görüntüleme, transfer, ek basım, yakma, sahiplikten vazgeçme)

**[Aracı aç](https://ton.gtokentool.com/management)** <!-- tool-cta -->

Token yönetimi sayfası, cüzdanın elinde tuttuğu veya yönettiği Jetton’ları listeler; token detayına girdiğinizde bakiyeyi, toplam arzı, yöneticiyi ve meta verileri görürsünüz. Token detay sayfasında ayrıca transfer, ek basım, yakma, meta veri güncelleme ve sahiplikten vazgeçme işlemleri bulunur; ek basım ve sahiplikten vazgeçme için 2 TON platform hizmet ücreti alınır, gas ayrıca ödenir.

## Önkoşullar

1. Tonkeeper cüzdanı ([Tonkeeper cüzdan kurulumu rehberi](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)).
2. Hedef tokenı elinde tutan veya yöneten cüzdan; yalnızca token bilgilerini görüntüleyecekseniz cüzdan bağlamanız gerekmez.
3. Hedef tokenın adı, kısaltması veya Jetton ana sözleşme adresi.
4. Ek basım ve sahiplikten vazgeçme için 2 TON hizmet ücreti alınır; transfer, yakma ve meta veri güncelleme için yalnızca zincir üstü gas ödenir, kesin tutar cüzdan onay ekranındaki miktardır.

## Adımlar

### 1. Token yönetimini açın ve cüzdanı bağlayın

Sayfayı açın: [https://ton.gtokentool.com/management](https://ton.gtokentool.com/management)

Sağ üstteki "Cüzdanı bağla"ya tıklayın, Tonkeeper’ı seçip onaylayın. Bağlantıdan sonra sayfa, cüzdanın elinde tuttuğu veya yönettiği Jetton’ları listeler.

<figure><img src="../.gitbook/assets/ton-manage-list-2026-12.png" alt="Token yönetimi listesi"><figcaption><p>Token yönetimi: listeleme, arama ve token açma</p></figcaption></figure>

### 2. Tokenı bulun

* **Listeden giriş:** Cüzdanı bağladıktan sonra "Token listesi"nde ad, kısaltma veya bakiyeye göre tokenı bulup detayına tıklayın.
* **Adresle açma:** Arama alanına Jetton ana sözleşme adresini yapıştırıp "Aç"a tıklayın; cüzdan bağlamadan da token bilgilerini görüntüleyebilirsiniz.

### 3. Token bilgilerini görüntüleyin

Token detay sayfasında token adı, kısaltma, toplam arz, holder adresi sayısı, ondalık, yönetici adresi ve meta veri durumu gösterilir. Yönetici ayrıca "Ek basım", "Tokenı düzenle" ve "Sahiplikten vazgeç" girişlerini görür; sağdaki "Cüzdanım" bölümünden doğrudan transfer yapabilirsiniz.

<figure><img src="../.gitbook/assets/ton-manage-token-2026-12.png" alt="Token detay sayfası"><figcaption><p>Kırmızı kutu: ek basım, tokenı düzenle, sahiplikten vazgeç</p></figcaption></figure>

### 4. Transfer

Sağdaki "Cüzdanım" kartında şu alanları doldurun:

* **Alıcı cüzdan adresi**: TON adreslerinin birden fazla sürümü vardır; adresin tamamını mutlaka kontrol edin;
* **Transfer tutarı**: Token ondalığına göre girin; sayfa kullanılabilir bakiyeyi gösterir.

"Transfer"e tıklayın ve işlemi Tonkeeper’da onaylayın. Transferde yalnızca zincir üstü gas alınır, platform ek ücret almaz.

<figure><img src="../.gitbook/assets/ton-manage-transfer-2026-12.png" alt="Token transferi"><figcaption><p>Kırmızı kutu: alıcı adresi ve transfer tutarı; onayladıktan sonra "Transfer"e tıklayın</p></figcaption></figure>

### 5. Yönetici işlemleri

Token detay sayfası, mevcut cüzdanın yetkisine göre işlem girişlerini gösterir. Yönetici değilseniz ek basım, tokenı düzenle ve sahiplikten vazgeç seçenekleri görünmez.

#### Ek basım

Üstteki "Ek basım"a tıklayın, eklenecek miktarı girin; sayfa 2 TON platform hizmet ücretini bildirir, gas ayrıca ödenir. "Gönder"e tıklayıp cüzdanda onayladığınızda toplam arz artar.

<figure><img src="../.gitbook/assets/ton-manage-mint-2026-12.png" alt="Token ek basımı"><figcaption><p>Ek basım: miktarı girin, platform hizmet ücreti 2 TON</p></figcaption></figure>

#### Meta veri güncelleme

"Tokenı düzenle"ye tıklayarak logoyu değiştirebilir, token tam adını, kısaltmayı ve açıklamayı düzenleyebilirsiniz. Kontrol ettikten sonra "Kaydet"e tıklayın ve işlemi cüzdanda onaylayın.

<figure><img src="../.gitbook/assets/ton-manage-edit-2026-12.png" alt="Tokenı düzenle"><figcaption><p>Tokenı düzenle: logoyu değiştir, ad / kısaltma / açıklamayı düzenle</p></figcaption></figure>

#### Sahiplikten vazgeçme

Yönetici adresinin yanındaki "Sahiplikten vazgeç"e tıklayın; açılan pencerede vazgeçtikten sonra yapılamayacak işlemler listelenir: logoyu değiştirme, ek basım yapma, ad ve açıklamayı değiştirme. Onayladıktan sonra "Vazgeç"e tıklayın; platform hizmet ücreti 2 TON, gas ayrıca ödenir, işlem geri alınamaz.

<figure><img src="../.gitbook/assets/ton-manage-revoke-2026-12.png" alt="Sahiplikten vazgeçme"><figcaption><p>Sahiplikten vazgeçme: onaydan sonra geri alınamaz</p></figcaption></figure>

#### Yakma

Yakma token arzını azaltır ve yalnızca zincir üstü gas gerektirir; miktarı ve token sözleşmesini kontrol ettikten sonra imzalayın.

## Sonuç ve önemli notlar

* Transfer veya işlem başarılı olduktan sonra token detay sayfasındaki bakiye, toplam arz ve yönetici durumu güncellenir; işlemi TON blok gezgininde de kontrol edebilirsiniz.
* Ek basım ve sahiplikten vazgeçme için 2 TON platform hizmet ücreti alınır; diğer işlemlerde yalnızca zincir üstü gas ödenir, kesin tutar cüzdan onay ekranındaki miktardır.
* Sahiplikten vazgeçtikten sonra yönetici "Sahiplikten vazgeçildi" olarak görünür; bundan sonra ek basım yapılamaz, bilgiler değiştirilemez ve yetki geri alınamaz.
* Transfer, yakma ve sahiplikten vazgeçme geri alınamaz; imzalamadan önce adresi, miktarı ve token sözleşmesini kontrol edin.

## Sıkça sorulan sorular

### S: Yönetim sayfasında oluşturduğum tokenı göremiyorum?

**C:** Önce tokenı oluşturan veya elinde tutan cüzdanın bağlı olduğunu kontrol edin; ayrıca Jetton ana sözleşme adresini doğrudan yapıştırıp "Aç"a tıklayarak detay sayfasına girebilirsiniz.

### S: Ek basım ve sahiplikten vazgeçme ne kadar?

**C:** Her biri için 2 TON platform hizmet ücreti alınır; zincir üstü gas ayrıca ödenir, tutar cüzdan onay ekranında görünen miktardır.

### S: Sahiplikten vazgeçtikten sonra token bilgileri değiştirilebilir mi?

**C:** Hayır. Sahiplikten vazgeçme geri alınamaz; bundan sonra ek basım yapılamaz, ad, kısaltma, açıklama ve logo değiştirilemez.

### S: Transferde platform hizmet ücreti alınıyor mu?

**C:** Alınmıyor; platform yalnızca zincir üstü gas alır. Alıcı adresini ve miktarı kontrol ettikten sonra cüzdanda onaylamanız yeterlidir.

## GTokenTool ile bağlantı <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeleri takip edin](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına bakın](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> Risk uyarısı ve feragatname
>
> GTokenTool bu bildirimi önceden haber vermeksizin, herhangi bir zamanda ve herhangi bir gerekçeyle değiştirme, güncelleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgilendirme amaçlıdır. GTokenTool bu platformdaki hiçbir dijital varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Dijital varlıkların fiyatları yüksek dalgalanma gösterir; dijital varlık alıp satmak ciddi risk taşır. **Dikkatli yatırım yapın.**
