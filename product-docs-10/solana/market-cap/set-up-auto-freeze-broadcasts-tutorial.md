---
description: "Otomatik dondurma uyarılarını Telegram grubunuza gönderin."
---

# Otomatik dondurma bildirimlerini ayarlama rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/market/autoFreeze)** <!-- tool-cta -->

Otomatik dondurma, izlediği durumları belirlediğiniz Telegram grubuna gönderebilir; böylece önce kontrol edip sonra işlem yapabilirsiniz. Bildirimler otomatik dondurmayla birlikte de kullanılabilir. Bu özelliği kullanmak için önce grup ID’sini almanız, bildirim botunu gruba eklemeniz ve ardından otomatik dondurma sayfasına dönüp bildirimi açıp grup ID’sini girmeniz gerekir.

## Önkoşullar

1. Kullanılabilir bir Telegram hesabı ve uyarıları alacağınız bir grup (başlangıç için test grubu önerilir).
2. Grup ID’si. Bunu bir bot aracılığıyla alabilirsiniz; yöntemi aşağıdaki adımlarda anlatılıyor. Süper grupların grup ID’si genellikle `-100` ile başlar.
3. Otomatik dondurma sayfasının açık olması ve "Grup ID" alanını doldurmaya hazır olmanız. Ayar yöntemi için [Solana otomatik dondurma rehberi](solana-auto-freeze-tutorial.md) sayfasına bakın.

## Adımlar

### 1. Telegram grup ID’sini alın

Gruba <mark style="color:purple;">@raw\_data\_bot</mark> botunu davet edin ve `/start` komutunu gönderin. Bot, grup ID’sini de içeren grup bilgilerini döndürür. Grup ID’sini not alın; birazdan otomatik dondurma sayfasına gireceksiniz.

Örnek (sayılar örnektir, kendi grup ID’nizle değiştirin):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID` satırındaki değer, girmeniz gereken grup ID’sidir. Süper gruplarda grup ID’si genellikle `-100` ile başlar.

### 2. Otomatik dondurma bildirim botunu davet edin

Aynı gruba <mark style="color:purple;">@OfflineTxBot</mark> botunu davet edin. Davetten sonra otomatik dondurma sayfasında "Telegram bildirimi"ni açmanız ve grup ID’sini girmeniz gerekir; ancak o zaman uyarılar çalışır.

### 3. Otomatik dondurma sayfasında bildirimi açın ve grup ID’sini girin

Otomatik dondurma sayfasını açın: [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)

"İzleme ayarları" bölümünde "Gelişmiş ayarlar"ı açın (isteğe bağlı, varsayılan olarak kapalıdır). Bu sayfada "Telegram bildirimi" varsayılan olarak kapalıdır; elle açmanız gerekir. Ardından "Grup ID" alanına bir önceki adımda kopyaladığınız grup ID’sini girin; alanın ipucu metni "Telegram grup ID’nizi girin" şeklindedir.

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Telegram bildirimini açıp grup ID’sini girme"><figcaption><p>Otomatik dondurma sayfasında Telegram bildirimi varsayılan olarak kapalıdır; açtıktan sonra "Grup ID" alanını doldurun</p></figcaption></figure>

Otomatik dondurma ile Telegram bildirimi iki ayrı anahtardır: yalnızca uyarı gönderebilir, yalnızca otomatik dondurmayı açabilir veya ikisini birlikte çalıştırabilirsiniz. Girdikten sonra sayfayı açık tutun. Aşağıdaki görsel eski bir bildirim biçiminden örnektir; yalnızca mesaj yapısını karşılaştırmak içindir, bu işlemin sonucu değildir.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Telegram otomatik dondurma uyarısı örneği"><figcaption><p>Telegram uyarı biçimi örneği (bu işlemin sonucu değildir)</p></figcaption></figure>

## Sonuç ve önemli notlar

* Grup ID’sinin yanlış girilmesi, <mark style="color:purple;">@OfflineTxBot</mark> botunun davet edilmemesi veya "Telegram bildirimi"nin açılmaması mesajların gelmemesine yol açabilir.
* Otomatik dondurma sayfasında Telegram bildirimi varsayılan olarak kapalıdır; takip satış sayfasının (varsayılan açık) aksine, önce anahtarı açıp sonra grup ID’sini girmeniz gerekir.
* Otomatik dondurma çalışırken otomatik dondurma sayfasını açık tutun; aksi halde izleme ve uyarılar kesilebilir.
* Gerçek kişisel ID’nizi veya grup ID’nizi herkese açık yerlerde paylaşmayın.

## Sıkça sorulan sorular

### S: Neden hâlâ uyarı gelmiyor?

**C:** Sırasıyla şunları kontrol edin: <mark style="color:purple;">@OfflineTxBot</mark> botu gruba davet edildi mi; otomatik dondurma sayfasında "Gelişmiş ayarlar" açıldı, "Telegram bildirimi" etkinleştirildi ve grup ID’si doğru girildi mi; izleme başlatıldı ve sayfa hâlâ açık mı.

### S: Otomatik dondurmayı açmadan yalnızca Telegram bildirimi açabilir miyim?

**C:** Evet. Sayfada otomatik dondurma ile Telegram bildiriminin iki ayrı anahtar olduğu, yalnızca uyarı gönderebileceğiniz veya ikisini birlikte açabileceğiniz belirtiliyor.

### S: Otomatik dondurma sayfasında grup ID’si nereye girilir?

**C:** [Solana otomatik dondurma rehberi](solana-auto-freeze-tutorial.md) sayfasındaki arayüzde "Gelişmiş ayarlar"ı açın ve "Telegram bildirimi" ile "Grup ID" alanlarını kullanın.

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
