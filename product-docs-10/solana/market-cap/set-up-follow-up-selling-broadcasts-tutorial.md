---
description: "Takip satış botunun işlem sonuçlarını Telegram grubunuza gönderin."
---

# Takip satışı bildirimlerini ayarlama rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/market/followUpSell)** <!-- tool-cta -->

Takip satış botu, yakaladığı alım emirlerini ve satış sonuçlarını belirlediğiniz Telegram grubuna gönderebilir. Bu özelliği kullanmak için önce grup ID’sini almanız, bildirim botunu gruba eklemeniz ve ardından takip satış sayfasına dönüp grup ID’sini girmeniz gerekir.

## Önkoşullar

1. Kullanılabilir bir Telegram hesabı ve bildirimleri alacağınız bir grup (başlangıç için test grubu önerilir).
2. Grup ID’si. Bunu bir bot aracılığıyla alabilirsiniz; yöntemi aşağıdaki adımlarda anlatılıyor. Süper grupların grup ID’si genellikle `-100` ile başlar.
3. Takip satış botu sayfasının açık olması ve "Grup ID" alanını doldurmaya hazır olmanız. Ayar yöntemi için [Solana takip satış botu rehberi](solana-follow-up-robot-tutorial.md) sayfasına bakın.

## Adımlar

### 1. Telegram grup ID’sini alın

Gruba <mark style="color:purple;">@raw\_data\_bot</mark> botunu davet edin ve `/start` komutunu gönderin. Bot, grup ID’sini de içeren grup bilgilerini döndürür. Grup ID’sini not alın; birazdan takip satış sayfasına gireceksiniz.

Örnek (sayılar örnektir, kendi grup ID’nizle değiştirin):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` satırındaki değer, girmeniz gereken grup ID’sidir. Süper gruplarda grup ID’si genellikle `-100` ile başlar.

### 2. Takip satışı bildirim botunu davet edin

Aynı gruba <mark style="color:purple;">@hdjfnmdbot</mark> botunu davet edin. Davetten sonra takip satış sayfasında bildirimi açmanız ve grup ID’sini girmeniz gerekir; ancak o zaman bildirimler çalışır.

### 3. Takip satış sayfasında grup ID’sini girin

Takip satış botu sayfasını açın: [https://sol.gtokentool.com/zh-CN/market/followUpSell](https://sol.gtokentool.com/zh-CN/market/followUpSell)

"Satış kuralları" bölümünün altında "Bildirimler ve altyapı" alanını bulun. Bu alan isteğe bağlıdır; doldurmasanız da izleme normal çalışır. Takip satış sayfasında "Telegram bildirimi" varsayılan olarak açıktır. "Grup ID" alanına bir önceki adımda kopyaladığınız grup ID’sini girin; alanın ipucu metni "Telegram grup ID’nizi girin" şeklindedir.

<figure><img src="../../.gitbook/assets/a5-followupsell-telegram.png" alt="Bildirimler ve altyapı bölümündeki Telegram bildirimi ve grup ID alanı"><figcaption><p>"Grup ID" alanına Telegram grup ID’nizi girin</p></figcaption></figure>

Girdikten sonra izlemeyi başlatın ve sayfayı açık tutun. Yapılandırma doğruysa gruba satışla ilgili mesajlar gelir. Aşağıdaki görsel eski bir bildirim biçiminden örnektir; yalnızca mesaj yapısını karşılaştırmak içindir, bu işlemin sonucu değildir.

<figure><img src="../../.gitbook/assets/photo_2025-07-18_11-28-52.jpg" alt="Telegram satış mesajı örneği"><figcaption><p>Telegram bildirim biçimi örneği (bu işlemin sonucu değildir)</p></figcaption></figure>

## Sonuç ve önemli notlar

* Grup ID’sinin yanlış girilmesi, <mark style="color:purple;">@hdjfnmdbot</mark> botunun davet edilmemesi veya "Telegram bildirimi"nin açılmaması mesajların gelmemesine yol açabilir.
* "Bildirimler ve altyapı" isteğe bağlıdır: grup ID’si girilmese de izleme çalışır, yalnızca Telegram’a bildirim gönderilmez.
* Takip satışı çalışırken takip satış sayfasını açık tutun; aksi halde izleme ve bildirimler kesilebilir.
* Gerçek kişisel ID’nizi veya grup ID’nizi herkese açık yerlerde paylaşmayın.

## Sıkça sorulan sorular

### S: Neden hâlâ bildirim gelmiyor?

**C:** Sırasıyla şunları kontrol edin: <mark style="color:purple;">@hdjfnmdbot</mark> botu gruba davet edildi mi; takip satış sayfasında "Telegram bildirimi" açık ve grup ID’si doğru girildi mi; takip izlemesi başlatıldı ve sayfa hâlâ açık mı.

### S: Grup ID’si girmeden takip satışı yapabilir miyim?

**C:** Evet. Sayfada "isteğe bağlı ayar, doldurmasanız da izleme çalışır" yazıyor. Grup ID’si yalnızca Telegram’a bildirim gönderilip gönderilmeyeceğini etkiler.

### S: Takip satış sayfasında grup ID’si nereye girilir?

**C:** [Solana takip satış botu rehberi](solana-follow-up-robot-tutorial.md) sayfasındaki arayüzde "Bildirimler ve altyapı" bölümünü açın ve "Telegram bildirimi" ile "Grup ID" alanlarını kullanın.

## GTokenTool ile iletişim <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
