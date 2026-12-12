---
description: "OKLink gezgininde X Layer tokenını açık kaynağa açma"
---

# X Layer token açık kaynak doğrulama rehberi

**[Aracı aç](https://www.gtokentool.com/tr/managetokens?chainId=196)** <!-- tool-cta -->

Pek çok kişi GTokenTool'da token oluşturduktan sonra açık kaynağa nasıl açacağını bilemiyor. Bu rehberde X Layer (OK zinciri) üzerindeki bir tokenın açık kaynak doğrulamasını nasıl yapacağınızı anlatıyoruz.

## **Açık kaynak ne demek?** <a href="#shen-me-shi-kai-yuan" id="shen-me-shi-kai-yuan"></a>

Açık kaynak, token sözleşmesinin kodunu eksiksiz biçimde ortaya koymak demektir: herkes blok gezgini üzerinden tokenınızın kodunu görebilir, böylece kodda arka kapı olup olmadığı bir bakışta anlaşılır. Açık kaynağın amacı kullanıcılara güven vermektir.

## **X Layer tokenını açık kaynağa açma adımları** <a href="#ru-he-kai-yuan" id="ru-he-kai-yuan"></a>

### **1. Token yönetimi sayfasını açın** Önce token yönetimi sayfasına gitmemiz gerekir: [https://www.gtokentool.com/managetokens?chainId=196](https://www.gtokentool.com/managetokens?chainId=196)

Sayfa açıldığında X Layer ağını seçin ve cüzdanı bağlayın.

<figure><img src="../.gitbook/assets/en-aux-xlayer-manage-tokens.png" alt=""><figcaption><p>Cüzdanı bağlayın ve X Layer ağını seçin</p></figcaption></figure>

### **2. Tokenı seçip konsola girin**

### **3. «Blok gezginine git»e tıklayın**

### **4. «Sözleşme»ye tıklayın**

### **5. «Sözleşmeyi doğrula»ya tıklayın**

### 6. İlgili parametreleri girin

**Sözleşme adresi:** token sözleşme adresini girin.

**Derleyici türü:** Solidity(SingleFile)

**Derleyici sürümü:** v0.8.6+commit.11564f7e

Doldurduktan sonra «`İleri`»ye tıklayın.

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-parameters.png" alt=""><figcaption><p>İlgili parametreleri girin</p></figcaption></figure>

### 7. İlgili parametreleri seçin

**Optimizasyon açık mı:** Evet

**Optimizasyon turu:** 200

**IR tabanlı mı:** Hayır

**Açık kaynak lisansı:** MIT License (MIT)

**Sanal makine sürümü:** default

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-compiler-options.png" alt=""><figcaption><p>İlgili parametreleri seçin</p></figcaption></figure>

### 8. Kaynak kodu kopyalayın

Konsol sayfasına dönün ve «`Kaynak kodu kopyala`»ya tıklayın.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-43-21.png" alt=""><figcaption><p>Kaynak kodu kopyalayın</p></figcaption></figure>

Kopyaladıktan sonra açık kaynak sayfasına yapıştırın.

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-source-code.png" alt=""><figcaption><p>Sözleşme kaynak kodunu yapıştırın</p></figcaption></figure>

### 9. «Gönder»e tıklayın

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-submit.png" alt=""><figcaption><p>«Gönder»e tıklayın</p></figcaption></figure>

Kısa bir bekleyişin ardından sözleşme açık kaynağa açılır.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-47-41.png" alt=""><figcaption><p>Açık kaynağa açma başarılı</p></figcaption></figure>

Sözleşme adresine, ardından «`Sözleşme`» sekmesine tıklayın; sözleşmenin açık kaynak olduğunu görürsünüz.

<figure><img src="../.gitbook/assets/en-aux-xlayer-contract-verified.png" alt=""><figcaption><p>Sözleşme kaynak kodu doğrulandı</p></figcaption></figure>

### GTokenTool'a bağlanın <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeler için bizi takip edin](https://x.com/gtokentool)
* **Resmi belgeler**: [GitBook belgelerine göz atın](https://docs.gtokentool.com/)
* **Açık kaynak kodu**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberleri**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> Risk uyarısı ve feragatname
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, herhangi bir zamanda tamamen kendi takdirine göre değiştirme, düzenleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük dalgalanma gösterir; sanal varlıklara yatırım yapmak ve işlem açmak ciddi risk taşır. **Lütfen dikkatli yatırım yapın.**
