---
description: "Solana öncelik ücretleri zincire yazılma hızını nasıl etkiler ve GTokenTool’daki kademeler ne anlama gelir."
---

# Solana öncelik ücreti

Öncelik ücreti, işleminizin **paketlenme önceliğini artırmak** için doğrulayıcılara ödediğiniz ek SOL’dür. Ağ tıkanıklığında öncelik ücretini artırmak, işlemin uzun süre `pending` kalma olasılığını genellikle azaltır.

## Önemli noktalar

* Diğer ağlardaki "madenciye/doğrulayıcıya bahşiş" mantığına benzer, ancak modeli Ethereum gas açık artırmasından farklıdır.
* GTokenTool’un bazı araçları öncelik ücreti kademeleri veya Jito bahşişi seçenekleri sunar; üst sınırlar ve varsayılan değerler için **güncel sayfa** esas alınır.
* Eski dokümanlarda şu örnek verilmiştir: düşük kademede tek işlem öncelik ücreti yaklaşık **0.00015 SOL** mertebesine kadar inebilir, yüksek kademede yaklaşık **0.003 SOL** mertebesine çıkabilir — bunlar yalnızca büyüklük sırası referansıdır, göndermeden önceki fiyat teklifi esas alınmalıdır.

## Öneriler

1. Normal ağ koşullarında varsayılan kademe yeterlidir.
2. Açılış yakalama, bundle alım gibi senaryolarda bahşiş/öncelik ücretini artırın.
3. Öncelik ücretini ne kadar yükseltseniz de talimatın kendisi hatalıysa işlem yine başarısız olur; önce parametrelerin doğru olduğundan emin olun.

## Sıkça sorulan sorular

### S: Öncelik ücreti ile hizmet ücreti aynı şey mi?

**C:** Hayır. Hizmet ücreti platformun aldığı bedeldir; öncelik ücreti / Jito bahşişi ise ağa veya blok üretiminde yer alan taraflara ödenen hızlandırma ücretidir.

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
