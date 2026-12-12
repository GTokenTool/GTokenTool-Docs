---
description: "Solana tokenının sahip adreslerini ve bakiyelerini ücretsiz dışa aktarın; sıralamaya veya minimum bakiyeye göre filtreleyin, cüzdan bağlamanız gerekmez."
---

# Solana token snapshot rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/Token/Snapshot)** <!-- tool-cta -->

GTokenTool’un token snapshot aracı bir tokenın belirli bir andaki dağılımını okur, belirlediğiniz koşullara göre sahip adreslerini filtreler ve xlsx dosyası olarak dışa aktarır. Araç ücretsizdir ve cüzdan bağlamanız gerekmez.

Snapshot’lar genellikle airdrop dağıtımı, oy hakkı veya ödül listesi belirlemek için kullanılır; token yoğunlaşmasını görmek ve büyük sahipleri tespit etmek için de yararlıdır.

## Video rehberi

{% embed url="https://youtu.be/_0CcJeQTcHs" %}

## Önkoşullar

1. Snapshot alınacak tokenın sözleşme adresi (Mint Address).
2. Cüzdan bağlamak gerekmez, ücret de alınmaz.

## Adımlar

### 1. Snapshot sayfasını açın ve ana ağı seçin

[Token snapshot](https://sol.gtokentool.com/zh-CN/Token/Snapshot) sayfasını açın ve ağ düğümü olarak **Main** (ana ağ) seçin. Bu özellik için cüzdan bağlamanız gerekmez.

<figure><img src="../../.gitbook/assets/en-soltokb-snapshot-page.png" alt=""><figcaption><p>Token snapshot sayfasını açma ve ana ağ seçimi</p></figcaption></figure>

### 2. Token adresini girin

“Token adresi” alanına snapshot alınacak tokenın adresini yapıştırın. Adres tanındığında altında tokenın adı ve simgesi görünür; doğru tokenı sorguladığınızdan emin olun.

<figure><img src="../../.gitbook/assets/en-soltokb-snapshot-token.png" alt=""><figcaption><p>Token adresini girme ve token bilgilerinin gösterimi</p></figcaption></figure>

### 3. Filtre koşullarını ayarlayın, “Hemen snapshot al”a tıklayın

“Snapshot verisi filtresi” bölümünde dışa aktarılacak aralığı ayarlayın:

* **Bakiye sıralaması**: TOP100, TOP500, TOP1000, TOP2000 gibi kademeleri seçin ya da “Adet” alanına dışa aktarılacak adres sayısını girin.
* **Minimum token bakiyesi**: İsteğe bağlı. Doldurulursa yalnızca bakiyesi bu değerin altına inmeyen adresler kalır.

Ayarladıktan sonra “Hemen snapshot al”a tıklayın.

### 4. Snapshot sonucunu görüntüleyin ve indirin

Snapshot tamamlandığında sonucu sayfada görüntüleyebilir ve sonraki airdrop veya analiz çalışmaları için snapshot verilerini indirebilirsiniz (xlsx dosyası, varsayılan dosya adı wallets.xlsx).

<figure><img src="../../.gitbook/assets/image (531).png" alt=""><figcaption><p>Snapshot bilgilerini indirme</p></figcaption></figure>

## Sonuç ve önemli notlar

* Sayfa indirmenin başarılı olduğunu bildirip xlsx dosyası verildiğinde snapshot tamamlanmıştır.
* Snapshot verileri alındığı blok yüksekliğine veya ana dayanır; sonraki bakiye değişiklikleri indirilen dosyaya yansımaz. Güncel veri gerekiyorsa snapshot’ı yeniden alın.

## Sıkça sorulan sorular (SSS)

### Q: Snapshot aracı hangi token türlerini destekliyor?

**A:** Standart tokenlar, Token-2022 ve temettü dağıtan tokenlar dahil SPL standardına uyan tüm tokenları destekler.

### Q: Snapshot hangi adresleri filtreleyebilir?

**A:** En büyük 100–10000 sahip adresini filtreleyebilir veya minimum bakiye belirleyerek hedef kullanıcıları kendiniz seçebilirsiniz.

### Q: Snapshot sonucu dışa aktarılabilir mi?

**A:** Evet, xlsx dosyası olarak aktarılır; airdrop dağıtımı veya piyasa analizi için pratiktir.

### Q: Snapshot verileri doğru mu?

**A:** Snapshot verileri belirli bir blok yüksekliğine veya ana dayanır; bu zamanın ardından bakiye verileri değişebilir.

### Q: Token snapshot aracı ücretli mi?

**A:** Ücret alınmaz, kullanımı ücretsizdir.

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
