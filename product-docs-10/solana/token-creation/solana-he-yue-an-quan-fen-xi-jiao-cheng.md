---
description: "Cüzdan bağlamadan token adresini girin; yetkileri, meta verileri, sahiplik yoğunlaşmasını ve likidite havuzlarını riskleriyle birlikte görün."
---

# Solana sözleşme güvenlik analizi rehberi

Sözleşme güvenlik analizi aracı bir Solana tokenının yetkilerini, sahiplik yoğunlaşmasını, likidite havuzlarını ve temel bilgilerini okur, riskli noktaları işaretler. Satın alma veya iş birliği öncesinde ilk tur risk taraması olarak kullanıma uygundur; kritik sonuçlar yine de zincir üzerinde veya projenin resmi kaynaklarında doğrulanmalıdır.

Bu özellik ücretsizdir ve cüzdan bağlamanız gerekmez. Analiz sonuçları yalnızca bilgi amaçlıdır, yatırım tavsiyesi değildir.

## Önkoşullar

1. Analiz edilecek tokenın sözleşme adresi. Adresi projenin resmi kanallarından alın ve sonucu incelemeden önce yanlış kopyalamadığınızdan emin olun.
2. Cüzdan bağlamak gerekmez, ücret de alınmaz.

## Adımlar

### 1. Sözleşme güvenlik analizi sayfasını açın, doğru ağı seçin

GTokenTool Solana araçlarında “Sözleşme güvenlik analizi”ni açın (sağdaki token yönetimi menüsünde “Sözleşme güvenlik riski”). Sayfanın sağ üstündeki ağın **Solana Mainnet** (ana ağ) olduğunu doğrulayın. Bu özellik cüzdan bağlamadan da kullanılabilir.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-page.png" alt=""><figcaption><p>Doğru ağı seçme</p></figcaption></figure>

### 2. Token adresini girin, “Analiz et”e tıklayın

“Token adresi” kutusuna kontrol edilecek tokenın sözleşme adresini yapıştırın, ardından “Analiz et”e tıklayın.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-analyze.png" alt=""><figcaption><p>Token girin, analiz edin</p></figcaption></figure>

### 3. Temel bilgileri ve risk analizini görüntüleyin

Analiz tamamlandığında sayfa sırasıyla şunları gösterir:

**Temel bilgiler**: Token adı, sembol, sözleşme adresi, toplam arz; ayrıca bulunduğu blok zinciri, ondalık basamak, token modu (ör. SPL Token 2022), oluşturucu adresi ve açıklama. Önce ad, sembol, arz, ondalık basamak ve token programı türünün resmi bilgilerle uyumlu olup olmadığını kontrol edin. Simgenin aynı olması aynı token olduğunu kanıtlamaz.

**Risk analizi**: Sağ üstte “güvenli” ve “riskli” madde sayıları özetlenir; altında her kontrolün sonucu tek tek “güvenli” veya “riskli” etiketiyle listelenir:

* **Sözleşme açık kaynak**: Token programı zincire dağıtılmıştır; yayımlandıktan sonra sözleşmenin kendisi değiştirilemez.
* **Mint yetkisi**: Yetki hâlâ kullanımdayken oluşturucu istediği zaman yeni token basabilir.
* **Dondurma yetkisi**: Yetki hâlâ kullanımdayken oluşturucu herhangi bir sahip hesabını dondurabilir.
* **Meta veriler değiştirilebilir**: Meta veriler hâlâ değiştirilebildiği için ad, sembol veya simge sonradan değiştirilebilir.
* **En büyük 10 sahibin payı**: En büyük 10 sahip adresinin toplam payı. Oran yüksekse yoğunlaşma fazladır ve büyük satışlar fiyatı kolayca düşürebilir.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-risk.png" alt=""><figcaption><p>Temel bilgiler ve risk analizi</p></figcaption></figure>

### 4. Likidite havuzlarını ve sahiplik dağılımını görüntüleyin

Aşağı kaydırmaya devam edin:

**Likidite havuzları**: Tokenın likidite havuzlarını ve tutarlarını listeler. Havuz yoksa “henüz veri yok” gösterilir.

**Sahiplik dağılımı**: Sahip adresi sayısını, en büyük 10 sahibin payını ve en büyük 10 sahip adresinin sırasını, adresini, payını ve token miktarını gösterir.

<figure><img src="../../.gitbook/assets/en-soltokb-audit-holders.png" alt=""><figcaption><p>Likidite havuzları ve sahiplik dağılımı</p></figcaption></figure>

## Sonuç nasıl okunur

* Mint, dondurma ve meta veri yetkileri hâlâ geçerliyse token sahipleri arzı değiştirebilir, hesapları dondurabilir veya meta verileri değiştirebilir. Sayfa ayrıca şu uyarıyı verir: mint yetkisi olan ve ücret oranı değiştirilebilen tokenlar daha risklidir; örneğin satış ücreti %99’a çekilirse token satılamaz hâle gelen bir “honeypot”a dönüşür, mint yetkisi de benzer bir sonuç doğurabilir.
* En büyük 10 sahibin payı ne kadar yüksekse token o kadar yoğunlaşmıştır; büyük sahiplerin satışı fiyatı o kadar çok etkiler.
* Bu araç yalnızca ilk tur tarama yapar, sonuçlar bilgi amaçlıdır ve yatırım tavsiyesi değildir. Kritik sonuçları blok gezgininde veya projenin resmi kaynaklarında yeniden doğrulayın.

## Sıkça sorulan sorular (SSS)

### Q: Sözleşme güvenlik analizi için cüzdan bağlamak gerekir mi?

**A:** Hayır. Token adresini girmeniz analiz için yeterlidir.

### Q: Sözleşme güvenlik analizi ücretli mi?

**A:** Ücret alınmaz; sayfada hizmet ücreti “ücretsiz” olarak görünür.

### Q: Analiz sonucu “güvenli” ise rahatça satın alabilir miyim?

**A:** Hayır. Analiz sonucu yalnızca ilk tur risk taraması içindir ve yatırım tavsiyesi değildir; kritik sonuçların zincir üzerinde veya resmi kaynaklarda doğrulanması gerekir.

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
