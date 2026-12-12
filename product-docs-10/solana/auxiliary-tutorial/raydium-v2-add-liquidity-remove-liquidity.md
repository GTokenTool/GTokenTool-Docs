---
description: "Raydium eski sürüm (V2 / AMM) resmi arayüzünde likidite oluşturma ve kaldırma rehberi; GTokenTool CreatePool kullanmanız önerilir."
---

# Raydium V2 likidite ekleme ve kaldırma rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/Token/management)** <!-- tool-cta -->

Bu sayfa, **Raydium’un resmi eski likidite arayüzünde** (genellikle V2 / standart AMM olarak anılır, OpenBook marketine bağlıdır) havuz açma ve havuz kaldırma akışını özetler. Ağırlıklı olarak GTokenTool kullanıyorsanız platformun havuz oluşturma sayfasını doğrudan kullanmanız daha iyi olur; ücretler ve adımlar mevcut siteye göre geçerlidir.

## Önkoşullar

1. Phantom gibi bir Solana cüzdanı ve ana ağ.
2. Hedef token için genellikle **dondurma yetkisinden vazgeçilmiş** olması gerekir (aksi halde resmi havuz oluşturma `freeze authority enabled` hatası verebilir). Bu işlemi [Token yönetimi](https://sol.gtokentool.com/zh-CN/Token/management) sayfasından yapabilirsiniz.
3. Resmi eski V2 yolunu izleyecekseniz genellikle önce bir **OpenBook Market ID** gerekir. GTokenTool üzerinde öncelikle [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) sayfasından **AMM V4** seçmeniz önerilir (akış marketi otomatik oluşturur, ayrıca "market ID oluşturma/sorgulama" doküman sayfası tutmanız gerekmez).
4. Resmi havuz oluşturma ücreti, market kirası ve ağ ücreti için bakiye ayırın (tutarlar Raydium/OpenBook yapılandırmasına göre değişir; her sayfanın gösterdiği değer esas alınır).

## Adımlar

### Önerilen yol: GTokenTool ile tek noktadan havuz oluşturma

[https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) adresini açın, **AMM V4** (veya CPMM gibi) seçin ve [Likidite yönetimi](../liquidity-management/) altındaki ilgili rehbere göre ilerleyin. Platform hizmet ücreti **0.08 SOL / havuz**dur.

### Resmi V2 arayüzünde havuz açma (destekleyici)

1. Market ID’yi hazırladıktan sonra Raydium’un likidite sayfalarını açın (resmi alan adı ve girişler değişebilir; [raydium.io](https://raydium.io) üzerindeki güncel menüyü esas alın; eski dokümanlarda sıkça `v2.raydium.io/pools` geçer). Market ID’yi zamanında kaydetmediyseniz Solana tarayıcısında oluşturma hash’ini arayıp işlem detaylarında bulabilirsiniz:

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-market-id-explorer.png" alt=""><figcaption></figcaption></figure>

2. Cüzdanı bağlayın → havuz oluşturun → OpenBook market ID’sini girin.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pools-connect.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-create-pool-type.png" alt=""><figcaption></figcaption></figure>

3. İki tarafın miktarını ve açılış zamanını ayarlayın → başlatmayı onaylayın. Genellikle cüzdanda **birden fazla** işlemi onaylamanız gerekir; eksik imza başarısızlığa yol açar.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-amm-amounts.png" alt=""><figcaption></figcaption></figure>

4. AMM / havuz ID’sini kaydedin. Açılış zamanı gelmediyse arayüzde pozisyon bir süre görünmeyebilir.

### Resmi arayüzde likidite kaldırma

1. Raydium’daki "Likidite / Portfolio" bölümünde pozisyonunuzu bulun.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-portfolio-positions.png" alt=""><figcaption></figcaption></figure>

2. Kaldırma seçeneğini seçin, LP miktarını veya oranını girin (MAX tümü anlamına gelir) → cüzdanda onaylayın.

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-pool-position.png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solaux-raydium2-remove-liquidity.png" alt=""><figcaption></figcaption></figure>

GTokenTool’un [Likidite kaldırma](https://sol.gtokentool.com/zh-CN/liquidityManagement/remove) aracını da kullanabilirsiniz (hizmet ücreti **0.005 SOL**).

## Sonuç ve önemli notlar

* Resmi arayüzde ara sıra takılma olması normaldir; uzun süre yanıt gelmezse sayfayı yenileyin, düğüm değiştirin veya GTokenTool’a geçin.
* Solana’da "havuzu kilitleme" için yaygın yöntem [LP yakma](../liquidity-management/burn-liquidity.md) veya [kilit oluşturma](../lock/create-lock.md) işlemidir; merkezi kilit platformlarındaki yaklaşım burada geçerli değildir.

## Sıkça sorulan sorular

### S: base token freeze authority enabled uyarısı alıyorum?

**C:** Önce dondurma yetkisinden vazgeçin, sonra havuz oluşturun.

### S: base lot size is zero uyarısı alıyorum?

**C:** Karşı taraf (quote) bakiyesi yetersiz veya miktar çok düşük; quote token miktarını artırın.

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
