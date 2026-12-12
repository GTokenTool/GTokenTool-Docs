---
description: "STON.fi üzerinde TON tokenı için likidite havuzu oluşturun ve başlangıç fiyatını ayarlayın."
---

# TON likidite oluşturma rehberi

**[Aracı aç](https://ton.gtokentool.com/fluidity/create)** <!-- tool-cta -->

Likidite oluşturma aracı, STON.fi üzerinde TON ile bir Jetton için işlem çifti oluşturmak amacıyla kullanılır: Tokenı seçersiniz, iki taraftaki miktarları girersiniz, ilk yatırımın oranı başlangıç fiyatını belirler; onayladıktan sonra cüzdanda imzalayıp havuzu açarsınız ve LP alırsınız. Token çıktıktan sonra ilk açılış için uygundur.

Platform hizmet ücreti **cüzdan işlemi başına 2 TON**'dur, zincir üstü gas ayrıca ödenir; cüzdan bağlayabilir, dilerseniz özel anahtar veya kurtarma ifadesiyle yerel imza da kullanabilirsiniz.

## Önkoşullar

1. Tonkeeper cüzdanı ([Tonkeeper cüzdan kurulumu rehberi](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)) veya içe aktarılacak özel anahtar / kurtarma ifadesi.
2. Cüzdanda yeterli TON ve eşleştirilecek Jetton; iki tarafın değeri planladığınız açılış fiyatına göre hazırlanmalıdır.
3. Hedef Jetton’ın ana sözleşme adresi.
4. Platform hizmet ücreti cüzdan işlemi başına 2 TON’dur, zincir üstü gas ayrıca ödenir; birden fazla cüzdan içe aktardığınızda ücret cüzdan sayısına göre hesaplanır.

## Adımlar

### 1. Likidite oluşturma sayfasını açın

Sayfayı açın: [https://ton.gtokentool.com/fluidity/create](https://ton.gtokentool.com/fluidity/create)

<figure><img src="../.gitbook/assets/ton-liq-create-open-2026-12.png" alt="Likidite oluşturma"><figcaption><p>Likidite oluşturma sayfası</p></figcaption></figure>

### 2. Cüzdanı hazırlayın

* **Bağlı cüzdan**: Sağ üstteki bağlı cüzdanı doğrudan kullanırsınız, özel anahtar girmeniz gerekmez;
* **Özel anahtar / kurtarma ifadesi**: Cüzdan bölümünde içe aktarın; anahtarlar yalnızca yerel imza için kullanılır, yüklenmez.

İçe aktarmadan sonra sayfa cüzdan adresini ve TON bakiyesini gösterir.

<figure><img src="../.gitbook/assets/ton-liq-create-wallet-2026-12.png" alt="Cüzdanı hazırlama"><figcaption><p>Cüzdanı bağlayın veya aşağıda özel anahtar / kurtarma ifadesi içe aktarın</p></figcaption></figure>

### 3. DEX seçin

"DEX seçimi" bölümünde **STON.fi**'yi onaylayın. Şu anda yalnızca STON.fi destekleniyor, diğer DEX’lerin entegrasyonu sürüyor.

<figure><img src="../.gitbook/assets/ton-liq-create-dex-2026-12.png" alt="DEX seçimi"><figcaption><p>Kırmızı kutu: STON.fi’yi seçin</p></figcaption></figure>

### 4. Token A ve Token B’yi ayarlayın

* **Token A**: Varsayılan olarak TON ana parasıdır; havuza koyacağınız TON miktarını girin;
* **Token B**: Jetton ana sözleşme adresini arayın veya yapıştırın; havuza koyacağınız token miktarını girin;
* Sayfa, iki taraftaki miktarlara göre **tahmini başlangıç fiyatını** ve **tahmini LP** miktarını hesaplar.

İlk yatırımın oranı havuzun başlangıç fiyatıdır. Örneğin 100 TON ve 10,000 token koyarsanız başlangıç fiyatı 1 TON = 100 token olur.

<figure><img src="../.gitbook/assets/ton-liq-create-tokens-2026-12.png" alt="Token A/B ayarlama"><figcaption><p>Kırmızı kutu: Token B’yi seçin, sonra iki taraftaki miktarları girin</p></figcaption></figure>

### 5. Kayma ve ücretleri kontrol edin

* **Kayma (slippage, %)**: Varsayılan %1’dir; tahmini LP bu orana göre aşağı çekilir ve alacağınız en düşük LP miktarı olur;
* **Hizmet ücreti**: Cüzdan işlemi başına 2 TON, ayrıca zincir üstü gas ödenir;
* Cüzdandaki TON ve Jetton bakiyesinin yeterli olduğunu kontrol edin.

<figure><img src="../.gitbook/assets/ton-liq-create-slippage-2026-12.png" alt="Kayma ve ücretler"><figcaption><p>Kırmızı kutu: kayma; altta hizmet ücreti açıklaması</p></figcaption></figure>

### 6. Likiditeyi oluşturun

"Likidite oluştur"a tıklayın ve işlemi cüzdanda onaylayın. Zincire yazılması tamamlandığında havuz STON.fi’de görünür ve LP cüzdanınıza gelir.

<figure><img src="../.gitbook/assets/ton-liq-create-submit-2026-12.png" alt="Likidite oluşturma düğmesi"><figcaption><p>Kırmızı kutu: likidite oluştur; cüzdan bağlanıp bilgiler girildikten sonra düğme etkinleşir</p></figcaption></figure>

## Sonuç ve önemli notlar

* Cüzdanda onaydan sonra sayfa havuz bilgilerini ve LP miktarını gösteriyorsa oluşturma başarılıdır; STON.fi’de veya TON blok gezgininde kontrol edebilirsiniz.
* Başlangıç fiyatı ilk yatırımın oranıyla belirlenir; havuz açıldıktan sonra likidite ekleme veya çıkarma ile ve işlemlerle havuz oranı değişir, ancak fiyat doğrudan değiştirilemez.
* Platform hizmet ücreti cüzdan işlemi başına 2 TON’dur, zincir üstü gas ayrıca ödenir; birden fazla cüzdan içe aktarırsanız ücret cüzdan sayısına göre hesaplanır.
* Havuz açmadan önce token sözleşme adresini ve miktarları kontrol edin; açıldıktan sonra havuzdaki varlıklar payınıza göre kilitlenir, çıkış için likidite çıkarma işlemi gerekir.

## Sıkça sorulan sorular

### S: Başlangıç fiyatı nasıl belirlenir?

**C:** İlk yatırımda konan iki tarafın miktar oranıyla belirlenir. 100 TON ve 10,000 token koyarsanız başlangıç fiyatı 1 TON = 100 token olur.

### S: Havuz oluşturmak ne kadar?

**C:** Platform hizmet ücreti cüzdan işlemi başına 2 TON’dur, zincir üstü gas ayrıca ödenir; tutar cüzdan onay ekranında görünen miktardır.

### S: Doğrudan STON.fi’de havuz açmaktan farkı ne?

**C:** Burada token seçimi, miktar girişi, başlangıç fiyatı ve LP hesabı tek sayfada toplanmıştır ve cüzdan içe aktararak toplu işlem yapılabilir; platform cüzdan işlemi başına 2 TON hizmet ücreti alır. Doğrudan STON.fi’de işlem yaparsanız bu hizmet ücreti alınmaz, ancak adımlar daha fazladır.

### S: Oluşturduktan sonra başlangıç fiyatı değiştirilebilir mi?

**C:** Doğrudan değiştirilemez. Fiyat, havuzdaki iki tarafın mevcut varlık oranıyla belirlenir; sonradan yalnızca likidite ekleme veya çıkarma ve işlemlerle oran değişebilir.

### S: Diğer DEX’ler destekleniyor mu?

**C:** Şu anda yalnızca STON.fi destekleniyor, diğer DEX’lerin entegrasyonu sürüyor.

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
