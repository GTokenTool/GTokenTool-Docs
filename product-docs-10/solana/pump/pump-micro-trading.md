---
description: "İçe aktarılan cüzdanlarla pump.fun tokenına sürekli küçük alım emirleri gönderin; tutar aralığını, sırayı ve işlem aralığını kendiniz yönetin."
---

# Pump mikro hacim işlemleri rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/pump/pumpMicroTrade)** <!-- tool-cta -->

“Mikro işlem”, içe aktarılan cüzdanlarla seçilen tokena tekrar tekrar küçük alım emirleri gönderir. Tek işlem alım tutarı aralığını, uygulama aralığını, cüzdan sırasını ve işlem turu sayısının sınırlanıp sınırlanmayacağını ayarlayabilirsiniz. Pump ana sayfasında görünüp görünmemek platformun kurallarına bağlıdır; araç görünürlük sonucu garanti etmez. Çalışma süresince sayfayı açık tutun.

## Video rehberi

{% embed url="https://youtu.be/0AH0olcxezI" %}

## Önkoşullar

1. Bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](../auxiliary-tutorial/phantom-wallet-installation.md)), ağ **Solana Mainnet**.
2. Seçilen işlem platformunda hâlâ işlem gören bir token adresi (sayfadaki varsayılan platform **Pump**; açılır listede Raydium, PumpSwap, BonkFun gibi seçenekler de var).
3. İşlem için kullanılacak içe aktarılan cüzdanlar; her cüzdan kendi alım tutarını ve ağ ücretini hazırlamalı, hizmet ücretini ise işlem başına ödemeli.
4. **Ücretler (sayfada o anda görünen değer geçerlidir)**: **işlem başına 0.001 SOL**, o alımla birlikte kesilir ve işlemi yürüten cüzdan tarafından ödenir.

## Adımlar

### 1. Mikro işlem sayfasını açın

