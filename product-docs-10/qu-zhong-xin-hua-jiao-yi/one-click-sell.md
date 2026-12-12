---
description: "Tek tıkla satışa genel bakış: FOUR.MEME, PancakeSwap V2 ve V3 arasında seçim, ücretler ve özel anahtar güvenliği."
---

# Tek tıkla satış (FOUR / V2 / V3)

**[Aracı aç](https://www.gtokentool.com/tr/FourSell?chainId=56)** <!-- tool-cta -->

Tek tıkla satış tek bir girişten çalışır; DEX olarak **FOUR.MEME iç havuzu**, **SWAP(V2)** ve **SWAP(V3)** seçilebilir. Birden fazla cüzdanı içe aktardıktan sonra her cüzdan için satış miktarını ayrı ayrı girersiniz; onay, satış ve hizmet ücreti birlikte gönderilir ve mümkün olduğunca aynı bloğa düşer, böylece tek seferde büyük satışın fiyatı kırması önlenir.

Hangi seçeneği kullanacağınız, tokenın likiditesinin nerede olduğuna bağlıdır. Ayrıntılı adımlar DEX’e göre aşağıdaki üç sayfada anlatılır:

* [FOUR tek tıkla satış rehberi](../kun-bang-zhuan-qu/four-sell.md): Token hâlâ FOUR.MEME iç havuzunda.
* [PancakeSwap V2 tek tıkla satış rehberi](../kun-bang-zhuan-qu/pancakeswap-v2-sell.md): Token V2 standart havuzunda.
* [PancakeSwap V3 tek tıkla satış rehberi](../kun-bang-zhuan-qu/pancakeswap-v3-sell.md): Token V3 yoğunlaştırılmış likidite havuzunda, Fee Tier seçilmesi gerekir.

## Önkoşullar

1. Bir bilgisayar veya bir telefon.
2. BSC cüzdanı ([MetaMask kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md)).
3. Satılacak tokenın adresi ve tokenın bulunduğu DEX: FOUR, V2 veya V3.
4. V2/V3 için havuz tokenı doğrulanmalı; V3’te ayrıca ücret kademesi (0.01% / 0.05% / 0.25% / 1%) belirlenmelidir.
5. Tokenı satacak cüzdanların özel anahtarları ve her cüzdan için yaklaşık 0.001 BNB ağ ücreti.
6. Hizmet ücreti: 10 ve daha az adres için adres başına 0.008 BNB, 10 adresi geçince tamamı adres başına 0.005 BNB olarak hesaplanır ve ilk cüzdan tarafından toplu ödenir.

## Adımlar

### 1. Önce tokenın hangi havuzda olduğunu doğrulayın

* Hâlâ FOUR.MEME iç havuzunda: FOUR tek tıkla satışı kullanın.
* PancakeSwap V2’ye mezun olduysa: SWAP(V2) kullanın.
* V3 yoğunlaştırılmış likidite havuzundaysa: SWAP(V3) kullanın ve Fee Tier’ı doğrulayın.

Yanlış DEX seçilirse fiyat teklifi okunamaz.

### 2. Tek tıkla satış sayfasını açın ve DEX’i seçin

[https://www.gtokentool.com/FourSell?chainId=56](https://www.gtokentool.com/FourSell?chainId=56) adresini açın ve sağ üstteki ağın **BNB Chain** olduğunu doğrulayın. Sayfa cüzdan bağlantısı istemez.

<figure><img src="../.gitbook/assets/en-kunbang-sell-00-empty.png" alt=""><figcaption><p>Tek tıkla satış sayfası: sağ üstte BNB Chain’i doğrulayın</p></figcaption></figure>

«DEX seçimi» bölümünde ilgili seçeneğe tıklayın: FOUR.MEME, SWAP(V2) veya SWAP(V3).

### 3. Tokenı, havuz tokenını ve kaymayı girin

* Token sözleşme adresini girin; adı, kısaltmayı ve ondalığı doğrulayın.
* V2/V3 için havuz tokenını seçin; V3’te ayrıca Fee Tier seçin.
* Kaymayı ayarlayın: her cüzdanın gerçek satış miktarı için alınan teklif, belirli bir oranda düşülerek minimum işlem tutarı olarak kullanılır. Kayma çok küçükse işlem kolay başarısız olur, çok büyükse kötü bir fiyatı kabul edebilirsiniz.

### 4. Cüzdanları içe aktarın veya oluşturun

«Cüzdan oluştur» veya «Cüzdan içe aktar» düğmesine tıklayın:

* **Cüzdan oluştur**: Sayıyı girip oluşturun; cüzdanlar şifrelenerek yerel tarayıcıda saklanır. Oluşturduktan hemen sonra özel anahtarları dışa aktarıp yedekleyin.
* **Cüzdan içe aktar**: Her özel anahtarı ayrı satıra yapıştırın.

Her cüzdanda ağ ücreti için en az 0.001 BNB bırakın.

### 5. Satış miktarlarını satır satır girin

«Satış miktarı» sütununda her cüzdan için miktarı girin:

* Miktarlar aynıysa «Toplu satış miktarı» alanına bir değer yazıp «Tümüne uygula» düğmesine tıklayın.
* Tamamını satmak için ilgili satırdaki «Maks» düğmesine tıklayın.
* Her satır doldurulmalıdır; boş bırakılan satır için hangi cüzdanın eksik olduğu belirtilir.

### 6. «Tek tıkla sat» düğmesine tıklayın

Sayfa sırasıyla fiyat teklifini alır → nonce değerini okur → tüm işlemleri simüle eder → yerel olarak imzalar → bundle’ı gönderir → paketlenmesini bekler. Simülasyondan geçmeyen bir işlem varsa imzalamadan önce süreç durur ve ücret alınmaz.

Başarılı olduğunda durum **Zincire yazıldı** olur; altında her cüzdanın onayı, satışı ve hizmet ücreti listelenir, hash’leri «Blok gezgini» düğmesiyle görüntüleyebilirsiniz.

## Sonuç ve önemli notlar

* Birden fazla adres aynı blokta satış yapar ve tek seferde büyük satışın fiyat üzerindeki etkisi azalır; bu, etkiyi azaltır, en yüksek fiyattan satış garantisi vermez.
* Hizmet ücreti adres sayısına göre kademeli alınır ve ilk cüzdan tarafından toplu ödenir; her cüzdan ayrıca ağ ücreti için pay ayırmalıdır.
* Özel anahtarlar yalnızca yerel olarak imzalanır, sunucuya yüklenmez; bu iş için ayrı, yeni bir cüzdan kullanın ve satış bittikten sonra hemen değiştirin.
* Simülasyon geçmezse zincire hiçbir şey yazılmaz ve hizmet ücreti alınmaz; önce sayfadaki uyarılara göre bakiye, onay veya teklif sorununu düzeltin.
* En fazla 46 cüzdan desteklenir; sayfa ana ağı ve test ağını destekler, gerçek işlemlerde ana ağı esas alın.

## Sıkça sorulan sorular

### S: FOUR, V2 ve V3 arasında nasıl seçim yapmalıyım?

**C:** Tokenın likiditesinin nerede olduğuna bakın: token hâlâ FOUR iç havuzundaysa FOUR, PancakeSwap V2’ye mezun olduysa SWAP(V2), V3 yoğunlaştırılmış likidite havuzundaysa SWAP(V3) seçin.

### S: V3’te Fee Tier nasıl belirlenir?

**C:** PancakeSwap’ta bu tokenın havuzunu açın ve işlem ücreti oranına bakın (0.01% / 0.05% / 0.25% / 1%); sayfada da aynı kademeyi seçin. Yanlış kademe seçildiğinde genellikle «teklif okunamıyor» hatası görülür.

### S: Hizmet ücreti nasıl hesaplanır?

**C:** 10 ve daha az adres için adres başına 0.008 BNB, 10 adresi geçince tamamı adres başına 0.005 BNB olarak hesaplanır ve ilk cüzdan tarafından toplu ödenir; her cüzdan ayrıca yaklaşık 0.001 BNB ağ ücreti ayırmalıdır.

### S: Özel anahtar güvenli mi?

**C:** Özel anahtarlar yalnızca yerel olarak imzalanır, sunucuya yüklenmez. Bu iş için ayrı, yeni bir cüzdan kullanmanız ve satıştan sonra hemen değiştirmeniz önerilir.

### S: Neden bir onay işlemi de var?

**C:** Cüzdan daha önce tokenı ilgili rotaya onaylamamışsa sistem önce otomatik onay verir, sonra satışı yapar; hem onay hem satış sonuç listesinde görünür.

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
