---
description: "Flap’te token oluşturun ve birden fazla cüzdanla ilk alımı aynı blokta tamamlayın; yalnızca iç havuzu bundle’lama veya oluşturup doğrudan dış havuza geçirme, standart/vergili token, kasa ve vanity adres desteklenir."
---

# Flap token oluşturma ve bundle alım rehberi

**[Aracı aç](https://www.gtokentool.com/tr/flap)** <!-- tool-cta -->

**GTokenTool Flap iç havuzu**, «Flap tokenı oluşturma» ve «birden fazla cüzdanla iç havuzda alım» adımlarını tek bir bundle’a paketler; oluşturma ve alımlar mümkün olduğunca aynı bloğa düşer. Sayfa iki çıkış yöntemi sunar:

* **Yalnızca iç havuzu bundle’la**: Oluşturma ve iç havuz alımları aynı blokta tamamlanır, dış havuza geçilmez;
* **Oluştur ve doğrudan dış havuza geçir**: İç havuz dolduktan sonra PancakeSwap’ta ilk alıma devam edilir (en az 3 cüzdan gerekir).

Tüm süreçte **tarayıcı cüzdanı bağlamanız gerekmez**; ödeme ve oluşturma işlemleri sayfada içe aktarılan veya oluşturulan cüzdanlarla yapılır, özel anahtarlar yalnızca yerel olarak imzalanır.

## Video rehberi

{% embed url="https://youtu.be/_ojrVjQIZ9g" %}

## Önkoşullar

1. Bir bilgisayar veya bir telefon.
2. BSC cüzdanı ([MetaMask cüzdan kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md)).
3. Birden fazla **yeni** cüzdan adresi: 1. cüzdan oluşturma ve ödemeyi üstlenir; yalnızca iç havuzu bundle’lamak için en az 1, oluşturup doğrudan dış havuza geçirmek için en az 3 cüzdan gerekir (1 oluşturma, 1 iç havuz, 1 dış havuz).
4. 1. cüzdanda yeterli BNB: hizmet ücreti + oluşturma masrafı + ağ ücreti; diğer cüzdanların her biri yaklaşık 0.001 BNB ağ ücreti ayırmalıdır.
5. Her cüzdanın alım tutarı.

{% hint style="info" %}
Bu yazıdaki ekran görüntülerinde yer alan token adları, adresler ve bakiyeler yalnızca örnektir; işlem sırasında kendi tokenınızı ve cüzdanınızı kullanın.
{% endhint %}

## Adımlar

### 1. Flap iç havuzunu açın ve çıkış yöntemini seçin

`https://www.gtokentool.com/flap` adresine gidin ve sağ üstteki ağın **BNB Chain** olduğunu doğrulayın.

«Çıkış yöntemi» bölümünde seçim yapın:

* **Yalnızca iç havuzu bundle’la**: Yalnızca oluşturma + iç havuz alımı yapılır, dış havuza geçilmez;
* **Oluştur ve doğrudan dış havuza geçir**: İç havuz dolduktan sonra PancakeSwap’ta ilk alıma devam edilir, en az 3 cüzdan gerekir (1 oluşturma, 1 iç havuz, 1 dış havuz).

<figure><img src="../.gitbook/assets/en-bz-flap-page-top.png" alt=""><figcaption><p>Flap iç havuzu: önce ağı doğrulayın, sonra çıkış yöntemini seçin</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-launch-mode.png" alt=""><figcaption><p>Çıkış yöntemi: yalnızca iç havuzu bundle’la / oluştur ve doğrudan dış havuza geçir</p></figcaption></figure>

### 2. Cüzdanları hazırlayın

«Toplu cüzdanlar» bölümünde «Cüzdan oluştur» veya «Cüzdan içe aktar» düğmesine tıklayın:

* **Cüzdan oluştur**: Sayıyı girip «Oluştur» düğmesine tıklayın; cüzdanlar şifrelenerek yerel tarayıcıda saklanır. Oluşturduktan hemen sonra özel anahtarları dışa aktarıp yedekleyin.
* **Cüzdan içe aktar**: Her özel anahtarı ayrı satıra yapıştırın.

1. cüzdan oluşturmayı ve tüm hizmet ücretlerini öder; her cüzdan yaklaşık 0.001 BNB ağ ücreti ayırmalıdır. Hazır olduğunda «İleri» düğmesine tıklayın.

<figure><img src="../.gitbook/assets/en-bz-flap-wallets-step.png" alt=""><figcaption><p>01 Cüzdanları hazırlayın: cüzdan oluşturun veya içe aktarın, ilki oluşturma ve ödemeyi üstlenir</p></figcaption></figure>

### 3. Token bilgilerini girin

«Token bilgileri» bölümünde şunları doldurun:

* **Logo / medya URL**: Görsel yükleyin veya bağlantı yapıştırın; JPG / PNG / GIF / SVG gibi biçimler desteklenir, 1 MB’ı geçmemesi önerilir.
* **Token adı / token kısaltması / açıklama**.
* **Havuz tokenı**: Varsayılan **BNB**’dir (yerel coin); sayfada listelenen sık kullanılan coinleri/hisse tokenlarını da seçebilir veya doğrudan token sözleşme adresini yapıştırabilirsiniz.
* **Web sitesi / X / Telegram**: İsteğe bağlı.

Doldurduktan sonra «İleri» tıklanabilir hale gelir; görsel veya ad eksikse sihirbazın üstünde neyin eksik olduğu doğrudan belirtilir.

<figure><img src="../.gitbook/assets/en-bz-flap-token-details.png" alt=""><figcaption><p>02 Tokenı girin: logo, ad, kısaltma, açıklama, havuz tokenı ve sosyal bağlantılar</p></figcaption></figure>

### 4. Vergiyi ayarlayın (isteğe bağlı)

İşlem vergisi gerekmiyorsa bu adımı atlayabilirsiniz. Vergili token gerekiyorsa «Vergiyi etkinleştir» seçeneğini işaretleyip şunları doldurun:

* **Alım vergisi / satım vergisi**: 1%–10%;
* **«Kaz, çek, sat» koruma süresi**: 0–365 gün, 0 korumanın kapalı olduğu anlamına gelir;
* **Vergi dağılımı**: cüzdan payı, yakma, temettü ve likidite olmak üzere dört kalem; **toplamı 100% olmalıdır**;
* **Alıcı cüzdan**: Cüzdan payı 0 değilse zorunludur;
* **Temettü için minimum tutma**: Varsayılan 10000 adet;
* **Temettü para birimi**: Toplama para birimi, bu token veya özel bir token.

Sayfa «güncel toplam %x» değerini anlık gösterir; yalnızca 100% olduğunda devam edilebilir.

<figure><img src="../.gitbook/assets/en-bz-flap-tax-allocation.png" alt=""><figcaption><p>Vergi dağılımındaki dört kalemin toplamı 100% olmalıdır</p></figcaption></figure>

### 5. Kasayı etkinleştirin (isteğe bağlı)

Vergiyi kasa kurallarına göre yapılandırmanız gerekiyorsa «Daha fazla ayar göster» altındaki «Kasayı etkinleştir» seçeneğini işaretleyin. Kasa için önce verginin açılması ve BNB havuz tokenının kullanılması gerekir.

İşlem sırası: kasa fabrikasını seçin (veya adresi yapıştırın) → «Kasa parametrelerini oku» düğmesine tıklayın → kasanın istediği alanları doldurun → sonraki adıma geçin. Kasaya ihtiyacınız yoksa işareti kaldırılmış bırakın.

<figure><img src="../.gitbook/assets/en-bz-flap-vault.png" alt=""><figcaption><p>Kasa (Vault) isteğe bağlı bir özelliktir; önce verginin açılması ve BNB havuz tokenının kullanılması gerekir</p></figcaption></figure>

### 6. Alımları ayarlayın

«Alımları ayarla» adımına geçtiğinizde sayfa cüzdanları iç havuz ve dış havuz olarak iki gruba ayırır («Yalnızca iç havuzu bundle’la» seçildiğinde yalnızca iç havuz bulunur):

* Katılan her cüzdan için **0’dan büyük bir alım tutarı** girilmelidir;
* Tutarlar aynıysa «Toplu alım tutarı» + «Tümüne uygula» kullanabilirsiniz;
* Bakiyenin tamamıyla almak için «Tümünü bakiyeye göre maksimum yap» düğmesine tıklayın;
* Standart tokenlarda **cüzdan başına tutma üst sınırı (toplam arzın yaklaşık 2%’si)** vardır; iç havuzu tek seferde doldurmak istediğinizde sayfa kaç cüzdanın daha gerektiğini bildirir ve eksikleri otomatik oluşturabilir;
* Vergili tokenlarda cüzdan başına tutma sınırı yoktur; son işlem iç havuzu doldurur.

1. cüzdan oluşturmayı ve tüm hizmet ücretlerini öder, aynı zamanda alıma da katılabilir; diğer cüzdanlar sırayla iç havuz ve dış havuz alımlarına dağıtılır.

<figure><img src="../.gitbook/assets/en-bz-flap-buy-settings.png" alt=""><figcaption><p>03 Alımları ayarlayın: alım tutarlarını satır satır girin, sayfa ücretleri özetler</p></figcaption></figure>

### 7. Kontrol edin ve oluşturun

«Kontrol et ve oluştur» adımına geçtikten sonra önce **Yapılandırmayı kontrol et** düğmesine tıklayın:

* Kontrol, bu oluşturmada kullanılacak vanity adresi üretir (vergili tokenlar için 7777, standart tokenlar için 8888 son eki; araç otomatik olarak arar);
* Her işlemi bundle içinde simüle eder; **kontrol geçtiğinde işlem gönderilmez ve ücret alınmaz**;
* Kontrol geçtikten sonra «Oluşturmayı onayla» düğmesi tıklanabilir hale gelir.

**Oluşturmayı onayla** düğmesine tıkladığınızda sayfa yerel olarak imzalar ve gönderir: platform hizmet ücreti, token oluşturma ve cüzdan alımları birlikte bundle’a girer. Başarılı olduğunda «x işlem gönderildi» mesajı ve bu oluşturmada çıkan token sözleşme adresi gösterilir.

<figure><img src="../.gitbook/assets/en-bz-flap-review-create.png" alt=""><figcaption><p>04 Kontrol et ve oluştur: önce yapılandırmayı kontrol edin, sonra oluşturmayı onaylayın</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-check-passed.png" alt=""><figcaption><p>Kontrol geçti: işlem gönderilmedi ve ücret alınmadı</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bz-flap-created.png" alt=""><figcaption><p>Oluşturma başarılı: token adresi ve tamamlanan adımlar gösterilir</p></figcaption></figure>

## Sonuç ve önemli notlar

* «Yalnızca iç havuzu bundle’la» yalnızca oluşturma + iç havuz alımı yapar; «Oluştur ve doğrudan dış havuza geçir» PancakeSwap ilk alımına devam eder ve en az 3 cüzdan gerektirir.
* Standart tokenlarda cüzdan başına üst sınır toplam arzın yaklaşık 2%’sidir; iç havuzu tamamen doldurmak için birden fazla cüzdan gerekir. Vergili tokenlarda bu sınır yoktur.
* Vanity son ekleri araç otomatik üretir: vergili tokenlar 7777, standart tokenlar 8888. Yapılandırma kontrolü yalnızca hesaplama ve simülasyon yapar, işlem göndermez ve ücret almaz.
* Hizmet ücreti 10 ve daha az adres için adres başına 0.03 BNB, 10 adresi geçince adres başına 0.005 BNB’dir ve 1. cüzdan tarafından ödenir; ağ ücretleri ve cüzdanların alım tutarları ayrıca hesaplanır.
* Özel anahtarlar yalnızca yerel olarak imzalanır; yeni cüzdanlar kullanın ve oluşturma bittikten sonra hemen değiştirin.

## Sıkça sorulan sorular

### S: İki çıkış yöntemi arasında nasıl seçim yapmalıyım?

**C:** Yalnızca iç havuzda oluşturma ve ilk alımı tamamlamak istiyorsanız «Yalnızca iç havuzu bundle’la» seçin; token iç havuz dolduktan hemen sonra PancakeSwap’ta dış havuz ilk alımına da sahip olsun istiyorsanız «Oluştur ve doğrudan dış havuza geçir» seçin ve en az 3 cüzdan hazırlayın.

### S: Standart tokenlarda neden «şu kadar cüzdan daha gerekli» uyarısı çıkıyor?

**C:** Standart tokenlarda her cüzdan toplam arzın yaklaşık 2%’sinden fazlasını tutamaz. İç havuzu tek seferde doldurmak için yeterli sayıda cüzdana bölmek gerekir; sayfa kaç cüzdanın daha gerektiğini bildirir ve eksikleri otomatik oluşturabilir. Vergili tokenlarda bu cüzdan başına sınır yoktur.

### S: Bu özelliğin ücreti nedir?

**C:** Kademeli ücret: 10 ve daha az adres için **adres başına 0.03 BNB**, 10 adresi geçince tamamı **adres başına 0.005 BNB** olarak hesaplanır ve ilk cüzdan toplu öder. Oluşturma masrafı, alım tutarları ve cüzdanların ağ ücretleri ayrıca hesaplanır.

### S: «Yapılandırmayı kontrol et» ücret alır mı?

**C:** Almaz. Kontrol yalnızca vanity adres hesaplaması ve bundle simülasyonu yapar, işlem göndermez ve ücret kesmez; ancak kontrolden sonra «Oluşturmayı onayla» düğmesine tıkladığınızda gerçek gönderim yapılır.

### S: Vanity adres nedir?

**C:** Flap, oluşturulan token adresinin sabit bir son ek taşımasını ister: vergili tokenlarda 7777, standart tokenlarda 8888. Araç «Yapılandırmayı kontrol et» aşamasında salt değerini otomatik arayarak bu adresi üretir; elle bir işlem yapmanız gerekmez.

### S: Kasa mutlaka açılmalı mı?

**C:** Hayır. Kasa, seçilen kasa kurallarına göre vergi yapılandırmayı sağlayan ileri düzey bir özelliktir ve önce verginin açılmasını, BNB havuz tokenının kullanılmasını gerektirir; normal token çıkarma işlemlerinde işareti kaldırılmış bırakmanız yeterlidir.

### S: Özel anahtar güvenli mi?

**C:** Özel anahtarlar yalnızca tarayıcıda yerel olarak imzalanır, sunucuya yüklenmez. Bu iş için ayrı, yeni bir cüzdan kullanın ve oluşturma bittikten sonra hemen değiştirin.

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
