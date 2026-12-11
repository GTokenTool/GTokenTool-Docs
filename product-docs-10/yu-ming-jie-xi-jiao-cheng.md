---
description: "GoDaddy’de alan adı satın alıp IDO sitesine yönlendirme"
---

# Alan adı yönlendirme rehberi

Bu rehber iki bölümden oluşur: önce GoDaddy’den alan adı satın alacak, sonra alan adını GTokenTool’un IDO sitesine yönlendirecek ve en son IDO konsolunda alan adını bağlayacaksınız.

## Önkoşullar

1. Bir GoDaddy hesabı ve geçerli bir ödeme yöntemi.
2. Önceden oluşturulmuş bir IDO projesi (konsolda «Alan adı ayarları» açılabiliyor olmalı).
3. Belirlediğiniz alan adı, örneğin `markaniz.com`.

## 1. GoDaddy’den alan adı satın alma

### 1. GoDaddy sitesini açın ve hesap oluşturun

[GoDaddy sitesine gitmek için tıklayın](https://www.godaddy.com/)

### 2. Sayfanın en altına inip ödeme yöntemini seçin

<figure><img src=".gitbook/assets/image (384).png" alt=""><figcaption><p>Ödeme yöntemini seçin</p></figcaption></figure>

### 3. İstediğiniz alan adını seçip sepete ekleyin

<figure><img src=".gitbook/assets/image (383).png" alt=""><figcaption><p>Alan adını seçin</p></figcaption></figure>

### 4. Devam’a tıklayıp sepete gidin

<figure><img src=".gitbook/assets/image (385).png" alt=""><figcaption><p>Sepete gidin</p></figcaption></figure>

### 5. «Ödemeye hazırım»a tıklayın

<figure><img src=".gitbook/assets/image (388).png" alt=""><figcaption><p>Ödemeye hazırlanın</p></figcaption></figure>

### 6. Ödemeyi tamamlayın

Sayfadaki yönergeleri izleyerek ödemeyi tamamlayın; alan adı «Ürünlerim» bölümünde görünür.

## 2. Alan adını IDO sitesine yönlendirme

### 1. «Ürünlerim» sayfasını açın

[Ürünlerim sayfasına gitmek için tıklayın](https://account.godaddy.com/products?go_redirect=disabled)

<figure><img src=".gitbook/assets/image (389).png" alt=""><figcaption><p>Ürünlerim</p></figcaption></figure>

### 2. Yeni aldığınız alan adını seçip DNS’e tıklayın

<figure><img src=".gitbook/assets/image (390).png" alt=""><figcaption><p>DNS ayarlarına girin</p></figcaption></figure>

### 3. «Yeni kayıt ekle»ye tıklayın

<figure><img src=".gitbook/assets/image (391).png" alt=""><figcaption><p>Yeni kayıt ekleyin</p></figcaption></figure>

### 4. Kaydı görsele göre doldurup kaydedin

* Tür: `CNAME`
* Ad: `ido`
* Değer: `dns.gtokentool.com`

<figure><img src=".gitbook/assets/image (393).png" alt=""><figcaption><p>CNAME kaydını doldurun</p></figcaption></figure>

### 5. IDO konsolunda alan adını bağlayın

IDO konsolundaki «Alan adı ayarları» bölümünü açın, `ido.alanadiniz.com` yazın (örneğin `ido.example.com`) ve onaylayın.

<figure><img src=".gitbook/assets/image (394).png" alt=""><figcaption><p>Konsolda alan adını bağlayın</p></figcaption></figure>

### 6. Yönlendirmenin devreye girmesini bekleyin

Yeni alınan alan adlarında devreye girmesi yaklaşık 1 saat sürebilir, genelde 10 dakika civarındadır. Devreye girdikten sonra `ido.alanadiniz.com` adresini açtığınızda IDO sitesine ulaşırsınız.

## Sonuç ve önemli notlar

* Kayıt türü `CNAME` olmalı, A kaydı yazmayın; değer her zaman `dns.gtokentool.com`.
* Kayıt adına yalnızca `ido` yazın, alan adı son ekini eklemeyin; konsolda bağlanan şey tam adrestir: `ido.alanadiniz.com`.
* Yeni alan adlarının yönlendirmesi zaman alır; 10 dakika ile 1 saat arası normaldir. Bu sürede açılmıyorsa kayıtları tekrar tekrar değiştirmeyin.
* 1 saatten sonra hâlâ açılmıyorsa önce CNAME kaydının kaydedildiğini kontrol edin, sonra resmi Telegram topluluğunda bildirin.

## Sıkça sorulan sorular (SSS)

### S: Alan adı yönlendirmesi ne kadar sürede devreye girer?

**C:** Genelde 10 dakika civarı, yeni alan adlarında en fazla 1 saat sürebilir.

### S: CNAME değerine ne yazılır?

**C:** Her zaman `dns.gtokentool.com`; kayıt adına `ido` yazın.

### S: Bağladıktan sonra neden hâlâ açılmıyor?

**C:** Önce DNS’in devreye girmesini bekleyin, sonra konsolda `ido.alanadiniz.com` adresinin bağlı olduğunu ve CNAME kaydının başka bir kayıt tarafından ezilmediğini kontrol edin.

## GTokenTool ile bağlantı

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeler için bizi takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına bak](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret et](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, dilediği zaman ve dilediği gerekçeyle değiştirme, güncelleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alıp satmak büyük risk taşır. **Yatırımınızı dikkatli yapın.**
