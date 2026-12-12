---
description: "Birleşik likidite oluşturma sayfasında PumpSwap ile havuz açın; hizmet ücreti havuz başına 0.08 SOL, zincir üstü maliyet yaklaşık 0.01 SOL."
---

# PumpSwap likidite oluşturma ve alım rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/liquidityManagement/CreatePool)** <!-- tool-cta -->

GTokenTool’un **likidite havuzu oluşturma** aracı, farklı platformlarda havuz açmayı tek sayfada toplar: cüzdanı bağlayın, platform sekmesinde “**PumpSwap**” seçin, token çiftini ve miktarları (ya da fiyatı) girin, imzalayın; havuz zincire işlenir. Güncel giriş noktası [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) adresidir; bu sayfa yalnızca **PumpSwap** akışını anlatır. Platformun hizmet ücreti **havuz başına 0.08 SOL**’dür (havuz açılırken bir kez alınır). Ayrıca zincir üstünde işlem platformunun havuz açma ücreti/hesap kirası ödenir: yaklaşık **0.01 SOL** düzeyinde zincir üstü maliyet + ağ ücreti. **PumpSwap** havuzu. Havuz açıldıktan sonra PumpSwap LP’lerinizi kaldırma/yakma/toplu kaldırma araçlarıyla yönetebilirsiniz.

## Önkoşullar

1. Bir Solana cüzdanı ([Phantom cüzdan kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) ve **Solana Mainnet** bağlantısı.
2. Cüzdanda **havuz başına 0.08 SOL** platform hizmet ücreti ile aşağıda açıklanan zincir üstü havuz açma masrafları için bakiye; ayrıca ağ ücreti için az miktarda SOL.
3. Havuza eklenecek **hedef token** (homojen SPL veya Token-2022; NFT ile havuz açılamaz) ve karşı token bakiyesi.
4. PumpSwap’in zincir üstü havuz açma ücreti yaklaşık **0.01 SOL** düzeyindedir; buna platformun **0.08 SOL** ücreti ve ağ ücreti eklenir.
5. Ağ bağlantınızın sorunsuz olması (gerekiyorsa VPN/hızlandırıcı kullanın).

## Adımlar

### 1. Likidite oluşturma sayfasını açın ve cüzdanı bağlayın

Sayfayı açın: [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

Sağ üstte dilin Türkçe, ağın **Solana Mainnet** olduğunu doğrulayın ve “Connect” ile tokenları elinde tutan cüzdanı bağlayın.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-pumpswap.png" alt="CreatePool PumpSwap boş ekranı"><figcaption><p>Likidite havuzu oluşturma · PumpSwap (ücret: havuz açılışı başına 0.08 SOL)</p></figcaption></figure>

### 2. Platform sekmesinde “PumpSwap” seçin

Sayfanın üstündeki havuz türü seçeneklerinden **PumpSwap** platformunu işaretleyin (güncel arayüzde ayrı bir platform sekmesidir, “AMM PumpSwap” gibi bir ifade yoktur). Farklı platformlar farklı DEX / havuz sözleşmelerine karşılık gelir; pozisyonlar birbiri arasında geçerli değildir.

Sayfadaki alanlara baz token ve karşı token miktarlarını girin; havuz açıldıktan sonra havuz ve LP bilgilerini kaydedin. Eski dokümanlarda geçen “oluştur ve satın al” birleşik işlevi için güncel CreatePool ekranındaki gerçek düğme ve seçenekler geçerlidir (cüzdan bağlı değilken özel anahtar girmeyin).

### 3. Token çiftini seçin ve parametreleri girin

* **Baz token miktarı**: hedef token miktarı
* **Karşı token miktarı**: fiyatlama tarafındaki miktar
* **Başlangıç fiyatı**: miktar oranından oluşur, imzadan önce kontrol edin

### 4. Ücreti kontrol edip oluşturun ve imzalayın

Sayfanın ücret satırında platform hizmet ücreti (**havuz başına 0.08 SOL**) görünür. Başlangıç fiyatı ve miktarların doğru olduğunu doğruladıktan sonra oluştur/onayla düğmesine tıklayın ve cüzdanınızda imzalayın.

{% hint style="warning" %}
Havuz açıldığı anda işlem görebilen bir havuz oluşur. İlk denemede yalnızca kaybetmeyi göze alabileceğiniz tutarları kullanın; Token-2022 platformun desteklemediği bir uzantı taşıyorsa sayfa imzadan önce işlemi durdurur.
{% endhint %}

\### 5. Havuz bilgilerini kaydedin

Oluşturma başarılı olduktan sonra **havuz adresini** ve işlem imzasını kaydedin, cüzdanınıza LP tokenı veya pozisyon NFT’sinin geldiğini doğrulayın; ardından likidite eklemeyi veya kilitleme/yakma işlemlerini düşünebilirsiniz.

## Sonuç ve önemli notlar

* Platform hizmet ücreti **havuz başına 0.08 SOL**; ayrıca zincir üstü havuz açma ücreti ve ağ ücreti ödenir.
* Havuz açmak kalıcı kilit değildir: sonradan [likidite kaldırma](remove-liquidity.md) ile çekebilirsiniz. Likiditenin “çekilemez” olduğunu kanıtlamak için [likidite yakma](burn-liquidity.md) veya [kilit oluşturma](../lock/create-lock.md) kullanın.
* A platformunda açılan pozisyon, B platformunun girişinde görünmez.

## Sıkça sorulan sorular

### S: Likidite havuzu oluşturmak ne kadar tutar?

**C:** Platform **havuz başına 0.08 SOL** hizmet ücretini bir kez alır. Buna seçtiğiniz DEX’in zincir üstü havuz açma ücreti/kirası ve ağ ücreti eklenir; ayrıntılar için bu sayfadaki “Önkoşullar” bölümüne ve çevrimiçi açıklamalara bakın.

### S: Token-2022 destekleniyor mu?

**C:** Homojen SPL ve Token-2022 desteklenir, ancak işlem platformları yalnızca beyaz listedeki uzantıları kabul eder; desteklenmeyen uzantılar havuz açılmadan önce reddedilir. NFT’ler (ondalık 0, toplam arz 1) ile havuz açılamaz.

### S: Önce bir OpenBook piyasa ID’si oluşturmam gerekir mi?

**C:** **AMM V4** seçildiğinde havuz açma akışı bunu otomatik oluşturur; önceden Market ID girmeniz gerekmez. CPMM / CLMM / DLMM / DAMM V2 / PumpSwap / Orca OpenBook piyasası kullanmaz.

### S: Havuz açmak tokenları kalıcı olarak kilitler mi?

**C:** Hayır. LP veya pozisyon NFT’si alırsınız ve sonradan likiditeyi kaldırabilirsiniz. Geri çekmeyi yalnızca LP yakmak veya kilitleme araçlarını kullanmak kısıtlar.

### S: PumpSwap havuzunu toplu nasıl çekerim?

**C:** [Toplu likidite kaldırma](batch-remove-liquidity.md) aracını kullanın; pozisyon başına 0.001 SOL.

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