Şunu açın: [https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade](https://sol.gtokentool.com/zh-CN/pump/pumpMicroTrade)

Sayfa başlığı “Mikro işlem”. **Connect** ile cüzdanı bağlayın.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-01-full.png" alt="Mikro işlem, bağlantı yokken tam sayfa"><figcaption><p>Bağlantı yokken tam sayfa: işlem yapılacak token, cüzdan listesi, işlem ayarları ve boş yürütme günlüğü</p></figcaption></figure>

### 2. İşlem yapılacak tokenı ve platformu seçin

“01 İşlem tokenı” bölümünde “lütfen token adresini seçin veya girin” metnine göre tokenı girin ve işlem platformunu doğrulayın (ekran görüntüsünde **Pump**). Açılır seçenekler arasında Raydium, Pump, PumpSwap, BonkFun, BoopFun, Moonit, Meteora, Orca vb. bulunur. Token birleşik eğriden çıktıysa sayfa devam edemeyebilir; tokenın gerçekten bulunduğu platformu seçmeniz gerekir.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-02-token.png" alt="İşlem tokenı boş giriş ve platform"><figcaption><p>İşlem yapılacak token adresini girip işlem platformunu doğrulayın (örnekte Pump)</p></figcaption></figure>

### 3. İşlem cüzdanlarını içe aktarın

“02 Cüzdan listesi”nde “Cüzdanı içe aktar”a tıklayın. Boş durum ipucu: henüz içe aktarılmış cüzdan yok, eklemek için “Cüzdanı içe aktar”a tıklayın. Tablo sütunları: #, adres, SOL bakiyesi, işlem sayısı, işlem. Toplam bölümü adres sayısını, SOL bakiyesini ve GTOKENTOOL bakiyesini gösterir.

{% hint style="warning" %}
Özel anahtarları sohbete yapıştırmayın. İçe aktardıktan sonra yenileyerek bakiyeyi kontrol edebilirsiniz; bakiyesi tek işlem tutarı ile ayrılan ücretlerin altında kalan cüzdan atlanabilir.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-03-wallets-empty.png" alt="Mikro işlem cüzdan listesi boş durumu"><figcaption><p>İşlem için kullanılacak cüzdanları içe aktarın; içe aktarılmadığında liste boştur</p></figcaption></figure>

### 4. İşlem parametrelerini ayarlayın

“03 İşlem ayarları”nda şunları yapılandırın (görev henüz başlamamışken):

* **Tek işlem alım tutarı**: Aralık verilebilir (sayfadaki varsayılan örnek yaklaşık 0.01–0.02); ikisi aynıysa sabit tutar olur. “Rastgele” anahtarı açılıp kapatılabilir.
* **Uygulama aralığı (saniye)**
* **Cüzdan yürütme sırası**: “Sıralı” veya “Rastgele”
* **Madencilik ücreti ekle (Gas)**: “Varsayılan” veya “Hızlı” vb.
* **İşlem turu sayısı**: Kapalıysa elle durdurulana kadar sürekli çalışır; açıksa tur sayısı belirlenip otomatik durur.

Bağlantı yokken düğme **Connect** olur; bağlanıp cüzdanları işaretledikten sonra sayfadaki düğmeye göre başlatın. Ücret **işlem başına 0.001 SOL** olarak görünür. Parametreleri değiştirmek isterseniz önce durdurun, sonra yeniden başlatın.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-04-settings.png" alt="İşlem ayarları ve ücretler"><figcaption><p>Tek işlem alım tutarını, uygulama aralığını, cüzdan sırasını, gas ve tur sayısını ayarlayın; ücret işlem başına 0.001 SOL</p></figcaption></figure>

### 5. Yürütme günlüğünü görüntüleyin

“Yürütme günlüğü” çalışmadığında 0’dır. Boş tablo ipucu: her yürütme cüzdan, zaman ve işlem hash’iyle burada görünür. Bu rehber yalnızca boş günlüğü gösterir, gerçek hash ekran görüntüsü almaz.

<figure><img src="../../.gitbook/assets/en-solpump-pump-micro-05-log-empty.png" alt="Boş yürütme günlüğü"><figcaption><p>Başlamadan önce yürütme günlüğü boştur; başladıktan sonra her işlem için zaman, cüzdan ve hash görünür</p></figcaption></figure>

## Sonuç ve önemli notlar

* Her işlem gerçek zincir üstü alımdır; sayfayı kapatmak veya yenilemek döngüyü keser.
* Sayfa, yaklaşık 0.01 SOL’dan başlayan emirlerin Pump ana sayfasında gösterilme olasılığının daha yüksek olduğunu, ancak ana sayfaya çıkmanın garanti edilmediğini belirtir.
* Tek bir işlemin başarısız olması genellikle yalnızca o işlemi etkiler; döngü aralıktan sonra devam eder. Bakiyesi yetersiz cüzdanlar atlanabilir.
* Bu cüzdanları siz fonluyorsunuz; zincir üzerinde yine de bir grup olarak analiz edilebilirler.

## Sıkça sorulan sorular (SSS)

### Q: Mikro işlem Pump ana sayfasında görünmeyi garanti eder mi?

**A:** Hayır. Ana sayfa sıralamasını Pump kontrol eder. Tekrarlanan küçük alımlar yalnızca herkese açık işlem hareketliliğini artırır, sonuç garantisi değildir.

### Q: Bir işlemin gerçek maliyeti nedir?

**A:** İşlem başına 0.001 SOL hizmet ücreti, ayrıca ağ ücreti ve öncelik ücreti; alımda kullanılan SOL cüzdandaki tokena dönüşür, gerçekte harcanan ücretler ve kaymadır (slippage).

### Q: Cüzdan bakiyesi yetmezse ne olur?

**A:** Sayfadaki kılavuz: bakiye tek işlem tutarı ile ayrılan ücretlerin altındaysa o cüzdan atlanır ve bir sonrakine geçilir; tur bu yüzden kesilmez.

### Q: Özel anahtarlar yükleniyor mu?

**A:** Sayfadaki açıklamaya göre içe aktarılan cüzdanlar tarayıcıda yerel olarak çözülür ve imzalanır; zincire yalnızca imzalanmış işlem yazılır. Yedeğini kendiniz alın, özel anahtarları başkalarına göndermeyin.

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
