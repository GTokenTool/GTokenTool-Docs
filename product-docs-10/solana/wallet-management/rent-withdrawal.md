---
description: "Mevcut cüzdanın token hesaplarını kapatarak kirayı geri alın; hizmet ücreti geri alınan tutarın %5’i."
---

# Solana kira geri alma rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/walletManagement/rentRecovery)** <!-- tool-cta -->

Solana’da her token hesabı yaklaşık **0.00204 SOL** kira kilitler. GTokenTool’un **kira geri alma** aracı boş veya artık ihtiyaç duymadığınız token hesaplarını tarar, kapatır ve kirayı cüzdana iade eder. Token-2022 desteklenir. Sayfada “Mevcut cüzdan” ve “Toplu cüzdan içe aktarma” olmak üzere iki mod vardır; toplu kullanım için [toplu kira geri alma rehberine](rent-bulk-withdrawal.md) bakın.

Hizmet ücreti geri alınan tutarın **%5**’idir (hesap başına yaklaşık **0.0001 SOL**). Geri alma yapılabilmesi için cüzdan bakiyesi **0.001 SOL**’den büyük olmalıdır (ağ ücretini karşılamak için).

## Video rehberi

{% embed url="https://www.youtube.com/watch?v=uTVSuehvnR8" %}

## Önkoşullar

1. Bir Solana cüzdanı ([Phantom cüzdan kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Daha önce token almış, içinde boş veya kapatılabilir hesap bulunan bir cüzdan.
3. Ağ ücretini karşılayacak en az **0.001 SOL** bakiyesi olan cüzdan.
4. Ağ olarak **Solana Mainnet** seçilmelidir. Ekran görüntülerinde “Connect” görünse de cüzdan bağlı olmayabilir; gerçek işlemde cüzdanı bağlayın ve ana ağı seçin.

## Adımlar

### 1. Kira geri almayı açın ve cüzdanı bağlayın

Sayfayı açın: [https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery](https://sol.gtokentool.com/zh-CN/walletManagement/rentRecovery)

**Solana Mainnet** seçin ve “Connect”e tıklayın. Sayfa varsayılan olarak “Mevcut cüzdan” sekmesindedir.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-top.png" alt="Kira geri alma: mevcut cüzdan"><figcaption><p>Hesap kapatma – Solana kirasını geri alma (mevcut cüzdan)</p></figcaption></figure>

### 2. Güvenlik notlarını okuyun ve hesapları filtreleyin

Önce mutlaka “Güvenlik notları, bir kez okuyun” bölümünü açın:

1. Boş hesapların geri alınması genellikle hiçbir şeyi etkilemez; ilgili kirayı güvenle alabilirsiniz.
2. **Boş olmayan hesapların** geri alınmasında önce tokenlar veya NFT’ler yakılır, sonra hesap kapatılır; değeri olmadığından emin olun.
3. Geri alınan tutar hesabın kapanmasından gelir, hesaptaki token miktarıyla ilgisi yoktur (1 adet veya 100.000 adet tutmak kirayı değiştirmez).
4. Tahmini tutar gerçekleşen tutardan biraz farklı olabilir; geçerli olan işlem sonucudur.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-safety-notice.png" alt="Güvenlik notları"><figcaption><p>Güvenlik notları penceresi</p></figcaption></figure>

“Tümü / Boş hesaplar” filtresini kullanıp “Tümünü seç” ile veya tek tek işaretleyebilirsiniz. Boş hesapları da kapatmak için “Boş hesapları geri al” seçeneğini açın.

### 3. Onaylayın ve geri almayı imzalayın

“Tahmini geri alınacak” tutarı ve kapatılacak hesap sayısını kontrol ettikten sonra sayfadaki düğmeyle geri almayı başlatın ve cüzdanınızda onaylayın. Ücret satırında bu işlemin hizmet ücretinin %5 olduğu belirtilir.

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-list.png" alt="Token listesi ve boş hesapları geri alma"><figcaption><p>Token listesi ve “Boş hesapları geri al” anahtarı</p></figcaption></figure>

{% hint style="danger" %}
Boş olmayan bir hesap yakıldıktan sonra işlem geri alınamaz. Listede değerli token veya NFT kalmadığını bir kez daha doğrulayın.
{% endhint %}

### 4. Birden çok özel anahtar kullanacaksanız

“Toplu cüzdan içe aktarma” sekmesine geçin (URL `rentRecovery?mode=batch` olur); süreç için toplu rehbere bakın. [Toplu giriş](https://sol.gtokentool.com/zh-CN/batchRentRecovery) adresinden de girebilirsiniz (aynı sayfanın toplu moduna yönlendirir).

<figure><img src="../../.gitbook/assets/en-solwal-reclaim-batch-mode.png" alt="Toplu cüzdan içe aktarma sekmesi"><figcaption><p>Aynı sayfadaki “Toplu cüzdan içe aktarma” modu</p></figcaption></figure>

## Sonuç ve önemli notlar

* Sayfa geri almanın başarılı olduğunu bildiriyor ve cüzdan SOL bakiyesi artıyorsa işlemi [Solscan](https://solscan.io) üzerinde kontrol edebilirsiniz.
* Kapatılan her hesap için yaklaşık **0.00204 SOL** iade edilir; bunun yaklaşık %5’i hizmet ücretidir.
* USDC gibi kural setleri için toplu mod sayfasındaki bilgi geçerlidir; mevcut cüzdan modunda listelenen seçilebilir hesaplar esas alınır.

## Sıkça sorulan sorular

### S: Solana hesap kirası nedir?

**C:** Her token hesabının var olabilmesi için belirli miktarda SOL kilitlenir; hesap kapatıldığında bu kira iade edilir.

### S: Boş hesap ile boş olmayan hesap arasındaki fark nedir?

**C:** Boş hesabın bakiyesi 0’dır, kapatıldığında kira geri alınır. Boş olmayan hesapta önce bakiye yakılır, sonra hesap kapatılır; bu süreç geri alınamaz.

### S: Neden yetersiz bakiye uyarısı alıyorum?

**C:** Ağ ücretini ödemek için cüzdanda yaklaşık 0.001 SOL’den fazla bakiye gerekir. Önce az miktarda SOL gönderip tekrar deneyin.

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
