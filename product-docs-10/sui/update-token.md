---
description: "Sui ağında token bilgilerini güncelleme: token yönetimi sayfasından ad, sembol ve logoyu değiştirin."
---

# Sui ağında token bilgilerini güncelleme rehberi

**[Aracı aç](https://sui.gtokentool.com/tr/Token/management)** <!-- tool-cta -->

GTokenTool’un Sui token yönetimi sayfasında **Bilgileri değiştir** işlevi hazır gelir: **Token yönetimi** bölümünü açın, tokenı arayın veya seçin ve **Bilgileri değiştir** sekmesine geçin; ad, sembol, logo ve açıklamayı başka bir sayfaya gitmeden düzenleyebilirsiniz. Değişiklik yapılıp yapılamayacağı, tokenın meta veri değiştirme yetkisinin elinizde olup olmamasına bağlıdır.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Önkoşullar

1. Sui Wallet cüzdanını kurun (yeni adı Slush): [Sui Wallet cüzdanı kurulum ve kullanım rehberi](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Cüzdanınızda ağ ücretini (gas) karşılayacak kadar SUI bulundurun.
3. Bağlı cüzdanın o token için meta veri değiştirme yetkisine sahip olması gerekir.

## Adımlar

### 1. Token yönetimi sayfasını açın ve cüzdanı bağlayın

Token yönetimi: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Sağ üstte ağın **Ana ağ** olduğunu doğrulayın, **Cüzdan bağla**’ya tıklayın; Sui Wallet (Slush) kullanmanız önerilir.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Sağ üstten cüzdan bağlama"><figcaption><p>Sağ üstte ana ağı doğrulayın ve "Cüzdan bağla"ya tıklayın</p></figcaption></figure>

### 2. Tokenı arayın veya seçin

**Token ara** alanına token adresini girip **Ara**’ya tıklayın veya **Tokenlarım** listesinden değiştirmek istediğiniz tokena doğrudan tıklayın. Seçim yaptıktan sonra temel bilgi alanında token adı, oluşturma adresi, toplam arz ve yetkiler görünür.

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="Token arama veya seçme"><figcaption><p>Tokenı arayın ya da "Tokenlarım" listesinden seçin</p></figcaption></figure>

### 3. Bilgileri değiştir sekmesine geçin

Sayfanın üstündeki **Bilgileri değiştir** sekmesine tıklayın. Tokenın **meta veri değiştirme yetkisi** sizde değilse bu sekme görünmez ve değişiklik yapılamaz.

### 4. Bilgileri düzenleyin ve onaylayın

**Bilgileri değiştir** bölümünde güncellenecek alanları (ad, sembol, logo, açıklama vb.) düzenleyin, kontrol ettikten sonra onaylayın ve açılan cüzdan penceresinde imzalayıp gas ücretini ödeyin.

### 5. Sonucu kontrol edin

İşlem başarılı olduğunda sayfada işlem hash’i görünür; hash’e tıklayarak güncelleme sonucunu Suiscan’da görebilirsiniz.

## Sonuç ve önemli notlar

* Sayfada işlem hash’i görünüyor ve bu işlem Suiscan’da bulunabiliyorsa güncelleme başarılıdır.
* Değişiklik yapılıp yapılamayacağı tokenın meta veri yetkisine bağlıdır; yetki bırakılmış veya devredilmişse sayfada **Bilgileri değiştir** sekmesi görünmez.
* Ad, sembol ve diğer meta veriler cüzdanlarda ve blok gezginlerinde görünen bilgilere yansır; değişiklik sonrası önbelleğin yenilenmesi gerekebilir.
* Ağ ücreti (gas) ödenmesi gerekir; kesin tutar için sayfadaki bilgiyi esas alın.

## Sıkça sorulan sorular

### S: Bilgi değiştirme ekranı nerede?

**C:** **Token yönetimi** bölümünü açın, tokenı seçin ve **Bilgileri değiştir** sekmesine tıklayın. Sekme görünmüyorsa bağlı cüzdan meta veri değiştirme yetkisine sahip değildir.

### S: Hangi bilgiler değiştirilebilir?

**C:** Genellikle ad, sembol, logo ve açıklama; kesin liste **Bilgileri değiştir** formunda düzenlenebilen alanlara göre belirlenir.

### S: Değişiklikten sonra cüzdanda bir şey görünmüyor?

**C:** Cüzdanlar ve gezginler eski simgeyi veya adı önbelleğe almış olabilir; bir süre bekleyin ya da tokenı yeniden içe aktarın.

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
