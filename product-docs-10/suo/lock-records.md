---
description: "Cüzdanınızda oluşturduğunuz token kilitlerini ve LP kilitlerini görüntüleyin: kilidi açın, süreyi uzatın, kilit miktarını artırın."
---

# Kilit kayıtlarım: kilidi açma, süre uzatma ve ek kilitleme

**[Aracı aç](https://www.gtokentool.com/tr/lockrecords?chainId=56)** <!-- tool-cta -->

Token kilitleri ve LP kilitleri oluşturulduktan sonra «Kilit kayıtlarım» sayfasına düşer. Burada cüzdana göre oluşturduğunuz tüm kayıtlar toplanır; kilit miktarı, kilidi açılmış miktar, kilit açılma zamanı ve durum doğrudan zincirdeki sözleşmeden okunur.

## Önkoşullar

1. Bir EVM cüzdanı ([MetaMask kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md)).
2. Kilidi oluştururken kullandığınız cüzdanı bağlayın ve ilgili ağa geçin.
3. Kilit kayıtları cüzdan ve zincir bazında ayrı tutulur; cüzdanı veya ağı değiştirirseniz kayıtları göremezsiniz.

## Adımlar

### 1. Sayfayı açın ve cüzdanı bağlayın

[https://www.gtokentool.com/lockrecords?chainId=56](https://www.gtokentool.com/lockrecords?chainId=56) adresini açın, kilidi oluştururken kullandığınız cüzdanı bağlayın ve ilgili ağı seçin.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>Kilit kayıtlarım: token kilitleri ve LP kilitleri birlikte listelenir</p></figcaption></figure>

Listede token kilitleri ve LP kilitleri birlikte görünür; kayıt numarası, tür, token veya LP adresi, kilit adı, kilit miktarı, kilidi açılmış miktar, kilit açılma zamanı ve durum bilgileri yer alır.

Liste boşsa önce kilidi oluştururken kullandığınız cüzdanı bağladığınızı ve sağ üstteki ağın doğru olduğunu doğrulayın.

### 2. Kayıtlarda arama yapın

Arama kutusuna token veya LP adresinin tamamını yazıp `Ara` düğmesine tıklayın; yalnızca belirli bir tokenın veya LP’nin kilit kayıtlarını görürsünüz. `Tümüne dön` düğmesiyle tam listeye geri dönebilirsiniz.

### 3. Kilidi açın

Kilit açılma zamanı geldiğinde kaydın durumu kilidi açılabilir olarak değişir. İlgili satırdaki `Kilidi aç` düğmesine tıklayın ve işlemi cüzdanda onaylayın; kilitli tokenlar veya LP o anki cüzdana geri döner.

Süre dolmadan kilit açma seçeneği görünmez ve sözleşme erken kilidi açmayı desteklemez.

### 4. Kilit süresini uzatın

<figure><img src="../.gitbook/assets/en-lock-records-extend.png" alt=""><figcaption><p>«Kilit süresini artır» düğmesine tıkladıktan sonra daha ileri bir kilit açılma zamanı girin</p></figcaption></figure>


Kaydın sağ tarafında `Kilit süresini artır` düğmesine tıklayın ve mevcut kilit açılma zamanından daha ileri bir tarih seçin. Onayladıktan sonra kilit miktarı aynı kalır, yalnızca kilit açılma zamanı ileri alınır.

### 5. Kilit miktarını artırın

Kaydın sağ tarafında `Kilit miktarını artır` düğmesine tıklayın ve ekleme sonrası toplam kilit miktarını girin. Aradaki fark için önce onay verilir, sonra ek kilitleme yapılır. Onayladıktan sonra kilit açılma zamanı aynı kalır, yalnızca kilit miktarı artar.

Sözleşme yalnızca kilit miktarını artırmayı destekler, azaltmayı desteklemez; mevcut miktardan düşük bir değer girerseniz işlem engellenir.

## Sonuç ve önemli notlar

* Token kilidi açıldığında tokenlar cüzdana döner ve normal şekilde transfer edilebilir veya satılabilir.
* LP kilidi açıldığında geri alınan şey LP tokenıdır; havuzdan likidite çekmek için ayrıca ilgili DEX’te işlem yapmanız gerekir.
* Kilit süresini uzatma ve kilit miktarını artırma yalnızca artırma yönünde çalışır; erken kilidi açma veya miktarı azaltma mümkün değildir.
* Her adımda ağ ücreti ödenir; kayıt durumu ve miktarlar zincirdeki sözleşmeden okunur.

## Sıkça sorulan sorular

### S: Kilitlediğim token neden listede yok?

**C:** Önce kilidi oluştururken kullandığınız cüzdanı bağladığınızı ve ağın doğru olduğunu doğrulayın. Kilit kayıtları cüzdan ve zincir bazında ayrı tutulur; cüzdanı veya ağı değiştirirseniz kayıtları göremezsiniz.

### S: Erken kilidi açabilir miyim?

**C:** Hayır. Kilit açılma zamanı kilit sözleşmesine yazılır; süre dolmadan tokenlar çekilemez.

### S: Kilidi açtıktan hemen sonra satabilir miyim?

**C:** Token kilidi açıldığında tokenlar cüzdana döner ve normal şekilde transfer edilebilir veya satılabilir; LP kilidi açıldığında geri alınan şey LP tokenıdır, havuzdan çekmek için ayrıca ilgili DEX’te işlem yapmanız gerekir.

### S: Kilit miktarını azaltabilir miyim?

**C:** Hayır. Kilit sözleşmesi yalnızca eklemeyi destekler, azaltmayı desteklemez; süre uzatma da yalnızca daha ileri bir tarihe yapılabilir.

### S: Topluluğa likiditenin kilitli olduğunu nasıl kanıtlarım?

**C:** Kilit sözleşmesi adresini veya işlem hash’ini topluluğa iletin; kilit açılma zamanı ve kilit miktarı blok gezgininde herkese açık şekilde doğrulanabilir.

## GTokenTool ile bağlantı kurun

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeler için bizi takip edin](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposuna gidin](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video rehberi**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve sorumluluk reddi**
>
> GTokenTool, bu duyuruyu önceden bildirimde bulunmaksızın, herhangi bir zamanda tamamen kendi takdirine bağlı olarak ve herhangi bir gerekçeyle değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük ölçüde dalgalanır ve sanal varlık alım satımı ciddi riskler taşır. **Lütfen dikkatli yatırım yapın.**
