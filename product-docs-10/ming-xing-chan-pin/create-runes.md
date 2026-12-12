---
description: "Sabit birim fiyatla yeni arz düzenleyin; transferle basım desteklenir veya yalnızca Binance AI özel cüzdanları katılabilir."
---

# Yeni arz oluşturma (rune / inscription)

**[Aracı aç](https://www.gtokentool.com/tr/createInscription?chainId=56)** <!-- tool-cta -->

Yeni arz (çoğu zaman rune veya inscription olarak da anılır) «transfer et, bas» mantığıyla çalışan bir arz yöntemidir: kullanıcı sözleşme adresine bir miktar yerel coin gönderir, sözleşme «birim fiyat × adet» hesabıyla tokenları anında kullanıcının adresine basar. Onay gerekmez, ikinci bir işlem beklenmez.

GTokenTool’un yeni arz aracı bu süreci tek bir forma indirir: token adresini, birim fiyatı, adet başına miktarı ve alıcı adresi girin, dağıtım hazır. **Standart yeni arz** ve **Binance AI’ya özel** olmak üzere iki katılım biçimi desteklenir; toplam basım adedi ve adres başına üst sınır isteğe bağlı olarak ayarlanabilir.

İki katılım biçimi var: **standart yeni arz**a her cüzdan katılabilir; **Binance AI’ya özel** mod ise yalnızca Binance Agent ID taşıyan cüzdanları kabul eder, sayfa yalnızca Binance AI’ya yapıştırılacak talimatı verir. Bu mod şu an yalnızca BNB Chain ana ağında ve test ağında desteklenir.

## Önkoşullar

1. Bir EVM cüzdanı ([MetaMask kurulum rehberi](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)); cüzdanda dağıtım ücreti ve gas için az miktarda yerel coin bulunsun.
2. Arz için kullanılacak ERC-20 token ve oluşturucu cüzdanda yeterli miktar:
   * Yeni arz, kullanıcıların bastığı adet kadar tokenı onlara gönderir; oluşturucunun önce dağıtılacak sözleşmeye token onayı vermesi gerekir.
   * «Toplam basım adedi × adet başına miktar» kadar hazırlamanız önerilir; toplam belirlenmediyse en az fiilen satılacak miktarı karşılayacak kadar bulundurun.
3. Token işlemleri kapatılmalıdır. Aksi hâlde kullanıcılar yeni arzdan aldıkları tokenı havuza ekleyip arbitraj yapabilir, sonra dönüp katılabilir.
4. Token sahipliği kaybolmamalıdır, aksi hâlde sözleşme tokenları düzgün dağıtamayabilir.

## Adımlar

### 1. Cüzdanı bağlayın ve ağı seçin

[https://www.gtokentool.com/createInscription?chainId=56](https://www.gtokentool.com/createInscription?chainId=56) sayfasını açın ve sağ üstten cüzdanı bağlayın. Sayfanın üstündeki ağ bu dağıtımda kullanılacak zincirdir; ağı değiştirdiğinizde hizmet ücreti ve kullanılabilir özellikler de buna göre değişir.

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Yeni arz parametrelerini girin</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Binance AI’ya özel modu seçin</p></figcaption></figure>

### 2. Yeni arz parametrelerini girin

<figure><img src="../.gitbook/assets/en-mx-runes-form.png" alt=""><figcaption><p>Token adresini, birim fiyatı, adet başına miktarı ve alıcı adresi girin</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-ai.png" alt=""><figcaption><p>Standart yeni arz veya Binance AI’ya özel</p></figcaption></figure>

BNB Chain örneğinde şu alanları doldurun:

* **Token adresi (BNB ile fiyatlandırılır)**: arz edilecek ERC-20 token sözleşme adresi. Girdikten sonra sayfa adı, kısaltmayı ve ondalık basamağı otomatik okur.
* **Birim fiyat**: kullanıcının bir adet basmak için kaç BNB ödeyeceği.
* **Adet başına miktar**: bir adede kaç token karşılık geldiği. Token ondalık basamağına göre hesaplanır; ondalık 18 ise `10000` yazmak bir adette 10 bin token demektir.
* **Alıcı adres**: kullanıcıların basım sırasında ödediği BNB anında bu adrese geçer.

### 3. Gelişmiş ayarlar (isteğe bağlı)

«Gelişmiş: toplam basım adedi ve adres başına üst sınır» bölümünü açtığınızda şunları sınırlayabilirsiniz:

* **Toplam basım adedi (adet)**: toplamda kaç adet basılabileceği.
* **Adres başına basım üst sınırı (adet)**: her adresin en fazla kaç adet basabileceği; tek bir adresin tüm arzı kapmasını engeller.

<figure><img src="../.gitbook/assets/en-mx-runes-advanced.png" alt=""><figcaption><p>Toplam arzı ve adres başına üst sınırı ayarlayın</p></figcaption></figure>

### 4. Ücretleri kontrol edip oluşturun

Sayfanın altında şunlar gösterilir:

* **Dağıtım hizmet ücreti**: geçerli ağa göre fiyatlandırılır, sayfada gösterilen değer geçerlidir.
* **Platform işlem ücreti**: yeni arz satış tutarı üzerinden %2 alınır.
* **Yeni arz için hazırlanması gereken token miktarı**: geçerli toplam ve adet başına miktara göre hesaplanır.

Doğru olduğunu onayladıktan sonra `Oluşturmayı onayla`ya tıklayın ve cüzdanda dağıtım ücreti ile gas’ı ödeyin. Dağıtım başarılı olduğunda yeni arz anında basıma açılır.

<figure><img src="../.gitbook/assets/en-mx2-runes-submit.png" alt=""><figcaption><p>Dağıtım ücretini kontrol edip gönderin, cüzdanda onaylayın</p></figcaption></figure>

## Sonuç ve önemli notlar

* Her yeni arzın kendi detay sayfası vardır; bağlantıyı doğrudan kullanıcılara gönderip katılmalarını sağlayabilirsiniz.
* [Yeni arzlarım](https://www.gtokentool.com/createInscription/list?chainId=56) sayfasında satış ilerlemesini görebilir, istediğiniz zaman `Basımı kapat` veya `Basımı aç` ile durumu değiştirebilirsiniz. Kapattıktan sonra yeni basım kabul edilmez; önceden dağıtılmış tokenlar etkilenmez.
* Tüm projeler [yeni arz listesinde](https://www.gtokentool.com/fwlist) görünür; kullanıcılar token adresine göre arama yapabilir.

<figure><img src="../.gitbook/assets/en-mx-runes-mine.png" alt=""><figcaption><p>«Yeni arzlarım» bölümünden basım durumunu yönetin</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-list.png" alt=""><figcaption><p>Yeni arz listesi</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-runes-detail.png" alt=""><figcaption><p>Kullanıcıların gördüğü yeni arz detay sayfası</p></figcaption></figure>

## Sıkça sorulan sorular (SSS)

### S: Yeni arz, rune ve inscription aynı şey mi?

**C:** Bu platformda aynı ürün ailesini anlatır: sabit birim fiyat, transferle basım. Sayfalarda ortak ad «yeni arz»dır; eski kullanıcılar çoğu zaman «rune» veya «inscription» der.

### S: Kullanıcıların ödediği para platformdan mı geçiyor?

**C:** Hayır. Kullanıcıların basım sırasında ödediği yerel coin anında sizin girdiğiniz alıcı adrese geçer; platform yalnızca satış tutarı üzerinden %2 işlem ücreti alır.

### S: Oluşturduktan sonra birim fiyat, adet başına miktar veya toplam değiştirilebilir mi?

**C:** Hayır. Bu parametreler sözleşmeye yazılır; oluşturduktan sonra yalnızca basımı açıp kapatabilirsiniz. Parametre değiştirmek için yeni bir arz oluşturmanız gerekir.

### S: Token işlemlerini neden kapatmak zorundayım?

**C:** Yeni arz sözleşmesi sabit birim fiyatla token basar. Token havuzda işlem görüyorsa kullanıcılar önce havuzdan alıp sonra yeni arza katılabilir veya yeni arzdan aldıkları tokenı hemen havuza satarak arbitraj yapabilir; o zaman yeni arzın fiyatı anlamını yitirir.

### S: Standart yeni arz ile Binance AI’ya özel mod arasındaki fark ne?

**C:** Standart yeni arzda her cüzdan doğrudan transferle katılabilir; Binance AI’ya özel mod sözleşme düzeyinde yalnızca Binance Agent ID taşıyan cüzdanları kabul eder, sayfa sadece Binance AI’ya yapıştırılacak talimatı verir ve doğrudan basım düğmesi göstermez.

### S: Oluşturma genelde neden başarısız olur?

**C:** En yaygın nedenler: cüzdanda dağıtım ücretini karşılayacak yerel coin olmaması, token bakiyesi veya onayının yetersiz olması, tokenın hâlâ işlem görebilmesi ya da girilen adresin ERC-20 sözleşmesi olmaması. Sayfa göndermeden önce nedeni doğrudan listeler.

### GTokenTool ile bağlantı <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeler için bizi takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına bak](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret et](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> Risk uyarısı ve feragatname
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, dilediği zaman ve dilediği gerekçeyle değiştirme, güncelleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alıp satmak büyük risk taşır. **Yatırımınızı dikkatli yapın.**
