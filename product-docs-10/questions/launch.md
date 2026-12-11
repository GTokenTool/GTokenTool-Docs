---
description: "Logo ekleme, havuz açma, kilitleme, piyasa değeri operasyonu ve yayına girdikten sonra sık çıkan sorunlar"
---

# Listeleme ve dolaşım

Logo ekleme, havuz açma, kilitleme, piyasa değeri operasyonu ve yayına girdikten sonra sık çıkan sorunlar. Ayrıntılı işlemler için her özelliğin rehberine bakın.

## İlgili rehberler

- [Likidite ve havuz oluşturma](../evm/liquidity/README.md)
- [Kilit](../evm/lock/README.md)
- [Piyasa değeri botu](../evm/market/README.md)

Token çıktıktan sonra değer üretebilmesi için dolaşıma girmesi gerekir; iş "oluşturma tamamlandı" ile bitmez. Sonraki token yönetimi, işlem desteği ve sorun giderme, projenin sorunsuz yürüyüp yürümeyeceğini doğrudan belirler; bu bölümün asıl değeri de buradadır.

### 1. Token çıktıktan sonra nerede durur?

* Tüm tokenlar "token oluştururken bağlanan cüzdan adresine" gider.

### 2. Cüzdanda neden token görünmüyor?

* Bazı cüzdanlar tokenları doğrudan göstermez; özel token ekleme yoluyla elle eklemeniz gerekir.

<figure><img src="../.gitbook/assets/image (6) (1).png" alt=""><figcaption></figcaption></figure>

### 3. Token çıktıktan sonra nasıl açık kaynak yapılır, sözleşme kodu nasıl doğrulanır?

