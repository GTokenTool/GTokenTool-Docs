---
description: "Solana / GTokenTool kullanırken sık karşılaşılan Program Error mesajları ve bunlara karşı izlenecek yollar."
---

# Solana zincirinde sık görülen hata mesajları

Zincir üstü hatalar genellikle tek bir talimatın başarısız olmasından kaynaklanır. Cüzdanda veya sayfada görünen `Instruction #N Failed` ifadesi N numaralı talimatın hata verdiğini gösterir; aşağıda sık görülen birkaç türün anlamı derlenmiştir.

## Önkoşullar

1. Hata metninin tamamını kopyalayın (Instruction numarası dahil).
2. [Solscan](https://solscan.io) üzerinde işlem imzasını açıp günlüğü inceleyin.
3. Ağın Mainnet olduğunu ve cüzdan bakiyesinin yeterli olduğunu doğrulayın.

## Sık görülen hatalar

### Account is frozen

**Anlamı:** Token hesabı dondurulmuş. Dondurma yetkisinden vazgeçilmediyse dondurma yetkisine sahip taraf ATA’yı dondurabilir; bu da transfer veya takas yapılamamasına yol açar.

**Çözüm:** Siz ihraççıysanız yanlışlıkla dondurma yapılıp yapılmadığını kontrol edin; karşı tarafın hesabı dondurulmuşsa işlem gerçekleşmez. Token çıkardıktan sonra DEX’e çıkmak istiyorsanız genellikle dondurma yetkisinden vazgeçmeniz gerekir.

### Instruction #N Failed - InvalidInput / null

**Anlamı:** N numaralı talimatın parametreleri geçersiz veya giriş boş.

**Çözüm:** Token adresi, miktar, havuz türü, kayma, açılış zamanı gibi alanlarda hata olup olmadığını kontrol edin; sayfayı yenileyip tekrar deneyin; test ağı adresini ana ağda göndermeyin.

### insufficient funds

**Anlamı:** Bakiye yetersiz (SOL veya belirli bir SPL tokeni).

**Çözüm:** SOL ekleyin (hizmet ücreti + kira + öncelik ücreti) veya ilgili token miktarını artırıp yeniden gönderin.

### Diğer kontrollerin sırası

1. Resmi RPC’ye geçin / biraz sonra tekrar deneyin (ağ tıkanıklığında zaman aşımı sık görülür).
2. Site önbelleğini temizleyin (bkz. [önbellek temizleme rehberi](../auxiliary-tutorial/gu-ge-liu-lan-qi-qing-chu-huan-cun-jiao-cheng.md)).
3. Doğru havuz türünü seçtiğinizi doğrulayın (yanlış DEX’te kaldırma denerseniz "pozisyon yok" uyarısı alırsınız).
4. Telegram grubunda soru sorarken **işlem imzasını** ve ekran görüntüsünü ekleyin.

## Sıkça sorulan sorular

### S: Hatadaki #3, #5 gibi numaraların sabit bir anlamı var mı?

**C:** Numara yalnızca talimatın sırasını gösterir; gerçek nedeni görmek için o talimatın program günlüğüne bakmak gerekir, tek başına sayıdan sonuç çıkarılamaz.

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
