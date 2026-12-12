---
description: "Cüzdandaki PumpSwap LP pozisyonlarını toplu kaldırın; seçilen her pozisyon için hizmet ücreti 0.001 SOL."
---

# Solana toplu likidite kaldırma rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/liquidityManagement/batchRemove)** <!-- tool-cta -->

GTokenTool’un **toplu likidite kaldırma** aracı, mevcut cüzdandaki **PumpSwap** LP pozisyonlarını tarar ve birden çok pozisyonu tek tıkla çekmenize olanak verir. Kilitlenmiş kısımlar toplu kaldırmaya girmez; vadesi dolduktan sonra kilit yönetimi ekranından işlem yapmanız gerekir.

Platformun hizmet ücreti **seçilen her pozisyon için 0.001 SOL**’dür (sayfa özeti: `Hizmet ücreti 0.001 SOL × N`). Ağ ücreti ayrıca ödenir.

## Önkoşullar

1. PumpSwap LP’si bulunan bir cüzdan ([Phantom kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)), **Solana Mainnet**.
2. Pozisyon sayısına göre `0.001 SOL × adet` + ağ ücreti için bakiye ayırın.
3. Yalnızca tek bir PumpSwap dışı havuzu çekmek istiyorsanız [likidite kaldırma](remove-liquidity.md) aracını kullanın.

## Adımlar

### 1. Toplu kaldırma sayfasını açın ve cüzdanı bağlayın

Sayfayı açın: [https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove](https://sol.gtokentool.com/zh-CN/liquidityManagement/batchRemove)

<figure><img src="../../.gitbook/assets/liq-05-batch-remove-form.png" alt="Toplu likidite kaldırma boş ekranı"><figcaption><p>Toplu likidite kaldırma (pozisyon 0 / hizmet ücreti 0.001 SOL × 0)</p></figcaption></figure>

### 2. Pozisyon özetini ve listesini inceleyin

Bağlantı kurulduktan sonra sayfa LP bakiyesi 0’dan büyük olan PumpSwap pozisyonlarını listeler ve kaldırılabilir / kısmen kilitli / tamamen kilitli olarak ayırır. Kilitli LP’ler toplu kaldırmaya dahil edilmez.

### 3. Kaldırılacak pozisyonları işaretleyin

Her pozisyon ayrı ayrı işaretlenebilir. Toplu sayfa, seçilen pozisyonların **tamamını** çeker; kısmi çekme yapılamaz. Kısmi çekme için tek havuz kaldırma sayfasını kullanın.

### 4. Özeti onaylayın ve imzalayın

“Seçili” ve “Hizmet ücreti 0.001 SOL × N” bilgilerini kontrol edip işlemi başlatın ve cüzdanınızda onaylayın. Her havuz genellikle ayrı bir işlemdir; cüzdan art arda imza isteyebilir.

## Sonuç ve önemli notlar

* Çekilen SOL ve tokenlar mevcut cüzdana döner.
* Kilitli LP’ler için vade dolduktan sonra [kilit yönetimi](https://sol.gtokentool.com/zh-CN/locks/managementLock) ekranından talep/işlem yapın.

## Sıkça sorulan sorular

### S: Yalnızca bazı pozisyonları seçebilir miyim?

**C:** Evet, onay kutularıyla birden çok pozisyon seçebilirsiniz.

### S: Neden birden çok işlem oluşuyor?

**C:** Her havuz zincire ayrı ayrı işlenir; sayfa işlemleri tek tek gönderir.

## GTokenTool ile bağlantıda kalın

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeleri takip edin](https://x.com/gtokentool)
* **Resmi dokümanlar**: [GitBook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberleri**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve sorumluluk reddi**
>
> GTokenTool bu duyuruyu önceden haber vermeksizin, dilediği gerekçeyle tamamen kendi takdirine bağlı olarak değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgilendirme amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük dalgalanma gösterir; sanal varlık alım satımı ciddi risk taşır. **Lütfen dikkatli yatırım yapın.**
