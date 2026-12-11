---
description: "Oluşturma sayfasını açmaktan dağıtımın tamamlanmasına kadar — cüzdanı bağlama, parametreleri girme ve ücreti onaylama ile ilgili tüm sorular"
---

# Token çıkarma uygulaması

Oluşturma sayfasını açmaktan dağıtımın tamamlanmasına kadar: cüzdanı bağlama, parametreleri girme ve ücreti onaylama ile ilgili tüm sorular. Ayrıntılı işlemler için her özelliğin rehberine bakın.

## İlgili rehberler

- [Standart token](../chuang-jian-dai-bi/standard-token.md)
- [Token türleri karşılaştırması](../chuang-jian-dai-bi/dai-bi-lei-xing.md)
- [Hizmet ücretleri](../fu-wu-fei-yong.md)

Bu bölüm token çıkarmanın teknik akışına odaklanır; ağ seçiminden tokenın dağıtımına kadar teknik adımları anlaşılır bir dille açıklar. Öne çıkan sorular:

### 1. Temel parametreler

* **Tam ad:** Tokenın adı; Bitcoin / BTC örneğindeki gibi. Harf, sayı veya ikisinin karışımı olabilir.
* **Kısaltma:** Tokenın sembolü; BTC, ETH gibi. Harf, sayı veya ikisinin karışımı olabilir.
* **Toplam arz:** Tokenın üst sınırı; 1 milyar ile 10 milyar aralığında ayarlamanız önerilir. (Arz tek seferde hesaba geçer; parçalara bölünemez veya madencilikle üretilemez.)
* **Ondalık:** Tokenın en küçük bölünme birimi; varsayılan değeri bırakın.
* **Avatar:** Bazı ağlarda (Solana gibi) avatar yüklenebilir, bazılarında (BSC gibi) yüklenemez. Avatar yüklenseniz bile görüneceği anlamına gelmez.

### 2. Gelişmiş fonksiyonlar

