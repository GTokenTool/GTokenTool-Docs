---
description: "Four.meme’de token oluştururken birden fazla cüzdanla ilk alımı aynı blokta tamamlayın. Logo yükleme, özel vergi ve cüzdan başına alım tutarı desteklenir."
---

# FOUR token oluşturma ve bundle alım rehberi

**[Aracı aç](https://www.gtokentool.com/tr/bundle)** <!-- tool-cta -->

**GTokenTool Four alanı**, «Four.meme tokenı oluşturma» ve «birden fazla cüzdanla ilk alım» adımlarını tek bir bundle’a paketler: oluşturma işlemi ile cüzdanların alımları mümkün olduğunca aynı bloğa düşer, token çıkarma ile ilk alım arasındaki ön koşma (front-run) penceresi daralır.

Tüm süreçte **tarayıcı cüzdanı bağlamanız gerekmez**; ödeme ve oluşturma işlemleri sayfada içe aktardığınız veya oluşturduğunuz cüzdanlarla yapılır, özel anahtarlar yalnızca yerel olarak imzalanır.

## Video rehberi

{% embed url="https://youtu.be/Z6dwlMSAwb0?si=6PkKVAq0GoyS4xI9" %}

## Önkoşullar

1. Bir bilgisayar veya bir telefon.
2. BSC cüzdanı ([MetaMask cüzdan kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md)).
3. Birden fazla **yeni** cüzdan adresi: en az 1 tane (oluşturma ve ödemeyi üstlenir); birden fazla cüzdanın ilk alıma katılmasını istiyorsanız daha fazlasını hazırlayın.
4. 1. cüzdanda yeterli BNB: hizmet ücreti + oluşturma masrafı + ağ ücreti; diğer cüzdanların her biri yaklaşık 0.001 BNB ağ ücreti ayırmalıdır.
5. Her cüzdanın alım tutarı (BNB veya seçilen havuz tokenı).

{% hint style="info" %}
Bu yazıdaki ekran görüntülerinde yer alan token adları, adresler ve bakiyeler yalnızca örnektir; işlem sırasında kendi tokenınızı ve cüzdanınızı kullanın.
{% endhint %}

## Adımlar

### 1. Four alanını açın ve ağı doğrulayın

`https://www.gtokentool.com/bundle` adresine gidin ve sağ üstteki ağın **BNB Chain** olduğunu doğrulayın.

Four alanı yalnızca BNB Chain ana ağında kullanılabilir; sayfanın üstünde «yalnızca BNB Chain» uyarısı görürseniz önce ağı değiştirin.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-01.png" alt=""><figcaption><p>Four alanı: Four.meme tokenı oluşturun ve birden fazla cüzdanla aynı blokta ilk alımı yapın</p></figcaption></figure>

### 2. Token bilgilerini girin ve logo yükleyin

«Token bilgileri» bölümünde şunları doldurun:

* **Logo URL**: Four.meme’de yükledikten sonra aldığınız `static.four.meme` görsel bağlantısını yapıştırın; ayrıntılar için [FOURMEME logo yükleme rehberi](fourmeme-upload-logo.md) sayfasına bakın. JPG / PNG / GIF / SVG desteklenir; görselin 1 MB’ı geçmemesi önerilir.
* **Token adı**: Örneğin `Four alanı demo tokenı`.
* **Token kısaltması**: Örneğin `FOURDEMO`.
* **Açıklama**: Tokenı tek cümleyle tanıtın.
* **Web sitesi / X / Telegram**: İsteğe bağlı; doldurursanız oluşturma parametrelerine eklenir.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-02.png" alt=""><figcaption><p>Token bilgilerini girin, logoyu yükleyin; sosyal bağlantılar isteğe bağlıdır</p></figcaption></figure>

### 3. Havuz tokenını seçin

«Havuz tokenı» varsayılan olarak **BNB**’dir ve alımlar doğrudan BNB ile yapılır; açılır listeden USDT, USD1, BUSD, U, DOGE, FIST seçebilir veya doğrudan token sözleşme adresini yapıştırabilirsiniz.

Sağ tarafta bu havuzun toplam toplama tutarı, ilk kademe tutarı ve fiyat kademeleri görünür; havuzların parametreleri farklıdır, sayfada gösterilen değerler geçerlidir.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-03.png" alt=""><figcaption><p>Havuz tokenını seçin; sağ tarafta toplam toplama tutarı ve fiyat kademeleri görünür</p></figcaption></figure>

### 4. Vergiyi ayarlayın (isteğe bağlı)

Vergiyi açmazsanız token standart olur, alım satımda vergi kesilmez. Vergili token gerekiyorsa «Vergiyi etkinleştir» seçeneğini işaretleyip şunları doldurun:

* **Alım vergisi / satım vergisi**: 1%–10%.
* **Verginin dağılımı**: cüzdan (pazarlama/bağış), yakma, temettü ve geri akış (likidite ekleme) olmak üzere dört kalem; **toplamı 100% olmalıdır**.
* **Cüzdan payı alıcı adresi**: Cüzdan payı 0 değilse zorunludur.
* **Temettü için minimum tutma**: Temettü almak için bu miktarın üzerinde token tutulmalıdır; en az 10000 adet.

Sayfa «güncel toplam %x» değerini anlık gösterir; yalnızca 100% olduğunda gönderilebilir.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-04.png" alt=""><figcaption><p>Vergi etkinleştirildiğinde dört kalemin toplamı 100% olmalıdır</p></figcaption></figure>

### 5. Cüzdanları içe aktarın veya oluşturun

«Toplu cüzdanlar» bölümünde «Cüzdan oluştur» veya «Cüzdan içe aktar» düğmesine tıklayın:

* **Cüzdan oluştur**: Sayıyı girip «Oluştur» düğmesine tıklayın; cüzdanlar şifrelenerek yerel tarayıcıda saklanır. Oluşturduktan hemen sonra özel anahtarları dışa aktarıp yedekleyin.
* **Cüzdan içe aktar**: Her özel anahtarı ayrı satıra yapıştırın.

Dikkat edilmesi gerekenler:

* Tüm cüzdanlarda **yeni adresler** kullanın;
* 1. cüzdan oluşturmayı ve tüm hizmet ücretlerini öder, bakiyesi yeterli olmalıdır;
* Her cüzdan alım ağ ücreti için yaklaşık 0.001 BNB ayırmalıdır;
* Özel anahtarlar yalnızca yerel olarak imzalanır, sunucuya yüklenmez ve diske yazılmaz; işlem bittikten sonra cüzdanları değiştirmeniz önerilir.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05a.png" alt=""><figcaption><p>Cüzdan yönetimi: özel anahtar içe aktarın veya doğrudan yeni cüzdan oluşturun</p></figcaption></figure>

### 6. Her cüzdanın alım tutarını ayarlayın

Tablodaki «Alım tutarı (BNB)» sütununu satır satır doldurun. Tutarlar aynıysa «Toplu alım tutarı» + «Tümüne uygula» kullanabilirsiniz; bakiyenin tamamıyla almak için ilgili satırdaki «Maks» düğmesine tıklayın.

Sayfa «toplam alım» ve hizmet ücretini özetler. 3 cüzdan örneğinde **5 işlem** gönderilir: oluşturma + hizmet ücreti + 3 alım.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-05.png" alt=""><figcaption><p>3 cüzdan oluşturun, alım tutarlarını satır satır girin</p></figcaption></figure>

### 7. «Oluştur ve ilk alımı yap» düğmesine tıklayın

Hizmet ücretini ve toplam alım tutarını doğruladıktan sonra «Oluştur ve ilk alımı yap» düğmesine tıklayın. Sayfa sırasıyla şunları yapar:

1. Four arayüzüne imzalı giriş yapar;
2. Logoyu yükler (yerel bir görsel seçtiyseniz);
3. Oluşturma parametrelerini hazırlar;
4. Bu oluşturmada üretilecek token adresini hesaplar;
5. Bundle’ın tamamını simüle eder: herhangi bir işlem geçmezse durur, ücret almaz;
6. Yerel olarak imzalar ve işlemleri gönderir.

Başarılı olduğunda altında bu oluşturmada çıkan **token sözleşme adresi** görünür; doğrudan kopyalayabilir veya «Piyasa değeri botuna git» düğmesiyle bu adresi taşıyarak işleme devam edebilirsiniz.

<figure><img src="../.gitbook/assets/en-kunbang-four-create-06.png" alt=""><figcaption><p>Hizmet ücretini ve toplam alımı doğrulayın, oluştur ve ilk alımı yap düğmesine tıklayın</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-four-create-created.png" alt=""><figcaption><p>Oluşturma başarılı: token adresi ve tamamlanan adımlar gösterilir</p></figcaption></figure>

## Sonuç ve önemli notlar

* Oluşturma, hizmet ücreti ve cüzdanların ilk alımları mümkün olduğunca aynı bloğa düşer; onay genellikle 1–2 dakika sürer, ancak en düşük fiyattan alım garantisi yoktur.
* Hizmet ücreti adres sayısına göre kademeli alınır: 10 ve daha az adres için adres başına 0.03 BNB, 10 adresi geçince adres başına 0.005 BNB; ilk cüzdan toplu öder. Oluşturma masrafı, alım tutarları ve cüzdanların ağ ücretleri ayrıca hesaplanır.
* Bundle’ın tamamı simüle edilir; herhangi bir işlem geçmezse süreç durur ve ücret alınmaz. Başarılı işlemden sonra sayfada gösterilen alt token sözleşme adresini kaydedin.
* Vergili tokenlarda dört kalemin toplamı 100% olmalıdır; oluşturduktan sonra değiştirmek çok zordur, göndermeden önce tekrar kontrol edin.
* Özel anahtarlar yalnızca yerel olarak imzalanır; yeni cüzdanlar kullanın ve oluşturma bittikten sonra hemen değiştirin.

## Sıkça sorulan sorular

### S: Bu özelliğin ücreti nedir?

**C:** Kademeli ücret: 10 ve daha az adres için **adres başına 0.03 BNB**, 10 adresi geçince tamamı **adres başına 0.005 BNB** olarak hesaplanır ve ilk cüzdan toplu öder. Oluşturma masrafı, alım tutarları ve cüzdanların ağ ücretleri ayrıca hesaplanır.

### S: Ne kadar BNB hazırlamalıyım?

**C:** 1. cüzdan «tüm hizmet ücretleri + oluşturma masrafı + kendi alım tutarı + ağ ücreti»ni karşılamalıdır; diğer cüzdanların her biri «alım tutarı + yaklaşık 0.001 BNB ağ ücreti» ayırmalıdır. Sayfadaki «toplam hizmet ücreti» ve «toplam alım» satırlarından doğrudan kontrol edebilirsiniz.

### S: Neden «simülasyon başarısız» uyarısı alıyorum?

**C:** En yaygın nedenler bir cüzdanda BNB yetersizliği, havuz tokenı bakiyesinin yetmemesi veya vergi dağılımının 100% olmamasıdır. Sayfa hangi işlemin geçmediğini belirtir; uyarıya göre eksikleri tamamlayıp yeniden deneyin, simülasyon aşamasında ücret alınmaz.

### S: Oluşturma başarılı olduktan sonra tokenı nerede görürüm?

**C:** Sayfa token sözleşme adresini gösterir; adresi Four.meme’de veya blok gezgininde görüntüleyebilirsiniz. Four.meme’in bonding curve’ü 100%’e ulaştığında token PancakeSwap’a taşınır; ayrıntılı kurallar için Four.meme’in resmi açıklamalarını esas alın.

### S: Standart token mı vergili token mı seçmeliyim?

**C:** İşlem vergisi gerekmiyorsa «Vergiyi etkinleştir» seçeneğini işaretlemeyin; pazarlama, temettü, yakma veya geri akış mekanizması gerektiğinde etkinleştirin. Vergi dağılımındaki dört kalemin toplamı 100% olmalıdır.

### S: Özel anahtar güvenli mi?

**C:** Özel anahtarlar yalnızca tarayıcıda yerel olarak imzalanır, sunucuya yüklenmez. Bu iş için ayrı, yeni bir cüzdan kullanın, oluşturma bittikten sonra hemen değiştirin ve uzun süre varlık tuttuğunuz cüzdanlarla işlem yapmayın.

## GTokenTool ile bağlantı kurun <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeler için bizi takip edin](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [Gitbook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposuna gidin](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video rehberi**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> Risk uyarısı ve sorumluluk reddi
>
> GTokenTool, bu duyuruyu önceden bildirimde bulunmaksızın, herhangi bir zamanda tamamen kendi takdirine bağlı olarak ve herhangi bir gerekçeyle değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük ölçüde dalgalanır ve sanal varlık alım satımı ciddi riskler taşır. **Lütfen dikkatli yatırım yapın.**
