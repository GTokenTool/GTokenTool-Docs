---
description: "Raydium standart / CPMM gibi resmi arayüzlerde havuz açma ve kaldırma rehberi, GTokenTool CreatePool ile karşılaştırmalı."
---

# Raydium V3 likidite ekleme ve kaldırma rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/liquidityManagement/CreatePool)** <!-- tool-cta -->

Topluluk dokümanlarında "Raydium V3" genellikle **kendi OpenBook marketini oluşturmanın gerekmediği, ücreti daha düşük standart havuz (CPMM vb.)** yolunu ifade eder. Düğme metinleri için Raydium resmi sitesinin güncel arayüzü esas alınmalıdır; GTokenTool’da bu yol CreatePool içindeki **CPMM** (ve CLMM gibi) seçeneklerine karşılık gelir.

## Video rehberi

{% embed url="https://youtu.be/AEkgk44asBI" %}

## Önkoşullar

1. Bir Solana cüzdanı; tokenin dondurma/basım yetkileri Raydium’un istediği şekilde düzenlenmeli (genellikle dondurma yetkisinden vazgeçmek gerekir).
2. Havuz oluşturma ücreti (resmi CPMM tarafında genellikle **0.2 SOL** mertebesinde) ve ağ ücreti için bakiye ayırın; GTokenTool ayrıca **0.08 SOL / havuz** platform ücreti alır.
3. Şunu bilin: bazı üçüncü taraf sniper/panel araçları CPMM/CLMM desteğinde eksik kalabilir.

## Adımlar

### Önerilen: GTokenTool

1. [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) adresini açın.
2. **CPMM** (standart sabit çarpım) veya **CLMM** seçin.
3. Token çiftini, miktarları ve fiyatı girip → imzalayın. Ayrıntılar için [Raydium CPMM rehberi](../liquidity-management/raydium-cpmm-create-liquidity.md) ve [CLMM rehberi](../liquidity-management/raydium-clmm-create-liquidity.md) sayfalarına bakın.

### Resmi arayüzde havuz açma (destekleyici)

1. [https://raydium.io/liquidity-pools/](https://raydium.io/liquidity-pools/) adresini açın (veya resmi sitedeki likidite girişini kullanın) ve cüzdanı bağlayın. Sağ üstteki ayarlardan dil de değiştirilebilir:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-settings-language.png" alt=""><figcaption></figcaption></figure>

2. Oluştur’u seçin → standart AMM / CPMM (yoğunlaştırılmış likidite için CLMM seçin, işlem daha karmaşıktır).

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-pools-page.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Token miktarını, quote miktarını, açılış zamanını ve başlangıç fiyatını girin → başlatın ve cüzdanda onaylayın.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-initial-liquidity.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time.png" alt=""><figcaption></figcaption></figure>

Açılış zamanı için Raydium genellikle UTC ve yerel saat dilimi karşılaştırması sunar:

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-start-time-calendar.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-price-range.png" alt=""><figcaption></figcaption></figure>

4. Başarı mesajındaki havuz bilgilerini kaydedin.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-clmm-deposit-amount.png" alt=""><figcaption></figcaption></figure>

### Likidite kaldırma

* Resmi arayüz: Portfolio / pozisyonlarım bölümünde standart havuzu bulun ve orana göre kaldırın.

<figure><img src="../../.gitbook/assets/en-solaux-raydium-v3-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (325).png" alt=""><figcaption></figcaption></figure>

* Veya GTokenTool’un [Likidite kaldırma](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) aracını kullanın.

İleri bir açılış zamanı belirlediyseniz açılıştan önce pozisyonu göremeyebilirsiniz.

## Sıkça sorulan sorular

### S: V3/CPMM’in eski V2’ye göre avantajı ne?

**C:** Genellikle Market ID’yi elle oluşturmak gerekmez, havuz maliyeti daha düşüktür ve Token-2022 desteği daha kolaydır. Dezavantajı, bazı eski araç zincirlerinin buna uyum sağlamamış olabilmesidir.

### S: Dondurma yetkisini kapatmadım, ne yapmalıyım?

**C:** [Token yönetimi](https://sol.gtokentool.com/zh-CN/Token/management) sayfasından dondurma yetkisinden vazgeçip yeniden deneyin; yine başarısız olursa önbelleği temizleyin veya ağı değiştirip tekrar deneyin.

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
