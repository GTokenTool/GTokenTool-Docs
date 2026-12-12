---
description: "PancakeSwap V3 yoğunlaştırılmış likidite havuzundaki tokenları birden fazla adresten eşzamanlı satın: her adresin satış miktarı ayrı belirlenir, hepsi tek blokta paketlenir."
---

# PancakeSwap V3 tek tıkla satış rehberi

**[Aracı aç](https://www.gtokentool.com/tr/FourSell?chainId=56)** <!-- tool-cta -->

**GTokenTool tek tıkla satış**, PancakeSwap V3 yoğunlaştırılmış likidite havuzlarını destekler: birden fazla cüzdanı içe aktardıktan sonra her cüzdan için satış miktarını ayrı ayrı girersiniz; onay, satış ve hizmet ücreti birlikte gönderilir ve mümkün olduğunca aynı bloğa düşer.

V3’ün V2’den farkı, **aynı token çiftinin birden fazla ücret kademesinde** (0.01%, 0.05%, 0.25%, 1%) bulunabilmesidir; satışta gerçek havuzla aynı Fee Tier’ı seçmeniz gerekir, aksi halde teklif okunamaz. Hâlâ FOUR.MEME iç havuzundaki tokenlar için [FOUR tek tıkla satış rehberi](four-sell.md), V2 standart havuzları için [PancakeSwap V2 tek tıkla satış rehberi](pancakeswap-v2-sell.md) sayfasını kullanın.

## Önkoşullar

1. Bir bilgisayar veya bir telefon.
2. BSC cüzdanı ([MetaMask cüzdan kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md)).
3. Satılacak tokenın adresi, eşleştiği havuz tokenı ve tokenın bulunduğu V3 havuzunun ücret kademesi.
4. Tokenı satacak cüzdanların özel anahtarları ve her cüzdanda ayrılmış BNB ağ ücreti.

## Adımlar

### 1. Sayfayı açın ve ağı doğrulayın

`https://www.gtokentool.com/FourSell?chainId=56` adresine gidin ve sağ üstteki ağın **BNB Chain** olduğunu doğrulayın. Bu sayfa cüzdan bağlantısı istemez.

<figure><img src="../.gitbook/assets/kunbang-sell-00-empty.png" alt=""><figcaption><p>Tek tıkla satış sayfası: sağ üstte BNB Chain’i doğrulayın</p></figcaption></figure>

### 2. Token adresini girin, SWAP(V3) seçin

Token sözleşme adresini girin, token adını, kısaltmayı ve ondalığı doğrulayın; «DEX seçimi» bölümünde **SWAP(V3)** seçeneğine tıklayın.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-01.png" alt=""><figcaption><p>SWAP(V3) seçin, havuz tokenını ve Fee Tier’ı belirleyin</p></figcaption></figure>

### 3. Havuz tokenını seçin

«Havuz tokenını seç» alanı varsayılan olarak WBNB’dir; açılır listeden sık kullanılan bir token seçebilir veya doğrudan havuz tokenının adresini yapıştırabilirsiniz.

Havuz tokenı, tokenın gerçekte bulunduğu V3 havuzuyla aynı olmalıdır; yanlış seçilirse sayfa teklifin okunamadığını bildirir.

### 4. Fee Tier’ı seçin

«Fee Tier» alanında havuzun ücret kademesini seçin: **0.01% / 0.05% / 0.25% / 1%**.

Aynı token çiftinin farklı ücret kademelerinde havuzları olabilir, ancak likidite genellikle bunlardan birinde toplanır. Yanlış kademe seçilirse teklif okunamaz; sayfada «SWAP(V3) üzerinde bu tokenın havuzu bulundu» mesajını gördüğünüzde rota kullanılabilir demektir.

Ücret kademesinden emin değilseniz PancakeSwap’ta tokenın sayfasına giderek havuzun işlem ücreti oranına bakın.

### 5. Kaymayı ayarlayın

«Kayma ayarı» varsayılan olarak 10%’dur; her cüzdanın gerçek satış miktarı için alınan teklif bu oranda düşülerek minimum işlem tutarı olarak kullanılır. V3 yoğunlaştırılmış likidite havuzlarında fiyat daha hızlı değişebilir; sığ havuzlarda kaymayı biraz genişletmek mantıklıdır, ancak yalnızca işlem gerçekleşsin diye çok yüksek değerlere çıkarmayın.

### 6. Cüzdanları içe aktarın veya oluşturun

«Cüzdan oluştur» veya «Cüzdan içe aktar» düğmesine tıklayın:

* **Cüzdan oluştur**: Sayıyı girip «Oluştur» düğmesine tıklayın; cüzdanlar şifrelenerek yerel makinede saklanır, oluşturduktan hemen sonra özel anahtarları dışa aktarıp yedekleyin;
* **Cüzdan içe aktar**: Her özel anahtarı ayrı satıra yazın.

Her cüzdanda ağ ücreti için en az 0.001 BNB bırakın.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-02.png" alt=""><figcaption><p>Cüzdan yönetimi: özel anahtar içe aktarın veya yeni cüzdan oluşturun</p></figcaption></figure>

### 7. Satış miktarlarını satır satır girin

«Satış miktarı (token kısaltması)» sütununda her cüzdan için miktarı girin; miktarlar aynıysa «Tümüne uygula» düğmesini, tamamını satmak için ilgili satırdaki «Maks» düğmesini kullanabilirsiniz. Her satır doldurulmalıdır.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-03.png" alt=""><figcaption><p>Üç cüzdan için satış miktarlarını girin; hizmet ücreti kademeli olarak özetlenir</p></figcaption></figure>

### 8. «Tek tıkla sat» düğmesine tıklayın

Tıkladıktan sonra sayfa sırasıyla **teklif alır → nonce alır → tüm işlemleri simüle eder → yerel olarak imzalar → bundle’ı gönderir → paketlenmesini bekler**. Simülasyon geçmezse imzalamadan önce süreç durur ve ücret alınmaz.

Başarılı olduğunda «Durum» alanı **Zincire yazıldı** gösterir; altında her cüzdanın onayı, satışı ve 1. cüzdanın ödediği hizmet ücreti listelenir.

<figure><img src="../.gitbook/assets/kunbang-v3-sell-04.png" alt=""><figcaption><p>Satış başarılı: onay, satış ve hizmet ücreti zincire paketlendi</p></figcaption></figure>

## Sonuç ve önemli notlar

* Birden fazla adres aynı blokta satış yapar ve tek seferde büyük satışın fiyat üzerindeki etkisi azalır; en yüksek fiyattan satış garantisi yoktur.
* Hizmet ücreti adres başına 0.008 BNB’dir (10 ve daha az adres); 10 adresi geçince tamamı adres başına 0.005 BNB olur ve ilk cüzdan toplu öder; her cüzdan ayrıca yaklaşık 0.001 BNB ağ ücreti ayırmalıdır.
* V3’te doğru Fee Tier’ı (0.01% / 0.05% / 0.25% / 1%) seçmek zorunludur; yanlış seçilirse teklif okunamaz.
* Simülasyon geçmezse zincire hiçbir şey yazılmaz ve hizmet ücreti alınmaz; sığ havuzlarda kaymayı biraz genişletin, ancak işlem gerçekleşsin diye aşırı yükseltmeyin.
* Özel anahtarlar yalnızca yerel olarak imzalanır; bu iş için ayrı, yeni bir cüzdan kullanın ve satış bittikten sonra hemen değiştirin.

## Sıkça sorulan sorular

### S: Fee Tier nasıl belirlenir?

**C:** PancakeSwap’ta bu tokenın havuz sayfasını açın ve işlem ücreti oranına bakın (0.01%, 0.05%, 0.25% veya 1%); sayfada da aynı kademeyi seçin. Yanlış kademe seçildiğinde genellikle «teklif okunamıyor» hatası görülür.

### S: V3 mü V2 mi seçmeliyim?

**C:** Tokenın likiditesinin hangi havuzda olduğuna bakın. V3 yoğunlaştırılmış likidite havuzudur ve ücret kademelerine ayrılır; V2 sabit ücretli standart havuzdur. Yanlış DEX seçilirse teklif okunamaz.

### S: Neden bir onay işlemi de var?

**C:** Cüzdan daha önce tokenı V3 rotasına onaylamamışsa sistem önce otomatik onay verir, sonra satışı yapar; hem onay hem satış sonuç listesinde görünür.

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
