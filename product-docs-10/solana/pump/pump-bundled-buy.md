---
description: "Birden fazla içe aktarılan cüzdanla pump.fun tokenını aynı Jito Bundle’da satın alın."
---

# Pump tek tıkla alım rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/pump/pumpBuy)** <!-- tool-cta -->

“İçe aktarılan cüzdanlarla toplu alım”, birden fazla cüzdanın yönlendirme üzerinden aynı Jito Bundle’da birlikte alım yapmasını destekler. Sayfadaki tanıtım şunu yazıyor: Pump iç piyasası ve PumpSwap’ta en fazla yaklaşık **10** cüzdan, Raydium’da yaklaşık **15**; hizmet ücreti **cüzdan başına 0.005 SOL** (abonelikte 0.001 SOL) ve Jito bahşişiyle birlikte **ilk içe aktarılan cüzdan** tarafından ödenir; kayma (slippage) 100% olarak sabittir.

## Video rehberi

{% embed url="https://youtu.be/XoTYUGJOiRI" %}

## Önkoşullar

1. Bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](../auxiliary-tutorial/phantom-wallet-installation.md)), ağ **Solana Mainnet**.
2. Alınacak token adresi ve alım için kullanılacak içe aktarılan cüzdanlar.
3. Sayfadaki kılavuza göre her cüzdanda şu kadar pay bırakın: satırdaki alım tutarı × 1.01 ve yaklaşık 0.007 SOL ağ ücreti (gas); ilk içe aktarılan cüzdan ayrıca toplam hizmet ücretini ve Jito bahşişini karşılamalı.
4. **Ücretler (sayfada o anda görünen değer geçerlidir)**: ücret **0.005 SOL**; bahşiş kademeleri varsayılan **0.0001** / hızlı **0.0003** / çok hızlı **0.0008** SOL.

## Adımlar

### 1. İçe aktarılan cüzdanlarla toplu alım sayfasını açın

Şunu açın: [https://sol.gtokentool.com/zh-CN/pump/pumpBuy](https://sol.gtokentool.com/zh-CN/pump/pumpBuy)

Sayfa başlığı “İçe aktarılan cüzdanlarla toplu alım”. **Connect** ile cüzdanı bağlayın.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-01-full.png" alt="İçe aktarılan cüzdanlarla toplu alım, bağlantı yokken tam sayfa"><figcaption><p>Bağlantı yokken tam sayfa: alınacak token, cüzdan listesi ve hızlandırma bahşişi</p></figcaption></figure>

### 2. Alınacak tokenı girin

“01 Alınacak token” bölümünde “lütfen token adresini seçin veya girin” metnine göre tokenı girin veya seçin.

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-02-token.png" alt="Alınacak token boş giriş"><figcaption><p>Alınacak token adresini seçin veya girin</p></figcaption></figure>

### 3. (İsteğe bağlı) Belirtilen adrese alım

“Alınacak tokenı belirtilen adrese gönder (isteğe bağlı)” alanının yer tutucu açıklaması: alınan TOKEN belirtilen adrese gönderilir, doldurulmazsa ilgili hesaba alınır. “Mevcut cüzdan” düğmesi kullanılabilir (sayfadaki yönlendirmeye göre).

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-03-recv-optional.png" alt="Belirtilen adrese alım, isteğe bağlı"><figcaption><p>İsteğe bağlı olarak alım adresi girilebilir; boş bırakılırsa ilgili içe aktarılan hesaba alınır</p></figcaption></figure>

### 4. Cüzdanları içe aktarıp alım miktarını girin

“02 Cüzdan listesi”nde “Cüzdanı içe aktar”a tıklayın. Boş durum ipucu: henüz içe aktarılmış cüzdan yok, eklemek için “Cüzdanı içe aktar”a tıklayın. Tablo sütunları: #, adres, SOL bakiyesi, alım miktarı, işlem. Toplam bölümü adres sayısını, SOL bakiyesini ve toplam alım miktarını gösterir.

{% hint style="warning" %}
Özel anahtarlar yalnızca yerel imzalama için kullanılır. Özel anahtarları başkalarına göndermeyin. İçe aktardıktan sonra “Cüzdanları yenile” ile bakiyeyi kontrol edip her satırın alım miktarını girebilirsiniz.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-04-wallets-empty.png" alt="Toplu alım cüzdan listesi boş durumu"><figcaption><p>Cüzdanları içe aktardıktan sonra her satırın alım miktarını girin; içe aktarılmadığında liste boştur</p></figcaption></figure>

### 5. Bahşişi ayarlayıp gönderin

“03 Hızlandırma bahşişi”nde varsayılan / hızlı / çok hızlı veya özel bahşiş seçin. Bağlantı yokken düğme **Connect** olur; bağlanıp toplam alım miktarını kontrol ettikten sonra sayfadaki düğmeye göre gönderin ve cüzdanda onaylayın. Kılavuza göre bundle zincire yazılmazsa hizmet ücreti ve bahşiş doğmaz (bu rehber başarılı hash ekran görüntüsü içermez).

<figure><img src="../../.gitbook/assets/en-solpump-pump-buy-05-tip-fee.png" alt="Hızlandırma bahşişi ve ücret 0.005 SOL"><figcaption><p>Bahşiş kademesini seçin; ücret 0.005 SOL olarak görünür</p></figcaption></figure>

## Sonuç ve önemli notlar

* Tüm alım emirleri tek bir Jito Bundle olarak gönderilir: ya hepsi ya hiçbiri.
* İlk içe aktarılan cüzdan hizmet ücreti × cüzdan sayısını, Jito bahşişini ve alım adresi girildiğinde oluşabilecek token hesabı kirasını karşılamalıdır.
* Cüzdanların alım tutarları farklı olabilir; boş satır varsa genellikle gönderim yapılamaz.
* Sayfa tokenın hâlâ birleşik eğride mi yoksa PumpSwap’a geçmiş mi olduğunu otomatik belirler; taşınma sürecindeki tokenlar alınamayabilir.

## Sıkça sorulan sorular (SSS)

### Q: Her cüzdan ne kadar SOL hazırlamalı?

**A:** Sayfadaki kılavuz: en az satırdaki tutar × 1.01 ve üzerine 0.007 SOL gas. İlk içe aktarılan cüzdan ayrıca hizmet ücretini ve Jito bahşişini öder.

### Q: Tüm cüzdanların alım tutarı aynı olmak zorunda mı?

**A:** Hayır. Her içe aktarılan adresin ayrı bir alım miktarı alanı vardır.

### Q: En fazla kaç cüzdan destekleniyor?

**A:** Tanıtım ve kılavuz: Pump iç piyasası ve PumpSwap 10; Raydium 15. Sayfadaki güncel açıklama geçerlidir.

### Q: Bundle başarısız olursa hizmet ücreti ve bahşiş kesilir mi?

**A:** Sayfadaki açıklamaya göre hizmet ücreti ve bahşiş paketlenen işlemin içindedir; bundle zincire yazılmazsa kesilmez, yalnızca gerçekten zincire yazılan işlemler kendi ağ ücretlerini öder.

## GTokenTool’a bağlanın <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeleri takip edin](https://x.com/gtokentool)
* **Resmi belgeler**: [GitBook belgelerini görüntüleyin](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberleri**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu önceden haber vermeden, dilediği zaman ve tamamen kendi takdirine bağlı olarak değiştirme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük dalgalanmalar gösterir; sanal varlıklarda işlem yapmak yüksek risk taşır. **Lütfen dikkatli yatırım yapın.**
