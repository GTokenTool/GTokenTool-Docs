---
description: "Piyasa değeri yönetimi sayfasındaki DEX seçiminde Bonk’u kullanın. Mevcut sitede ayrı bir Letsbonk arayüzü yok."
hidden: true
---

# Letsbonk tokenlerinde Jupiter piyasa değeri rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/market/jupMarket)** <!-- tool-cta -->

İşlem yapmak istediğiniz token Bonk platformundaysa yine aynı "Piyasa değeri yönetimi" sayfasını kullanırsınız. "DEX seçimi"nde "Bonk"u seçmeniz yeterli. Mevcut açılır menüde Letsbonk veya LetsBonk adı yok, ayrı bir Letsbonk arayüzü de bulunmuyor.

Tam adımlar (token çifti seçimi, cüzdan içe aktarma, dört mod, ücretler ve çalışma günlüğü) için [Jup piyasa değeri yönetim botu rehberi](jup-volume-bot.md) sayfasına bakın. Bu sayfa yalnızca Bonk’un nasıl seçileceğini anlatır.

## Video gösterim

{% embed url="https://youtu.be/uO_NzeIGos8" %}

## Önkoşullar

1. Bir bilgisayar veya telefon ve kurulu bir Solana cüzdanı ([Phantom cüzdanı kurulum rehberi](../auxiliary-tutorial/phantom-wallet-installation.md)).
2. Hedef token adresi ve işlemleri yürütecek cüzdan. Tokenin taban havuzunun Bonk’ta olduğunu doğrulayın.
3. Ücretler piyasa değeri yönetiminin diğer seçenekleriyle aynıdır: her cüzdan işlemi için 0.001 SOL platform hizmet ücreti, abonelik fiyatıyla 0.0001 SOL alınır; ayrıca ağ ücreti, gas öncelik ücreti, işlem platformu ücreti ve kayma maliyeti ödenir.
4. Çalışma sırasında sayfayı açık tutmanız gerekir.

## Adımlar

### 1. Piyasa değeri yönetimi sayfasını açın

[https://sol.gtokentool.com/zh-CN/market/jupMarket](https://sol.gtokentool.com/zh-CN/market/jupMarket) adresini açın. Sol menüde "Piyasa değeri", varsayılan DEX olarak PumpFun AMM görünür. [Raydium girişinden](raydium-volume-bot.md) de girebilirsiniz. Sağ üst köşedeki **Connect** düğmesine tıklayın ve ağın **Solana Mainnet** olduğunu doğrulayın. Bu sayfadaki ekran görüntüleri cüzdan bağlı değilken alınmış boş durumu gösterir.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-enter.png" alt="Piyasa değeri yönetimi sayfası, varsayılan DEX PumpFun AMM"><figcaption><p>Piyasa değeri yönetimi sayfasını açın. Burası ayrı bir Letsbonk arayüzü değildir</p></figcaption></figure>

### 2. "DEX seçimi"nde "Bonk"u seçin

"Token çifti" bölümünde "DEX seçimi"ni açın. Açılır menüde toplam 11 madde vardır; aralarında "Bonk" bulunur, Letsbonk veya LetsBonk yoktur. Tam liste: Raydium AMM, Raydium CPMM, Raydium CLMM, Bonk, PUMP, PumpFun AMM, BoopFun, Moonit, Meteora, Orca, Believe.

"Bonk"u seçtikten sonra hedef tokeni ve temel tokeni seçin, "Cüzdan listesi"nde "Cüzdan içe aktar"a tıklayın ve fiyat yükseltme, fiyat düşürme, işlem hacmi artırma veya sandwich korumalı hacim artırma modlarından birini ayarlayın. Bu adımlar ana rehberle aynıdır; burada tekrar edilmeyecek.

<figure><img src="../../.gitbook/assets/en-solmkt-jup-dex-list-a.png" alt="DEX seçimi açılır menüsünde Bonk görünüyor"><figcaption><p>DEX seçiminde "Bonk"u seçin. Menüde Letsbonk adı yok</p></figcaption></figure>

### 3. Piyasa değeri yönetiminin normal adımlarıyla başlayın

Parametreleri doğruladıktan sonra "Çalışma günlüğü" bölümünde "Başlat"a tıklayın ve sayfayı açık tutun. Fiyat yükseltme örneği için [Jup piyasa değeri yönetim botu rehberi](jup-volume-bot.md), sandwich korumalı hacim artırma için [Sandwich korumalı hacim artırma rehberi](pump.fun-market-cap-anti-pinch-brush-amount.md), fiyat düşürme ve çok iş parçacıklı çalışma için [Çok iş parçacıklı hızlı fiyat düşürme rehberi](market-cap-multi-threaded-rapid-market-dumping.md) sayfalarına bakın.

## Sonuç ve önemli notlar

* Bonk, aynı sayfadaki "DEX seçimi"nde yer alan bir seçenektir; ayrı bir Letsbonk ürünü veya başka bir arayüz değildir.
* Her cüzdan işlemi için 0.001 SOL platform hizmet ücreti, abonelik fiyatıyla 0.0001 SOL alınır; ayrıca ağ ücreti, gas öncelik ücreti, işlem platformu ücreti ve kayma maliyeti ödenir.
* Tokenin birden fazla taban havuzu varsa ilgili DEX’i seçin. Yanlış platform seçimi işlemin başarısız olmasına veya kayba yol açabilir.
* Çalışma sırasında sayfayı açık tutmanız gerekir. Her işlem gerçek bir zincir üstü işlemdir.

## Sıkça sorulan sorular

### S: Mevcut sitede hâlâ Letsbonk adlı bir DEX var mı?

**C:** "DEX seçimi" açılır menüsündeki ad "Bonk"; Letsbonk veya LetsBonk yok. Menü etiketlerine göre seçim yapın.

### S: Bonk’u seçtikten sonra modlar ve ücretler değişiyor mu?

**C:** Ayrı bir parametre seti yok. Dört mod, cüzdan listesi, çalışma günlüğü ve ücretler diğer DEX seçenekleriyle aynıdır; bkz. [Jup piyasa değeri yönetim botu rehberi](jup-volume-bot.md).

## GTokenTool ile iletişim <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeleri takip edin](https://x.com/gtokentool)
* **Resmi dokümanlar**: [GitBook dokümanlarına göz atın](https://docs.gtokentool.com/)
* **Açık kaynak kod**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve yasal feragat**
>
> GTokenTool bu duyuruyu önceden haber vermeksizin, herhangi bir gerekçeyle ve tamamen kendi takdirine bağlı olarak değiştirme, güncelleme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgilendirme amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük ölçüde dalgalanır ve sanal varlık alım satımı ciddi riskler taşır. **Lütfen yatırımınızı dikkatle yapın.**
