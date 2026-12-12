---
description: "Tarayıcınızda tek seferde birden fazla yeni EVM cüzdanı (adres ve özel anahtar) oluşturun; kopyalayın veya CSV olarak indirin."
---

# Toplu cüzdan oluşturma

**[Aracı aç](https://www.gtokentool.com/tr/wallet/generate?chainId=56)** <!-- tool-cta -->

Toplu cüzdan oluşturma tek seferde bir grup yepyeni adres verir; her biri kendi özel anahtarı ve adresiyle gelir. Hepsini birden kopyalayabilir, tablo olarak indirip sonra da kullanabilirsiniz. Tüm işlem tarayıcınızda tamamlanır: cüzdan bağlamanız, zincir üstü işlem yapmanız veya ücret ödemeniz gerekmez. Bunun karşılığında özel anahtarlar yalnızca bu cihazda oluşturulur ve sayfada şifreleme seçeneği yoktur; oluşturduğunuz anda dışa aktarıp saklamanız gerekir.

## Önkoşullar

1. Cüzdan araçları sayfası: [https://www.gtokentool.com/wallet/generate?chainId=56](https://www.gtokentool.com/wallet/generate?chainId=56).
2. Kaç cüzdan oluşturacağınıza karar verin: yalnızca 1 ve üzeri tam sayı girilebilir, üst sınır yok. Tek seferde çok fazla girerseniz tablo aşırı uzar; parti parti oluşturmanız önerilir.
3. Çevrimdışı bir saklama yeri hazırlayın: yerel bir klasör veya şifre yöneticisi. Özel anahtarları sohbet uygulamalarıyla göndermeyin.
4. Bunlar yeni oluşturulmuş sıcak cüzdanlardır, içlerine yalnızca o an ihtiyaç duyduğunuz tutarı koyun. Oluşturmanın kendisi ücretsizdir; gas yalnızca adreslere token gönderirken gerekir.

## Adımlar

### 1. Oluşturulacak adedi girin

Sayfayı açın ve «Toplu cüzdan oluşturma» kartındaki «Oluşturulacak adet» alanını doldurun. Giriş kutusu yalnızca tam sayı kabul eder, en az 1 olmalıdır; boş bırakır veya 0 girerseniz kırmızı uyarı çıkar ve «Oluştur» düğmesi de işlemi başlatmaz.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-form.png" alt=""><figcaption><p>Oluşturulacak adedi girin; henüz oluşturma yapılmadığında «Tümünü kopyala» ve «Özel anahtar tablosunu indir» pasif görünür</p></figcaption></figure>

### 2. «Oluştur»a tıklayın, adresleri ve özel anahtarları alın

«Oluştur»a tıklayın; tarayıcı girdiğiniz adette cüzdanı bu cihazda oluşturur. Her satırda adres ve özel anahtar görünür, sağında «Özel anahtarı kopyala» bulunur. Özel anahtarlar sunucudan geçmediği için hız yalnızca bu cihaza bağlıdır.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-result.png" alt=""><figcaption><p>Sonuç: her satırda bir cüzdan, üstte adres altta özel anahtar (görselde anahtarlar maskelenmiştir)</p></figcaption></figure>

### 3. Yedek alın

Oluşturduktan hemen sonra dışa aktarın; iki yol var:

* **Tümünü kopyala**: Tüm cüzdanları «özel anahtar,adres» biçiminde satır satır panoya kopyalar.
* **Özel anahtar tablosunu indir**: `wallets-N.csv` dosyasını indirir; başlık satırı «özel anahtar,adres» şeklindedir, Excel veya WPS’te açtığınızda iki sütun görürsünüz.

Tıkladıktan sonra sayfa, kopyalandığını veya indirildiğini bildiren bir uyarı gösterir. Sonuçlar yalnızca açık sayfada durur; sayfayı yeniler veya kapatırsanız liste silinir. Bu yüzden önce dışa aktarın, sonra başka işe geçin.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-toast.png" alt=""><figcaption><p>«Tümünü kopyala»ya tıkladıktan sonra çıkan bildirim</p></figcaption></figure>

Sayfanın altında da aynı konuyu hatırlatan bir güvenlik notu var: özel anahtarlar yalnızca bu cihazda oluşturulur ve yüklenmez; ama bu cihazda duruyorsa riski de bu cihazdadır.

<figure><img src="../../.gitbook/assets/en-ft-walletgen-security.png" alt=""><figcaption><p>Sayfanın altındaki güvenlik uyarısı</p></figcaption></figure>

## Sonuç ve önemli notlar

* Özel anahtarlar oluşturulduğu anda elinizde olur, platform saklamaz. Sayfayı yeniler veya kapatırsanız liste silinir ve geri getirilemez; mutlaka o anda dışa aktarın.
* Şifre veya şifreleme seçeneği yoktur: kopyaladığınız metin de indirdiğiniz CSV de düz metindir. Bulut senkronizasyon klasörüne koymayın, sohbet uygulamalarıyla göndermeyin.
* Cüzdan bağlanmaz, ücret alınmaz, zincir üstü işlem gönderilmez; gas yalnızca bu adreslere token gönderirken gerekir.
* Oluşturulanlar standart EVM cüzdanlarıdır: aynı özel anahtar BNB Chain, Ethereum, Base, Arbitrum gibi tüm EVM ağlarında geçerlidir ve doğrudan MetaMask’a aktarılabilir.
* Adet sınırı yok, ancak tek seferde çok üretmek tabloyu çok uzatır; ihtiyaca göre parti parti ilerlemek daha güvenlidir.
* Yeni adresleri airdrop almak veya bot çalıştırmak için kullanacaksanız önce küçük tutarlı bir test yapın; anahtar aktarımının ve yedeğin sorunsuz olduğunu doğruladıktan sonra büyük tutara geçin.

## Sıkça sorulan sorular (SSS)

### S: Cüzdan oluşturmak ücretli mi?

**C:** Hayır. Cüzdanlar tarayıcınızda yerel olarak oluşturulur; zincir üstü işlem yoktur ve platform hizmet ücreti alınmaz.

### S: Özel anahtarlar sunucuya yükleniyor mu?

**C:** Hayır. Özel anahtarlar yalnızca bu cihazda oluşturulur ve gösterilir; dışa aktarma dosyasını da tarayıcı doğrudan cihazınıza kaydeder.

### S: Sayfayı yeniledikten sonra cüzdanlar duruyor mu?

**C:** Hayır. Sonuçlar yalnızca açık sayfada tutulur; sayfayı yeniler veya sekmeyi kapatırsanız silinir. Bu yüzden oluşturduktan hemen sonra «Tümünü kopyala» veya «Özel anahtar tablosunu indir» seçeneğini kullanın.

### S: Oluşturulan cüzdanlar MetaMask’a aktarılabilir mi?

**C:** Evet. Standart bir EVM cüzdanıdır; özel anahtarla aktarmanız yeterlidir, elle oluşturduğunuz cüzdandan hiçbir farkı yoktur.

### S: Hangi ağlar destekleniyor?

**C:** Aynı özel anahtar tüm EVM ağlarında geçerlidir: BNB Chain, Ethereum, Base, Arbitrum, Polygon ve daha fazlası. Her ağ için ayrı cüzdan oluşturmanız gerekmez.

### S: Tek seferde kaç cüzdan oluşturabilirim?

**C:** Giriş kutusundaki tek kısıt «en az 1» kuralıdır, üst sınır yoktur. Ancak tablo uzadıkça kontrol etmek zorlaşır; parti başına birkaç on ile birkaç yüz arası önerilir, bir partiyi dışa aktarıp sonrakini oluşturun.

## GTokenTool ile bağlantı

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeler için bizi takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına bak](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret et](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, dilediği zaman ve dilediği gerekçeyle değiştirme, güncelleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alıp satmak büyük risk taşır. **Yatırımınızı dikkatli yapın.**
