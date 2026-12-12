---
description: "PancakeSwap V2 havuzundaki tokenları birden fazla adresten eşzamanlı satın: her adresin satış miktarı ayrı belirlenir, hepsi tek blokta paketlenir."
---

# PancakeSwap V2 tek tıkla satış rehberi

**[Aracı aç](https://www.gtokentool.com/tr/FourSell?chainId=56)** <!-- tool-cta -->

**GTokenTool tek tıkla satış**, PancakeSwap V2 likidite havuzlarını destekler: birden fazla cüzdanı içe aktardıktan sonra her cüzdan için satış miktarını ayrı ayrı girersiniz; onay, satış ve hizmet ücreti birlikte gönderilir ve mümkün olduğunca aynı bloğa düşer.

Bu sayfa, PancakeSwap V2’ye mezun olmuş veya baştan itibaren V2 havuzunda işlem gören tokenlar için uygundur. Hâlâ FOUR.MEME iç havuzundaki tokenlar için [FOUR tek tıkla satış rehberi](four-sell.md) sayfasını, PancakeSwap V3 yoğunlaştırılmış likidite havuzları için [PancakeSwap V3 tek tıkla satış rehberi](pancakeswap-v3-sell.md) sayfasını kullanın.

## Önkoşullar

1. Bir bilgisayar veya bir telefon.
2. BSC cüzdanı ([MetaMask cüzdan kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md)).
3. Satılacak tokenın adresi ve bu tokenın PancakeSwap V2’de eşleştiği havuz tokenı (genellikle WBNB veya USDT).
4. Tokenı satacak cüzdanların özel anahtarları ve her cüzdanda ayrılmış BNB ağ ücreti.

## Adımlar

### 1. Sayfayı açın ve ağı doğrulayın

`https://www.gtokentool.com/FourSell?chainId=56` adresine gidin ve sağ üstteki ağın **BNB Chain** olduğunu doğrulayın.

Bu sayfa cüzdan bağlantısı istemez: cüzdanlar özel anahtar içe aktarılarak veya doğrudan oluşturularak eklenir.

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>Tek tıkla satış sayfası: sağ üstte BNB Chain’i doğrulayın</p></figcaption></figure>

### 2. Token adresini girin ve SWAP(V2) seçin

Token sözleşme adresini girin, altında görünen token adı, kısaltma ve ondalık bilgisinin doğru olduğunu kontrol edin, ardından «DEX seçimi» bölümünde **SWAP(V2)** seçeneğine tıklayın.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-01.png" alt=""><figcaption><p>SWAP(V2) seçin, token adresini ve havuz tokenını girin</p></figcaption></figure>

### 3. Havuz tokenını seçin

«Havuz tokenını seç» alanı varsayılan olarak WBNB’dir; açılır listeden sık kullanılan bir token seçebilir veya doğrudan havuz tokenının sözleşme adresini yapıştırabilirsiniz.

Havuz tokenı yanlış seçilirse havuz okunamaz ve sayfa «teklif okunamıyor» uyarısı verir. Bu durumda tokenın PancakeSwap V2’de hangi tokenla havuz oluşturduğunu (WBNB, USDT, BUSD vb.) kontrol edip doğru havuz tokenını seçin. «SWAP(V2) üzerinde bu tokenın havuzu bulundu» mesajını gördüğünüzde rota kullanılabilir demektir.

### 4. Kaymayı ayarlayın

«Kayma ayarı» varsayılan olarak 10%’dur; her cüzdanın gerçek satış miktarı için alınan teklif bu oranda düşülerek minimum işlem tutarı olarak kullanılır. Kayma çok küçükse işlem kolayca başarısız olur, çok büyükse kötü bir fiyatı kabul edebilirsiniz.

### 5. Cüzdanları içe aktarın veya oluşturun

«Cüzdan oluştur» veya «Cüzdan içe aktar» düğmesine tıklayarak cüzdan yönetimini açın:

* **Cüzdan oluştur**: Sayıyı girip «Oluştur» düğmesine tıklayın; cüzdanlar şifrelenerek yerel tarayıcıda saklanır. Oluşturduktan hemen sonra özel anahtarları dışa aktarıp yedekleyin.
* **Cüzdan içe aktar**: Her özel anahtarı ayrı satıra yapıştırın.

Her cüzdanda ağ ücreti için en az 0.001 BNB bırakın.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-02.png" alt=""><figcaption><p>Cüzdan yönetimi: özel anahtar içe aktarın veya yeni cüzdan oluşturun</p></figcaption></figure>

### 6. Satış miktarlarını satır satır girin

«Satış miktarı (token kısaltması)» sütununda her cüzdan için miktarı girin:

* Miktarlar aynıysa «Toplu satış miktarı» alanına bir değer yazıp «Tümüne uygula» düğmesine tıklayın;
* Tamamını satmak için ilgili satırdaki «Maks» düğmesine tıklayın;
* Her satır doldurulmalıdır; boş bırakılan satır için hangi cüzdanın eksik olduğu belirtilir.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-03.png" alt=""><figcaption><p>Üç cüzdan için satış miktarlarını girin; hizmet ücreti kademeli olarak özetlenir</p></figcaption></figure>

### 7. «Tek tıkla sat» düğmesine tıklayın

Tıkladıktan sonra sayfa sırasıyla **teklif alır → nonce alır → tüm işlemleri simüle eder → yerel olarak imzalar → bundle’ı gönderir → paketlenmesini bekler**. Simülasyondan geçmeyen bir işlem varsa imzalamadan önce süreç durur ve ücret alınmaz.

Başarılı olduğunda «Durum» alanı **Zincire yazıldı** gösterir; altında her cüzdanın onayı, satışı ve 1. cüzdanın ödediği hizmet ücreti listelenir, hash’leri «Blok gezgini» düğmesiyle görüntüleyebilirsiniz.

<figure><img src="../.gitbook/assets/kunbang-v2-sell-04.png" alt=""><figcaption><p>Satış başarılı: onay, satış ve hizmet ücreti zincire paketlendi</p></figcaption></figure>

## Sonuç ve önemli notlar

* Birden fazla adres aynı blokta satış yapar ve tek seferde büyük satışın fiyat üzerindeki etkisi azalır; en yüksek fiyattan satış garantisi yoktur.
* Hizmet ücreti adres başına 0.008 BNB’dir (10 ve daha az adres); 10 adresi geçince tamamı adres başına 0.005 BNB olur ve ilk cüzdan toplu öder; her cüzdan ayrıca yaklaşık 0.001 BNB ağ ücreti ayırmalıdır.
* Havuz tokenı, tokenın V2’deki havuzuyla aynı olmalıdır; aksi halde teklif okunamaz. V2 sabit ücretli standart havuzdur.
* Simülasyon geçmezse zincire hiçbir şey yazılmaz ve hizmet ücreti alınmaz; önce bakiye, onay veya teklif sorununu düzeltin.
* Özel anahtarlar yalnızca yerel olarak imzalanır; bu iş için ayrı, yeni bir cüzdan kullanın ve satış bittikten sonra hemen değiştirin.

## Sıkça sorulan sorular

### S: V2 mi V3 mü seçmeliyim?

**C:** Tokenın likiditesinin hangi havuzda olduğuna bakın. PancakeSwap V2 sabit ücretli standart havuzdur; V3 yoğunlaştırılmış likidite havuzudur ve ücret kademelerine ayrılır. Sayfada yanlış DEX seçilirse teklif okunamaz.

### S: Havuz tokenı alanına ne yazmalıyım?

**C:** Bu tokenın V2 havuzunda eşleştiği diğer tokenı yazın. En yaygını WBNB’dir; USDT, BUSD gibi seçenekler de olabilir. Emin değilseniz PancakeSwap’ta tokenın sayfasından işlem çiftine bakın.

### S: Neden bir onay işlemi de var?

**C:** Cüzdan daha önce tokenı V2 rotasına onaylamamışsa sistem önce otomatik onay verir, sonra satışı yapar; hem onay hem satış sonuç listesinde görünür.

### S: Hizmet ücreti nasıl hesaplanır?

**C:** 10 ve daha az adres için adres başına 0.008 BNB, 10 adresi geçince tamamı adres başına 0.005 BNB olarak hesaplanır ve ilk cüzdan toplu öder; her cüzdan ayrıca yaklaşık 0.001 BNB ağ ücreti ayırmalıdır.

### S: Özel anahtar güvenli mi?

**C:** Özel anahtarlar yalnızca yerel olarak imzalanır, sunucuya yüklenmez. Bu iş için ayrı, yeni bir cüzdan kullanmanız ve satıştan sonra hemen değiştirmeniz önerilir.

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