* Doğrulama gereksinimleri ağa göre değişir:
* EVM ağlarında (BSC, ETH, Base vb.) varsayılan olarak açık kaynaktır, işlem gerekmez;
* X Layer’da açık kaynağı elle yapmanız gerekir ([açık kaynak rehberi](https://docs.gtokentool.com/fu-zhu-xin-xi/x-layer-dai-bi-kai-yuan-yan-zheng-jiao-cheng));
* Solana, Sui ve Ton ağlarında şimdilik açık kaynak gerekmez;
* TRON’da açık kaynağı elle yapmanız gerekir ([açık kaynak rehberi](https://docs.gtokentool.com/tron/dai-bi-kai-yuan)).

### 4. Token çıktıktan sonra nasıl işlem görür?

* Tokenın işlem görebilmesi için bir likidite havuzu oluşturmanız gerekir. Havuz açma yöntemi ağa ve işlem platformuna göre değişir; aşağıdaki rehberleri okuyabilirsiniz:
* [Solana’da Raydium AMM ile likidite oluşturma (havuz açma) rehberi](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Solana’da Raydium CPMM ile likidite oluşturma (havuz açma) rehberi](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Solana’da stabil coin (CLMM) likidite ekleme rehberi](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Solana’da PumpSwap ile likidite oluşturma ve alım rehberi](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Solana’da Meteora DLMM ile likidite oluşturma rehberi](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [BNB Chain’de (BSC) likidite oluşturma ve %100 önceden alım rehberi](https://docs.gtokentool.com/kun-bang-zhuan-qu/create-liquidity-and-buy)
* [Sui’de Cetus stabil havuzu oluşturma rehberi](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 5. Havuz açmadan transfer yapılabilir mi?

* Evet. Tokenlar arası transfer havuz olmasına bağlı değildir; istediğiniz zaman transfer edebilirsiniz.

### 6. Token neden yüksek risk olarak işaretleniyor?

* Standart tokenda hiçbir risk olmaz. Birçok risk kontrol veya saklama platformu sözleşme yetkileri, havuz büyüklüğü ve holder dağılımı gibi kurallara göre risk belirler; her platformun mantığı farklıdır ve karmaşık fonksiyonlar (ek basım, kara liste gibi) daha kolay işaretlenir. Örneğin aynı token OKX kontrolünde sorunsuzken Binance kontrolünde sorunlu çıkabilir. Riske önem veriyorsanız doğrudan **standart token** oluşturmanızı öneririz.

### 7. Tokenın avatarı / logosu neden görünmüyor?

* Gösterim kuralları cüzdana, ağa ve platforma göre değişir:
* **Ücretli gösterim:** Bazı platformlar (Ave, TP cüzdanı gibi) ücret ödemeden göstermez;
* **Otomatik gösterim:** Bazı platformlar (OKX cüzdanı gibi) Solana avatarlarını varsayılan olarak gösterebilir;
* **Elle yükleme:** Bazı ağlarda (BSC, ETH gibi) avatarı elle yüklemeniz ve resmi site, sosyal medya gibi bilgilerle incelemeye başvurmanız gerekir;
* **Veri entegrasyonu:** Bazı platformlar (PancakeSwap, Trust cüzdanı gibi) CMC ve CG verilerini kullanır.
* Avatar için grup yöneticisine ulaşın [@xuxugege](https://t.me/xuxugege)

<figure><img src="../.gitbook/assets/image (7) (1).png" alt="" width="291"><figcaption></figcaption></figure>

### 8. Token neden fiyat göstermiyor?

* Fiyat gösterimi platforma bağlıdır:
* Gösterenler: Havuz oluşturulup işlem başladıktan sonra Ave, Dextool, GMGN gibi platformlar fiyat gösterir; OKX cüzdanı fiyat gösterebilir;
* Göstermeyenler: TP cüzdanı gibi platformlarda fiyatın görünmesi için "yüksek işlem hacmi, çok sayıda holder ve büyük havuz" koşulları gerekir; ortak bir standart yoktur.

### 9. Token için resmi site, beyaz kitap hazırlamalı mıyım?

* Önerilir (bütçe ve teknik imkân varsa). Olgun bir token projesinde resmi site, beyaz kitap, Telegram grubu, X hesabı, Medium blogu ve Discord bulunur.
* İleri düzey öneriler:
* Bir denetim şirketiyle görüşüp token denetim raporu alın;
* CMC (CoinMarketCap) listelenmesi için başvurun;
* CG (CoinGecko) listelenmesi için başvurun.

### 10. Tokenımı fiziksel bir işletmeyle, şirketle veya uygulamayla entegre edebilir miyim?

* Entegrasyonun karmaşıklığına bağlı; genel olarak pek olası değil. Bunun için ayrı bir teknik ekip gerekir ve tokenın kendisi de mevzuata uygun olmalıdır.

### 11. Tokenımı başka blok zincirlerinde kullanabilir miyim?

* Teknik olarak mümkündür, ancak bir köprü (cross-chain bridge) kurmak gerekir. Köprüyle token bir ağdan birden fazla ağa taşınır. Köprü desteği yoksa mümkün değildir.

### 12. Havuz açacak ve avatar yükleyecek param yok; önce ön satış yapabilir miyim?

* Evet. Ön satış, tokenınızla önceden bir miktar fon toplayıp bu fonu tokenın tanıtımına ayırmanın yoludur.
* [Rune ön satışı](https://www.gtokentool.com/createInscription), [IDO özel ön satış](https://www.gtokentool.com/idov2?chainId=56).

### 13. Havuzu kim oluşturabilir?

* Teorik olarak tokenı olan her adres oluşturabilir, ancak genellikle proje ekibi oluşturur. "İşlemleri elle açma" fonksiyonunu etkinleştirdiyseniz proje ekibi dışında kimse havuz oluşturamaz.

### 14. **Havuzu oluşturdum, kullanıcılar nasıl ve nerede işlem yapacak?**\* Genellikle havuzu nerede oluşturduysanız kullanıcılar orada işlem yapar. Örneğin BSC’de oluşturulan havuz PancakeSwap’ta, ETH’de oluşturulan Uniswap’ta, Solana’daki Raydium’da işlem görür.

### 15. **Token OKX Web3 cüzdanında veya TP cüzdanının hızlı takasında işlem görebilir mi?**\* Her zaman değil. Cüzdanlar toplayıcı DEX kullanır ve yalnızca kendi koşullarına uyan tokenları destekler (örneğin TP hızlı takası ve Phantom’ın yerleşik Swap’ı için belirli şartlar vardır). Tokenınız bazı cüzdanlarda işlem görmüyorsa ilgili cüzdanın desteğine danışın.

### 16. **Havuz oluşturmak için ne kadar fon gerekir, alt sınır var mı?**\* İlk likidite havuzunu oluştururken ağ genelinde geçerli bir "alt sınır" yoktur; teorik olarak çok az miktar koyabilirsiniz. Ne kadar (USDT, BNB, ETH vb.) koyacağınız tamamen bütçenize ve proje hedefinize bağlıdır, zorunlu bir standart yoktur.

### 17. **Koyduğum fon az ya da çok olsun, ne fark eder?**\* Genel olarak ne kadar fon koyarsanız işlem görebilecek token miktarı o kadar artar.

* 100 USDT koyarsanız kullanıcı tek seferde 100\~200 USDT’lik token alabilir;
* 10 USDT koyarsanız kullanıcı tek seferde yalnızca 10 USDT’lik token alabilir.

### 18. Fonu az koyup kullanıcının daha fazla almasını sağlayan bir yol var mı?

* Normalde kullanıcının alım yapabilmesi için havuza eşdeğer tutarda USDT konması gerekir. Ancak bu, stabil havuzda mümkündür.
* Solana’da [CLMM stabil havuzu oluşturarak](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity) bunu yapabilirsiniz. "Tek tokenla havuz açma" yöntemiyle yalnızca çıkardığınız meme coinı ekleyip USDT gibi değerli bir token koymadan kullanıcıların alım yapmasını sağlarsınız; böylece "küçük havuz, büyük tutar" işlem modeli oluşur.

### 19. **Havuz oluştururken tokenın tamamını eklemek gerekir mi, bir kısmını ayırabilir miyim?**\* Elbette. İlk likidite oluşturmada havuza istediğiniz kadar token ekleyebilirsiniz (toplam arzı geçmemek kaydıyla); tamamının havuza girmesi gerekmez. Ne kadarını ayıracağınız tamamen size bağlıdır.

### 20. **Havuzdaki tokenlar tamamen alınabilir mi? Alınırsa ne olur?**\* Havuz sözleşmesinin mantığı gereği "havuzdaki tokenların tamamen alınması" durumu oluşmaz. Alımlarla havuzdaki token azalır ama fiyat kademeli olarak yükselir. Böylece token miktarı sıfıra yaklaşırken fiyat sonsuza doğru yükselir. Yani havuzdaki token miktarı hiçbir zaman tam olarak sıfırlanmaz, yavaşça azalır. Fiyat yükseldikçe alınabilecek token miktarı da azalır. Havuzdaki token miktarını artırmak isterseniz likidite ekleyebilirsiniz.

* <mark style="color:blue;">Önemli uyarı:</mark> Havuz adresine doğrudan token göndermeyin; aksi halde havuzdaki USDT boşaltılabilir.

### 21. **Havuza koyduğum parayı geri alabilir miyim?**\* Likidite havuzu oluşturduğunuzda, havuzdaki payınızı temsil eden bir LP (likidite makbuzu) tokenı alırsınız. Bu LP tokenını yakmadığınız sürece havuzdaki varlıkları istediğiniz zaman çekebilirsiniz. Ne kadar çekebileceğiniz, havuzda o anda ne kadar token olduğuna bağlıdır.

### 22. **Başkaları tokenımı aldığında para nereye gidiyor, doğrudan benim adresime mi?**\* Hayır. Birisi tokenınızı aldığında parayı havuza koyar, havuz ona token verir. Satışta ise token havuza konur, havuz kullanıcıya para verir. Yani tüm akış havuz üzerinden işler. Kullanıcıların alım parasını almak istiyorsanız havuzdan çıkmanız gerekir.

* Kullanıcı alımı: Parayı havuza aktarır, havuz kullanıcıya token verir;
* Kullanıcı satışı: Tokenı havuza aktarır, havuz kullanıcıya para verir;
* Proje ekibinin tahsilatı: Kullanıcı alım fonlarını almak için havuzdan çıkış yapılması gerekir.

### 23. **Başkaları tokenımı aldıktan sonra satmalarını engellemek için dondurabilir miyim?**\* Tokenınızda kara liste fonksiyonu varsa bunu yapabilirsiniz. Ancak bu fonksiyon yüksek risk taşır; bu özelliğe sahip tokenlar yüksek riskli olarak işaretlenebilir.

### 24. **Token fiyatı nasıl belirlenir?**\* Başlangıç fiyatı, ilk likidite ekleme oranıyla belirlenir. 100 U ve 100 token eklerseniz tokenın açılış fiyatı 1 U olur. 100 U ve 10000 token eklerseniz açılış fiyatı 0.01 U olur; bu şekilde devam eder.

* 100 USDT + 100 token eklerseniz başlangıç fiyatı token başına 1 USDT olur;
* 100 USDT + 10000 token eklerseniz başlangıç fiyatı token başına 0.01 USDT olur.
* Fiyat yalnızca alım ve satımla değişir. Alım satımdan fazlaysa fiyat yükselir, tersi durumda düşer. Kısaca ne kadar çok alım olursa fiyat o kadar yükselir, ne kadar çok satış olursa o kadar düşer.

### 25. **Token fiyatı sabitlenebilir mi?**\* Stabil havuz oluşturarak token fiyatının küçük bir aralıkta dalgalanmasını sağlayabilir, böylece fiyatı görece stabil tutabilirsiniz.

* [Solana’da CLMM stabil havuzu oluşturma rehberi](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Solana’da Meteora DLMM ile likidite oluşturma rehberi](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)
* [Sui’de Cetus stabil havuzu oluşturma rehberi](https://docs.gtokentool.com/sui/create-cetus-stable-pool)

### 26. **Solana’da havuz oluşturmak için market ID gerektiğini duydum, doğru mu?**\* Tam olarak öyle değil. Solana’da platform altı havuz türü sunar: AMM, AMM V4, CPMM, CLMM, PumpSwap ve DLMM stabil havuzu. Bunlardan yalnızca AMM market ID gerektirir; AMM oluşturmadan önce market ID oluşturmanız ve maliyetini ödemeniz gerekir. Bu ücreti ödemek istemiyorsanız başka bir tür seçebilirsiniz; aşağıdaki rehberlere bakabilirsiniz:

* [Solana’da Raydium AMM ile likidite oluşturma (havuz açma) rehberi](https://docs.gtokentool.com/solana/liquidity-management/raydium-amm-create-liquidity)
* [Solana’da Raydium CPMM ile likidite oluşturma (havuz açma) rehberi](https://docs.gtokentool.com/solana/liquidity-management/raydium-cpmm-create-liquidity)
* [Solana’da stabil coin (CLMM) likidite ekleme rehberi](https://docs.gtokentool.com/solana/liquidity-management/raydium-clmm-create-liquidity)
* [Solana’da PumpSwap ile likidite oluşturma ve alım rehberi](https://docs.gtokentool.com/solana/liquidity-management/pumpswap-create-liquidity-and-buy)
* [Solana’da Meteora DLMM ile likidite oluşturma rehberi](https://docs.gtokentool.com/solana/liquidity-management/meteora-dlmm-create-liquidity)

### 27. **Peki market ID tam olarak nedir?**\* Openbook Market ID, tokenınızın DeFi platformlarında işlem görmesini sağlayan benzersiz bir kimliktir. Bu ID sayesinde işlem platformları likiditenizi tanır; bu nedenle bir ID yalnızca bir işlem çiftine (USDT/SOL gibi) karşılık gelir. Tarihsel bir üründür, zorunlu bir işlem değildir.

* [Market ID oluşturma aracı](https://sol.gtokentool.com/zh-CN/liquidityManagement/createMarket), [Market ID oluşturma rehberi](https://docs.gtokentool.com/solana/liquidity-management/openbook-marketplace-id-creation).

### 28. **Havuzu oluşturdum ama token işleminde hâlâ yetersiz likidite uyarısı alıyorum, neden?**\* Genellikle iki nedeni vardır:

* DEX bu likiditeyi desteklemiyordur (örneğin OKX cüzdanının toplayıcı DEX’i bazı havuzları desteklemez);
* İşlem tutarı havuzdaki token miktarından fazladır; likidite eklemeniz veya işlem tutarını düşürmeniz gerekir.

### 29. Oluşturduğum likidite BNB çifti; USDT ile alım yapılabilir mi?

* Sorun yok. Likidite havuzu USDT’yi otomatik olarak BNB’ye çevirip havuzda tutar; endişelenmeden takas yapabilirsiniz.
