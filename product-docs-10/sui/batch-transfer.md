---
description: "Sui ağında toplu transfer: tek cüzdandan birden fazla adrese SUI veya token gönderin."
---

# Sui ağında toplu transfer rehberi

**[Aracı aç](https://sui.gtokentool.com/tr/batchTool/batchTransfer/Token)** <!-- tool-cta -->

GTokenTool’un toplu dağıtım aracı dört mod sunar: **birden çoğa, çoktan bire, çoktan çoğa ve aktarmalı transfer**. Bu rehber en sık kullanılan **birden çoğa** modunu anlatır: tek cüzdandan birden fazla adrese toplu SUI veya token gönderme. Adresleri yapıştırabilir ya da Excel / CSV / TXT listesi yükleyebilirsiniz; tutarlar tek tip olabilir veya aralık içinde rastgele dağıtılabilir.

Platform hizmet ücreti **işlem başına 2 SUI**’dir (sayfada gösterilen tutar geçerlidir); ağ ücreti (gas) ayrıca ödenir.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Önkoşullar

1. Sui Wallet cüzdanını kurun (yeni adı Slush): [Sui Wallet cüzdanı kurulum ve kullanım rehberi](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Cüzdanınızda yeterli SUI bulundurun: transfer tutarının yanı sıra hizmet ücreti ve ağ ücretini de karşılamalıdır.
3. Alıcı adres listesini hazırlayın (her satırda bir adres, tutar da eklenebilir).

## Adımlar

### 1. Toplu transfer sayfasını açın

Toplu transfer: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/Token)

Sağ üstte ağın **Ana ağ** olduğunu doğrulayın, **Cüzdan bağla**’ya tıklayın. Sayfanın sağındaki **Bu modül** alanından dört mod arasında geçiş yapabilirsiniz; şu anda **birden çoğa** modu açıktır.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Sağ üstten cüzdan bağlama"><figcaption><p>Sağ üstte ana ağı doğrulayın ve "Cüzdan bağla"ya tıklayın</p></figcaption></figure>

### 2. Göndereceğiniz tokenı seçin

**Airdrop tokenı** alanına tıklayıp göndereceğiniz SUI’yi veya belirli tokenı seçin; sağ tarafta token türü, ondalık basamak ve cüzdan bakiyesi görünür.

<figure><img src="../.gitbook/assets/en-sui3-batch-airdrop-token.png" alt="Airdrop tokenı seçimi"><figcaption><p>Airdrop tokenı: tokenı seçin ve bakiyeyi görün</p></figcaption></figure>

### 3. Alıcı adreslerini girin

**Alıcı adresler** alanına her satıra bir adres ve tutar yazın (`adres,tutar`). Alternatif olarak:

* **Dosya yükle**: Excel / CSV / TXT içe aktarın (tabloda adres ve tutar olmak üzere iki sütun bulunmalıdır);
* **Doğrudan yapıştır**: Her satıra bir adres ya da virgül/boşlukla ayırın;
* Yalnızca adres girdiyseniz, sağdaki **Tek tutar** ile hepsini tek seferde doldurabilirsiniz.

<figure><img src="../.gitbook/assets/en-sui3-batch-recipients.png" alt="Alıcı adreslerini girme"><figcaption><p>Alıcı adresler: dosya yükleyin veya her satıra adres ve tutar yazın</p></figcaption></figure>

### 4. Tutarı ayarlayın

**Tutar** bölümünde **Tek tutar** veya **Rastgele aralık** seçeneğini belirleyin, tutarı girdikten sonra **Tümüne uygula (N adres)** düğmesine tıklayın:

* **Tek tutar**: Tüm adresler aynı miktarı alır;
* **Rastgele aralık**: Her adres için minimum ve maksimum arasında rastgele tutar üretilir.

<figure><img src="../.gitbook/assets/en-sui3-batch-amounts.png" alt="Tutar ayarlama"><figcaption><p>Tutar: tek tutar veya rastgele aralık, ardından tümüne uygulayın</p></figcaption></figure>

### 5. Gönderin ve cüzdanda onaylayın

Alıcı adresleri ve tutarları kontrol edin (tutarlar soldaki adreslerle satır satır eşleşmelidir), gönder düğmesine tıklayın ve cüzdanda işlemi onaylayın.

<figure><img src="../.gitbook/assets/en-sui3-batch-fee.png" alt="Ücret ve gönderim"><figcaption><p>Ücret alanı: toplam tutarı ve hizmet ücretini kontrol edip gönderin</p></figcaption></figure>

## Sonuç ve önemli notlar

* Sayfada başarı mesajı görünüyor ve ilgili işlem Suiscan’da bulunabiliyorsa parti gönderilmiş demektir.
* Hizmet ücreti **işlem başına 2 SUI**’dir (sayfada gösterilen tutar geçerlidir); ağ ücreti (gas) ayrıca ödenir.
* Adresler ve tutarlar satır satır eşleşmelidir; sayılar uyuşmazsa doğrulama başarısız olur.
* Excel / CSV / TXT listeleri yükleyebilir veya doğrudan yapıştırabilirsiniz; göndermeden önce adresleri sayfada kontrol edin.
* Adres sayısı fazla olduğunda işlemler parti parti yürütülür ve her partiyi cüzdanda ayrı ayrı onaylamanız gerekir.

## Sıkça sorulan sorular

### S: Her adrese farklı tutar gönderilebilir mi?

**C:** Evet. Her satıra `adres,tutar` yazabilir veya **Rastgele aralık** ile farklı tutarlar üretebilirsiniz.

### S: Hangi liste biçimleri destekleniyor?

**C:** Doğrudan yapıştırma, Excel, CSV ve TXT desteklenir; tabloda adres ve tutar olmak üzere iki sütun bulunmalıdır. Sayfada indirilebilir bir şablon da vardır.

### S: Diğer üç mod nerede?

**C:** Sayfanın sağındaki **Bu modül** alanından **çoktan bire**, **çoktan çoğa transfer** ve **aktarmalı transfer** modlarına geçebilirsiniz.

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
