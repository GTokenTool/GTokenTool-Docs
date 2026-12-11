---
description: "GTokenTool işlemleri için neden SOL hazırlamanız gerektiği ve ücretlerin hangi kalemlerden oluştuğu."
---

# SOL hazırlığı

## SOL nedir?

SOL, Solana’nın yerel tokenidir; ağ işlem ücretlerini ödemek için kullanılır, stake gibi işlemlerde de kullanılabilir. **1 SOL = 10⁹ lamport** (0.000000001 SOL = 1 lamport).

## Neden SOL gerekiyor?

GTokenTool’da token çıkarma, havuz oluşturma, kilit oluşturma, toplu transfer gibi işlemlerin neredeyse tamamı şu kalemleri tüketir:

* **Ağ ücreti / öncelik ücreti** (doğrulayıcılara ödenir)
* **Hesap kirası** (ATA, market, kilit hesabı oluşturma vb.; bir kısmı hesap kapatıldığında geri alınabilir)
* **Platform hizmet ücreti** (her aracın sayfasında fiyat farklıdır; örneğin havuz oluşturma 0.08 SOL, kilit oluşturma 0.02 SOL)

Bu yüzden cüzdanda yeterli SOL ayırmalısınız; "sadece token var, SOL yok" durumu işe yaramaz.

## Öneriler

1. Uyumlu bir borsadan Phantom’unuzdaki **Solana** adresine SOL çekin.
2. Kullanacağınız aracın sayfasında yazan hizmet ücretine küçük bir pay ekleyip toplamı transfer edin.
3. Göndermeden önce sayfadaki ücret satırına ve cüzdanın tahmini ücretine bir kez daha bakın.

## Sıkça sorulan sorular

### S: Hizmet ücreti işlem başarısız olursa yine alınır mı?

**C:** Çoğu araç işlem başarısız olduğunda platform hizmet ücreti almaz, ancak küçük bir ağ ücreti kaybı olabilir; zincir üstü sonuç esas alınır.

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
