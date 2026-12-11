---
description: "Solana hesap kirası (rent) nedir, neden geri alınabilir ve ATA ile araç hizmet ücretleriyle ilişkisi nedir."
---

# Solana kira (rent) ücreti

Solana verileri hesaplarda saklar. Depolama alanı kullanmak için SOL cinsinden **kira (rent)** teminatı gerekir; kira tutarı hesabın veri boyutuyla ilişkilidir.

## Önemli noktalar

* Yeni bir mint’i ilk kez aldığınızda genellikle otomatik olarak bir **ATA (ilişkili token hesabı)** oluşturulur ve yaklaşık **0.00204 SOL** mertebesinde kira kilitlenir (kesin tutar ağa ve hesap türüne göre değişir).
* Çoğu durumda **hesap kapatıldığında kira hesap sahibine geri döner**.
* GTokenTool’un [kira geri alma](../wallet-management/rent-withdrawal.md) gibi araçları, artık gerekli olmayan token hesaplarını tarayıp kapatarak kirayı geri almanızı sağlar (platform hizmet ücreti ayrıca alınır).

## Platform hizmet ücretinden farkı

* **Kira**: zincir üstü depolama teminatı, geri alınabilir (hesap kapatıldığında).
* **Platform hizmet ücreti**: aracın hizmet bedeli, her sayfada gösterildiği şekilde alınır.
* **Ağ ücreti**: her işlem için ağa ödenen tutar.

## Sıkça sorulan sorular

### S: Havuz ve market oluştururken neden bir anda çok SOL gerekiyor?

**C:** Platform ücretine ek olarak birden fazla program hesabı oluşturulur ve kira ödenir (örneğin OpenBook kuyruğu, havuz hesabı). Bu, "madencinin keyfi zam yapması" değil, hesap oluşturma maliyetidir.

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
