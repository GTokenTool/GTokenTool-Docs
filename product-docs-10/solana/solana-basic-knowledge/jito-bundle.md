---
description: "Jito Bundle (bundle) birden fazla işlemi nasıl atomik olarak yürütür ve GTokenTool’da ne için kullanılır."
---

# Jito bundle

## Jito Bundle nedir?

Jito Bundle birden fazla işlemi bir araya paketleyerek sırayla ve **atomik** olarak yürütülmeye çalışır: paket içindeki işlemler ya tasarlandığı gibi birlikte zincire yazılır ya da başarısızlık durumunda "sadece yarısının gerçekleşmesi" riski önlenir (kesin sonuç garantör/blok üretim sonucuna bağlıdır).

Basit bir örnek: "likidite oluşturma + alım" tek bir bundle hâline getirilirse, iki işlemin ayrı ayrı zincire çıkması sırasında sandwich saldırısına uğrama veya araya başka işlem girmesi riski azalır.

## GTokenTool ile ilişkisi

1. **Doğrulayıcıya/blok üreticisine bahşiş**: paketlenme önceliğini artırır.
2. **Çok adımlı stratejiler**: token çıkardıktan sonra havuz oluşturma, alım, aktarma gibi araçlarda sayfa Jito seçeneği sunuyorsa uyarılara göre açabilirsiniz.
3. **Her derde deva değildir**: parametre hatası, bakiye yetersizliği, hesap yetkisinin yanlış olması durumunda bundle da başarısız olur; başarısızlıkta genellikle başarı hizmet ücreti alınmaz, ancak ağ maliyeti yine doğabilir.

## Sıkça sorulan sorular

### S: Tüm GTokenTool işlemleri Jito üzerinden mi gidiyor?

**C:** Hayır. Yalnızca bazı araçlar/modlar sunar; sayfada bundle bahşişi veya Jito ile ilgili bir anahtar olup olmadığına bakın.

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
