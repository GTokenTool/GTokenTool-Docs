---
description: "Birleşik likidite oluşturma sayfasında Raydium AMM V4 seçin; OpenBook piyasası otomatik açılır ve likidite eklenir. Hizmet ücreti havuz başına 0.08 SOL."
---

# Raydium AMM likidite oluşturma (havuza ekleme) rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/liquidityManagement/CreatePool)** <!-- tool-cta -->

GTokenTool’un **likidite havuzu oluşturma** aracı, farklı platformlarda havuz açmayı tek sayfada toplar: cüzdanı bağlayın, havuz türü olarak “**AMM V4**” seçin, token çiftini ve miktarları (ya da fiyatı) girin, imzalayın; havuz zincire işlenir. Güncel giriş noktası [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) adresidir; bu sayfa yalnızca **AMM V4** akışını anlatır. Platformun hizmet ücreti **havuz başına 0.08 SOL**’dür (havuz açılırken bir kez alınır). Ayrıca zincir üstünde işlem platformunun havuz açma ücreti/hesap kirası ödenir: ana ağda karşı likiditenin dışında genellikle toplam **0.80 SOL** civarı bir bakiye ayırmak gerekir (otomatik piyasa açma dahil); test ağında Raydium’un havuz açma ücreti daha yüksek olduğu için bu tutar yaklaşık **1.65 SOL** olabilir. Raydium **AMM V4** (dokümanlarda sıkça AMM V2/V4/standart havuz olarak anılır; özünde aynı standart AMM türüdür).

## Video rehberi

{% embed url="https://youtu.be/N6rQNz1uoxw" %}

{% embed url="https://youtu.be/pGsl0PbSzCY" %}

## Önkoşullar

1. Bir Solana cüzdanı ([Phantom cüzdan kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) ve **Solana Mainnet** bağlantısı.
2. Cüzdanda **havuz başına 0.08 SOL** platform hizmet ücreti ile aşağıda açıklanan zincir üstü havuz açma masrafları için bakiye; ayrıca ağ ücreti için az miktarda SOL.
3. Havuza eklenecek **hedef token** (homojen SPL veya Token-2022; NFT ile havuz açılamaz) ve karşı token bakiyesi.
4. AMM V4, karşı likiditenin dışında yaklaşık **0.65 SOL** ayırmayı gerektirir (OpenBook/havuz hesabı kirası, platform ücreti ve Gas dahil); ana ağda toplam genellikle **0.80 SOL** civarındadır (eklediğiniz karşı token hariç). Geçerli olan sayfadaki tutardır.
5. Ağ bağlantınızın sorunsuz olması (gerekiyorsa VPN/hızlandırıcı kullanın).

## Adımlar

### 1. Likidite oluşturma sayfasını açın ve cüzdanı bağlayın

Sayfayı açın: [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

Sağ üstte dilin Türkçe, ağın **Solana Mainnet** olduğunu doğrulayın ve “Connect” ile tokenları elinde tutan cüzdanı bağlayın.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-amm-v4.png" alt="CreatePool AMM V4 boş ekranı"><figcaption><p>Likidite havuzu oluşturma · Raydium AMM V4 (ücret: havuz açılışı başına 0.08 SOL)</p></figcaption></figure>

### 2. Havuz türü olarak “AMM V4” seçin

Sayfanın üstündeki havuz türü seçeneklerinden **AMM V4**’ü işaretleyin. Farklı seçenekler farklı DEX / havuz sözleşmelerine karşılık gelir; pozisyonlar birbiri arasında geçerli değildir.

AMM V4 havuz açma sırasında **OpenBook piyasasını otomatik oluşturur**; ayrıca piyasa oluşturmanız veya Market ID girmeniz gerekmez.

### 3. Token çiftini seçin ve parametreleri girin

* **Baz token miktarı**: hedef token miktarı, bakiyeyi aşmasın
* **Karşı token miktarı**: SOL/USDC gibi fiyatlama tarafındaki miktar, bakiyeyi aşmasın
* **Başlangıç fiyatı**: iki tarafın miktar oranından otomatik hesaplanır; imzadan önce mutlaka kontrol edin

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

### S: Raydium AMM, Token-2022’yi destekliyor mu?

**C:** Geleneksel AMM V4 ağırlıklı olarak standart SPL için tasarlanmıştır; Token-2022 için öncelikle **CPMM** veya destekleyen başka bir havuz türü seçin.

### S: Başlangıç likiditesi çok düşük olursa ne olur?

**C:** Karşı taraf çok düşükse Raydium işlemi reddedebilir (örneğin 0x39 hatası); iki tarafın miktarını ya da en azından fiyatlama tarafını artırın.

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
