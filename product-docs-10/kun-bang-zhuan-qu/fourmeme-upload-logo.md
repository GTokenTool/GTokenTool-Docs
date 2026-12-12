---
description: "Logoyu önce Four.meme gibi herkese açık bir yere yükleyin, static bağlantısını alın ve GTokenTool Four alanına girin."
---

# FOURMEME logo yükleme rehberi

**[Aracı aç](https://www.gtokentool.com/tr/bundle)** <!-- tool-cta -->

GTokenTool Four alanı görselleri saklamaz. Logoyu önce Four.meme’de (veya herkese açık başka bir görsel barındırma hizmetinde) yüklemeniz, `https://static.four.meme/...` biçiminde bir görsel bağlantısı almanız ve bu bağlantıyı Four alanındaki Logo URL alanına girmeniz gerekir.

## Önkoşullar

1. Bir logo görseli: JPG / PNG / GIF / SVG, 1 MB’ı geçmemesi önerilir.
2. Four.meme oluşturma sayfasını açabilen bir tarayıcı.
3. BSC cüzdanı ([MetaMask kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md)).
4. GTokenTool Four alanı: [https://www.gtokentool.com/bundle](https://www.gtokentool.com/bundle).

## Adımlar

### 1. Four.meme’de görseli yükleyin, static bağlantıyı kopyalayın

Four.meme oluşturma sayfasını açıp logoyu yükleyin, ardından F12 ile tarayıcı geliştirici araçlarını açın, Network (ağ) paneline geçin, `static.four.meme` için filtre uygulayın ve yükleme sonrası dönen görsel adresini kopyalayın.

<figure><img src="../.gitbook/assets/image (432).png" alt=""><figcaption><p>Four.meme’de görseli yükledikten sonra Network panelinden static.four.meme bağlantısını bulun</p></figcaption></figure>

<figure><img src="../.gitbook/assets/image (433).png" alt=""><figcaption><p>Görsel bağlantısını kopyalayın</p></figcaption></figure>

Four.meme sayfası tasarım değiştirebilir; önemli olan, gizli sekmede doğrudan açılabilen bir görsel bağlantısı elde etmenizdir.

### 2. Bağlantıyı Four alanına yapıştırın ve oluşturmaya devam edin

[Four alanını](https://www.gtokentool.com/bundle) açın, «Token bilgileri → Logo URL» bölümünde bağlantıyı «Görsel bağlantısını yapıştır» kutusuna yapıştırın.

Soldaki önizlemenin düzgün göründüğünü doğruladıktan sonra token adını, kısaltmayı ve açıklamayı doldurun, ardından oluşturmayı [FOUR token oluşturma ve bundle alım rehberi](four-create-and-buy.md) ile tamamlayın.

<figure><img src="../.gitbook/assets/en-bz-bundle-logo-url.png" alt=""><figcaption><p>static.four.meme görsel bağlantısını Four alanındaki Logo URL alanına yapıştırın</p></figcaption></figure>

## Sonuç ve önemli notlar

* Görsel Four.meme’de veya seçtiğiniz görsel barındırma hizmetinde durur, GTokenTool üzerinden geçmez; GTokenTool yalnızca bağlantıyı oluşturma parametrelerine ekler.
* Bağlantı herkese açık bir `https://` adresi olmalıdır; `blob:`, yerel dosya yolu veya oturum açma gerektiren bağlantılar çalışmaz.
* `static.four.meme` bağlantıları en güvenilir olanlardır; başka bir hizmet kullanıyorsanız gizli sekmede doğrudan açıldığını önce doğrulayın.
* Görselin 1 MB’ı geçmemesi önerilir; JPG / PNG / GIF / SVG biçimleri desteklenir.
* Göndermeden önce önizlemeyi bir kez daha kontrol edin; oluşturduktan sonra logoyu değiştirmek Four.meme kurallarına göre sınırlı olabilir.

## Sıkça sorulan sorular

### S: Logo nerede yüklenir?

**C:** Four.meme oluşturma sayfasında yükleyin ve bu yazının 1. adımıyla `static.four.meme` bağlantısını alın; başka bir herkese açık görsel hizmetine de yükleyebilirsiniz, yeter ki doğrudan açılabilen bir görsel bağlantısı elde edin.

### S: Bağlantı hangi biçimde olmalı?

**C:** `https://static.four.meme/...` önerilir; başka `https://` görsel bağlantıları da olur, ancak herkese açık olmalıdır.

### S: Bağlantıyı yapıştırdım ama önizleme görünmüyor?

**C:** Önce bağlantının gizli sekmede doğrudan açıldığını, `blob:` veya yerel yol olmadığını doğrulayın; açılmıyorsa görseli yeniden yükleyip bağlantıyı tekrar kopyalayın.

### S: Görsel ne kadar büyük olmalı?

**C:** 1 MB’ı geçmemesi önerilir; kare görseller en iyi görünür. JPG / PNG / GIF / SVG biçimleri desteklenir.

### S: Oluşturduktan sonra logoyu değiştirebilir miyim?

**C:** Bu, Four.meme kurallarına ve token sözleşmesinin üst veri güncellemesine izin verip vermemesine bağlıdır. Oluşturmadan sonra değiştirmek zorunda kalmamak için önizlemeyi önceden doğrulayın.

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
