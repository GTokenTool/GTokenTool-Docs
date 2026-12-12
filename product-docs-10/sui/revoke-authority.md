---
description: "Sui ağında yetkilerden vazgeçme: token yönetimi sayfasından basım veya dondurma yetkisini bırakın."
---

# Sui ağında yetkilerden vazgeçme rehberi

**[Aracı aç](https://sui.gtokentool.com/tr/Token/management)** <!-- tool-cta -->

GTokenTool’un Sui token yönetimi sayfasında **Yetkiden vazgeç** işlevi hazır gelir: **Token yönetimi** bölümünü açın, tokenı arayın veya seçin, **Yetkiden vazgeç** sekmesine geçin, bırakmak istediğiniz yetkileri işaretleyip gönderin; başka bir sayfaya gitmeniz gerekmez. Yetkiden vazgeçmek geri alınamaz bir işlemdir, göndermeden önce tokenı ve yetki türünü doğrulayın.

Bu işlem için **hizmet ücreti alınmaz (ücret 0 SUI)**; yalnızca ağ ücreti (gas) ödenir.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Önkoşullar

1. Sui Wallet cüzdanını kurun (yeni adı Slush): [Sui Wallet cüzdanı kurulum ve kullanım rehberi](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Cüzdanınızda ağ ücretini (gas) karşılayacak kadar SUI bulundurun.
3. Bağlı cüzdanın bırakılacak yetkiye (basım / dondurma) sahip olması gerekir.

## Adımlar

### 1. Token yönetimi sayfasını açın ve cüzdanı bağlayın

Token yönetimi: [https://sui.gtokentool.com/zh-CN/Token/management](https://sui.gtokentool.com/zh-CN/Token/management)

Sağ üstte ağın **Ana ağ** olduğunu doğrulayın, **Cüzdan bağla**’ya tıklayın; Sui Wallet (Slush) kullanmanız önerilir.

<figure><img src="../.gitbook/assets/en-sui2-connect-mainnet.png" alt="Sağ üstten cüzdan bağlama"><figcaption><p>Sağ üstte ana ağı doğrulayın ve "Cüzdan bağla"ya tıklayın</p></figcaption></figure>

### 2. Tokenı arayın veya seçin

**Token ara** alanına token adresini girip **Ara**’ya tıklayın veya **Tokenlarım** listesinden işlem yapacağınız tokena doğrudan tıklayın.

<figure><img src="../.gitbook/assets/sui-manage-revoke-pick.png" alt="Token arama veya seçme"><figcaption><p>Tokenı arayın ya da "Tokenlarım" listesinden seçin</p></figcaption></figure>

### 3. Yetkiden vazgeç sekmesine geçin ve yetkileri işaretleyin

Sayfanın üstündeki **Yetkiden vazgeç** sekmesine tıklayın. Sayfada mevcut token adresi ve iki anahtar görünür:

* **Dondurma yetkisinden vazgeç**
* **Basım yetkisinden vazgeç**

İhtiyacınıza göre işaretleyin ve **Seçili yetkilerden vazgeç**’e tıklayın. Sayfa şu uyarıyı gösterir: "Bu işlem geri alınamaz; yalnızca artık kesinlikle ihtiyaç duymadığınız yetkilerden vazgeçin."

<figure><img src="../.gitbook/assets/en-sui2-manage-revoke.png" alt="Token yönetimi işlemleri"><figcaption><p>Token yönetimi: ilgili sekmenin işlem alanı</p></figcaption></figure>

### 4. Cüzdanda onaylayın

Açılan cüzdan penceresinde işlemi onaylayın. Ücret 0 SUI’dir, yalnızca ağ ücreti (gas) ödenir.

## Sonuç ve önemli notlar

* Yetkiden vazgeçmek **geri alınamaz bir işlemdir**: basım yetkisini bıraktıktan sonra yeni basım yapamazsınız; dondurma yetkisini bıraktıktan sonra adresleri dondurup çözemezsiniz.
* İşlemi yalnızca ilgili yetkiye sahip cüzdan gerçekleştirebilir; yetki devredilmişse işlem yapılamaz.
* Göndermeden önce tokenı ve yetki türünü doğrulayın; yanlışlıkla bırakılan yetki ilerideki faaliyetlerinizi etkiler.
* Bu işlemin hizmet ücreti 0 SUI’dir, yalnızca ağ ücreti (gas) ödenir.

## Sıkça sorulan sorular

### S: Yetkiden vazgeçme ekranı nerede?

**C:** **Token yönetimi** bölümünü açın, tokenı seçin ve **Yetkiden vazgeç** sekmesine tıklayın; ayrı bir sayfaya girmeniz gerekmez.

### S: Vazgeçtikten sonra yetki geri alınabilir mi?

**C:** Hayır. Zincir üstünde bırakılan yetki geri alınamaz; işlemden önce tokenı ve yetki türünü doğrulayın.

### S: Basım ve dondurma yetkisinden vazgeçmek arasındaki fark ne?

**C:** Basım yetkisini bıraktığınızda yeni token basamazsınız; dondurma yetkisini bıraktığınızda adresleri dondurup çözemezsiniz. İkisinden ayrı ayrı vazgeçebilirsiniz.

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
