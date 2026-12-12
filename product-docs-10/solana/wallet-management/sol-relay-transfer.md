---
description: "Yerelde üretilen aktarma adresleri üzerinden birkaç sıçramayla SOL gönderin; hizmet ücreti 0.0001 SOL/aktarma adresi."
---

# SOL aktarma yoluyla transfer rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/walletManagement/relayTransfer)** <!-- tool-cta -->

GTokenTool’un **aktarma yoluyla transfer** aracı (platformda **toplu araçlar** modülünde yer alır) yerelde üretilen birden çok aktarma adresi üzerinden SOL’u ödeme cüzdanından birkaç sıçrama sonrasında nihai alıcı adrese ulaştırır. Doğrudan ilişkilendirmeyi azaltmak istediğiniz transfer yolları için uygundur.

Hizmet ücreti **0.0001 SOL / aktarma adresi**’dir. Ayrıca her sıçrama için yaklaşık **0.000005 SOL** temel ağ ücreti ve isteğe bağlı Jito bahşişi vardır (varsayılan 0.0001; hızlı 0.0003, çok hızlı 0.0008 veya özel değer seçilebilir). Alıcıya ulaşan tutar yaklaşık olarak şöyle hesaplanır: girilen tutar − hizmet ücreti × aktarma sayısı − sıçrama başına temel ücret − sıçrama başına Jito bahşişi.

## Önkoşullar

1. Bir Solana cüzdanı ([Phantom cüzdan kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) veya ödeme cüzdanının özel anahtarı.
2. Nihai alıcı adres (birkaç kez kontrol edin; bilinmeyen “son transferler” kayıtlarından kopyalamayın).
3. Ödeme cüzdanında yeterli SOL: transfer anaparası, hizmet ücreti, ağ ücreti ve Jito bahşişi.
4. Ağ olarak **Solana Mainnet** seçilmelidir. Ekran görüntülerinde cüzdan gerçekten bağlı olmayabilir; işlem yaparken ana ağı seçin.

## Adımlar

### 1. Aktarma yoluyla transferi açın ve ödeme kaynağını seçin

Sayfayı açın: [https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer](https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer)

Ödeme cüzdanı için “Cüzdan” veya “Özel anahtar” seçilebilir. Bağladıktan ya da içe aktardıktan sonra “Yenile”ye tıklayabilirsiniz.

<figure><img src="../../.gitbook/assets/en-solwal-relay-source.png" alt="Ödeme kaynağı"><figcaption><p>Ödeme kaynağı: cüzdan veya özel anahtar; sağda transfer yolu görünür</p></figcaption></figure>

### 2. Transfer tutarını, tekrar sayısını ve nihai alıcı adresi girin

* **Transfer tutarı**: örneğin varsayılan 0.1 SOL.
* **Nihai alıcı cüzdan**: varış adresini girin.
* **Transfer tekrarı**: hızlı seçenekler 10 / 50 / 100 / 200 / 500 veya özel değer (bu sayı aktarma adresi sayısıdır).

Alt bölümde tahmini GAS kaybı, tahmini hizmet ücreti ve tahmini ulaşan tutar gösterilir. Ulaşan tutarın yeterli olduğundan emin olun (çok küçükse işlem başarısız olabilir).

<figure><img src="../../.gitbook/assets/en-solwal-relay-params.png" alt="Transfer parametreleri"><figcaption><p>Transfer tutarı, nihai alıcı cüzdan ve transfer tekrarı</p></figcaption></figure>

### 3. Jito bahşişi ve işlem geri alma ayarları (isteğe bağlı)

Bahşiş için varsayılan 0.0001, hızlı 0.0003, çok hızlı 0.0008 veya özel değer seçilebilir. “İşlem geri alma” varsayılan olarak kapalıdır; açıldığında başarısız işlemde Gas alınmaz, ancak daha yüksek Jito paket bahşişi ödenir (sayfadaki bilgiye göre pratikte 0.0008 SOL ve üzeri), genellikle açılmaması önerilir.

<figure><img src="../../.gitbook/assets/en-solwal-relay-tip.png" alt="Gelişmiş ayarlar"><figcaption><p>İşlem geri alma ve bahşiş</p></figcaption></figure>

### 4. Aktarma cüzdanını üretin ve kurtarma ifadesini mutlaka kaydedin

“Aktarma cüzdanı oluştur”a tıklayın. Araç aktarma yolunu **yerelde** üretir.

{% hint style="danger" %}
Üretimden hemen sonra aktarma cüzdanının kurtarma ifadesini indirin veya çevrimdışı kaydedin. Kurtarma ifadesi özel anahtar gibidir. Kaydetmeden transfere devam ederseniz, olası bir kesintide fonlar aktarma adresinde sıkışabilir ve kurtarılması zorlaşır. Kesinti sonrası devam etmek için “Kurtarma ifadeniz var mı? Görevi sürdür” seçeneğini kullanabilirsiniz.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solwal-relay-generate.png" alt="Aktarma cüzdanı oluşturma"><figcaption><p>Aktarma cüzdanı oluşturma; kesilen transferi “Görevi sürdür” ile devam ettirebilirsiniz</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-relay-restore-modal.png" alt="Kesilen görevi sürdürme"><figcaption><p>Kesilen görevi sürdürme: 12/24 kelimeyi yapıştırın</p></figcaption></figure>

### 5. Yolu doğrulayın ve transferi başlatın

Yol şeması: başlangıç → N aktarma adresi → varış. Kurtarma ifadesinin kaydedildiğini ve alıcı adresin doğru olduğunu bir kez daha kontrol edip transferi başlatın ve cüzdanınızda imzalayın. Ücret satırı: **0.0001 SOL / adres**.

<figure><img src="../../.gitbook/assets/en-solwal-relay-path.png" alt="Transfer yolu ve ücret tahmini"><figcaption><p>Transfer yolu ve ücret tahmini</p></figcaption></figure>

{% hint style="info" %}
Bu araç yerelde çalışır. Aktarma kurtarma ifadesini çevrimdışı saklayın; platform sizin adınıza saklamaz.
{% endhint %}

## Sonuç ve önemli notlar

* Varış adresine tahmine yakın SOL ulaşıyor ve yolu [Solscan](https://solscan.io) üzerinde takip edebiliyorsanız işlem tamamlanmıştır.
* Gerçek ağ ücreti biraz değişebilir.
* Aktarma kurtarma ifadesini kaybedip görev kesilirse, transfere devam etmek veya sıkışan fonları kurtarmak mümkün olmayabilir.

## Sıkça sorulan sorular

### S: Normal transferden farkı ne?

**C:** Normal transfer doğrudan A’dan B’ye gider; aktarma yoluyla transferde yerelde üretilen birkaç aktarma adresinden geçerek varışa ulaşır.

### S: Her aktarma adresine önceden SOL göndermem gerekir mi?

**C:** Hayır. Araç yolu kendisi izler; ödeme cüzdanındaki bakiyenin tüm ücretleri ve anaparayı karşıladığından emin olun.

### S: Yol ortasında işlem başarısız olursa ne yapmalıyım?

**C:** Kurtarma ifadesini kaydettiyseniz “Kurtarma ifadeniz var mı? Görevi sürdür” ile devam edebilirsiniz. Kaydetmediyseniz risk çok yüksektir.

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
