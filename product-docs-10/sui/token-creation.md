---
description: "Sui ağında tek tıkla token oluşturma: cüzdanı bağlayın, bilgileri girin ve imzalayarak tokenı çıkarın."
---

# Sui ağında token oluşturma rehberi

**[Aracı aç](https://sui.gtokentool.com/tr/Token/createToken)** <!-- tool-cta -->

GTokenTool’un Sui token oluşturma aracı kod yazmayı gerektirmez: cüzdanı bağlayın, adı ve sembolü girin, logoyu yükleyin; tek imzayla tokenınız Sui ağına çıkar. Ad, sembol ve ondalık basamak sayısı zincir üstü meta veriye yazılır ve oluşturma sonrasında değiştirilemez; toplam arz ise ilk basım miktarını belirler.

Platform hizmet ücreti **işlem başına 10 SUI**’dir; ağ ücreti (gas) ayrıca ödenir.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Önkoşullar

1. Sui Wallet cüzdanını kurun (yeni adı Slush): [Sui Wallet cüzdanı kurulum ve kullanım rehberi](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Bu iki cüzdan kurulu değilse OKX Web3 cüzdanı da desteklenir.
3. Cüzdanınızda en az **11 SUI** bulundurun: 10 SUI hizmet ücretidir, kalanı ağ ücretini (gas) karşılamalıdır; bakiye yetersizse oluşturma işlemi başarısız olur.
4. Telefondan token oluşturacaksanız OKX Web3 cüzdanını kullanın, TP cüzdanını kullanmayın; TP logo yüklemeyi desteklemez.

## Adımlar

### 1. Token oluşturma sayfasını açın ve cüzdanı bağlayın

Token oluşturma: [https://sui.gtokentool.com/zh-CN/Token/createToken](https://sui.gtokentool.com/zh-CN/Token/createToken)

Sayfaya girdikten sonra sağ üstte ağın **Ana ağ** olduğunu doğrulayın, **Cüzdan bağla**’ya tıklayın ve açılan cüzdan eklentisinde yetki verin. Bağlantı kurulduğunda sağ üstte cüzdan adresiniz görünür.

<figure><img src="../.gitbook/assets/en-sui3-create-token-connect.png" alt="Sağ üstten cüzdan bağlama"><figcaption><p>Sağ üstte ana ağı doğrulayın ve "Cüzdan bağla"ya tıklayın</p></figcaption></figure>

### 2. Temel bilgileri girin

Sayfadaki **Temel bilgiler** bölümünde doldurulması gereken dört alan var:

* **Token adı:** En fazla 32 karakter; yalnızca harf, rakam ve İngilizce noktalama işaretleri kullanılabilir.
* **Token sembolü:** En fazla 8 karakter; ilk karakter rakam olamaz.
* **Ondalık basamak:** 9 önerilir; 9 seçildiğinde toplam arzın üst sınırı 10,000,000,000’dir.
* **Toplam arz:** Yalnızca tam sayı girin; tamamı bağlı cüzdana basılır.

<figure><img src="../.gitbook/assets/en-sui3-create-token-base-info.png" alt="Temel bilgileri doldurma"><figcaption><p>Temel bilgiler: ad, sembol, ondalık basamak, toplam arz</p></figcaption></figure>

### 3. Logo ve açıklama yükleyin (isteğe bağlı)

* **Token logosu (zorunlu):** PNG / JPG / GIF / WebP desteklenir; görsel yükleyebilir veya doğrudan görsel bağlantısı yapıştırabilirsiniz. Kare görsel (1000×1000) kullanmanız önerilir.
* **Token açıklaması (isteğe bağlı):** Projenizi tanıtan bir metin yazın; en fazla 320 karakter olabilir ve logo ile birlikte meta veriye yazılır.

### 4. Özellik seçeneklerini belirleyin

**Özellik seçenekleri** zincir üstü sözleşmenin yeteneklerini değiştirir ve oluşturma sonrasında eklenemez; ihtiyacınıza göre seçin:

* **Kara listeyi aç:** Oluşturduktan sonra **Token yönetimi → Engelle** bölümünden belirli adresleri kara listeye ekleyebilirsiniz.
* **Özel son ek:** Son ek, modül adının bir parçası olarak sözleşmeye yazılır; yalnızca küçük harf kullanılabilir.

<figure><img src="../.gitbook/assets/en-sui3-create-token-features.png" alt="Özellik seçenekleri"><figcaption><p>Özellik seçenekleri: kara liste, özel son ek</p></figcaption></figure>

### 5. Oluşturmayı doğrulayın ve imzalayın

**Dağıtım ücreti: 10 SUI** (ağ ücreti ayrıca ödenir) bilgisini kontrol edin, **Oluştur**’a tıklayın ve cüzdanınızda yetkiyi onaylayıp ücreti ödeyin:

<figure><img src="../.gitbook/assets/en-sui3-create-token-launch.png" alt="Oluştur düğmesi ve ücret"><figcaption><p>Oluşturma alanı: 10 SUI dağıtım ücreti</p></figcaption></figure>

Dağıtım başarılı olduğunda işlemi ve token bilgilerini [Sui blok gezgininde](https://suiscan.xyz/) görebilirsiniz:

<figure><img src="../.gitbook/assets/en-sui4-suiscan-coin-page.png" alt=""><figcaption><p>Suiscan’da token sayfası</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui4-suiscan-token-info.png" alt="" width="497"><figcaption><p>Suiscan’da token bilgileri</p></figcaption></figure>

## Sonuç ve önemli notlar

* Sayfada işlem hash’i görünüyor ve bu işlem Suiscan’da bulunabiliyorsa oluşturma başarılıdır.
* Hizmet ücreti **işlem başına 10 SUI**’dir; ağ ücreti (gas) ayrıca ödenir. Bakiye yetersizse işlem doğrudan başarısız olur.
* Ad, sembol, ondalık basamak ve özellik seçenekleri zincir üstü sözleşmeye yazılır; **oluşturma sonrasında değiştirilemez veya eklenemez**. Göndermeden önce dikkatle kontrol edin.
* Başlangıç arzının tamamı bağlı cüzdana basılır; oluşturma tamamlandıktan sonra **Token yönetimi** bölümünden ek basım yapabilir veya meta veriyi değiştirebilirsiniz.
* İlk oluşturmada küçük değerlerle test etmeniz, doğruladıktan sonra asıl işlemi yapmanız önerilir.

## Sıkça sorulan sorular

### S: Token oluşturulduktan sonra adı, sembolü veya toplam arzı değiştirilebilir mi?

**C:** Ad, sembol ve ondalık basamak değiştirilemez; başlangıç toplam arzı oluşturma anında belirlenir. Daha sonra **Token yönetimi → Token bas** ile ek basım yapabilirsiniz, ancak bunun için ek basım yetkisine sahip olmanız gerekir.

### S: Logo yüklemek neden zorunlu?

**C:** Logo, meta veriyle birlikte zincire yazılır; cüzdanlar ve blok gezginleri token simgesini göstermek için bu veriyi okur. Boş bırakılırsa oluşturma işlemi başarısız olur.

### S: Kara liste ve özel son ek ne işe yarar?

**C:** Kara liste, tokenınıza adres engelleme yeteneği kazandırır ve oluşturma sonrasında **Token yönetimi → Engelle** bölümünden kullanılabilir. Özel son ek modül adına yazılır, böylece tokenı gezginde kolayca tanırsınız. İkisi de oluşturma sonrasında eklenemez.

### S: Token oluşturmanın hizmet ücreti ne kadar?

**C:** Şu anda **işlem başına 10 SUI**’dir, ağ ücreti (gas) ayrıca ödenir. Kesin tutar için sayfadaki **Dağıtım ücreti** alanına bakın.

## GTokenTool ile bağlantı

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeleri takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarını görüntüle](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposuna git](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu herhangi bir zamanda, herhangi bir nedenle, tamamen kendi takdirine bağlı olarak ve önceden bildirimde bulunmaksızın değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya promosyon için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alım satımı ciddi risk taşır. **Lütfen dikkatli yatırım yapın.**
