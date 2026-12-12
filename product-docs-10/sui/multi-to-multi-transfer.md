---
description: "Sui ağında çoktan çoğa transfer: gönderen cüzdanlar ile alıcı adresleri serbestçe eşleştirin."
---

# Sui ağında çoktan çoğa transfer rehberi

**[Aracı aç](https://sui.gtokentool.com/tr/batchTool/batchTransfer/manyToMany)** <!-- tool-cta -->

GTokenTool toplu dağıtım aracının **çoktan çoğa transfer** modu, **birden fazla gönderen cüzdan ile birden fazla alıcı adresi serbestçe eşleştirmenize** olanak tanır. Tutarları tek tip belirleyebilir, alıcı adres başına özel tutar girebilir veya her gönderen cüzdanın kullanılabilir bakiyesinin tamamını göndermesini sağlayabilirsiniz. Aynı anda birden fazla cüzdan grubunu ve adresi yöneten projeler için idealdir.

Platform hizmet ücreti sayfada gösterilen tutar kadardır; ağ ücreti (gas) ayrıca ödenir.

## Video rehber

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## Önkoşullar

1. Sui Wallet cüzdanını kurun (yeni adı Slush): [Sui Wallet cüzdanı kurulum ve kullanım rehberi](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. Gönderen cüzdanların özel anahtarları (her satırda bir tane; yalnızca Ed25519 Sui özel anahtarları desteklenir).
3. Alıcı adres listesi (her satırda bir adres; yinelenen adresler otomatik olarak kaldırılır).
4. Her gönderen cüzdanda gas için bir miktar SUI bırakın.

## Adımlar

### 1. Çoktan çoğa sayfasını açın

Çoktan çoğa transfer: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany)

Sağ üstte ağın **Ana ağ** olduğunu doğrulayın; sağdaki **Bu modül** alanından da bu sayfaya geçebilirsiniz. Sayfa **hazırlık → onay → toplu gönderim** olmak üzere üç adımda ilerler.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="Sağ üstten cüzdan bağlama"><figcaption><p>Sağ üstte ana ağı doğrulayın ve "Cüzdan bağla"ya tıklayın</p></figcaption></figure>

### 2. Tokenı ve tutar modunu seçin

* **Token**: Göndereceğiniz SUI’yi veya belirli tokenı seçin;
* **Tutar modu**:
  * **Sabit tutar**: Her alıcı adrese aynı miktar gönderilir;
  * **Özel tutar**: Her alıcı adres için ayrı tutar belirlenir;
  * **Tüm bakiyeyi kullan**: Gönderen cüzdanın kullanılabilir bakiyesinin tamamı gönderilir.

### 3. Gönderen cüzdanları ve alıcı adresleri girin

* **Gönderen cüzdanlar (özel anahtar)**: Her satıra bir özel anahtar yapıştırın veya dosya yükleyin; yalnızca Ed25519 Sui özel anahtarları desteklenir;
* **Alıcı adresler**: Her satıra bir adres yazın veya dosya yükleyin; yinelenen adresler otomatik olarak kaldırılır.

<figure><img src="../.gitbook/assets/en-sui3-multisender-setup.png" alt="Çoktan çoğa ayarları"><figcaption><p>Tutar modu, gönderen cüzdanlar ve alıcı adresler</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-multisender-amounts.png" alt="Miktarlar ve gönderim"><figcaption><p>Alıcı adres başına miktar, bakiye sorgusu ve gönderim eşleşmesi</p></figcaption></figure>

### 4. Alıcı adres başına miktarı girin

**Alıcı adres başına miktar** alanına, gönderen cüzdanların her alıcı adrese göndereceği miktarı yazın (sabit tutar modu).

### 5. Bakiyeleri sorgulayın ve gönderin

**Bakiyeleri sorgula**’ya tıklayarak gönderen cüzdanların bakiyelerini ve gönderim/alım dökümünü kontrol edin; onayladıktan sonra **onay → toplu gönderim** adımına geçin ve her işlemi cüzdanda ayrı ayrı onaylayın.

## Sonuç ve önemli notlar

* Gönderim tamamlandıktan sonra her işlemi Suiscan’da kontrol edebilirsiniz; sayfada gönderim/alım eşleşmesi ve sonuçlar görünür.
* Özel anahtarlar yalnızca bu tarayıcıda yerel imzalama için kullanılır ve yüklenmez; başlamadan önce dışa aktarıp yedekleyin.
* Gönderen cüzdanın gas ödeyecek bakiyesi yoksa o cüzdanın işlemleri başarısız olabilir; bakiyeyi tamamlayıp yeniden deneyin.
* Hizmet ücreti ve paketleme yöntemi sayfada gösterildiği gibidir; ağ ücreti (gas) ayrıca ödenir.

## Sıkça sorulan sorular

### S: Gönderen cüzdan ve alıcı adres sayıları eşit olmak zorunda mı?

**C:** Hayır. İkisi serbestçe eşleştirilebilir; gönderim ilişkisi tutar moduna ve **alıcı adres başına miktar** değerine göre belirlenir.

### S: Özel anahtarlar için hangi biçimler destekleniyor?

**C:** Yalnızca Ed25519 Sui özel anahtarları desteklenir (her satırda bir tane); cüzdandan dışa aktarıp yapıştırabilir veya dosya yükleyebilirsiniz.

### S: Adresler yinelenir mi?

**C:** Alıcı adreslerdeki yinelenen kayıtlar otomatik olarak kaldırılır; elle bir işlem yapmanız gerekmez.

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
