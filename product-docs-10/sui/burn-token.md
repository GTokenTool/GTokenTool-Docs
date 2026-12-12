---
description: "Sui ağında token yakma: token yönetimi sayfasından elinizdeki tokenları kalıcı olarak yakın."
---

# Sui ağında token yakma rehberi

**[Aracı aç](https://sui.gtokentool.com/tr/Token/management)** <!-- tool-cta -->

GTokenTool’un Sui token yönetimi sayfasında yakma işlevi hazır gelir: **Token yönetimi** bölümünü açın, tokenı arayın veya seçin ve **Token yak** sekmesine geçin; cüzdanınızdaki token bakiyesini başka bir sayfaya gitmeden yakabilirsiniz. Yakma işlemi toplam arzı kalıcı olarak azaltır ve tamamen zincir üzerinde gerçekleşir.

Platform hizmet ücreti **işlem başına 1 SUI**’dir; ağ ücreti (gas) ayrıca ödenir.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Önkoşullar

1. Sui Wallet cüzdanını kurun (yeni adı Slush): [Sui Wallet cüzdanı kurulum ve kullanım rehberi](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Cüzdanınızda en az **2 SUI** bulundurun: 1 SUI hizmet ücreti, kalanı ağ ücretini (gas) karşılamalıdır.
3. Yakılacak tokenların bağlı cüzdanda bulunması gerekir.

## Adımlar

### 1. Token yönetimi sayfasını açın ve cüzdanı bağlayın

Token yönetimi: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Sağ üstte ağın **Ana ağ** olduğunu doğrulayın, **Cüzdan bağla**’ya tıklayın; Sui Wallet (Slush) kullanmanız önerilir.

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Sağ üstten cüzdan bağlama"><figcaption><p>Sağ üstte ana ağı doğrulayın ve "Cüzdan bağla"ya tıklayın</p></figcaption></figure>

### 2. Tokenı arayın veya seçin

**Token ara** alanına token adresini girip **Ara**’ya tıklayın veya **Tokenlarım** listesinden yakmak istediğiniz tokena doğrudan tıklayın.

<figure><img src="../.gitbook/assets/sui-manage-burn-pick.png" alt="Token arama veya seçme"><figcaption><p>Tokenı arayın ya da "Tokenlarım" listesinden seçin</p></figcaption></figure>

### 3. Token yak sekmesine geçin ve miktarı girin

Sayfanın üstündeki **Token yak** sekmesine tıklayın ve **Tutar** alanına yakmak istediğiniz token miktarını yazın.

<figure><img src="../.gitbook/assets/en-sui2-manage-burn.png" alt="Token yönetimi işlemleri"><figcaption><p>Token yönetimi: ilgili sekmenin işlem alanı</p></figcaption></figure>

### 4. Yak’a tıklayın ve cüzdanda onaylayın

Miktarı kontrol ettikten sonra **Yak**’a tıklayın ve açılan cüzdan penceresinde işlemi onaylayın. Sayfada 1 SUI ücret gösterilir.

### 5. Sonucu kontrol edin

İşlem başarılı olduğunda sayfada işlem hash’i görünür; hash’e tıklayarak yakma sonucunu Suiscan’da görebilirsiniz.

## Sonuç ve önemli notlar

* Sayfada işlem hash’i görünüyor ve bu işlem Suiscan’da bulunabiliyorsa yakma başarılıdır.
* Yakma işlemi **toplam arzı kalıcı olarak azaltır ve geri alınamaz**; imzalamadan önce tokenı ve miktarı doğrulayın.
* Yakma için ilgili tokenın yetkisine (TreasuryCap) sahip olmanız gerekir ve yalnızca cüzdanınızda bulunan bakiyeyi yakabilirsiniz.
* Hizmet ücreti **işlem başına 1 SUI**’dir; ağ ücreti (gas) ayrıca ödenir.

## Sıkça sorulan sorular

### S: Yakma ekranı nerede?

**C:** **Token yönetimi** bölümünü açın, tokenı arayın veya seçin ve sayfanın üstündeki **Token yak** sekmesine tıklayın.

### S: Yakılan tokenlar geri alınabilir mi?

**C:** Hayır. Yakma arzı kalıcı olarak azaltır; işlem onaylandıktan sonra geri dönüş yoktur, bu yüzden miktarı dikkatle kontrol edin.

### S: Neden yetkiniz olmadığı uyarısı alıyorum?

**C:** Yakma, tokenın TreasuryCap’ine (basım/yakma yetkisi) sahip olmayı gerektirir. Yetki başka bir adrese devredilmiş veya bırakılmışsa işleme devam edilemez.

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
