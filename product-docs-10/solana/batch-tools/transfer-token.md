---
description: "Solana toplu transfer: tek imzayla birden fazla adrese SOL veya SPL token gönderin."
---

# Solana toplu transfer rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/batchTool/batchTransfer)** <!-- tool-cta -->

GTokenTool’un toplu transfer aracı, **tek bir cüzdandan** birden fazla adrese SOL veya SPL token göndermenizi sağlar: tokenı seçin, alıcı adresleri ve miktarları yapıştırın veya dosyadan yükleyin, onaylayın ve işlemleri parti parti imzalayarak gönderin. Airdrop, ödül dağıtımı ve çok adresli bakiye yönetimi için uygundur.

Platformun hizmet ücreti **0.004 SOL / işlem**’dir. SOL transferinde her işlem en fazla **19** adres, SPL token transferinde en fazla **8** adres taşır; adres sayısı fazlaysa işlem birden çok partiye bölünür ve birden çok imza gerekir.

## Video rehberi

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Önkoşullar

1. Bir Solana cüzdanı ([Phantom cüzdan kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Göndereceğiniz SOL veya SPL token ve alıcı adreslerin listesi.
3. Cüzdanda yeterli SOL: hizmet ücretinin yanı sıra ağ ücretini de karşılamalı; alıcı adres yeniyse SOL gönderirken yaklaşık **0.001 SOL** hesap kirası da ayrılır.
4. Ağ olarak **Mainnet (Main)** seçilmelidir. Ekran görüntüleri “Connect” yazıp cüzdanı gerçekten bağlamamış olabilir; işlem yaparken cüzdanınızı bağlayın ve ana ağı seçin.

## Adımlar

### 1. Toplu transferi açın ve cüzdanı bağlayın

Sayfayı açın: [https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer](https://sol.gtokentool.com/zh-CN/batchTool/batchTransfer)

Sağ üstten **Solana Mainnet** seçin ve “Connect” düğmesine tıklayarak cüzdanı bağlayın. Bağlantı kurulunca onay alanında bakiye gibi bilgileri görürsünüz.

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-form.png" alt="Toplu transfer formu"><figcaption><p>Toplu transfer formu (gönderilecek varlık / alıcı adresler / onay)</p></figcaption></figure>

### 2. Göndereceğiniz varlığı seçin

“Gönderilecek varlık” alanına tokenın Mint adresini girin; **boş bırakırsanız SOL toplu gönderilir**. Adresi girdikten sonra ilgili bakiye görünür. Token-2022 ücretli (transfer fee) tokenları desteklenir.

Sayfa şu uyarıyı gösterir: yeni bir adres ilk kez SOL aldığında yaklaşık **0.001 SOL** kira kesilir; yeni adrese SOL gönderirken tutarın **0.002 SOL** üzerinde olması önerilir, aksi halde bakiye çok düşük kalır ve adres sonraki işlemlerde zorlanır.

### 3. Alıcı adresleri ve miktarları girin

“Alıcı adresler” alanına her satıra bir kayıt olacak şekilde yazın:

```
adres,miktar
```

Yalnızca adresleri de girebilir, ardından “Miktarları otomatik doldur” ile tutarları topluca ekleyebilirsiniz. Desteklenenler:

* **Dosya yükle**: adres listesi veya “adres,miktar” biçiminde liste içe aktarın
* **Temizle**: mevcut alanı boşaltın
* **+ Rastgele adres**: deneme için rastgele adres üretin (gerçek transferde bunları gerçek alıcı adresleriyle değiştirin)

Sistem yinelenen adresleri ayıklar ve kalan adres sayısını gösterir. Sağdaki “Onay” alanında gereken toplam miktar, bakiye ve adres sayısı özetlenir.

### 4. Miktarları otomatik doldurun (isteğe bağlı)

“Miktarları otomatik doldur”a tıkladığınızda şu seçenekler çıkar:

* **Sabit miktar**: tüm adreslere aynı miktar yazılır
* **Aralıkta rastgele**: her adrese minimum ile maksimum arasında rastgele miktar yazılır

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-same.png" alt="Sabit miktarla otomatik doldurma"><figcaption><p>Miktarı otomatik doldurma: sabit miktar</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solliq-batch-transfer-fill-range.png" alt="Aralıkta rastgele otomatik doldurma"><figcaption><p>Miktarı otomatik doldurma: aralıkta rastgele</p></figcaption></figure>

### 5. Kontrol edin ve işlemi gönderin

Sağdaki özetin doğru olduğundan emin olduktan sonra “Connect” yanındaki gönder düğmesine tıklayın (cüzdan bağlıysa “işlemi gönder” olarak görünür). Cüzdanınız onay isteyecek; partileri sırayla imzalayın.

* SOL: işlem başına en fazla 19 adres
* SPL: işlem başına en fazla 8 adres

Adres sayısı tek işlem sınırını aşarsa birden çok imza gerekir. Tüm partiler bittiğinde sayfa transfer sonucunu gösterir.

{% hint style="info" %}
Özel anahtarlar ve imzalama tamamen tarayıcı tarafında yapılır; platform özel anahtarınızı saklamaz. Yine de içiniz rahat etmiyorsa işlemi düşük bakiyeli yeni bir cüzdanla deneyin.
{% endhint %}

## Sonuç ve önemli notlar

* Sayfa başarı mesajı veriyorsa ve işlem hash’i veya alıcı adresle [Solscan](https://solscan.io) üzerinden kaydı görebiliyorsanız, o parti zincire işlenmiştir.
* Ücretler ve limitler sayfanın altındaki bilgi satırında yazar (şu anda 0.004 SOL / işlem; SOL için 19, SPL için 8 adres).
* Yeni alıcı adresler SOL alırken kira ayırır; tutar çok küçükse o adres neredeyse hiç işlem başlatamaz hale gelebilir.

## Sıkça sorulan sorular

### S: Her adrese farklı miktar gönderebilir miyim?

**C:** Evet. Her satıra `adres,miktar` yazın ya da “Aralıkta rastgele” ile farklı miktarları otomatik doldurun.

### S: Alıcı adresleri nasıl içe aktarırım?

**C:** Elle yapıştırabilir veya “Dosya yükle” ile aktarabilirsiniz. Hem salt adres listesi hem de “adres,miktar” biçimi desteklenir.

### S: Adresler ve bakiye doğru olduğu halde neden işlem başarısız oluyor?

**C:** Genellikle düğüm (RPC) veya ağ kaynaklı geçici sorunlardır. Düğümü değiştirip sayfayı yenileyerek tekrar deneyin; SOL bakiyenizin hizmet ücreti ve ağ ücretine yettiğinden emin olun.

## GTokenTool ile bağlantıda kalın

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeleri takip edin](https://x.com/gtokentool)
* **Resmi dokümanlar**: [GitBook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberleri**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve sorumluluk reddi**
>
> GTokenTool bu duyuruyu önceden haber vermeksizin, dilediği gerekçeyle tamamen kendi takdirine bağlı olarak değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgilendirme amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük dalgalanma gösterir; sanal varlık alım satımı ciddi risk taşır. **Lütfen dikkatli yatırım yapın.**
