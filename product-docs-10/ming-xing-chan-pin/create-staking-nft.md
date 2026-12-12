---
description: "NFT stake havuzu oluşturun: kullanıcılar belirlediğiniz NFT koleksiyonunu stake eder, saniye bazında ödül kazanır; kilit süresi ve referans getirisi desteklenir."
---

# Stake edilebilir NFT madenciliği oluşturma

**[Aracı aç](https://www.gtokentool.com/tr/pledgeNFT?chainId=56)** <!-- tool-cta -->

NFT stake madenciliği, NFT’leri havuza koyup zaman içinde ödül tokenı kazanma modelidir. Kullanıcılar tek seferde birden fazla NFT stake edebilir; ödüller saniye bazında birikir ve istendiği zaman talep edilir, stake çözüldüğünde aynı NFT’ler geri alınır.

Oluşturma akışı [stake madenciliği oluşturma](create-mining.md) ile neredeyse aynıdır; farkı, stake edilen varlığın ERC-20 yerine bir NFT koleksiyonu olmasıdır.

## Önkoşullar

1. Bir EVM cüzdanı ([MetaMask kurulum rehberi](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)); cüzdanda dağıtım ücreti ve gas için yerel coin bulunsun.
2. Kabul edilecek **NFT sözleşme adresi**. Havuz yalnızca bu koleksiyondaki NFT’leri kabul eder; kullanıcıların stake etmeden önce NFT onayı vermesi gerekir.
3. **Ödül tokenı**: kullanıcıların kazandığı ödül; oluşturucu cüzdanından dağıtılır. «Günlük ödül × gün sayısı» kadar ödül tokenını tam olarak hazırlayın.
4. Kilit süresi ve referans getirisi olup olmayacağına karar verin.

## Adımlar

### 1. Cüzdanı bağlayın ve ağı seçin

[https://www.gtokentool.com/pledgeNFT?chainId=56](https://www.gtokentool.com/pledgeNFT?chainId=56) sayfasını açın, cüzdanı bağlayın ve ağı seçin.

<figure><img src="../.gitbook/assets/en-ft-nftstaking-form.png" alt=""><figcaption><p>Stake edilebilir NFT madenciliği parametrelerini girin</p></figcaption></figure>

### 2. Madencilik parametrelerini girin

<figure><img src="../.gitbook/assets/en-ft-nftstaking-fields.png" alt=""><figcaption><p>NFT sözleşmesini, ödül tokenını ve günlük ödülü girin</p></figcaption></figure>

* **Başlangıç zamanı**: faiz bu saatten itibaren işlemeye başlar.
* **Madencilik süresi (gün)**: havuzun kaç gün çalışacağı.
* **NFT sözleşme adresi**: yalnızca bu koleksiyondaki NFT’ler kabul edilir.
* **Ödül tokenı**: kullanıcıların kazandığı ödül tokenının adresi.
* **Sahip adresi**: havuz yöneticisi; proje bilgilerini ve kilit süresini değiştirebilir, varsayılan olarak mevcut cüzdandır.
* **Günlük ödül**: günde kaç ödül tokenı dağıtılacağı; ondalık desteklenir.

### 3. İsteğe bağlı sınırlar

<figure><img src="../.gitbook/assets/en-ft-nftstaking-limits.png" alt=""><figcaption><p>Kilit süresi ve adres başına üst sınır gibi isteğe bağlı sınırları ayarlayın</p></figcaption></figure>

İlgili anahtarı açtığınızda şunlar ayarlanabilir:

* **En çok stake / en az stake**: her adresin stake miktarını sınırlar.
* **Referans getirisi (%)**: davet eden, alt seviyesinin madencilik gelirinden pay alır.
* **Kilit süresi (gün)**: stake ettikten sonra stake çözmek için bu kadar gün beklenir; 0 yazarsanız kilit uygulanmaz.

Sayfa toplam ödül miktarını anlık hesaplar; göndermeden önce ödül tokenı bakiyesini kontrol edin.

### 4. Ücretleri kontrol edip oluşturun

Parametreleri onayladıktan sonra `Stake edilebilir NFT oluşturmayı onayla`ya tıklayın ve cüzdanda ödül tokenı onayını verip dağıtım ücreti ile gas’ı ödeyin. Dağıtım başarılı olduğunda havuz anında [stake edilebilir NFT listesinde](https://www.gtokentool.com/miningListnft) görünür.

<figure><img src="../.gitbook/assets/en-ft-nftstaking-submit.png" alt=""><figcaption><p>Ücretleri kontrol edip stake edilebilir NFT oluşturmayı onaylayın</p></figcaption></figure>

## Sonuç ve önemli notlar

* Kullanıcılar [stake edilebilir NFT listesinde](https://www.gtokentool.com/miningListnft) havuzu bulur; içeri girdiklerinde tek seferde birden fazla NFT stake edebilir, stake çözebilir ve ödül talep edebilir.
* Havuz sayfası katılımcı sayısını, toplam stake miktarını, başlangıç ve bitiş zamanlarını, toplam dağıtımı, kilit süresini, kabul edilen NFT koleksiyonunu ve ödül tokenını gösterir.
* Sahip [havuz yönetiminde](https://www.gtokentool.com/mining/info?chainId=56) proje adını, açıklamayı, sosyal medya bağlantılarını ve kilit süresini değiştirebilir; ödül, süre, kota gibi parametreler oluşturmadan sonra değiştirilemez.
* Stake süresince NFT’ler havuzda tutulur; stake çözüldüğünde aynı tokenId’ler geri verilir.

## Sıkça sorulan sorular (SSS)

### S: Hangi NFT’ler stake edilebilir?

**C:** Yalnızca havuz dağıtılırken belirtilen koleksiyon. Havuz sayfası koleksiyon adresini gösterir; stake etmeden önce kontrol edin.

### S: Tek seferde kaç NFT stake edilebilir?

**C:** Birden fazla seçilebilir. Sayfadaki üst sınır, elinizdeki o koleksiyona ait NFT sayısına bağlıdır; her adres yine en az/en çok stake ayarına tabidir.

### S: Geri alınanlar aynı NFT’ler mi?

**C:** Evet. Stake süresince NFT’ler havuz sözleşmesinde tutulur; stake çözüldüğünde aynı tokenId’ler geri verilir.

### S: Kilit süresi içinde stake çözülebilir mi?

**C:** Hayır. Kilit süresi son stake işleminden itibaren hesaplanır ve ancak dolduktan sonra stake çözülebilir; kilit süresi içinde biriken ödüller yine talep edilebilir.

### S: Ödül havuzu boşalırsa ne olur?

**C:** Stake etmek yine mümkündür, ancak yeni getiri üretilmez; proje ekibi ödül tokenı ekledikten sonra dağıtım devam eder.

### GTokenTool ile bağlantı <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeler için bizi takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına bak](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret et](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> Risk uyarısı ve feragatname
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, dilediği zaman ve dilediği gerekçeyle değiştirme, güncelleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alıp satmak büyük risk taşır. **Yatırımınızı dikkatli yapın.**
