---
description: "Bağlı cüzdandan belirli miktarda token yakarak toplam arzı azaltın. Yakma geri alınamaz."
---

# Solana token yakma rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/Token/management/actions/burn-token)** <!-- tool-cta -->

GTokenTool’un token yakma aracı cüzdanınızdaki tokenları yakmak için kullanılır: yakma sonrası bu tokenlar cüzdandan kalıcı olarak çıkar ve tokenın toplam arzı azalır. Sözleşme yazmanız gerekmez; tokenı seçin, miktarı girin ve cüzdanda onaylayın.

Proje ekipleri bunu genellikle deflasyon planlarını uygulamak veya yakma etkinlikleri düzenleyerek topluluğa uzun vadeli bağlılığını göstermek için kullanır. Yakmanın tek başına fiyat artışını garanti etmediğini unutmayın.

## Önkoşullar

1. Bir Solana cüzdanı, örneğin Phantom ([Phantom cüzdanı kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Cüzdanda yeterli SOL. Yakma ücreti 0.01 SOL’dur; zincir üstü ağ ücreti ise bağlı cüzdan tarafından ayrıca ödenir.
3. Yakılacak tokenın sözleşme adresi ve yakılması planlanan miktar. Token bağlı cüzdanda bulunmalıdır.

## Adımlar

### 1. Cüzdanı bağlayın

[GTokenTool](https://www.gtokentool.com) token yakma sayfasını açın: [https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token](https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token)

Sağ üstten cüzdanı bağla’ya tıklayın, Phantom cüzdanını seçin ve ağ düğümü olarak **Main** (ana ağ) seçin. Aşağıdaki ekran görüntüsü test ağıyla alınmıştır; gerçek işlemde Main’i seçin.

<figure><img src="../../.gitbook/assets/en-soltokb-burn-connect.png" alt=""><figcaption><p>Cüzdanı bağlama ve ağ seçimi</p></figcaption></figure>

### 2. Yakılacak tokenı girin

Token adresi kutusuna yakılacak tokenın adresini girin. Yükleme tamamlandığında sayfa tokenla ilgili bilgileri gösterir; işlem yapmak istediğiniz token olduğunu doğrulayın.

<figure><img src="../../.gitbook/assets/en-solburn-loaded.png" alt=""><figcaption><p>Token girme ve bilgilerin yüklenmesi</p></figcaption></figure>

### 3. Yakma miktarını ayarlayın

“Yakma miktarı” alanına miktarı doğrudan girin veya %25, %50, %75, tümü seçeneklerine tıklayarak oransal olarak otomatik doldurun. Kutunun altında cüzdanın yakılabilir bakiyesi görünür; kontrol için kullanabilirsiniz.

{% hint style="warning" %}
Yakma işlemi geri alınamaz; yakılan tokenlar dolaşımdan kalıcı olarak çıkar ve geri getirilemez.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solburn-amount.png" alt=""><figcaption><p>Yakma miktarını girme veya seçme</p></figcaption></figure>

### 4. Yakmayı gönderin

Miktarı bir kez daha kontrol edip “`Yakmayı onayla`”ya tıklayın ve açılan cüzdan penceresinde işlemi onaylayın. İşlem tamamlandığında sayfa yakmanın başarılı olduğunu bildirir.


<figure><img src="../../.gitbook/assets/en-solburn-confirm.png" alt=""><figcaption><p>Cüzdanda onaylama</p></figcaption></figure>
<figure><img src="../../.gitbook/assets/en-solburn-success.png" alt=""><figcaption><p>Yakma başarılı bildirimi</p></figcaption></figure>

## Sonuç ve önemli notlar

* Sayfa yakmanın başarılı olduğunu bildirdikten sonra cüzdandaki token bakiyesi ve tokenın toplam arzı buna bağlı olarak azalır.
* Yakmadan önce yakmanın amacını ve projenin ekonomi modeline etkisini tam olarak anladığınızdan emin olun.
* Yakma geri döndürülemez; bir kez yürütüldüğünde yakılan tokenlar dolaşımdan kalıcı olarak çıkar. Göndermeden önce miktarı mutlaka dikkatle kontrol edin; yanlış girilen miktar beklenmedik ekonomik kayıplara yol açabilir.

## Sıkça sorulan sorular (SSS)

### Q: Hesabı kapatmak ne anlama geliyor?

**A:** Yeni bir token aldığınız her seferinde Solana, adresiniz altında o token için otomatik bir depolama hesabı açar. “Hesabı kapatmak”, bu hesaptaki tokenların tamamını yakmak ve hesabı kapatmak demektir. Hesabı kapatmak cüzdanınızın kendisini etkilemez, endişelenmenize gerek yok.

### Q: NFT yakılabilir mi?

**A:** Burada havuz ekleyerek elde edilen LP makbuzları kastediliyor. Orca’da havuz ekleyince NFT alırsınız; yakma (havuz yakma) henüz desteklenmiyor. Şu anda yakılabilenler Raydium ve Meteora LP’leridir.

### Q: Havuz yakıldıktan sonra likidite geri çekilebilir mi?

**A:** Hayır. Havuz yakıldıktan sonra likidite bir daha çekilemez.

### Q: Yakma işlemi geri alınabilir mi?

**A:** Hayır. Yakma sonrası tokenlar kalıcı olarak kaldırılır, geri getirilemez.

### Q: Yakma fiyatı doğrudan yükseltir mi?

**A:** Yakmanın kendisi fiyat artışını garanti etmez, ancak arzın azalması kıtlık etkisi yaratabilir.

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
