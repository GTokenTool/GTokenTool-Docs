---
description: "Birleşik likidite oluşturma sayfasında Raydium CPMM seçin; OpenBook gerekmez, Token-2022 desteklenir. Hizmet ücreti havuz başına 0.08 SOL."
---

# Raydium CPMM likidite oluşturma (havuza ekleme) rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/liquidityManagement/CreatePool)** <!-- tool-cta -->

GTokenTool’un **likidite havuzu oluşturma** aracı, farklı platformlarda havuz açmayı tek sayfada toplar: cüzdanı bağlayın, havuz türü olarak “**CPMM**” seçin, token çiftini ve miktarları (ya da fiyatı) girin, imzalayın; havuz zincire işlenir. Güncel giriş noktası [CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool) adresidir; bu sayfa yalnızca **CPMM** akışını anlatır. Platformun hizmet ücreti **havuz başına 0.08 SOL**’dür (havuz açılırken bir kez alınır). Ayrıca zincir üstünde işlem platformunun havuz açma ücreti/hesap kirası ödenir: zincir üstü havuz açma maliyeti yaklaşık **0.26–0.28 SOL** düzeyindedir (ağ ücreti hariç); geçerli olan sayfadaki tutardır. Raydium **CPMM** (sabit çarpım, yeni standart havuz). Sayfadaki açıklamaya göre yeni CPMM oluştururken Raydium resmi taraf yaklaşık **0.2 SOL** düzeyinde ücret alır (zincir üstü hesaplar ve GAS dahil; geçerli olan sayfadaki bilgidir).

## Video rehberi

{% embed url="https://youtu.be/LuwCsEjAEJg" %}

## Önkoşullar

1. Bir Solana cüzdanı ([Phantom cüzdan kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) ve **Solana Mainnet** bağlantısı.
2. Cüzdanda **havuz başına 0.08 SOL** platform hizmet ücreti ile aşağıda açıklanan zincir üstü havuz açma masrafları için bakiye; ayrıca ağ ücreti için az miktarda SOL.
3. Havuza eklenecek **hedef token** (homojen SPL veya Token-2022; NFT ile havuz açılamaz) ve karşı token bakiyesi.
4. 0.08 SOL platform ücretinin yanı sıra CPMM’nin zincir üstü havuz açma ücreti yaklaşık **0.26–0.28 SOL**’dür (sayfa ayrıca resmi tarafın yaklaşık 0.2 SOL düzeyinde olduğunu belirtir); bakiyeyi gönderme öncesi gösterilen tutara göre ayırın.
5. Ağ bağlantınızın sorunsuz olması (gerekiyorsa VPN/hızlandırıcı kullanın).

## Adımlar

### 1. Likidite oluşturma sayfasını açın ve cüzdanı bağlayın

Sayfayı açın: [https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool](https://sol.gtokentool.com/zh-CN/liquidityManagement/CreatePool)

Sağ üstte dilin Türkçe, ağın **Solana Mainnet** olduğunu doğrulayın ve “Connect” ile tokenları elinde tutan cüzdanı bağlayın.

<figure><img src="../../.gitbook/assets/en-solliq-createpool-cpmm.png" alt="CreatePool CPMM boş ekranı"><figcaption><p>Likidite havuzu oluşturma · Raydium CPMM (ücret: havuz açılışı başına 0.08 SOL)</p></figcaption></figure>

### 2. Havuz türü olarak “CPMM” seçin

Sayfanın üstündeki havuz türü seçeneklerinden **CPMM**’i işaretleyin. Farklı seçenekler farklı DEX / havuz sözleşmelerine karşılık gelir; pozisyonlar birbiri arasında geçerli değildir.

CPMM OpenBook piyasa ID’si **gerektirmez**; ücret genellikle piyasayı elle açmanız gereken eski yöntemden düşüktür ve Token-2022 için daha uygundur.

### 3. Token çiftini seçin ve parametreleri girin

* **Baz token miktarı**: hedef token miktarı
* **Karşı token miktarı**: SOL gibi fiyatlama tarafındaki miktar
* **Başlangıç fiyatı**: miktar oranından otomatik hesaplanır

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

