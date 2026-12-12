---
description: "Solana vanity cüzdan adreslerini özel önek veya sonekle yerelde üretin; hizmet ücreti alınmaz."
---

# Solana vanity cüzdan üretme rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/walletManagement/LiangHao)** <!-- tool-cta -->

GTokenTool’un **vanity adres üretme** aracı, belirlediğiniz önek ve/veya sonekle Solana adresleri üretmek için yerelde deneme yapar. Büyük/küçük harf duyarlılığını ve iş parçacığı sayısını ayarlayabilirsiniz; marka ödeme adresleri veya kolay tanınan vitrin adresleri için uygundur.

Platformun hizmet ücreti **yoktur**. Karakter kümesi Base58’dir (58 karakter) ve `0`, `O`, `I`, `l` harflerini **içermez**.

## Video rehberi

{% embed url="https://youtu.be/2a9Cm-SX23U" %}

## Önkoşullar

1. Bir bilgisayar (masaüstü tarayıcı önerilir; iş parçacığı sayısı arttıkça işlem gücü tüketimi de artar).
2. İsteğe bağlı: üretilen özel anahtarı sonradan içe aktarmak için bir Solana cüzdanı ([Phantom cüzdan kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
3. Bu araç **cüzdan bağlantısı istemez**. Ağ olarak **Solana Mainnet** seçmeniz yeterlidir.
4. Önek/sonek uzunluğunu kısa tutmanız önerilir; uzunluk arttıkça gereken süre üstel olarak büyür.

## Adımlar

### 1. Vanity adres üretme sayfasını açın

Sayfayı açın: [https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao](https://sol.gtokentool.com/zh-CN/walletManagement/LiangHao)

Sağ üstte dilin Türkçe ve ağın **Solana Mainnet** olduğunu doğrulayın.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-header.png" alt="Vanity adres üretme sayfası"><figcaption><p>Vanity adres üretme (Base58, 58 karakter)</p></figcaption></figure>

### 2. Önek, sonek ve seçenekleri girin

* **Vanity öneki** / **Vanity soneki**: ihtiyacınıza göre doldurun; yalnızca birini veya ikisini birlikte girebilirsiniz (ikisi birlikte girilirse önek ve sonek aynı anda eşleşmelidir).
* **Büyük/küçük harf duyarlı**: varsayılan “Hayır”; harf büyüklüğünün birebir eşleşmesi gerekiyorsa “Evet” yapın.
* **İş parçacığı sayısı**: 1 / 4 / 8 / 16 arasından seçilir, varsayılan 1. Cihazınız kaldırıyorsa artırarak eşleşmeyi hızlandırabilirsiniz.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-pattern.png" alt="Önek ve sonek"><figcaption><p>Vanity öneki ve sonekini doldurma</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-vanity-case-sensitive.png" alt="Büyük/küçük harf duyarlılığını açma"><figcaption><p>“Büyük/küçük harf duyarlı” seçeneğini “Evet” yapma</p></figcaption></figure>

{% hint style="warning" %}
Base58’de bulunmayan karakterleri kullanmayın: `0`, `O`, `I`, `l`. Çok uzun özel kalıplar eşleşmeyi uzun süre bulamamanıza neden olabilir.
{% endhint %}

### 3. Üretin ve özel anahtarı kaydedin

“Üret”e tıkladığınızda sayfa üretilen adet, hız, zorluk ve tahmini süreyi gösterir. Eşleşme bulunduğunda **özel anahtarı hemen kaydedin**, sonra Phantom gibi bir cüzdana aktarın. Durdurmak için “Durdur”a tıklayın.

<figure><img src="../../.gitbook/assets/en-solwal-vanity-generate.png" alt="Üretme ve durdurma"><figcaption><p>İş parçacığı sayısı ve “Üret / Durdur”</p></figcaption></figure>

{% hint style="danger" %}
Özel anahtar, varlıklarınızın kontrolüyle eşdeğerdir. Çevrimdışı yedekleyin; ekran görüntüsü alıp sohbet uygulamalarına göndermeyin. Kaybı geri alınamaz. Vanity adresler daha dikkat çekicidir, bu yüzden daha da özenli saklanmalıdır.
{% endhint %}

## Sonuç ve önemli notlar

* Eşleşme bulunduğunda hedef adres ve özel anahtar görünüyorsa üretim başarılıdır.
* Hizmet ücreti yoktur; cüzdana aktardıktan sonraki zincir üstü işlemler için yine kendi SOL’unuz gerekir.
* Altyapı güvenliği normal cüzdanlarla aynıdır, ancak vanity adresler oltalama ve sosyal mühendislik saldırılarında daha sık hedef olur.

## Sıkça sorulan sorular

### S: Vanity cüzdan normal cüzdan kadar güvenli mi?

**C:** Şifreleme algoritması aynıdır. Vanity adresler daha dikkat çektiği için özel anahtarı daha sıkı korumanız gerekir.

### S: Ücret alınıyor mu?

**C:** GTokenTool yerel üretim için hizmet ücreti almaz. “Saniyeler içinde vanity adres” vaat eden aracı üretim dolandırıcılıklarına karşı dikkatli olun.

### S: İstediğim her karakteri kullanabilir miyim?

**C:** Hayır. Kalıp Base58’e uygun olmalı ve `0`, `O`, `I`, `l` karakterlerini içermemelidir.

### S: Özel anahtarı kaybedersem geri alabilir miyim?

**C:** Hayır. Özel anahtarınızı saklayan merkezi bir hizmet yoktur; kaybı kalıcıdır.

## GTokenTool ile bağlantıda kalın

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeleri takip edin](https://x.com/gtokentool)
* **Resmi dokümanlar**: [GitBook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberleri**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve sorumluluk reddi**
>
> GTokenTool bu duyuruyu önceden haber vermeksizin, dilediği gerekçeyle tamamen kendi takdirine bağlı olarak değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgilendirme amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük dalgalanma gösterir; sanal varlık alım satımı ciddi risk taşır. **Lütfen dikkatli yatırım yapın.**
