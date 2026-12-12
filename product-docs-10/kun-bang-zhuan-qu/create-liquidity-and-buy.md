---
description: "PancakeSwap V2 likidite havuzunu oluştururken birden fazla cüzdanla ilk alımı yapın: havuz açma ve alımlar aynı bloğa paketlenir."
---

# Havuz açarken ilk alımı kapma (yalnızca BNB)

**[Aracı aç](https://www.gtokentool.com/tr/createLiquidityAndBuy?chainId=56)** <!-- tool-cta -->

Bir tokenın fiyatı olmamasının nedeni henüz işlem çiftinin bulunmamasıdır; fiyat yalnızca likidite havuzunda oluşur. **Havuz açarken ilk alımı kapma** işlemi «V2 likidite havuzu oluşturma» ve «birden fazla cüzdanla ilk alım» adımlarını tek bir bundle’a paketler; havuz işlemi ile cüzdanların alımları mümkün olduğunca aynı bloğa düşer, böylece botların araya girme süresi azalır.

Tüm süreçte **tarayıcı cüzdanı bağlamanız gerekmez**: havuzu kuran işlemi ve platform ücretini girdiğiniz oluşturma cüzdanının özel anahtarı başlatır, alım cüzdanları da özel anahtar içe aktarılarak veya oluşturularak eklenir; özel anahtarlar yalnızca yerel olarak imzalanır.

## Önkoşullar

1. Bir bilgisayar veya bir telefon.
2. BSC cüzdanı ([MetaMask kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md)).
3. Oluşturma cüzdanının özel anahtarı: havuzu kurar, platform ücretini ve ağ ücretini öder.
4. TokenA (fiyat birimi token) ve TokenB’nin (proje tokenı) adresleri ile havuza eklenecek miktarlar.
5. İlk alıma katılacak cüzdanların özel anahtarları ve her birinin alım tutarı.
6. Platform hizmet ücreti adres başına 0.005 BNB’dir ve oluşturma cüzdanı tarafından toplu ödenir; her alım cüzdanı ayrıca yaklaşık 0.001 BNB ağ ücreti ayırmalıdır.

## Adımlar

### 1. Sayfayı açın ve ağı doğrulayın

[https://www.gtokentool.com/createLiquidityAndBuy?chainId=56](https://www.gtokentool.com/createLiquidityAndBuy?chainId=56) adresine gidin ve sağ üstteki ağın **BNB Chain** olduğunu doğrulayın.

Sayfa cüzdan bağlantısı istemez; havuz cüzdanı 2. adımda özel anahtarla içe aktarılır.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-page.png" alt=""><figcaption><p>Havuz açarken ilk alımı kapma: havuz ve çok cüzdanlı ilk alım aynı blokta tamamlanır</p></figcaption></figure>

### 2. Oluşturma cüzdanının özel anahtarını girin

«Likidite oluşturma cüzdanı özel anahtarı» alanına özel anahtarı yazın (64 karakter onaltılık, başında 0x olabilir).

Altında bu özel anahtara karşılık gelen **cüzdan adresi** ve **BNB bakiyesi** görünür. Havuzu kurma, platform ücreti ve oluşturma cüzdanının kendi alım ağ ücreti bu bakiyeden karşılanır; bakiye yeterli olmalıdır.

{% hint style="danger" %}
Yeni açılmış bir havuz cüzdanı kullanın, uzun süre varlık tuttuğunuz cüzdanı kullanmayın; özel anahtar yalnızca yerel olarak imzalanır, sunucuya yüklenmez ve diske yazılmaz.
{% endhint %}

<figure><img src="../.gitbook/assets/en-bz-liqbuy-creator-key.png" alt=""><figcaption><p>Oluşturma cüzdanının özel anahtarını girin; sayfa adresi ve BNB bakiyesini gösterir</p></figcaption></figure>

### 3. Likidite parametrelerini girin

* **TokenA**: Fiyat birimi token, varsayılan WBNB; açılır listeden sık kullanılan bir token seçebilir veya doğrudan ERC-20 sözleşme adresini yapıştırabilirsiniz.
* **TokenA miktarı**: Havuzu kurarken yatırılacak fiyat birimi token miktarı.
* **TokenB adresi**: Çıkardığınız tokenın sözleşme adresi.
* **TokenB miktarı**: Havuzu kurarken yatırılacak proje tokenı miktarı.

İki miktar açılış fiyatını belirler: `TokenA miktarı ÷ TokenB miktarı` başlangıç fiyatıdır. Girdikten sonra sayfa token kısaltmasını, ondalığı ve cüzdan bakiyesini gösterir.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-liquidity-params.png" alt=""><figcaption><p>TokenA / TokenB adreslerini ve havuza eklenecek miktarları girin</p></figcaption></figure>

### 4. İşlem anahtarını ayarlayın (isteğe bağlı)

TokenB sözleşmesinde «işlemi aç» gibi parametresiz bir yöntem varsa (`openTrading` gibi), «İşlem anahtarı» seçeneğini işaretleyip yöntem adını girin. Havuz kurulduktan sonra bu yöntem çağrılır; böylece havuz açıldıktan sonra işlemi elle açmanız gerekmez.

TokenB’de böyle bir yöntem olup olmadığından emin değilseniz işareti kaldırılmış bırakın.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-trading-switch.png" alt=""><figcaption><p>İşlem anahtarı: havuz kurulduktan sonra TokenB’nin parametresiz yöntemini çağırarak takası açar</p></figcaption></figure>

### 5. Alım cüzdanlarını içe aktarın veya oluşturun

«Alım parametreleri · araç kutusu» bölümünde «Cüzdan oluştur» veya «Cüzdan içe aktar» düğmesine tıklayın:

* Her cüzdanın alım tutarı doğrudan tablodaki «Alım tutarı» sütununa yazılır, her satır doldurulmalıdır;
* Tutarlar aynıysa «Toplu alım tutarı» + «Tümüne uygula» kullanabilirsiniz;
* Her cüzdan için yaklaşık 0.001 BNB ağ ücreti ayırın;
* Platform hizmet ücretini ve havuz oluşturma masrafını yukarıdaki oluşturma cüzdanı toplu öder; tablodaki cüzdanlar yalnızca kendi alımlarını ve ağ ücretlerini karşılar.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-buy-wallets.png" alt=""><figcaption><p>3 alım cüzdanı oluşturun, alım tutarlarını satır satır girin</p></figcaption></figure>

### 6. «Onayla» düğmesine tıklayın

«Toplam hizmet ücreti»ni (adres başına 0.005 BNB) ve toplam alım tutarını doğruladıktan sonra «Onayla» düğmesine tıklayın.

Sayfa önce bundle’ın tamamını simüle eder; herhangi bir işlem geçmezse durur ve ücret almaz. Simülasyon geçtikten sonra yerel olarak imzalar ve gönderir:

1. Platform hizmet ücreti;
2. TokenB onayı (gerekiyorsa);
3. V2 likidite havuzu oluşturma;
4. Cüzdanların ilk alımları.

Başarılı olduğunda «Durum» alanı **Zincire yazıldı** olur ve altında bu bundle’deki her işlem listelenir (3 cüzdan örneğinde toplam 6 işlem); hash’leri «Blok gezgini» düğmesiyle görüntüleyebilirsiniz.

<figure><img src="../.gitbook/assets/en-bz-liqbuy-on-chain.png" alt=""><figcaption><p>Havuz ve alımlar başarılı: platform ücreti, havuz oluşturma ve cüzdan alımları aynı blokta paketlendi</p></figcaption></figure>

## Sonuç ve önemli notlar

* Havuz oluşturma ile cüzdanların ilk alımları mümkün olduğunca aynı bloğa düşer ve daha erken bir alım sırası elde edersiniz; bu, zaman farkını azaltır, en düşük fiyattan alım garantisi vermez.
* Platform hizmet ücreti adres başına 0.005 BNB’dir ve oluşturma cüzdanı tarafından toplu ödenir; her alım cüzdanı ayrıca ağ ücreti için pay ayırmalıdır.
* Havuz kurulmadan önce bundle’ın tamamı simüle edilir; herhangi bir işlem geçmezse süreç durur ve ücret alınmaz. Simülasyon geçtikten sonra gönderim yapılır.
* Özel anahtarlar yalnızca yerel olarak imzalanır, sunucuya yüklenmez. Yeni cüzdanlar kullanmanız ve işlem bittikten sonra cüzdanları değiştirmeniz önerilir.
* Sayfa BNB Chain ana ağını ve test ağını destekler, ancak test ağında gerçek aynı blokta paketleme hizmeti yoktur; gerçek token çıkarırken ana ağı esas alın.

## Sıkça sorulan sorular

### S: Havuz açarken ilk alımı kapma neden başarısız olur?

**C:** En yaygın neden, oluşturma cüzdanındaki BNB’nin platform ücretini, havuz oluşturmayı ve ağ ücretini karşılamaması ya da bir alım cüzdanının BNB’sinin yetersiz olmasıdır. Sayfa hangi işlemin geçmediğini belirtir; simülasyon aşamasında ücret alınmaz.

### S: Hizmet ücreti nasıl hesaplanır?

**C:** Platform hizmet ücreti adres başına 0.005 BNB’dir ve oluşturma cüzdanı tarafından toplu ödenir; havuz oluşturma ağ ücreti ve her alım cüzdanının kendi ağ ücreti ayrıca hesaplanır. En fazla 46 cüzdan desteklenir.

### S: Havuza eklenen miktarlarda oran zorunluluğu var mı?

**C:** Zorunlu bir sınır yok. TokenA miktarı ÷ TokenB miktarı başlangıç fiyatını verir; kendi token ekonomisine ve beklediğiniz açılış fiyatına göre ayarlayın.

### S: İşlem anahtarı mutlaka doldurulmalı mı?

**C:** Yalnızca TokenB sözleşmesinde «işlemi aç» türünde parametresiz bir yöntem varsa gerekir; yoksa boş bırakın, havuz oluşturmayı ve alımları etkilemez.

### S: Bu sayfa test ağını destekliyor mu?

**C:** Sayfa BNB Chain ana ağını ve test ağını destekler, ancak gerçek token çıkarırken ana ağı esas alın; test ağında gerçek aynı blokta paketleme hizmeti yoktur, davranış farklı olabilir.

### S: Özel anahtar güvenli mi?

**C:** Özel anahtarlar yalnızca yerel olarak imzalanır, sunucuya yüklenmez. Bu iş için ayrı, yeni bir cüzdan kullanın ve havuz kurulduktan sonra cüzdanı hemen değiştirin.

## GTokenTool ile bağlantı kurun

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeler için bizi takip edin](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposuna gidin](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video rehberi**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve sorumluluk reddi**
>
> GTokenTool, bu duyuruyu önceden bildirimde bulunmaksızın, herhangi bir zamanda tamamen kendi takdirine bağlı olarak ve herhangi bir gerekçeyle değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük ölçüde dalgalanır ve sanal varlık alım satımı ciddi riskler taşır. **Lütfen dikkatli yatırım yapın.**
