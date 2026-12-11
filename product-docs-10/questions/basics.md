---
description: "Token çıkarmak nedir, hangi ağ seçilmeli, kod gerekir mi — ilk tokenınızı çıkarmadan önce netleştirmeniz gereken kavramlar"
---

# Temel bilgiler

Token çıkarmak nedir, hangi ağ seçilmeli, kod gerekir mi: ilk tokenınızı çıkarmadan önce netleştirmeniz gereken kavramlar. Ayrıntılı işlemler için her özelliğin rehberine bakın.

## İlgili rehberler

- [Özelliklere genel bakış](../functions.md)
- [Çok zincir desteği](../evm/start/duo-lian-zhi-chi.md)
- [Token türleri karşılaştırması](../chuang-jian-dai-bi/dai-bi-lei-xing.md)

Bu bölüm, token çıkarmanın temel kavramlarına ve işleyiş mantığına odaklanır; yeni başlayanların doğru bir zihinsel çerçeve kurmasına ve kavram karışıklığından doğan hatalardan kaçınmasına yardımcı olur. Öne çıkan sorular:

### 1. "Token çıkarma" tam olarak ne demek?

* **Token çıkarma:** Bir blok zincirinde Token oluşturmaktır. Tokenın adı ve arzı tamamen size ait olur; o tokenın kurucusu sizsiniz.

### 2. Yeni başlayanlar hangi ağda token çıkarmalı?

* **Teknik uygunluk:** Teknik eşik ve maliyet açısından **BNB Smart Chain (BSC)** ve **Solana** yeni başlayanlar için daha uygundur; GTokenTool birden fazla popüler ağı destekler.

### 3. Token nasıl çıkarılır?

* Normalde token çıkarmak için bir geliştiricinin kod yazıp bu kodu blok zincirine dağıtması gerekir. Kod yazamıyorsanız GTokenTool gibi tek tıkla token çıkarma platformlarını kullanabilirsiniz. Küçük bir hizmet ücreti ödeyerek tokenınızı oluşturursunuz.

### 4. Token çıkarma platformlarında arka kapı var mı?

* Bu platformlar hizmet ücretinden, yani oluşturma ücretinden kazanır. GTokenTool her token oluşturmada ilgili ücreti alır. GTokenTool sözleşmeleri açık kaynaklıdır ve blok gezgininde doğrulanabilir. Endişeniz varsa sözleşme kodunu kendiniz denetleyebilirsiniz.

### 5. Token çıkarmak için ne kadar hizmet ücreti ödenir?

