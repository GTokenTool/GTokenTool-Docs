---
description: "Kira geri alma sayfasının “toplu cüzdan içe aktarma” modunda hesapları toplu kapatıp kirayı geri alın; hizmet ücreti %5."
---

# Solana toplu kira geri alma rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/walletManagement/rentRecovery?mode=batch)** <!-- tool-cta -->

Toplu kira geri alma ile “Mevcut cüzdan” kira geri alma **aynı aracın** farklı sekmeleridir. Toplu giriş bağlantısını açtığınızda şu adrese yönlendirilirsiniz:

[https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery?mode=batch)

(`/walletManagement/batchRentRecovery` de yukarıdaki adrese yönlendirir.)

Bu modda birden çok cüzdanın özel anahtarını içe aktarıp atıl hesapları tek seferde tarayabilir ve kapatabilirsiniz. Hizmet ücreti yine geri alınan tutarın **%5**’idir. Sayfadaki bilgiye göre her adres için yaklaşık **0.00001 GAS** gerekir ve geri alma için bakiye **0.001 SOL**’den büyük olmalıdır; **ödemeyi karşılayan (sponsor) cüzdan kullanmanız önerilir**, GAS’ı bu cüzdan öder. **USDC geri alınmaz.**

## Video rehberi

{% embed url="https://youtu.be/gRyFP1W362k" %}

## Önkoşullar

1. Bağlanmak ve (isteğe bağlı) Gas sponsorluğu yapmak için bir Solana cüzdanı ([Phantom cüzdan kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Geri alınacak cüzdanların özel anahtar listesi (her satıra bir tane) veya yüklenebilir dosya.
3. Sponsor cüzdanda ya da her geri alınacak cüzdanda yeterli SOL (sponsor kullanımı önerilir).
4. Ağ olarak **Solana Mainnet** seçilmelidir. Ekran görüntülerinde cüzdan gerçekten bağlı olmayabilir; işlem yaparken ana ağı seçin.

## Adımlar

### 1. Toplu modu açın

Açın: [https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/batchRentRecovery)

“Toplu cüzdan içe aktarma” sekmesinde olduğunuzu doğrulayın; başlık hâlâ “Hesap kapatma – Solana kirasını geri alma”dır, alt metin ise atıl hesapları toplu kapatıp kirayı geri almayı anlatır.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-top.png" alt="Toplu kira geri alma formu"><figcaption><p>Toplu cüzdan içe aktarma: hizmet ücreti, cüzdanları içe aktarma ve tüm hesapları kapatma</p></figcaption></figure>

[Kira geri alma](rent-withdrawal.md) sayfasından sekmeyi değiştirerek de buraya gelebilirsiniz.

### 2. Cüzdanları içe aktarın

“Cüzdan içe aktar”a tıklayıp “Yerel cüzdan asistanı” veya “Elle cüzdan içe aktarma”yı seçin. Elle içe aktarmada özel anahtarları satır satır yapıştırın ya da dosya yükleyin; sistem yinelenenleri ayıklar. “Aynı anda yerel cüzdan asistanına kaydet” seçeneğini işaretleyebilirsiniz.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-import-modal.png" alt="Toplu içe aktarma penceresi"><figcaption><p>Cüzdan içe aktarma penceresi (her satıra bir özel anahtar)</p></figcaption></figure>

{% hint style="warning" %}
Özel anahtarlar yalnızca yerelde imzalanır. Özel anahtar kullanan işlevlerden sonra cüzdanınızı değiştirmeniz önerilir; zahmetli diye güvenlikten vazgeçmeyin.
{% endhint %}

İçe aktarma sonrası şunları görürsünüz: cüzdan adresi, toplam hesap sayısı, boş hesaplar, geri alınabilir SOL, durum ve bakiye. “Cüzdanı yenile” ile yeniden tarayabilirsiniz.

### 3. Kapatma kapsamını seçin

Varsayılan olarak yalnızca boş hesaplar işlenir. “Tüm hesapları kapat” seçeneğini açarsanız taranan tüm hesaplar kapatılır — **boş olmayan hesaplarda önce içindeki tokenlar yakılır**, yalnızca boş hesaplar değil. Açmadan önce değerli bir şey olmadığından emin olun.

### 4. Gas sponsorluğu ve alıcı adres (önerilir)

“Gas sponsorluğu (önerilir)” seçeneğini açın ve bakiyesi yeterli bir cüzdanla her adres için gereken GAS’ı ödeyin.

“Alıcı adres” ile geri alınan SOL’u belirli bir adrese yönlendirebilirsiniz; boş bırakırsanız ilgili hesaba döner. “Mevcut cüzdan” seçeneği de kullanılabilir.

### 5. Geri almayı onaylayın

Özeti kontrol edip (toplam hesap sayısı, geri alınabilir SOL, seçili adet vb.) “Geri al”a tıklayın ve imzayı tamamlayın. Bittikten sonra “Cüzdanı yenile” ile durumu kontrol edin.

<figure><img src="../../.gitbook/assets/en-solwal-bulk-list.png" alt="Toplu cüzdan listesi"><figcaption><p>Cüzdan listesi: adres, hesap sayısı, geri alınabilir SOL ve durum</p></figcaption></figure>

{% hint style="danger" %}
1. Boş olmayan hesapları kapatmak token/NFT yakar ve geri alınamaz.
2. Geri alınan tutar hesaptaki token miktarıyla ilgili değildir; yalnızca kapatılan hesaptan dönen kiraya bağlıdır.
3. Tahmini tutar ile gerçek tutar biraz farklı olabilir.
4. Her adres için yaklaşık 0.00001 GAS gerekir, bakiye 0.001 SOL’den büyük olmalıdır; sponsor kullanımı önerilir.
5. USDC geri alınmaz.
{% endhint %}

## Sonuç ve önemli notlar

* Durum güncelleniyor ve SOL (özgün adrese veya belirttiğiniz alıcı adrese) ulaşıyorsa işlemi [Solscan](https://solscan.io) üzerinde kontrol edebilirsiniz.
* Hizmet ücreti %5’tir; kesin tutar için sayfadaki “Ücret” satırı geçerlidir.
* “Mevcut cüzdan” moduyla aynı hesap kapatma mantığını kullanır; farkı birden çok özel anahtarı toplu işleyebilmesidir.

## Sıkça sorulan sorular

### S: Kirayı tek bir adreste toplayabilir miyim?

**C:** Evet. “Alıcı adres” alanını doldurmanız yeterli; boş bırakırsanız kira ilgili hesaplara döner.

### S: İçe aktarılan cüzdanda SOL yoksa yine geri alınabilir mi?

**C:** Evet, Gas sponsorluğunu açıp ağ ücretini sponsor cüzdan öderse alınabilir. Sponsor cüzdanın bakiyesinin yeterli olduğundan emin olun.

### S: “Mevcut cüzdan” kira geri almadan farkı ne?

**C:** Aynı sayfanın iki sekmesidir. Mevcut cüzdan bağlı cüzdanı işler; toplu mod birden çok özel anahtarı tek seferde işler.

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
