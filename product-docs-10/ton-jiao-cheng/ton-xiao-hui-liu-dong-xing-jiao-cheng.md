---
description: "LP tokenlarını kara delik adresine göndererek bu likiditeyi kalıcı olarak yakın."
---

# TON likidite yakma rehberi

**[Aracı aç](https://ton.gtokentool.com/fluidity/burn)** <!-- tool-cta -->

Likidite yakma aracı, cüzdandaki STON.fi LP tokenlarını kara delik adresine göndererek dolaşımdan kalıcı olarak çıkarmak için kullanılır. Yakma sonrasında kimse bu LP’leri geri alamaz, havuzdaki karşılık gelen likidite kalıcı olarak kilitlenir; bu **geri alınamaz** bir işlemdir.

Platform hizmet ücreti **cüzdan işlemi başına 2 TON**'dur, zincir üstü gas ayrıca ödenir; cüzdan bağlayabilir, dilerseniz özel anahtar veya kurtarma ifadesiyle yerel imza da kullanabilirsiniz.

## Önkoşullar

1. LP tutan cüzdan veya içe aktarılacak özel anahtar / kurtarma ifadesi.
2. Bu LP’leri artık geri almayacağınızdan emin olun; yakma sonrası geri dönüş yoktur.
3. Platform hizmet ücreti cüzdan işlemi başına 2 TON’dur, zincir üstü gas ayrıca ödenir.
4. Önce az miktarda LP ile bir deneme yapıp işlemin ve sayfa uyarılarının beklendiği gibi olduğunu doğrulamanız önerilir.

## Adımlar

### 1. Likidite yakma sayfasını açın

Sayfayı açın: [https://ton.gtokentool.com/fluidity/burn](https://ton.gtokentool.com/fluidity/burn)

Sayfanın üstünde işlem modunu seçebilirsiniz:

* **Cüzdan işlemi**: Bağlı cüzdanı kullanır, her adımda bir kez imzalar;
* **Özel anahtar işlemi**: Özel anahtar veya kurtarma ifadesi içe aktarılır, yerel imza kullanılır.

<figure><img src="../.gitbook/assets/ton-liq-burn-open-2026-12.png" alt="Likidite yakma"><figcaption><p>Likidite yakma sayfası</p></figcaption></figure>

### 2. LP pozisyonunu bulun ve seçin

Cüzdanı bağladıktan veya içe aktardıktan sonra "Yenile"ye tıklayın; sayfa "Likiditem" bölümünde adresin tuttuğu havuzları, LP bakiyesini ve payını listeler. Havuzu kontrol ettikten sonra "Seç"e tıklayın.

<figure><img src="../.gitbook/assets/ton-liq-burn-list-2026-12.png" alt="LP pozisyonu"><figcaption><p>Kırmızı kutu: yakacağınız LP pozisyonunu seçin</p></figcaption></figure>

### 3. Yakma miktarını girin ve geri alınamaz olduğunu onaylayın

%25, %50, %75, %100 seçeneklerinden birini seçin veya özel bir LP miktarı girin. Sayfa, yakılacak LP’yi, kalıcı olarak kilitlenecek değeri ve "yakma, LP’yi kara delik adresine gönderir, kimse geri alamaz" uyarısını gösterir.

<figure><img src="../.gitbook/assets/ton-liq-burn-percent-2026-12.png" alt="Yakma miktarı"><figcaption><p>Kırmızı kutu: %100’ü seçin veya miktarı girin; altta geri alınamazlık uyarısı</p></figcaption></figure>

### 4. Yakmayı imzalayın

Havuzu, LP miktarını ve geçici kayıp uyarısını kontrol ettikten sonra "N cüzdanda LP yak"a tıklayın ve işlemi cüzdanda onaylayın. Tamamlandıktan sonra TON blok gezgininde doğrulayın; LP bakiyesi azalır.

<figure><img src="../.gitbook/assets/ton-liq-burn-submit-2026-12.png" alt="Yakma düğmesi"><figcaption><p>Kırmızı kutu: kontrol ettikten sonra "1 cüzdanda LP yak"a tıklayın</p></figcaption></figure>

## Sonuç ve önemli notlar

* İşlem başarılı olduğunda LP tokenları kara delik adresine gönderilir; bu likidite kalıcı olarak havuzda kalır ve geri alınamaz.
* Platform hizmet ücreti cüzdan işlemi başına 2 TON’dur, zincir üstü gas ayrıca ödenir; birden fazla cüzdan ayrı ayrı imzalar ve ayrı ayrı ücretlendirilir.
* Yakma, havuzdaki tokenları değil yalnızca karşılık gelen LP makbuzunu yakar; havuzdaki varlıklar yerinde kalır, ancak bu payın kontrolünden kalıcı olarak vazgeçilir.
* Yakma geri alınamaz; imzalamadan önce havuzu, LP miktarını ve projeye etkisini kontrol edin.

## Sıkça sorulan sorular

### S: LP yakmak havuzdaki tokenları da yakar mı?

**C:** Hayır. Tokenlar havuzda kalır, ancak karşılık gelen payın LP makbuzu kalıcı olarak yakılır; bu nedenle bu likidite artık geri alınamaz.

### S: Yakma sonrası geri dönüş var mı?

**C:** Yok. LP kara delik adresine gider, hiç kimse geri alamaz; işlem geri alınamaz.

### S: Yakma ile likidite çıkarma arasındaki fark ne?

**C:** Likidite çıkarma LP’yi yakar ve iki taraftaki varlıkları geri alır; likidite yakma yalnızca LP’yi yakar ve karşılık gelen likiditeyi kalıcı olarak havuzda kilitler.

### S: Yakma ne kadar hizmet ücreti alıyor?

**C:** Platform hizmet ücreti cüzdan işlemi başına 2 TON’dur, zincir üstü gas ayrıca ödenir; tutar cüzdan onay ekranında görünen miktardır.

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
