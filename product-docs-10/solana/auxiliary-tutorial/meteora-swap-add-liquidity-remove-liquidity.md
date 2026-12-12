---
description: "Meteora resmi arayüzünde veya GTokenTool’da DLMM / DAMM likidite oluşturma ve kaldırma rehberi."
---

# Meteora swap havuz açma / havuz kaldırma rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/liquidityManagement/CreatePool)** <!-- tool-cta -->

Meteora, Solana üzerinde likidite altyapısı sunar (dinamik havuzlar, DLMM vb.). Havuz oluşturduktan sonra tokeniniz Jupiter gibi toplayıcılar tarafından rotalanabilir (görünüp görünmemesi Jupiter kurallarına ve havuz kalitesine bağlıdır).

## Önkoşullar

1. Bir Solana cüzdanı ile yeterli hedef token ve quote token (SOL/USDC vb.).
2. Toplayıcılar tarafından daha kolay listelenmek istiyorsanız karşı tarafın likidite büyüklüğü gibi koşullarını karşılamanız gerekir (Jupiter dokümanları esas alınır).
3. Doğrudan GTokenTool CreatePool üzerinden **DLMM** veya **DAMM V2** de seçebilirsiniz.

## Adımlar

### Önerilen: GTokenTool

[https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) adresini açın, **DLMM** veya **DAMM V2** seçin ve ilgili rehbere göre doldurun. Platform ücreti **0.08 SOL / havuz**dur.

### Resmi arayüz (destekleyici)

1. Meteora uygulamasını açın: [https://app.meteora.ag](https://app.meteora.ag) (havuz türü girişleri resmi sitenin menüsüne göre değişebilir). Create Pool / havuz oluştur bölümünü bulun:

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pools-page.png" alt=""><figcaption></figcaption></figure>

2. Create Pool / havuz oluştur’u seçin ve projenize göre havuz türünü belirleyin (dalgalı havuz / stabil havuz vb.; bazı meme seçenekleri likiditeyi kalıcı olarak kilitleyebilir, açıklamayı dikkatle okuyun).

<figure><img src="../../.gitbook/assets/en-solaux-meteora-choose-pool-type.png" alt=""><figcaption></figcaption></figure>

3. Base (sizin tokeniniz) ve Quote (SOL/USDC vb.) tarafını seçin, fiyatı belirlemek için başlangıç miktarlarını girin.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-create-pool-form.png" alt=""><figcaption></figcaption></figure>

4. Cüzdanda onayladıktan sonra havuz sayfasına geçersiniz; Deposit / Withdraw / Swap ile yönetebilirsiniz.

<figure><img src="../../.gitbook/assets/en-solaux-meteora-pool-page.png" alt=""><figcaption></figcaption></figure>

### Havuz kaldırma

Resmi havuz sayfasında **Withdraw** seçin veya GTokenTool’un [Likidite kaldırma](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) aracını kullanın (DAMM V2 vb. için doğru havuz türünü seçmeniz gerekir).

## Sıkça sorulan sorular

### S: Likiditenin mutlaka 500 doları geçmesi gerekiyor mu?

**C:** Bu, eski dokümanlardaki "Jupiter’da daha kolay listelenme" deneyim eşiğidir; zincir üstünde havuz oluşturmanın zorunlu koşulu değildir. Jupiter’in güncel listeleme/rotalama koşulları esas alınır.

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
