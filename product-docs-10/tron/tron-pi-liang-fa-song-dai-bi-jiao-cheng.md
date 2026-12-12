# Tron'da toplu token gönderimi rehberi

**[Aracı aç](https://tron.gtokentool.com/batchSender)** <!-- tool-cta -->

GTokenTool'un toplu gönderim aracı, **tek bir cüzdandan** birden çok adrese TRX veya TRC-20 token göndermenizi sağlar: adres ve tutarları yapıştırın ya da dosya yükleyin, kontrol edip tek imzayla partiler hâlinde gönderin. Airdrop, ödül dağıtımı ve çok adresli transferler için idealdir.

Platformun hizmet ücreti **parti başına 30 TRX**'tir; bir parti en fazla **200** adres içerir, ücret adres başına alınmaz. Ağ enerjisi ayrıca hesaplanır. TRX ve herhangi bir TRC-20 token aynı akışla gönderilir.

## Video rehberi

{% embed url="https://youtu.be/DQ1YmRUB7MM" %}

## Önkoşullar

1. TronLink ya da TRON nesnesini sayfaya enjekte eden herhangi bir tarayıcı cüzdanı.
2. Göndereceğiniz TRX veya TRC-20 token ve alıcı listesi. Liste yalnızca iki sütun içerir: adres, tutar.
3. Cüzdanda yeterli TRX: her parti için 30 TRX hizmet ücreti ve ağ enerjisi. Liste 200 adresi aşarsa birden çok partiye bölünür.
4. Ağ olarak «Ana ağ»ı seçin. Toplu gönderim sözleşmesi yalnızca ana ağda dağıtılmıştır, test ağında bu özellik kapalıdır.

## Adımlar

### 1. Toplu gönderim sayfasını açın ve cüzdanı bağlayın

Sayfayı açın: [https://tron.gtokentool.com/batchSender](https://tron.gtokentool.com/batchSender)

Sağ üstteki «Cüzdanı bağla»ya tıklayıp TronLink'e yetki verin; ağ «Ana ağ»da kalsın.

<figure><img src="../.gitbook/assets/en-tron2-batch-connect.png" alt="Cüzdanı bağlama"><figcaption><p>Sağ üstten ağı doğrulayıp cüzdanı bağlayın</p></figcaption></figure>

### 2. Airdrop yapacağınız varlığı seçin

* **Token adresini boş bırakın**: yerel TRX gönderilir.
* **TRC-20 sözleşme adresini girin**: o token gönderilir. İlk gönderimde bu partinin toplam tutarını toplu gönderim sözleşmesine onaylamanız gerekir; ardından tek çağrıyla bakiyeniz adres adres aktarılır, her adres için ayrı imza gerekmez.

<figure><img src="../.gitbook/assets/en-tron2-batch-asset.png" alt="Airdrop varlığını seçme"><figcaption><p>Boş bırakırsanız TRX, sözleşme adresi girerseniz TRC-20 gönderilir</p></figcaption></figure>

### 3. Alıcı listesini hazırlayın

İki yöntem desteklenir:

* Doğrudan giriş alanına yapıştırın, her satıra bir adres.
* CSV, TXT veya XLSX dosyası yükleyin. Tabloda yalnızca iki sütun olmalı: adres, tutar. Eski `.xls` biçimi desteklenmez; dosyayı `.xlsx` ya da CSV olarak kaydedin.

Sayfada liste şablonu indirme bağlantısı vardır. Toplam tutar hesaplanmadan önce tekrar eden adresler tek işlemde birleştirilir ve sayfada listelenir.

<figure><img src="../.gitbook/assets/en-tron2-batch-address.png" alt="Alıcı listesini hazırlama"><figcaption><p>Listeyi yapıştırın ya da CSV / TXT / XLSX yükleyin</p></figcaption></figure>

### 4. Tutarları belirleyin

Liste hazır olduktan sonra tutarları iki şekilde belirlersiniz:

* **Sabit tutar**: tüm adreslere aynı miktar; girdikten sonra «Tümüne uygula»ya tıklayın.
* **Aralıkta rastgele**: en küçük ve en büyük değeri girin, satırlara rastgele dağıtılır, en fazla 6 ondalık basamak tutulur.

Tutarlar tokenın ondalık basamak sayısıyla uyumlu olmalıdır.

<figure><img src="../.gitbook/assets/en-tron2-batch-amount.png" alt="Tutar belirleme"><figcaption><p>Sabit tutar ya da aralıkta rastgele</p></figcaption></figure>

### 5. Önizlemeyi ve ücretleri kontrol edin

«Eşleşme önizlemesi» her satırdaki adresi ve tutarı karşılıklı olarak listeler; göndermeden önce satır satır kontrol edin.

Ücret iki parçadan oluşur:

* **Hizmet ücreti**: parti başına en fazla 200 adres, sabit 30 TRX.
* **Ağ enerjisi**: zincir üstü dry-run ile satır satır tahmin edilir; veri yoksa 32.000 enerji taban alınır ve üzerine %10 pay eklenir.

Liste 200 adresi aşarsa otomatik olarak ardışık partilere bölünür ve her parti için 30 TRX alınır.

<figure><img src="../.gitbook/assets/en-tron2-batch-fee.png" alt="Önizleme ve ücretleri kontrol etme"><figcaption><p>Eşleşme önizlemesini ve ücretleri kontrol edip «Airdrop'u başlat»a tıklayın</p></figcaption></figure>

### 6. İmzalayıp gönderin

Bir liste için yalnızca bir kez imza onayı vermeniz yeterlidir. «Airdrop'u başlat»a tıklayın ve TronLink penceresinde onaylayın; sayfanın sağ alt köşesi gönderim ilerlemesini ve işlem durumunu gösterir, işlem bitince sonuçları satır satır kontrol edebilirsiniz.

{% hint style="info" %}
TRC-20 gönderirken toplu gönderim sözleşmesine yalnızca bu partinin toplam tutarı onaylanır; cüzdanınızdaki diğer bakiyelere dokunulmaz.
{% endhint %}

## Sonuç ve önemli notlar

* Sayfa başarı bildirimi veriyor ve işlemi [TronScan](https://tronscan.org) üzerinde işlem hash'i ya da alıcı adresiyle doğrulayabiliyorsanız o parti zincire yazılmıştır.
* Parti başına en fazla 200 adres; daha uzun listeler birden çok partiye bölünür ve her parti için 30 TRX alınır.
* Tekrar eden adresler toplam tutar hesaplanmadan önce birleştirilir, böylece aynı kişiye iki kez ödeme yapılmaz.
* Toplu gönderim yalnızca ana ağda çalışır, test ağında bu özellik açık değildir.
* Ağ enerjisi dry-run ile tahmin edilir; gerçek tüketim zincirdeki değerdir.

## Sıkça sorulan sorular

### S: Toplu gönderimde ücret adres başına mı alınıyor?

**C:** Hayır, adres başına değil. Bir parti en fazla 200 adres için 30 TRX alınır; ayrıca o partinin ağ enerjisini ödersiniz. Yeni bir parti daha gönderirseniz yeniden 30 TRX alınır.

### S: Listede tekrar eden adresler ne oluyor?

**C:** Toplam tutar hesaplanmadan önce tek işlemde birleştirilir ve birleşik sonuç sayfada listelenir.

### S: Tek seferde en fazla kaç adrese gönderebilirim?

**C:** Bir partide 200 adres. Daha uzun liste otomatik olarak ardışık partilere bölünür ve her parti için ayrı ayrı 30 TRX hesaplanır.

### S: Test ağında neden toplu gönderim yapamıyorum?

**C:** Toplu gönderim sözleşmesi yalnızca ana ağda dağıtılıp yapılandırılmıştır; test ağında bu özellik kapalıdır.

### S: Özel anahtarımı platforma vermem gerekiyor mu?

**C:** Hayır. Cüzdanı bağladıktan sonra imzayı kendi cüzdanınız atar; platform özel anahtarınızı saklamaz.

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
