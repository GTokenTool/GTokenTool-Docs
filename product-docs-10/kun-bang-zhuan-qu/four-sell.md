---
description: "Elinizdeki FOUR.MEME iç havuz tokenlarını birden fazla adresten eşzamanlı satın: her adresin satış miktarı ayrı belirlenir, hepsi tek blokta paketlenir."
---

# FOUR tek tıkla satış rehberi

**[Aracı aç](https://www.gtokentool.com/tr/FourSell?chainId=56)** <!-- tool-cta -->

**GTokenTool tek tıkla satış**, birden fazla cüzdandaki tokenları aynı bundle’de satar: her cüzdan için satış miktarı ayrı ayrı girilir; onay, satış ve hizmet ücreti birlikte gönderilir ve mümkün olduğunca aynı bloğa düşer. Bu yazıda FOUR.MEME iç havuz tokenları örnek alınmıştır; PancakeSwap’a mezun olmuş tokenlar için [PancakeSwap V2 tek tıkla satış rehberi](pancakeswap-v2-sell.md) veya [PancakeSwap V3 tek tıkla satış rehberi](pancakeswap-v3-sell.md) sayfasını kullanın.

## Önkoşullar

1. Bir bilgisayar veya bir telefon.
2. BSC cüzdanı ([MetaMask cüzdan kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md)).
3. Satılacak FOUR.MEME tokenının adresi; token hâlâ iç havuzda işlem görüyor olmalı.
4. Tokenı satacak cüzdanların özel anahtarları ve her cüzdanda ayrılmış BNB ağ ücreti.

## Adımlar

### 1. Sayfayı açın ve ağı doğrulayın

`https://www.gtokentool.com/FourSell?chainId=56` adresine gidin ve sağ üstteki ağın **BNB Chain** olduğunu doğrulayın.

Bu sayfa **cüzdan bağlantısı istemez**: cüzdanlar özel anahtar içe aktarılarak veya doğrudan oluşturularak eklenir, özel anahtarlar yalnızca yerel makinede kullanılır.

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>Tek tıkla satış sayfası: sağ üstte BNB Chain’i doğrulayın</p></figcaption></figure>

### 2. Token adresini girin ve FOUR.MEME’i seçin

«Token adresi» alanına satmak istediğiniz tokenın sözleşme adresini girin. Sözleşme okunduğunda altında **token adı, token kısaltması ve ondalık** bilgisi görünür; böylece doğru tokenı girdiğinizi kontrol edebilirsiniz.

Ardından «DEX seçimi» bölümünde **FOUR.MEME** seçeneğine tıklayın. Sayfa, bu tokenın FOUR.MEME’de hâlâ işlem gören bir iç havuzu olup olmadığını kontrol eder; «FOUR.MEME üzerinde bu tokenın havuzu bulundu» mesajını gördüğünüzde rota kullanılabilir demektir.

«Bu token FOUR.MEME’den mezun oldu» uyarısı görürseniz iç havuz kapanmıştır; **SWAP(V2)** veya **SWAP(V3)** seçeneğine geçin.

<figure><img src="../.gitbook/assets/kunbang-four-sell-01.png" alt=""><figcaption><p>Token adresini girin, FOUR.MEME’i seçin ve havuzun kullanılabilir olduğunu doğrulayın</p></figcaption></figure>

### 3. Kaymayı ayarlayın

«Kayma ayarı» varsayılan olarak 10%’dur ve her cüzdanın kabul edeceği minimum işlem tutarını belirler: sistem, alınan teklifi bu oranda düşerek minimum tutar olarak kullanır; işlem bu tutarın altında gerçekleşmez.

Meme tokenlarının fiyatı çok dalgalanır, kayma çok küçükse işlem kolayca başarısız olur; ancak yalnızca işlem gerçekleşsin diye kaymayı 100%’e yaklaştırmayın, aksi halde çok kötü bir fiyattan satış yapabilirsiniz.

### 4. Cüzdanları içe aktarın veya oluşturun

«Cüzdan oluştur» veya «Cüzdan içe aktar» düğmesine tıklayarak cüzdan yönetimini açın.

* **Cüzdan oluştur**: Sayıyı girip «Oluştur» düğmesine tıklayın; yeni cüzdanlar şifrelenerek yerel tarayıcıda saklanır. Oluşturduktan hemen sonra «Özel anahtarı dışa aktar» ile yedekleyin; önbelleği temizlerseniz, cihaz değiştirirseniz veya tarayıcıyı yeniden kurarsanız cüzdanlara erişemezsiniz.
* **Cüzdan içe aktar**: Her özel anahtarı ayrı satıra, «Özel anahtar içe aktar» kutusuna yapıştırın.

İçe aktarma bitince pencereyi kapatın; cüzdanlar aşağıdaki tabloda görünür. Her cüzdanda ağ ücreti için bir miktar BNB bırakın, en az 0.001 BNB önerilir.

<figure><img src="../.gitbook/assets/kunbang-four-sell-02.png" alt=""><figcaption><p>Cüzdan yönetimi: özel anahtar içe aktarabilir veya doğrudan yeni cüzdan oluşturabilirsiniz</p></figcaption></figure>

### 5. Satış miktarlarını satır satır girin

Tablodaki «Satış miktarı (token kısaltması)» sütununda her cüzdan için satılacak miktarı ayrı ayrı girin.

* Miktarlar aynıysa «Toplu satış miktarı» alanına bir değer yazıp «Tümüne uygula» düğmesine tıklayabilirsiniz.
* Bir cüzdanın tamamını satmak için ilgili satırdaki «Maks» düğmesine tıklayın; güncel token bakiyesi doldurulur.
* Her satır doldurulmalıdır; boş bırakılan satır için hangi cüzdanın eksik olduğu belirtilir.

Tablonun üstündeki «toplam satış» tüm cüzdanların miktarını özetler; toplam miktarın doğru olduğunu kontrol edin.

<figure><img src="../.gitbook/assets/kunbang-four-sell-03.png" alt=""><figcaption><p>Üç cüzdan için satış miktarlarını girin; hizmet ücreti kademeli olarak özetlenir</p></figcaption></figure>

### 6. «Tek tıkla sat» düğmesine tıklayın

«Tek tıkla sat» düğmesine tıkladıktan sonra sayfa sırasıyla şunları yapar:

1. **Teklif al**: Her cüzdanın satış miktarı için güncel teklifi okur ve minimum işlem tutarı olarak kullanır;
2. **Nonce al**: Her cüzdanın bir sonraki nonce değerini okur;
3. **Tüm işlemleri simüle et**: Önce bir simülasyon çalıştırır, herhangi bir işlem geçmezse durur ve ücret almaz;
4. **Yerel imza**: Her işlemi yerel makinede imzalar;
5. **Bundle’ı gönder / paketlenmesini bekle**: İşlemlerin tamamını bundle düğümüne iletir ve bloğa girmesini bekler.

Başarılı olduğunda «Durum» alanı **Zincire yazıldı** olur ve altında bu bundle’deki her işlem listelenir (her cüzdanın onayı, satışı ve 1. cüzdanın ödediği hizmet ücreti); her hash’i «Blok gezgini» düğmesiyle görüntüleyebilirsiniz.

<figure><img src="../.gitbook/assets/kunbang-four-sell-04.png" alt=""><figcaption><p>Satış başarılı: onay, satış ve hizmet ücreti zincire paketlendi</p></figcaption></figure>

## Sonuç ve önemli notlar

* Birden fazla adres aynı blokta satış yapar ve tek seferde büyük satışın fiyat üzerindeki etkisi azalır; bu, etkiyi azaltır, en yüksek fiyattan satış garantisi vermez.
* Hizmet ücreti adres başına 0.008 BNB’dir (10 ve daha az adres); 10 adresi geçince tamamı adres başına 0.005 BNB olur ve ilk cüzdan toplu öder; her cüzdan ayrıca yaklaşık 0.001 BNB ağ ücreti ayırmalıdır.
* Simülasyon geçmezse zincire hiçbir şey yazılmaz ve hizmet ücreti alınmaz; önce sayfadaki uyarılara göre bakiye, onay veya teklif sorununu düzeltin.
* FOUR iç havuz tokenları için FOUR sayfasını kullanın; PancakeSwap V2/V3’e mezun olmuş tokenlarda ilgili V2/V3 tek tıkla satışını kullanın.
* Özel anahtarlar yalnızca yerel olarak imzalanır; bu iş için ayrı, yeni bir cüzdan kullanın ve satış bittikten sonra hemen değiştirin.

## Sıkça sorulan sorular

### S: Önce cüzdan bağlamam gerekiyor mu?

**C:** Hayır. Tek tıkla satış, içe aktarılan özel anahtarları (veya yerel makinede oluşturulan cüzdanları) kullanır; tarayıcı cüzdanı bağlantısına ihtiyaç duymaz.

### S: Başarı listesinde neden bir «onay işlemi» de var?

**C:** Bir cüzdan bu tokenı daha önce satış sözleşmesine onaylamamışsa sistem önce otomatik bir onay işlemi, sonra satış işlemini gönderir. Hem onay hem satış sonuçlarda listelenir; bu normal akıştır.

### S: Hizmet ücreti nasıl hesaplanır?

**C:** 10 ve daha az adres için adres başına 0.008 BNB, 10 adresi geçince tamamı adres başına 0.005 BNB olarak hesaplanır ve ilk cüzdan toplu öder. Her cüzdan ayrıca kendisi için yaklaşık 0.001 BNB ağ ücreti bırakmalıdır.

### S: Özel anahtar güvenli mi?

**C:** Özel anahtarlar yalnızca tarayıcıda yerel olarak imzalanır, sunucuya yüklenmez. Yine de bu iş için ayrı, yeni bir cüzdan kullanmanız, satıştan sonra hemen değiştirmeniz ve uzun süre varlık tuttuğunuz cüzdanlarla işlem yapmamanız önerilir.

### S: «Teklif okunamıyor» uyarısı alırsam ne yapmalıyım?

**C:** Önce DEX’in doğru seçildiğini kontrol edin: hâlâ iç havuzdaki FOUR tokenları için **FOUR.MEME**, mezun olmuş tokenlar için **SWAP(V2)/(V3)**. DEX doğruysa sorun büyük olasılıkla havuzun çok sığ olması veya düğümün geçici olarak veri okuyamamasıdır; biraz sonra yeniden deneyin.

### S: En fazla kaç cüzdan desteklenir?

**C:** En fazla 46 cüzdan. Cüzdan sayısı arttıkça tek seferde paketlenen işlem sayısı da artar; önce küçük bir grupla denemeniz önerilir.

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
