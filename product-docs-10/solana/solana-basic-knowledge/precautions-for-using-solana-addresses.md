---
description: "Solana adreslerinde neredeyse hiç sağlama toplamı (checksum) yoktur; transferden önce tamamını doğrulayarak ’kara delik’ adreslere göndermeyi önleyin."
---

# Solana adresi kullanırken dikkat edilecekler

Solana cüzdan adresleri Base58 ile kodlanır ve uzunlukları genellikle 43 veya 44 karakterdir; iki uzunluk da geçerli bir adres olabilir.

Güçlü sağlama toplamı kullanan bazı ağların aksine Solana’da **"bir karakter eksik kopyalanmış" olmasını biçimden anlamak çok zordur** — değiştirilmiş metin çoğu zaman hâlâ "geçerli görünür", ancak orijinal özel anahtarla ilgisi yoktur ve aktarılan varlıklar genellikle **geri alınamaz** (kara delik etkisi).

## Öneriler

1. Transferden önce ilk ve son 4–6 karakteri karşılaştırın veya cüzdanın adres defterini kullanın.
2. Önce küçük bir tutarla deneme transferi yapın, sonra büyük tutarı gönderin.
3. Borsadan çekim yaparken **Solana** ağını ve adresini dikkatle seçin.
4. Uzunluğu "düzeltmek" için adrese elle karakter eklemeyin veya çıkarmayın.

## Sıkça sorulan sorular

### S: 43 karakter mi 44 karakter mi doğru?

**C:** İkisi de doğru olabilir; adresin kodlama sonucuna bağlıdır. Cüzdanın gösterdiği tam adres esas alınmalı, kendi başınıza karakter eklemeyin veya silmeyin.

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
