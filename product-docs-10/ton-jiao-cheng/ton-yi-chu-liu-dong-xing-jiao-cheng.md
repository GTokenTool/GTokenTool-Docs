---
description: "STON.fi havuzundan likidite çekin, LP payınıza göre iki varlığı geri alın."
---

# TON likidite çıkarma rehberi

**[Aracı aç](https://ton.gtokentool.com/fluidity/remove)** <!-- tool-cta -->

Likidite çıkarma aracı, STON.fi havuzundan likidite çekmek için kullanılır: Cüzdanda tuttuğunuz LP pozisyonunu seçersiniz, çıkış oranını belirlersiniz, onaydan sonra havuz LP payınıza göre baz tokenı ve kotasyon tokenını iade eder. Tek cüzdanla işlem yapabilir, birden fazla cüzdan içe aktararak toplu çıkış da yapabilirsiniz.

Platform hizmet ücreti **cüzdan işlemi başına 2 TON**'dur, zincir üstü gas ayrıca ödenir.

## Önkoşullar

1. LP tutan cüzdan veya içe aktarılacak özel anahtar / kurtarma ifadesi.
2. Çıkış yapacağınız havuzu ve LP miktarını belirleyin; LP’yi token listesinde veya STON.fi’de görebilirsiniz.
3. Platform hizmet ücreti cüzdan işlemi başına 2 TON’dur, zincir üstü gas ayrıca ödenir.
4. Çıkış, zincir üstünde uygulanma anındaki havuz durumuna göre iki varlığı iade eder; gerçek miktar önizlemeden biraz farklı olabilir.

## Adımlar

### 1. Likidite çıkarma sayfasını açın

Sayfayı açın: [https://ton.gtokentool.com/fluidity/remove](https://ton.gtokentool.com/fluidity/remove)

Sayfanın üstünde işlem modunu seçebilirsiniz:

* **Cüzdan işlemi**: Bağlı cüzdanı kullanır, cüzdan her adımda bir kez imzalar;
* **Özel anahtar işlemi**: Özel anahtar veya kurtarma ifadesi içe aktarılır, yerel imza kullanılır; birden fazla cüzdanla toplu çıkış için uygundur.

<figure><img src="../.gitbook/assets/ton-liq-remove-open-2026-12.png" alt="Likidite çıkarma"><figcaption><p>Likidite çıkarma sayfası</p></figcaption></figure>

### 2. LP pozisyonunu bulun ve seçin

Cüzdanı bağladıktan veya içe aktardıktan sonra "Yenile"ye tıklayın; sayfa "Likiditem" bölümünde adresin tuttuğu havuzları, LP bakiyesini, LP payını ve değerlemesini listeler. Havuzu kontrol ettikten sonra "Seç"e tıklayın.

<figure><img src="../.gitbook/assets/ton-liq-remove-list-2026-12.png" alt="LP pozisyonu"><figcaption><p>Kırmızı kutu: çıkış yapacağınız LP pozisyonunu seçin</p></figcaption></figure>

### 3. Çıkış oranını ayarlayın

**%25, %50, %75, %100** seçeneklerinden birini seçebilir veya özel bir LP miktarı girebilirsiniz. Sayfa, iade edilecek tahmini baz token ve kotasyon token miktarlarını gösterir.

<figure><img src="../.gitbook/assets/ton-liq-remove-percent-2026-12.png" alt="Çıkış oranı"><figcaption><p>Kırmızı kutu: %100’ü seçin veya özel bir oran girin</p></figcaption></figure>

### 4. İmzalayın ve kontrol edin

"N cüzdandan çıkış yap"a tıklayın ve işlemi cüzdanda onaylayın. Tamamlandıktan sonra cüzdandaki iki tokenın bakiyesini kontrol edin ve işlem sonucunu TON blok gezgininde doğrulayın.

<figure><img src="../.gitbook/assets/ton-liq-remove-submit-2026-12.png" alt="Çıkış düğmesi"><figcaption><p>Kırmızı kutu: kontrol ettikten sonra "1 cüzdandan çıkış yap"a tıklayın</p></figcaption></figure>

## Sonuç ve önemli notlar

* Cüzdanda onaydan sonra LP yakılır ve havuz, mevcut rezervlere ve LP payınıza göre iki varlığı iade ederse çıkış tamamlanmıştır.
* Platform hizmet ücreti cüzdan işlemi başına 2 TON’dur, zincir üstü gas ayrıca ödenir; birden fazla cüzdan ayrı ayrı imzalar ve ayrı ayrı ücretlendirilir.
* İade edilen gerçek miktar, zincir üstünde uygulanma anındaki havuz durumuna bağlıdır ve geçici kayıp (impermanent loss) etkisini içerdiği için önizlemeden biraz farklı olabilir.
* Çıkış geri alınamaz; imzalamadan önce havuzu, LP miktarını ve çıkış oranını kontrol edin.

## Sıkça sorulan sorular

### S: Çıkışta iki token da iade edilir mi?

**C:** Evet. LP yakıldıktan sonra havuz, mevcut rezervlere ve LP payınıza göre baz tokenı ve kotasyon tokenını iade eder; gerçek miktar zincir üstü uygulama sonucuna bağlıdır.

### S: Çıkışta ek fiyat riski var mı?

**C:** Var. Havuz oranı işlemlerle değişir; çıkış o andaki orana göre sonuçlanır ve geçici kayıp içerebilir. Önizleme yalnızca bir tahmindir.

### S: Birden fazla cüzdandan nasıl çıkış yapılır?

**C:** "Özel anahtar işlemi"ne geçin, birden fazla cüzdanın özel anahtarını veya kurtarma ifadesini içe aktarın, çıkış oranını seçip tek tek imzalayın; her cüzdanın hizmet ücreti ayrı hesaplanır.

### S: Çıkış ne kadar hizmet ücreti alıyor?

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
