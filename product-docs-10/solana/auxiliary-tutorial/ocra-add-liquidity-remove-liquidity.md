---
description: "Orca resmi arayüzünde veya GTokenTool’da likidite oluşturma ve kaldırma rehberi."
---

# Orca likidite oluşturma / kaldırma (havuz açma) rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/liquidityManagement/CreatePool)** <!-- tool-cta -->

Orca, Solana üzerindeki başlıca DEX’lerden biridir. Orca resmi arayüzünde havuz açabilir veya GTokenTool’daki [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) sayfasında **Orca** seçeneğini seçebilirsiniz.

## Önkoşullar

1. Bir Solana cüzdanı; platform ücreti (GTokenTool **0.08 SOL / havuz**) ile Orca tarafındaki hesap/ağ ücretleri için bakiye ayırın.
2. Hedef token ve quote token bakiyesi; stabil havuz/yoğunlaştırılmış likidite parametrelerinin anlamını bilin.

## Adımlar

### Önerilen: GTokenTool

1. [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) adresini açın.
2. **Orca** seçin.
3. Sayfaya başlangıç fiyatını ve yatırılacak miktarı girip → imzalayın. Ayrıntılar için [Orca havuz oluşturma rehberi](../liquidity-management/orca-create-stable-liquidity.md) sayfasına bakın.

### Resmi arayüz (destekleyici)

1. [https://www.orca.so](https://www.orca.so) adresindeki likidite/havuz girişini açın (eski dokümanlarda sıkça `orca.so/create-pool` geçer) ve cüzdanı bağlayın. Token bilgilerini doldurun:

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-pool-types.png" alt=""><figcaption></figcaption></figure>

2. Token çiftini ve havuz türünü seçin, miktarı veya fiyat aralığını girin.

<figure><img src="../../.gitbook/assets/en-solaux-orca-concentrated-pool-range.png" alt=""><figcaption></figcaption></figure>

3. İşlemi onaylayın ve pozisyon bilgilerini kaydedin. Likidite / Portfolio bölümünde görüntüleyebilirsiniz:

<figure><img src="../../.gitbook/assets/en-solaux-orca-liquidity-pools.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-orca-create-position-panel.png" alt=""><figcaption></figcaption></figure>

4. Çıkarken pozisyon sayfasında likiditeyi azaltın veya pozisyonu kapatın; cüzdan onayı esas alınır.

<figure><img src="../../.gitbook/assets/image (315).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (316).png" alt=""><figcaption></figcaption></figure>

## Sıkça sorulan sorular

### S: Raydium havuzuyla ortak kullanılabilir mi?

**C:** Hayır. Farklı DEX’lerin pozisyonları birbiriyle kullanılamaz; kaldırma sırasında doğru platformu seçmeniz gerekir.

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
