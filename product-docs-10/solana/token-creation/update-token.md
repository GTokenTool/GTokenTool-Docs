---
description: "Güncelleme yetkiniz elinizdeyken tokenın adını, sembolünü, logosunu, açıklamasını ve sosyal bağlantılarını değiştirin."
---

# Solana’da token bilgilerini güncelleme rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/Token/management/actions/update)** <!-- tool-cta -->

Bu rehber, yayınlanmış bir tokenın zincir üstü görünen bilgilerini (meta verilerini) nasıl değiştireceğinizi anlatır: token adı, sembol, logo, açıklama, resmi site ve sosyal medya bağlantıları. Yaygın kullanım alanları marka yenileme, logo değiştirme veya oluşturma sırasında yanlış girilen bilgileri düzeltmedir.

Değişiklik yapıp yapamayacağınız güncelleme yetkisine (Update Authority) bağlıdır: yalnızca token oluşturulurken güncelleme yetkisinden vazgeçilmediyse ve bu yetki şu anda bağlı cüzdanda ise değişiklik yapabilirsiniz. Yetkiden vazgeçildiğinde bilgiler bir daha değiştirilemez.

## Video rehberi

{% embed url="https://youtu.be/6J1c61mLBfI" %}

## Önkoşullar

1. Bu tokenın güncelleme yetkisini elinde tutan bir Solana cüzdanı.
2. Cüzdanda işlem ücretini karşılayacak kadar SOL: token bilgilerini güncellemek 0.05 SOL tutarındadır.
3. Değiştirmek istediğiniz token adresi ile yeni ad, sembol, logo gibi bilgiler.

## Adımlar

### 1. Token güncelleme sayfasını açın ve cüzdanı bağlayın

Token güncelleme sayfasını açın: [https://sol.gtokentool.com/zh-CN/Token/management/actions/update](https://sol.gtokentool.com/zh-CN/Token/management/actions/update)

Cüzdanı bağlayın ve ağ düğümü olarak **Main** (ana ağ) seçin.

<figure><img src="../../.gitbook/assets/en-soltokb-update-connect.png" alt=""><figcaption><p>Cüzdanı bağlama ve ana ağ seçimi</p></figcaption></figure>

### 2. Tokenı girin, güncelleme yetkiniz olup olmadığını kontrol edin

Token adresini girin; sayfa tokenı yükler ve mevcut bilgilerini gösterir.

<figure><img src="../../.gitbook/assets/en-soltokb-update-loaded.png" alt=""><figcaption><p>Token adresini girip bilgileri yükleme</p></figcaption></figure>

Bağlı cüzdanın güncelleme yetkisi yoksa sayfanın altında değişiklik yapılamayacağı belirtilir. Bu durumda güncelleme yetkisini elinde tutan cüzdana geçin; yetkiden tamamen vazgeçilmişse o tokenın bilgileri artık değiştirilemez.

<figure><img src="../../.gitbook/assets/en-soltokb-update-noperm.png" alt=""><figcaption><p>Yetki olmadığında görünüm</p></figcaption></figure>

### 3. Yeni token bilgilerini girin

Güncelleme yetkiniz olduğunu doğruladıktan sonra yeni bilgileri gerektiği gibi doldurun:

**Token adı**: Tokenın adı (ör. GTEST). İngilizce, Çince veya ikisinin karışımı olabilir; en fazla 32 karakter.

**Token sembolü**: Tokenın kısa gösterimi (ör. GTT). En fazla 10 karakter.

**Logo**: Tokenın profil görseli; cüzdanlarda ve benzeri yerlerde gösterilir. Görsel boyutu 2 MB’ı aşmamalıdır.

Aşağıdaki alanlar isteğe bağlıdır:

**Açıklama (isteğe bağlı)**: Tokenın açıklaması.

**Resmi site**: Projenin resmi site bağlantısı.

**Telegram**: Telegram bağlantısı.

**Twitter**: Twitter (X) bağlantısı.

**Discord**: Discord bağlantısı.

### 4. “Onayla”ya tıklayıp değişikliği gönderin

Bilgileri kontrol edip “Onayla”ya tıklayın; cüzdanda işlem onayı açıldığında “`Confirm`”e tıklayın.

<figure><img src="../../.gitbook/assets/image (455).png" alt=""><figcaption><p>Cüzdanda onaylama</p></figcaption></figure>

{% hint style="warning" %}
Genellikle ücretin kesilmesi, bilgilerin başarıyla değiştiği anlamına gelir. Cüzdandan ücret kesildiği hâlde sayfa güncellemenin başarısız olduğunu söylüyorsa tekrar tekrar tıklamayın; önce Solana blok gezgininde sözleşme adresini aratıp bilgilerin değişip değişmediğini kontrol edin.
{% endhint %}

### 5. Değişikliğin gerçekleşip gerçekleşmediğini kontrol edin

Token bilgilerine cüzdandan veya [Solana blok gezgini](https://solscan.io/) üzerinde token adresini aratarak bakabilirsiniz.

<figure><img src="../../.gitbook/assets/image (460).png" alt=""><figcaption><p>Zincir üstü bilgilerin karşılaştırılması</p></figcaption></figure>

## Sonuç ve önemli notlar

* Solana blok gezgininde yeni bilgiler görünüyorsa güncelleme başarılıdır. Zincir üstü veriler anında güncellenir; cüzdandaki görünüm için cüzdanın verileri yeniden çekmesi beklenir.
* Güncelleme yetkisinden vazgeçmediğiniz sürece bilgileri teorik olarak sınırsız sayıda değiştirebilirsiniz. Yine de projenin uzun vadeli işleyişi için dikkatli ilerlemenizi öneririz.

## Sıkça sorulan sorular (SSS)

### Q: GTokenTool üzerinden hangi token bilgileri güncellenebilir?

**A:** Token adı, token sembolü, logo, açıklama ve ilgili bağlantılar gibi meta veriler değiştirilebilir.

### Q: Token bilgilerini güncellemek ne kadar ücret gerektirir?

**A:** Token bilgilerini güncellemek 0.05 SOL tutarındadır.

### Q: Güncelleme hemen etkili olur mu?

**A:** Evet. Zincir üstü veriler anında güncellenir; cüzdandaki veriler ise cüzdan yeniden veri çektikten sonra değişir.

## GTokenTool’a bağlanın <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeleri takip edin](https://x.com/gtokentool)
* **Resmi belgeler**: [GitBook belgelerini görüntüleyin](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberleri**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu önceden haber vermeden, dilediği zaman ve tamamen kendi takdirine bağlı olarak değiştirme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük dalgalanmalar gösterir; sanal varlıklarda işlem yapmak yüksek risk taşır. **Lütfen dikkatli yatırım yapın.**
