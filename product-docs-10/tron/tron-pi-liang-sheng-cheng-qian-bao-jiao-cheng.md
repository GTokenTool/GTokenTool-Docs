# Tron'da toplu cüzdan oluşturma rehberi

**[Aracı aç](https://tron.gtokentool.com/wallet)** <!-- tool-cta -->

GTokenTool'un toplu cüzdan oluşturma aracıyla tek seferde birden çok TRON cüzdan adresi ve özel anahtarı üretebilirsiniz: adedi girip «Oluştur»a basın, anahtar çiftleri tarayıcınızda yerel olarak oluşturulur, tablo adresleri ve özel anahtarları birlikte listeler, sonucun tamamını XLSX olarak dışa aktarabilirsiniz. Toplu gönderim ve toplu toplama öncesinde yan cüzdan hazırlamak için idealdir.

Tek seferde oluşturulacak adet için üst sınır yoktur; adet arttıkça süre uzar. Yeni cüzdanların başlangıç bakiyesi **0 TRX, 0 enerji**dir; işlem başlatabilmek için önce TRX aktarmanız gerekir.

## Önkoşullar

1. Cüzdanları üretmeden önce ağ bağlantısını kesmenizi öneririz; bu, özel anahtarların çevrimiçi ortamda açığa çıkma riskini azaltır.
2. Kaç adet üreteceğinizi belirleyin; tek seferde üst sınır yoktur, adet arttıkça süre uzar ve sayfa takılırsa partiler hâlinde ilerlemeniz önerilir.
3. Çevrimdışı bir saklama yeri hazırlayın (USB bellek, internete bağlı olmayan bilgisayar vb.); dışa aktarılan dosya düz metindir.
4. Dışa aktarılan dosyanın cüzdanın kontrolü anlamına geldiğini bilin: dosyayı ele geçiren kişi bu adreslerdeki varlıkları kullanabilir.

## Adımlar

### 1. Toplu cüzdan oluşturma sayfasını açın

Sayfayı açın: [https://tron.gtokentool.com/wallet](https://tron.gtokentool.com/wallet)

Sayfa cüzdan bağlamanızı gerektirmez; adedi girip oluşturmanız yeterlidir.

<figure><img src="../.gitbook/assets/en-tron2-wallet-page.png" alt="Toplu cüzdan oluşturma"><figcaption><p>Toplu cüzdan oluşturma</p></figcaption></figure>

### 2. Adedi girin

«Cüzdan adedi» alanına üretmek istediğiniz sayıyı girin; tek seferde üst sınır yoktur.

### 3. «Oluştur»a tıklayın

«Oluştur»a tıklayın; anahtar çiftleri sayfa içinde yerel rastgele sayılarla, TronWeb ile aynı secp256k1 yolunu izleyerek üretilir ve sunucuya yüklenmez. Üretim sırasında «Oluşturuluyor… x / toplam» ve bir ilerleme çubuğu görünür; adet büyükse istediğiniz an «Durdur»a basabilirsiniz, o ana kadar üretilen cüzdanlar korunur. Üretim bitince tablo her cüzdanın adresini ve özel anahtarını listeler.

<figure><img src="../.gitbook/assets/en-tron2-wallet-result.png" alt="Üretim sonucu"><figcaption><p>Üretim sonucu (ekran görüntüsündeki özel anahtarlar maskelenmiştir)</p></figcaption></figure>

### 4. Dışa aktarın veya kopyalayın

* **İndir**: «İndir»e tıklayarak sonucun tamamını, adres ve özel anahtar olmak üzere iki sütun hâlinde XLSX olarak dışa aktarın.
* **Tek adresi kopyala**: bir satırdaki adres hücresine tıklayın, yalnızca o adres kopyalanır.

### 5. Çevrimdışı saklayın

Dışa aktarılan içerik düz metindir; nakit para gibi saklayın: çevrimdışı bir cihazda tutun, sohbet uygulamalarına veya bulut sürücülerine göndermeyin. Yalnızca hemen kullanacağınız cüzdanları araca aktarın.

{% hint style="warning" %}
Sunucu bu cüzdanlarla ilgili hiçbir bilgiyi saklamaz. Dışa aktarılan dosya kaybolursa veya sızarsa geri alınamaz ya da iptal edilemez; kullanmadan önce mutlaka yedek alın.
{% endhint %}

## Sonuç ve önemli notlar

* Cüzdan adresleri ve özel anahtarlar tarayıcınızda üretilir; platform özel anahtarları almaz.
* Dışa aktarılan XLSX düz metindir ve adres ile özel anahtar olmak üzere iki sütun içerir; dosyayı ele geçiren, bu adreslerdeki varlıklara da sahip olur.
* Yeni cüzdanlar 0 TRX ve 0 enerjiyle başlar; transfer yapabilmek veya hizmet ücreti ödeyebilmek için önce TRX aktarmanız gerekir.
* Tek seferde üst sınır yoktur; adet arttıkça üretim yavaşlar ve daha fazla bellek kullanır, sayfa takılırsa partiler hâlinde üretin.
* Üretim sırasında ilerleme gösterilir ve istediğiniz an durdurabilirsiniz; üretilmiş cüzdanlar korunur ve dışa aktarılabilir.
* Üretim sırasında ağ bağlantısını kesmeniz, üretimden sonra da vakit kaybetmeden çevrimdışı yedek almanız önerilir.

## Sıkça sorulan sorular

### S: Üretilen cüzdanlar gerçekten bana mı ait?

**C:** Evet. Anahtar çiftleri tarayıcınızda oluşturulur ve hiçbir yere gönderilmez; dışa aktarılan dosyayı ele geçiren kişi bu adreslerdeki varlıklara sahip olur.

### S: Dışa aktarılan dosya kaybolursa geri getirilebilir mi?

**C:** Hayır. Sunucu bu cüzdanlarla ilgili hiçbir bilgiyi saklamaz; dosya kaybolursa cüzdan da kaybolmuş olur.

### S: Yeni cüzdanda bakiye var mı?

**C:** Hayır. Yeni üretilen cüzdan 0 TRX ve 0 enerjiyle başlar; transfer başlatmak için önce TRX aktarmanız gerekir.

### S: Tek seferde kaç cüzdan üretebilirim?

**C:** Tek seferde üst sınır yoktur. Adet arttıkça üretim yavaşlar ve bellek kullanımı artar; sayfa takılırsa partiler hâlinde üretin.

### S: Özel anahtarlar sunucuya yükleniyor mu?

**C:** Hayır. Anahtar çiftleri sayfada yerel olarak üretilir; platformun sunucusu bu sürece katılmaz ve özel anahtarları saklamaz.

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
