---
description: "Mevcut veya içe aktarılmış cüzdandaki tokenları hedef adrese taşıyın; hizmet ücreti yaklaşık 0.001 SOL/cüzdan."
---

# Solana varlık taşıma rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/walletManagement/migrateAssets)** <!-- tool-cta -->

GTokenTool’un **cüzdan varlığı taşıma** aracı, kaynak cüzdandaki tokenları hedef alıcı adrese aktarır. **Tek cüzdan** (bağlı cüzdan) ve **çok cüzdan** (içe aktarıp toplu taşıma) modlarını destekler. Cüzdan değiştirmek, varlık toplamak veya riski ayırmak için uygundur.

Platform ücreti sayfada anlık olarak gösterilir: **yaklaşık 0.001 SOL / cüzdan** (yardım metninde dışa aktarılan her token hesabı için 0.001 SOL yazar; sayfa ise cüzdan başına 0.001 SOL üzerinden tahmin eder). Alıcıda ilgili token hesabı henüz yoksa gönderen her hesap için yaklaşık **0.00204 SOL** kira öder. Bu araç boş token hesaplarını **kapatmaz** ve kirayı **geri ödemez**.

## Önkoşullar

1. Bir Solana cüzdanı ([Phantom cüzdan kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Kaynak cüzdanda yeterli SOL: hizmet ücreti, ağ ücreti ve alıcıda yeni açılacak token hesaplarının kirası.
3. Doğru alıcı adres (birkaç kez kontrol edin; zincir üstü transfer geri alınamaz).
4. Ağ olarak **Solana Mainnet** seçilmelidir. Ekran görüntülerinde “Connect” görünse de cüzdan gerçekten bağlı olmayabilir; işlem yaparken cüzdanı bağlayın ve ana ağı seçin.

## Adımlar

### 1. Taşıma sayfasını açın ve cüzdanı bağlayın

Sayfayı açın: [https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets](https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets)

Sağ üstten **Solana Mainnet** seçin ve “Connect” ile cüzdanınızı bağlayın.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-source.png" alt="Tek cüzdanla varlık taşıma"><figcaption><p>Kaynak cüzdan: tek cüzdan / çok cüzdan</p></figcaption></figure>

### 2. Tek cüzdan: varlıkları işaretleyin ve alıcı adresi girin

Varsayılan “Tek cüzdan” modu bağlı cüzdanı tarar. “Listeyi yenile” ile yenileyebilir, “Tümünü seç” ile veya tek tek işaretleyebilirsiniz; gerekirse “SOL transferini dahil et” seçeneğini açın.

“Alıcı adresi girin” alanına hedef adresi yazın. Alt bölümde seçili cüzdan sayısı, token sayısı ve tahmini ücret özetlenir.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-list.png" alt="Token listesi"><figcaption><p>Listeyi yenileme, varlık seçimi ve “SOL transferini dahil et”</p></figcaption></figure>

### 3. Çok cüzdan: içe aktarıp sonra taşıyın (isteğe bağlı)

“Çok cüzdan”a geçin ve “Cüzdan içe aktar”a tıklayın. Seçenekler:

* **Yerel cüzdan asistanı**
* **Elle cüzdan içe aktarma**

Elle içe aktarmada özel anahtarları satır satır yapıştırın veya dosya yükleyin; sistem yinelenenleri ayıklar. “Aynı anda yerel cüzdan asistanına kaydet” seçeneğini de işaretleyebilirsiniz.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-multi-wallet.png" alt="Çok cüzdan modu"><figcaption><p>Çok cüzdan modu: cüzdanları içe aktarıp toplu taşıma</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-menu.png" alt="Cüzdan içe aktarma menüsü"><figcaption><p>İçe aktarma menüsü: yerel cüzdan asistanı / elle cüzdan içe aktarma</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-modal.png" alt="Cüzdan içe aktarma penceresi"><figcaption><p>Elle içe aktarma: her satıra bir özel anahtar, dosya da yüklenebilir</p></figcaption></figure>

{% hint style="warning" %}
Özel anahtarlar yalnızca yerelde imzalama için kullanılır. Özel anahtar içeren işlemleri bitirdikten sonra cüzdanınızı değiştirmeniz önerilir; özel anahtarı güvenmediğiniz bir ortama asla yapıştırmayın.
{% endhint %}

### 4. Ücreti kontrol edin ve taşımayı onaylayın

Alıcı adresin ve seçili varlıkların doğru olduğunu doğruladıktan sonra taşıma düğmesine tıklayın ve cüzdanınızda imzayı onaylayın. Gerçek ağ ücreti biraz değişebilir; geçerli olan zincir üstü sonuçtur.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-receive.png" alt="Alıcı adres ve ücret"><figcaption><p>Alıcı adres, özet ve ücret; Connect sonrası imzalama</p></figcaption></figure>

## Sonuç ve önemli notlar

* Hedef adreste ilgili varlıklar [Solscan](https://solscan.io) üzerinde görünüyorsa taşıma başarılıdır.
* Ücret için sayfanın altındaki bilgi satırı geçerlidir (cüzdan başına yaklaşık 0.001 SOL; alıcıda yeni açılan ATA başına yaklaşık 0.00204 SOL, gönderen tarafından ödenir).
* Taşıma yalnızca varlıkları aktarır; token sözleşmesinin yetkilerini değiştirmez. Boş hesapları kapatmaz ve kira iadesi yapmaz. Kira geri almak istiyorsanız [kira geri alma](rent-withdrawal.md) aracını kullanın.

## Sıkça sorulan sorular

### S: Taşıma token yetkilerini veya airdrop haklarını etkiler mi?

**C:** Genellikle etkilemez. Sadece varlıklarınız yeni adrese geçer; sözleşme ve yetki ayarları değişmez. Tokenları yakmadığınız veya satmadığınız sürece haklar adresle birlikte hareket eder.

### S: Tahmini ücret neden gerçekle uyuşmuyor?

**C:** Alıcıda ilgili token hesabı yoksa ek kira ödenir; ağ ücreti de dalgalanır. Geçerli olan, işlem çalıştıktan sonraki sonuçtur.

### S: Bu arada boş hesapları kapatıp kirayı geri alabilir miyim?

**C:** Bu araç boş hesapları kapatmaz. Bunun için kira geri alma sayfasını kullanın.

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
