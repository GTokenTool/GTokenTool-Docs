---
description: "Cüzdandaki seçili tokenları tek tıkla SOL’a satın; hizmet ücreti satıştan gelen SOL’un %1’i."
---

# Solana tek tıkla pozisyon kapatma rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/walletManagement/swapWalletAllToken)** <!-- tool-cta -->

GTokenTool’un **tek tıkla pozisyon kapatma** aracı cüzdanınızdaki varlıkları tarar, işaretlediklerinizi SOL’a satar. **Cüzdan** (bağlı cüzdan) ve **özel anahtar** olmak üzere iki kaynak destekler; “≥ $ tutarındakileri otomatik seç” ile dolar değerine göre toplu seçim yapabilirsiniz.

Platform hizmet ücreti: her satıştan gelen SOL üzerinden **%1**, işlemle birlikte kesilir; **takas başarısız olursa ücret alınmaz**. Yerel SOL cüzdanda kalır; SPL ve Token-2022 desteklenir. Pozisyon kapatma boş token hesaplarını **otomatik kapatmaz** (her biri yaklaşık 0.00204 SOL kira tutar; ayrıca [kira geri alma](rent-withdrawal.md) yapmanız gerekir).

## Önkoşullar

1. Bir Solana cüzdanı ([Phantom cüzdan kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) veya pozisyonu kapatılacak cüzdanın özel anahtarı.
2. Cüzdanda ağ ücreti ve hizmet ücretini karşılayacak yeterli SOL.
3. Satacağınız tokenların likiditesi olduğunu doğrulayın; likidite yoksa takas başarısız olabilir.
4. Ağ olarak **Solana Mainnet** seçilmelidir. Ekran görüntülerinde “Connect” görünse de cüzdan bağlı olmayabilir; gerçek işlemde cüzdanı bağlayın ve ana ağı seçin.

## Adımlar

### 1. Pozisyon kapatmayı açın ve kaynağı seçin

Sayfayı açın: [https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken](https://sol.gtokentool.com/zh-CN/walletManagement/swapWalletAllToken)

Varsayılan “Cüzdan” modudur: cüzdanı bağlayıp “Listeyi yenile”ye tıklayın.

<figure><img src="../../.gitbook/assets/en-solwal-swap-source.png" alt="Pozisyon kapatma: cüzdan modu"><figcaption><p>Kaynak cüzdan: cüzdan / özel anahtar olmak üzere iki mod</p></figcaption></figure>

“Özel anahtar” modunu kullanacaksanız özel anahtarı istemde belirtilen şekilde içe aktarın (güvenmediğiniz bir ortamda işlem yapmayın).

<figure><img src="../../.gitbook/assets/en-solwal-swap-private-key.png" alt="Pozisyon kapatma: özel anahtar modu"><figcaption><p>Özel anahtar modu: anahtarı içe aktardıktan sonra listeyi yenileyin</p></figcaption></figure>

### 2. Satılacak tokenları işaretleyin

Liste token kısaltmasını, adresi, değeri ve bakiyeyi gösterir. Elle işaretleyebilir veya “≥ $ tutarındakileri otomatik seç” değerini girip “Seç”e tıklayabilirsiniz (örneklerde genellikle 1 kullanılır, ihtiyacınıza göre değiştirin). Sayfa seçili token sayısını, seçili değeri ve cüzdanın toplam değerini özetler.

<figure><img src="../../.gitbook/assets/en-solwal-swap-list.png" alt="Token listesi ve otomatik seçim"><figcaption><p>Token listesi, otomatik seçim eşiği ve özet</p></figcaption></figure>

{% hint style="warning" %}
Pozisyon kapatmak satış demektir; kayma (slippage) ve işlemin başarısız olması mümkündür. Listeyi doğruladıktan sonra gönderin; büyük tutarlarda önce küçük bir deneme yapın.
{% endhint %}

### 3. Onaylayın ve imzalayın

Ücret satırını (**Ücret: 1%**) kontrol ettikten sonra işlemi başlatın ve cüzdanınızda onaylayın. Başarısız takaslarda platform hizmet ücreti alınmaz, ancak ağ ücreti yine oluşmuş olabilir.

<figure><img src="../../.gitbook/assets/en-solwal-swap-submit.png" alt="Onay ve ücret satırı"><figcaption><p>Özet ve ücret satırı: Connect sonrası imzalayıp gönderin</p></figcaption></figure>

## Sonuç ve önemli notlar

* Sayfa başarı gösteriyor ve SOL bakiyesi artıyorsa işlemi [Solscan](https://solscan.io) üzerinde kontrol edebilirsiniz.
* Hizmet ücreti, satıştan gelen SOL’un %1’idir.
* Boş hesaplar otomatik kapatılmaz; gerektiğinde kira geri alma aracını kullanın.

## Sıkça sorulan sorular

### S: Tüm tokenlar zorla satılır mı?

**C:** Hayır. Yalnızca işaretlediğiniz tokenlar satılır; değer eşiğiyle toplu seçim yapabilirsiniz.

### S: Neden bir miktar SOL bırakmalıyım?

**C:** Ağ ücretini ve %1 hizmet ücretini ödemek için. Bakiye çok düşükse işlem gönderilemeyebilir.

### S: Liste boşsa ne yapmalıyım?

**C:** “Listeyi yenile”ye tıklayın. Hâlâ boşsa varlık olmayabilir, düğüm gecikmesi olabilir veya tokenlar şu anda işlem görmüyor olabilir.

### S: İşlem başarısız olursa hizmet ücreti kesilir mi?

**C:** Takas başarısızsa platform hizmet ücreti alınmaz; zincir üstü Gas yine oluşabilir.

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
