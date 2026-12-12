# Tron'da toplu toplama rehberi

**[Aracı aç](https://tron.gtokentool.com/collect)** <!-- tool-cta -->

GTokenTool'un toplu toplama aracı, birden çok cüzdandaki TRX veya TRC-20 varlığını tek bir adreste biriktirmenizi sağlar: kaynak cüzdanların özel anahtarlarını yapıştırın, toplama hedefini ve tutarı belirleyin, araç her işlemi sırayla imzalayıp gönderir.

Platformun hizmet ücreti **toplanan her adres için 2 TRX**'tir; ağ enerjisi ayrıca hesaplanır. Kaynak adreste enerji yoksa araç önce **65.000** enerji kiralayıp öyle gönderir. Özel anahtarlar yalnızca bu sayfanın belleğinde, yerel imzalama için kullanılır.

## Video rehberi

{% embed url="https://youtu.be/yYtEoT5L_wA" %}

## Önkoşullar

1. Varlıkların aktarılacağı bir hedef adres.
2. Kaynak cüzdanların özel anahtar listesi, her satıra bir tane. Yalnızca toplama için açtığınız geçici cüzdanları kullanmanızı öneririz; ana cüzdanınızın özel anahtarını buraya yapıştırmayın.
3. Ağ ücretini her kaynak cüzdan kendisi öder; bakiyesi hizmet ücretine yetmeyen adresler hatalı olarak listelenir.
4. TRC-20 toplarken token sözleşme adresini hazırlayın; TRX toplarken bu alanı boş bırakmanız yeterlidir.

## Adımlar

### 1. Toplama sayfasını açın

Sayfayı açın: [https://tron.gtokentool.com/collect](https://tron.gtokentool.com/collect)

Toplu toplama için ana cüzdanı bağlamanız gerekmez: varlıklar aşağıda yapıştırdığınız özel anahtarlardan gelir, hedef adresi ayrıca girersiniz.

### 2. Toplama hedefini ayarlayın

* **Token sözleşme adresi**: boş bırakırsanız TRX toplanır; TRC-20 sözleşme adresi girerseniz o token toplanır. TRC-20 toplarken cüzdandaki TRX de beraberinde aktarılmaz.
* **Toplama adresi**: varlıkların aktarılacağı adres; tüm kaynak cüzdanlar bu adrese gönderir.
* **Cüzdan başına tutar**: boş bırakırsanız mevcut varlığın **tüm bakiyesi** toplanır; sabit bir miktar da girebilirsiniz.

TRX toplarken hizmet ücreti ve bant genişliği ücreti kaynak cüzdandan düşülür.

<figure><img src="../.gitbook/assets/en-tron2-collect-target.png" alt="Toplama hedefini ayarlama"><figcaption><p>Toplama adresini ve cüzdan başına tutarı girin</p></figcaption></figure>

### 3. Kaynak cüzdanları içe aktarın

Özel anahtar alanına cüzdan özel anahtarlarını yapıştırın, her satıra bir tane; virgül veya boşlukla ayırarak da girebilirsiniz.

Özel anahtarlar yalnızca bu sayfanın belleğinde, yerel imzalama için kullanılır: yüklenmez, tarayıcı depolamasına yazılmaz, hiçbir sunucuya gönderilmez. Buraya yalnızca toplama için açtığınız geçici cüzdanları girin, ana cüzdanınızın özel anahtarını yapıştırmayın.

<figure><img src="../.gitbook/assets/en-tron2-collect-import.png" alt="Kaynak cüzdanları içe aktarma"><figcaption><p>Her satıra bir özel anahtar; imzalama yalnızca yerelde yapılır</p></figcaption></figure>

### 4. Ücretleri ve hatalı adresleri kontrol edin

* **Hizmet ücreti**: toplanan her adres için 2 TRX; sayfa önce toplamı çıkarır.
* **Ağ enerjisi**: ayrıca hesaplanır. Kaynak adreste enerji yoksa araç önce 65.000 enerji kiralayıp gönderir; TRX toplarken bu maliyet kaynak cüzdandan düşülür.

Bakiyesi hizmet ücretini karşılamayan adresler önce hatalı olarak listelenir ve doğrudan imzalanmaz.

<figure><img src="../.gitbook/assets/en-tron2-collect-fee.png" alt="Ücretleri kontrol etme"><figcaption><p>Adres başına 2 TRX hizmet ücretini kontrol edip «Toplamayı başlat»a tıklayın</p></figcaption></figure>

### 5. Toplamayı başlatın

«Toplamayı başlat»a tıklayın ve istemleri onaylayın. İşlemler 5'erli partiler hâlinde gönderilir, bakiye sorgusu ise 4 adres eşzamanlı yapılır.

«Cüzdan başına tutar» boşsa tüm bakiye toplanır; sabit bir miktar girdiyseniz her kaynak cüzdandan yalnızca o kadar aktarılır, kalanı cüzdanda kalır.

{% hint style="warning" %}
Tutar girmezseniz bu araç cüzdandaki varlığın tamamını aktarır. İlk kullanımda küçük bir cüzdanla bir kez deneyin; hedef adresin ve tutarın doğru olduğundan emin olduktan sonra tüm listeyi çalıştırın.
{% endhint %}

## Sonuç ve önemli notlar

* Hizmet ücreti toplanan her adres için 2 TRX'tir, ağ enerjisi ayrıca hesaplanır.
* TRC-20 toplarken cüzdandaki TRX de aktarılmaz; TRX toplarken hizmet ücreti ve bant genişliği ücreti düşülür.
* «Cüzdan başına tutar» boşsa tüm bakiye toplanır; sabit miktar girildiğinde kalan kısım kaynak cüzdanda kalır.
* Kaynak adreste enerji yoksa önce 65.000 enerji kiralanır; TRX toplarken bu maliyet kaynak cüzdandan düşülür.
* Özel anahtarlar yalnızca bu sayfanın belleğinde imzalama için kullanılır, sunucuya yüklenmez ve tarayıcı depolamasına yazılmaz.

## Sıkça sorulan sorular

### S: Özel anahtarlar yükleniyor mu?

**C:** Hayır. Özel anahtarlar yalnızca sayfanın belleğinde bulunur; işlem tarayıcıda oluşturulup imzalanır, dışarıya yalnızca imzalanmış işlem gönderilir.

### S: Neden önce küçük bir adresle denemeliyim?

**C:** Toplama, yapıştırdığınız özel anahtarlarla gerçek varlıkları taşır. Önce küçük bir adresle bir kez çalıştırmak, hedef adresin ve tutarın doğru olduğunu doğrulamanızı sağlar; sonra tüm listeyi çalıştırırsınız.

### S: 2 TRX neyin ücreti?

**C:** Bir adresi toplamanın hizmet ücretidir. Transfer için gereken ağ enerjisi ayrı bir kalemdir; kaynak adreste enerji yoksa geçici olarak kiralanır.

### S: Bir miktar bakiye bırakabilir miyim?

**C:** Evet. «Cüzdan başına tutar» alanına sabit bir miktar girin, kalan kısım kaynak cüzdanda kalır.

### S: TRC-20 toplarken TRX de aktarılır mı?

**C:** Hayır. TRC-20 toplarken yalnızca o token aktarılır; cüzdandaki TRX'e yalnızca TRX toplarken dokunulur.

## GTokenTool'a bağlanın

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeler için bizi takip edin](https://x.com/gtokentool)
* **Resmi belgeler**: [GitBook belgelerine göz atın](https://docs.gtokentool.com/)
* **Açık kaynak kodu**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberleri**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, herhangi bir zamanda tamamen kendi takdirine göre değiştirme, düzenleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük dalgalanma gösterir; sanal varlıklara yatırım yapmak ve işlem açmak ciddi risk taşır. **Lütfen dikkatli yatırım yapın.**
