---
description: "Sui ağında token basma: token yönetimi sayfasından mevcut bir tokena ek basım yapın."
---

# Sui ağında token basma rehberi

**[Aracı aç](https://sui.gtokentool.com/tr/Token/management)** <!-- tool-cta -->

GTokenTool’un Sui token yönetimi sayfasında basım işlevi hazır gelir: **Token yönetimi** bölümünü açın, tokenı arayın veya seçin ve **Token bas** sekmesine geçin; ek basım için başka bir sayfaya gitmeniz gerekmez. Tek işlemde birden fazla adrese basım yapabilirsiniz; bu, ödül dağıtımı ve likidite takviyesi için idealdir.

Platform hizmet ücreti **işlem başına 1 SUI**’dir (sayfada gösterilen tutar geçerlidir); ağ ücreti (gas) ayrıca ödenir.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Önkoşullar

1. Sui Wallet cüzdanını kurun (yeni adı Slush): [Sui Wallet cüzdanı kurulum ve kullanım rehberi](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Cüzdanınızda en az **2 SUI** bulundurun: 1 SUI hizmet ücreti, kalanı ağ ücretini (gas) karşılamalıdır.
3. Bağlı cüzdanın o token için ek basım yetkisine (TreasuryCap) sahip olması gerekir.

## Adımlar

### 1. Token yönetimi sayfasını açın ve cüzdanı bağlayın

Token yönetimi: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Sağ üstte ağın **Ana ağ** olduğunu doğrulayın, **Cüzdan bağla**’ya tıklayın; Sui Wallet (Slush) kullanmanız önerilir.

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Sağ üstten cüzdan bağlama"><figcaption><p>Sağ üstte ana ağı doğrulayın ve "Cüzdan bağla"ya tıklayın</p></figcaption></figure>

### 2. Tokenı arayın veya seçin

**Token ara** alanına token adresini girin ve **Ara**’ya tıklayın; **Tokenlarım** listesinden işlem yapacağınız tokena doğrudan tıklayabilirsiniz.

<figure><img src="../.gitbook/assets/sui-manage-mint-pick.png" alt="Token arama veya seçme"><figcaption><p>Tokenı arayın ya da "Tokenlarım" listesinden seçin</p></figcaption></figure>

### 3. Token bas sekmesine geçin, adres ve miktarı girin

Tokenı seçtikten sonra sayfanın üstündeki **Token bas** sekmesine tıklayın. Düzenleme alanına her satıra bir **adres,miktar** yazın veya **Dosya yükle** ile içe aktarın; miktarları **Otomatik miktar ekle** ile topluca doldurabilirsiniz.

<figure><img src="../.gitbook/assets/en-sui2-manage-mint.png" alt="Token yönetimi işlemleri"><figcaption><p>Token yönetimi: ilgili sekmenin işlem alanı</p></figcaption></figure>

### 4. Bas’a tıklayın ve cüzdanda onaylayın

Adresleri ve miktarları (token ondalık basamağına dikkat edin) kontrol edin, basım düğmesine tıklayın ve açılan cüzdan penceresinde işlemi onaylayıp ücreti ödeyin.

### 5. Sonucu kontrol edin

İşlem başarılı olduğunda sayfada işlem hash’i görünür; hash’e tıklayarak Suiscan’da işlemi ve basım sonucunu görebilirsiniz.

## Sonuç ve önemli notlar

* Sayfada işlem hash’i görünüyor ve bu işlem Suiscan’da bulunabiliyorsa basım başarılıdır.
* Yalnızca ek basım yetkisine (TreasuryCap) sahip cüzdanlar basım yapabilir; yetki bırakılmış veya devredilmişse işlem yapılamaz.
* Basım miktarı token ondalık basamağına göre hesaplanır; fazla ya da eksik basmamak için girmeden önce ondalık basamağı kontrol edin.
* Hizmet ücreti için sayfada gösterilen tutar geçerlidir (şu anda işlem başına 1 SUI); ağ ücreti (gas) ayrıca ödenir.

## Sıkça sorulan sorular

### S: Basım ekranı nerede?

**C:** **Token yönetimi** bölümünü açın, tokenı arayın veya seçin ve sayfanın üstündeki **Token bas** sekmesine tıklayın; ayrı bir sayfaya girmeniz gerekmez.

### S: Tek seferde birden fazla adrese basım yapılabilir mi?

**C:** Evet. Her satıra bir **adres,miktar** yazın ve tek imzayla işlemi tamamlayın.

### S: Basım düğmesi neden kullanılamıyor?

**C:** Genellikle token seçilmemiştir, cüzdan bağlı değildir veya bağlı cüzdanın bu token için ek basım yetkisi yoktur.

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