* Ücret ağa göre değişir ve genellikle o ağın kendi parasıyla ödenir. Örneğin BNB Chain’de token çıkarırken BNB, Solana’da SOL alırız. Ağ bazlı ücretler için [ücret dokümanına](https://docs.gtokentool.com/fu-wu-fei-yong) bakabilirsiniz.

### 6. Token çıkardıktan sonra işlem görebilir mi?

* Token için bir likidite havuzu (Liquidity Pool) oluşturulduğu sürece işlem görebilir.

### **7. Çıkardığım token Binance’te veya OKX’te listelenebilir mi?**\* Teorik olarak hayır; borsanın desteği gerekir.

### 8. Çıkardığım token fiyat gösterir mi?

* Bazı platformlar gösterir (Ave, GMGN, Dextool gibi), bazıları göstermez; ilgili platformun desteğine danışmanız gerekir.

### 9. Çıkardığım tokenın avatarı, açıklaması görünür mü?

* Platformdan platforma ve cüzdandan cüzdana değişir: Bazıları doğrudan gösterir, bazıları ücret karşılığında gösterir, bazıları hiç göstermez.

### 10. Oluşturduğum token GMGN’de veya Eagle’da listelenir mi?

* Elbette. Likidite oluşturup işlem gerçekleştiği sürece GMGN, Ave, Dextool, Eagle ve DexScreener gibi platformlarda tokenınız sorgulanabilir.

### 11. Çıkardığım tokenın risk taraması tamamen yeşil çıkar mı, yüksek risk görünür mü?

* Risk, ağa ve tokenın fonksiyonlarına göre değişir. Risk sizin için kritik bir konuysa fonksiyonlu token çıkarmayın; risk taraması tamamen yeşil çıkan standart token oluşturun. Çünkü her fonksiyon beraberinde risk olasılığı taşır.

### 12. İç piyasa nedir? Tek tıkla token çıkarmadan farkı ne?

<table><thead><tr><th width="101.99996948242188">Tür</th><th>Likidite havuzu gereksinimi</th><th>Tokenın sahipliği</th><th>Fonksiyon mekanizması</th><th>Proje ekibinin kontrolü</th></tr></thead><tbody><tr><td>İç piyasada token çıkarma</td><td>Havuz oluşturmak gerekmez</td><td>Satın almak gerekir, başlangıç tokenı yoktur</td><td>Hiçbir fonksiyon yoktur</td><td>Neredeyse hiç kontrol yoktur</td></tr><tr><td>Tek tıkla token çıkarma</td><td>Havuzu elle oluşturmak gerekir</td><td>Tamamı kendi cüzdanınıza gelir</td><td>Çok fonksiyonlu token oluşturulabilir</td><td>Kontrol daha fazladır</td></tr></tbody></table>

* İç piyasada token çıkarma: Token çıktıktan sonra havuz oluşturmanız gerekmez, ancak elinizde token olmaz, satın almanız gerekir. Ayrıca iç piyasa tokenlarında hiçbir fonksiyon mekanizması yoktur ve proje ekibinin neredeyse hiçbir kontrolü bulunmaz.
* Tek tıkla token çıkarma: Tokenın tamamı kendi adresinize gelir, ancak havuzu elle oluşturmanız gerekir. Proje ekibinin kontrolü daha fazladır ve farklı fonksiyonlara sahip tokenlar oluşturulabilir.

GTokenTool bugün [tek tıkla token çıkarma](https://sol.gtokentool.com/zh-CN/Token/createToken) dışında [Pump iç piyasa token çıkarma](https://sol.gtokentool.com/zh-CN/pump/bundle) ve [LetsBonk ile token çıkarma](https://sol.gtokentool.com/zh-CN/LetsBonk/createToken) desteği de sunuyor; ayrıca işlemleri daha verimli hale getiren çok sayıda paket işlem aracı bulunuyor.

### 13. Tokenın yetkisi kimde? Fonksiyonlar nasıl değiştirilir?

* Bazı tokenların yetkileri vardır, bazılarında yoktur (standart token gibi). Oluşturduğunuz tokenın yetkisi varsa bu yetki varsayılan olarak token çıkarma ücretini ödeyen cüzdan adresine aittir. Konsolumuz veya yetki yönetimi aracıyla bu yetkileri kullanabilir ya da yetkiden vazgeçebilirsiniz.
* [Solana token yönetimi](https://sol.gtokentool.com/), [BSC çok zincirli token konsolu](https://www.gtokentool.com/managetokens).

<figure><img src=".gitbook/assets/Snipaste_2026-12-01_14-17-34.png" alt=""><figcaption></figcaption></figure>

<figure><img src=".gitbook/assets/Snipaste_2026-12-01_14-20-46.png" alt=""><figcaption></figcaption></figure>

### 14. Token çıkarmak için hangi cüzdan gerekir?

* **Cüzdan (yazılım / eklenti):** Bilgisayarda Chrome tarayıcı ve cüzdan eklentisi gerekir; MetaMask ve OKX Web3 cüzdan eklentilerini öneriyoruz. Telefonda OKX cüzdanı, TP cüzdanı ve MetaMask uygulamasını öneriyoruz.
* **Varlık (token):** Cüzdan yazılımı bir cüzdan adresi üretir; bu adreste token çıkarma ücretini ödeyecek varlık bulunmalıdır. Örneğin BSC’de token çıkaracaksanız cüzdanda en az 0.05 BNB olmalı.
