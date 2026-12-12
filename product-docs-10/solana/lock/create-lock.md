---
description: "Solana’da SPL / Token-2022 veya LP tokenlerini belirlediğiniz tarihe kadar kilitleyin; oluşturma ücreti 0.02 SOL, süre dolduğunda çekim 0.0001 SOL."
---

# Kilit oluşturma rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/locks/managementLock)** <!-- tool-cta -->

GTokenTool’un **Kilit oluştur** aracı, belirlediğiniz miktardaki SPL veya Token-2022 tokenini (LP dahil) sizin seçtiğiniz kilit açma zamanına kadar ayrı bir kilit hesabına aktarır. Kilit süresi boyunca erken çekim yapılamaz; bu bir **zaman kilididir** ve fiyat koruması sağlamaz.

Platform hizmet ücreti: **oluşturma başına 0.02 SOL** (sayfada `Ücret: 0.02 SOL`), ayrıca ağ ücreti ve kilit hesabı kirası ödersiniz. Süre dolduğunda **Kilit yönetimi** bölümünden çekerken **0.0001 SOL** + ağ ücreti alınır.

{% hint style="info" %}
Doküman ağacında şu anda yalnızca "Kilit oluşturma rehberi" sayfası var. Bu sayfa hem **kilit oluşturma** hem de **kilit yönetimi** adımlarını birlikte anlatır. Kilit yönetimi girişi: https://sol.gtokentool.com/zh-CN/locks/managementLock
{% endhint %}

## Önkoşullar

1. Bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) ve **Solana Mainnet** ağı.
2. Cüzdanda kilitlenecek token veya LP, ayrıca **0.02 SOL** + kira + ağ ücreti için yeterli bakiye.
3. Kilit adını (zincir üstü meta veriye yazılır) ve **ilerideki** kilit açma tarihini/saatini belirleyin (tarayıcının yerel saatine göre gösterilir).
4. Şunları kabul ettiğinizden emin olun: süre dolmadan **iptal edilemez**, kısaltılamaz veya erken çekilemez; kilit açıldığında **tek seferde tüm bakiye** serbest kalır, günlük kademeli bir bırakma yoktur.

## Adımlar

### A. Kilit oluşturma

### 1. Kilit oluşturma sayfasını açın ve cüzdanı bağlayın

Sayfayı açın: [https://sol.gtokentool.com/zh-CN/locks/createLock](https://sol.gtokentool.com/zh-CN/locks/createLock)

Sağ üst köşede dili ve **Solana Mainnet** ağını kontrol edip "Connect" düğmesine tıklayın.

<figure><img src="../../.gitbook/assets/en-solliq-lock-create.png" alt="Boş kilit oluşturma formu"><figcaption><p>Kilit oluşturma (cüzdan bağlı değil / Ücret: 0.02 SOL)</p></figcaption></figure>

### 2. Token veya LP seçin

"Token veya LP" bölümünde listeden seçim yapın ya da mint adresini doğrudan yapıştırın. Mevcut bakiyeyi gördükten sonra miktarı girin.

### 3. Kilit adını, kilitlenecek miktarı ve kilit açma tarihini girin

* **Kilit adı**: Daha sonra kilit yönetiminde ve zincir üstü kayıtlarda ayırt etmeyi kolaylaştırır.
* **Kilitlenecek miktar**: Token adedi olarak girin. **%25 / %50 / %75 / %100** kısayollarını kullanabilirsiniz; bakiyeyi aşmayın.
* **Kilit açma tarihi**: İlerideki bir tarih ve saat seçin; süre dolmadan çekim yapılamaz.

{% hint style="warning" %}
Kilit açma saatini kendi yerel saat diliminize göre dikkatle kontrol edin. Kilit süresi kısaltılamaz veya iptal edilemez; işlemden önce miktarı ve varlık türünü (token mı LP mi) bir kez daha doğrulayın.
{% endhint %}

### 4. İmzalayıp zincire gönderin

Ücret satırında **Ücret: 0.02 SOL** yazdığını doğrulayıp gönderin; cüzdanda hizmet ücretini, ağ ücretini ve kirayı ödeyin. Token/LP kilit hesabına aktarılır. İşlem imzasını (transaction signature) saklayın.

### B. Kilit yönetimi (süre dolunca çekim)

### 5. Kilit yönetimini açın ve **aynı** cüzdanı bağlayın

Sayfayı açın: [https://sol.gtokentool.com/zh-CN/locks/managementLock](https://sol.gtokentool.com/zh-CN/locks/managementLock)

<figure><img src="../../.gitbook/assets/en-solliq-lock-manage.png" alt="Boş kilit yönetimi listesi"><figcaption><p>Kilit yönetimi (lütfen cüzdanı bağlayın / Ücret: ücretsiz)</p></figcaption></figure>

Başka bir cüzdanla aynı kayıtları göremezsiniz. Görüntüleme ve filtreleme **ücretsizdir**; durum genellikle kilitli / çekilebilir / çekildi olarak görünür.

### 6. Hedef kilidi bulun

Token veya LP adresine göre arama yapabilir, token kilidi, LP kilidi ve duruma göre filtreleyebilirsiniz. Kilitlenen miktarı ve kilit açma tarihini kontrol edin; yalnızca "çekilebilir" yazdığında çekim yapabilirsiniz — süre dolduğunda varlıklar otomatik olarak cüzdana dönmez.

### 7. Süre dolduktan sonra çekin

Çek düğmesine tıklayıp cüzdanda onaylayın. Çekim transferi için **0.0001 SOL** + ağ ücreti alınır. Varlıklar o kilide bağlı alıcı cüzdana döner; yeni işlem imzasını saklayın ve listenin durumu "çekildi" olarak gösterdiğini görmek için yenileyin.

## Sonuç ve önemli notlar

* Kilitlenebilenler: cüzdanınızdaki herhangi bir SPL / Token-2022, **LP dahil** (LP kilitlemek, süre dolmadan havuzdan çekim yapılamayacağını kanıtlar).
* Kilit açma kuralı: uçurum tipi tek seferlik kilit açma, doğrusal bir hak ediş (vesting) değildir.
* İşlem başarısız olursa oluşturma hizmet ücreti alınmaz (sayfa ve zincir üstü sonuç esas alınır).
* Amacınız zamanlı kilit açma değil de havuzdan kalıcı olarak vazgeçmekse [likiditeyi yakma](../liquidity-management/burn-liquidity.md) sayfasına bakın.

## Sıkça sorulan sorular

### S: Süre dolmadan varlıkları geri alabilir miyim?

**C:** Hayır. Kilidi iptal edemez veya süresini kısaltamazsınız.

### S: Kilit açma kademeli mi oluyor?

**C:** Hayır. Süre dolduğunda tüm bakiye tek seferde çekime açılır.

### S: LP kilitleyebilir miyim?

**C:** Evet. LP, normal SPL akışıyla kilitlenir.

### S: Ücretler ne kadar?

**C:** Oluşturma **0.02 SOL** + kira ve ağ ücreti; çekim **0.0001 SOL** + ağ ücreti.

## GTokenTool ile iletişim

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeleri takip edin](https://x.com/gtokentool)
* **Resmi dokümanlar**: [GitBook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve yasal feragat**
>
> GTokenTool bu duyuruyu önceden haber vermeksizin, herhangi bir gerekçeyle ve tamamen kendi takdirine bağlı olarak değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgilendirme amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük ölçüde dalgalanır ve sanal varlık alım satımı ciddi riskler taşır. **Lütfen yatırımınızı dikkatle yapın.**
