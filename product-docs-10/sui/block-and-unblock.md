---
description: "Sui ağında engelleme ve engeli kaldırma: token yönetimi sayfasından hesapları dondurun veya çözün."
---

# Sui ağında engelleme ve engeli kaldırma rehberi

**[Aracı aç](https://sui.gtokentool.com/tr/Token/management)** <!-- tool-cta -->

GTokenTool’un Sui token yönetimi sayfasında dondurma ve dondurmayı kaldırma işlevi hazır gelir: **Token yönetimi** bölümünü açın, tokenı arayın veya seçin ve **Hesabı dondur / Hesabın dondurmasını kaldır** sekmesine geçin; adresleri kara listeye ekleyebilir ya da listeden çıkarabilirsiniz. Global engelleme ve global engeli kaldırma da desteklenir, başka bir sayfaya gitmeniz gerekmez.

Bunun için tokenın oluşturulurken kara liste özelliğiyle çıkarılmış olması ve yönetim cüzdanının ilgili dondurma yetkisine sahip olması gerekir. Platform hizmet ücreti **işlem başına 1 SUI**’dir; ağ ücreti (gas) ayrıca ödenir.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Önkoşullar

1. Sui Wallet cüzdanını kurun (yeni adı Slush): [Sui Wallet cüzdanı kurulum ve kullanım rehberi](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Cüzdanınızda en az **2 SUI** bulundurun: 1 SUI hizmet ücreti, kalanı ağ ücretini (gas) karşılamalıdır.
3. Tokenın oluşturulurken **Kara liste** özelliği açılmış olmalı ve bağlı cüzdan dondurma yetkisine sahip olmalıdır.

## Adımlar

### 1. Token yönetimi sayfasını açın ve cüzdanı bağlayın

Token yönetimi: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Sağ üstte ağın **Ana ağ** olduğunu doğrulayın, **Cüzdan bağla**’ya tıklayın; Sui Wallet (Slush) kullanmanız önerilir.

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Sağ üstten cüzdan bağlama"><figcaption><p>Sağ üstte ana ağı doğrulayın ve "Cüzdan bağla"ya tıklayın</p></figcaption></figure>

### 2. Tokenı arayın veya seçin

**Token ara** alanına token adresini girip **Ara**’ya tıklayın veya **Tokenlarım** listesinden işlem yapacağınız tokena doğrudan tıklayın.

<figure><img src="../.gitbook/assets/sui-manage-freeze-pick.png" alt="Token arama veya seçme"><figcaption><p>Tokenı arayın ya da "Tokenlarım" listesinden seçin</p></figcaption></figure>

### 3. Hesabı dondurun (adresi engelleyin)

**Hesabı dondur** sekmesine tıklayın ve **Adres** alanına engellemek istediğiniz adresi girin:

* **Engelle**: Adresi kara listeye ekler
* **Global engelle**: Tokenın tüm transferlerini tek seferde kısıtlar; acil durumlarda zararı durdurmak için uygundur
* **Global engeli kaldır**: Global transferleri yeniden açar

<figure><img src="../.gitbook/assets/en-sui2-manage-freeze.png" alt="Token yönetimi işlemleri"><figcaption><p>Token yönetimi: ilgili sekmenin işlem alanı</p></figcaption></figure>

Adresi doğruladıktan sonra ilgili düğmeye tıklayın ve açılan cüzdan penceresinde işlemi onaylayın (ücret 1 SUI).

### 4. Hesabın dondurmasını kaldırın (engeli kaldırın)

**Hesabın dondurmasını kaldır** sekmesine tıklayın, engeli kaldırılacak adresi girin, **Engeli kaldır**’a tıklayın ve cüzdanda onaylayın.

<figure><img src="../.gitbook/assets/en-sui2-manage-unfreeze.png" alt="Token yönetimi işlemleri"><figcaption><p>Token yönetimi: ilgili sekmenin işlem alanı</p></figcaption></figure>

### 5. Sonucu kontrol edin

İşlem başarılı olduğunda sayfada işlem hash’i görünür; hash’e tıklayarak işlem sonucunu Suiscan’da görebilirsiniz.

## Sonuç ve önemli notlar

* İşlem başarılı olduğunda işlem hash’i gösterilir ve ilgili işlem Suiscan’da bulunabilir.
* Engellenen adres bu tokenı gönderemez veya alamaz; engel kaldırıldığında normal işleyişe döner.
* Bu işlemi yalnızca oluşturulurken kara listesi açılmış ve yönetim cüzdanı dondurma yetkisine sahip tokenlarda yapabilirsiniz.
* Hizmet ücreti **işlem başına 1 SUI**’dir (sayfada gösterilen tutar geçerlidir); ağ ücreti (gas) ayrıca ödenir. Global engelleme ve normal engelleme ayrı ayrı ücretlendirilir.

## Sıkça sorulan sorular

### S: Engelleme ekranı nerede?

**C:** **Token yönetimi** bölümünü açın, tokenı seçin ve **Hesabı dondur** veya **Hesabın dondurmasını kaldır** sekmesine tıklayın; ayrı bir sayfaya girmeniz gerekmez.

### S: Neden engelleme yapılamıyor uyarısı alıyorum?

**C:** Tokenın oluşturulurken **Kara liste** özelliği açılmış olmalı ve bağlı cüzdan dondurma yetkisine sahip olmalıdır; ikisi birlikte gereklidir.

### S: Engelledikten sonra geri alınabilir mi?

**C:** Evet. **Hesabın dondurmasını kaldır** sekmesine geçin, adresi girip bir kez gönderin.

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