* **Ek basım:** İstediğiniz kadar token basabilirsiniz; arzın üst sınırı kalmaz.
* **Kara liste:** Bir adres kara listeye alındığında o adres token transfer edemez veya satamaz.
* **Beyaz liste:** Bir adres beyaz listeye alındığında muafiyet kazanır; örneğin vergiden ve pozisyon limitinden muaf olur.
* **Yakma ücreti:** İşlemde belirlenen orandaki token kara delik adresine gönderilir; böylece dolaylı bir deflasyon mekanizması oluşur.
* **Pazarlama ücreti:** İşlemde belirlenen orandaki token otomatik olarak pazarlama cüzdanına aktarılır ve proje ekibi bunu diğer pazarlama faaliyetlerinde kullanır.
* **Geri dönüş ücreti:** İşlemde belirlenen orandaki token otomatik olarak likidite havuzuna eklenir; böylece işlemlerde her zaman likidite bulunur.
* **Holder temettüsü:** İşlemde belirlenen orandaki token, temettü tokenı almak ve holder’lara dağıtmak için kullanılır.
* **LP temettüsü:** İşlemde belirlenen orandaki token, temettü tokenı almak ve LP sahiplerine dağıtmak için kullanılır.
* **Maksimum holder bakiyesi:** Bir cüzdan adresinin tutabileceği en fazla token miktarı; "balina" kontrolünü engeller.
* **Referans getirisi:** Kullanıcılar airdrop ile üst-alt ilişkisi kurabilir; alt kullanıcı işlem yaptığında üst kullanıcı referans ücreti alır. Referans getirisi en fazla 3 seviyeye eklenebilir; vergi birimi %’dir.
* **İşlemleri elle açma:** Likidite havuzu oluşturulduktan sonra bu fonksiyonu elle açmanız gerekir; aksi halde token işlem göremez.
* **Holder adresi artırma:** İşlem sırasında rastgele adreslere en küçük birimden token airdrop edilerek holder adresi sayısı artırılır; 10 adresi geçemez.
* **Botları temizleme:** İşlemler açıldığında kısa süre içinde alım yapan adresler "bot" kabul edilip kara listeye alınır; böylece botların fiyatı sıkıştırması önlenir.
* **Standart token:** Hiçbir fonksiyon, vergi veya yetki içermeyen saf token; risk taraması tamamen yeşil çıkar.
* **Holder temettüsü (token):** Tokenı elinde tutan kullanıcı başka bir tokenın (USDT, BNB gibi) temettüsünü alır.
* **Pazarlama geri dönüşü tokenı:** Bu model, vergi oranıyla otomatik likidite eklemeye izin verir ve havuzun asla kurumamasını sağlar. Ayrıca pazarlama vergisi belirleyerek proje ekibine ek gelir yaratabilirsiniz.
* **LP temettü tokenı:** Likidite havuzuna ekleme yapıp LP olan adresler ek token ödülü alır (genellikle USDT veya BNB gibi).
* **Holder faizi tokenı:** Tokenı tutan kullanıcıların bakiyesi otomatik olarak bileşik şekilde artar; ilk temettü türleri işlemlerden, faiz ise ek basımdan gelir.
* **NFT temettüsü + LP temettüsü:** Temettü dağıtılacak token, seçilen işlem çiftinin havuzunda ya da alt havuzdaki tokenla eşleşen bir havuzda bulunmalıdır; U havuzu U dağıtır, BNB havuzu WBNB dağıtır.
* **Kara delik temettüsü:** Kullanıcı tokenlarını kara delik adresine gönderip yaktığında temettü hakkı kazanır.
* **314 protokolü:** Swap kullanmadan da işlem yapılabilen bir token sözleşmesi.
* **Rune:** Kullanıcı BNB veya ETH’yi ön satış adresine göndererek Mint yapar ve token alır; bu, proje başlangıcında fon toplamanın bir yoludur.
* **Alt havuz yakma:** Likidite havuzunda belirli aralıklarla tokenın bir kısmı yakılır; havuzdaki diğer token (USDT veya BNB) sabit kaldığı için token fiyatı otomatik olarak yükselir.
* **LP madenciliği:** Likidite havuzuna ekleme yapıp LP olan kullanıcılar madencilik ödülü alır.

### 3. Ağlara göre fonksiyon farkları

* **EVM ağları (BSC, ETH, Base, X Layer vb.)**\* Avantaj: en zengin fonksiyon seti, karmaşık sözleşme mantığına uygundur;
* Dezavantaj: maliyet ve işlem karmaşıklığı daha yüksektir;
* Özel kural: genellikle avatar gösterimini doğrudan desteklemez.
* **Solana**\* Avantaj: ilgi yüksek; avatar ayarlanabilir; fiyatı stabil token oluşturulabilir;
* Dezavantaj: fonksiyon seti sade; yalnızca standart token, işlem ücretli token (Token2022) ve holder temettüsü olmak üzere üç mekanizma var;
* Özel kural: kara liste, ek basım ve token bilgisi güncelleme gibi fonksiyonlar bulunur.
* **Sui**\* Avantaj: avatar ayarlanabilir; fiyatı stabil token oluşturulabilir;
* Dezavantaj: tek token türü var, vergi oranı ayarlanamaz;
* Özel kural: kara liste, ek basım ve token bilgisi güncelleme gibi fonksiyonlar bulunur.
* **TRON**\* Avantaj: avatar, açıklama vb. ayarlanıp değiştirilebilir;
* Dezavantaj: token çıkarma ücreti yüksek; fonksiyon seti sade, şu anda yalnızca standart token ve saf işlem ücretli token var;
* Özel kural: adı bir web adresi olan, taklit veya Çince karakterli tokenlar kolayca engellenebilir.
* **TON**\* Avantaj: avatar desteklenir;
* Dezavantaj: fonksiyon seti sade, tek token türü desteklenir;
* Özel kural: ek basım ve token bilgisi güncelleme yapılabilir.
