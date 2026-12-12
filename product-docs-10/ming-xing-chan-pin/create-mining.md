---
description: "Stake madenciliği havuzu oluşturun: günlük ödül, madencilik süresi, kilit süresi ve referans getirisi ayarlayın; kullanıcılar stake ettikleri tokenlardan saniye bazında ödül kazanır."
---

# Stake madenciliği oluşturma

**[Aracı aç](https://www.gtokentool.com/tr/mining?chainId=56)** <!-- tool-cta -->

Stake madenciliği, tokenları havuza koyup zaman içinde başka bir token kazanma modelidir. Kullanıcı ne kadar çok ve ne kadar uzun süre stake ederse biriken ödülü o kadar artar; ödüller saniye bazında birikir, istediği zaman talep edebilir ve stake çözümünde tokenlarını geri alır.

GTokenTool’un stake madenciliği aracı havuzu tek tıkla dağıtır: başlangıç zamanını, madencilik süresini, günlük ödülü ve kilit süresini girmeniz yeterlidir. Oluşturduktan sonra kullanıcılar havuz sayfasında stake edebilir, stake çözebilir ve ödül talep edebilir; proje ekibi yönetim sayfasından proje bilgilerini ekleyip kilit süresini düzenleyebilir.

## Önkoşullar

1. Bir EVM cüzdanı ([MetaMask kurulum rehberi](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)); cüzdanda dağıtım ücreti ve gas için yerel coin bulunsun.
2. İki tokenı belirleyin:
   * **Stake tokenı**: kullanıcıların havuza yatırdığı token.
   * **Ödül tokenı**: kullanıcıların kazandığı ödül; oluşturucu cüzdanından dağıtılır.
3. Ödül tokenı tam olarak hazırlanmalı: **toplam ödül = günlük ödül × madencilik gün sayısı**. Dağıtım sırasında önce oluşturulacak havuza onay verilir, ardından havuz tokenları oluşturucu cüzdanından çeker.
4. Adres başına en az/en çok stake miktarı, referans getirisi ve kilit süresi olup olmayacağına karar verin.

## Adımlar

### 1. Cüzdanı bağlayın ve ağı seçin

[https://www.gtokentool.com/mining?chainId=56](https://www.gtokentool.com/mining?chainId=56) sayfasını açın, cüzdanı bağlayın ve ağı seçin. Dağıtım ücreti geçerli ağa göre gösterilir.

<figure><img src="../.gitbook/assets/en-ft-staking-form.png" alt=""><figcaption><p>Madencilik parametrelerini girin</p></figcaption></figure>

### 2. Madencilik parametrelerini girin

<figure><img src="../.gitbook/assets/en-ft-staking-tokens.png" alt=""><figcaption><p>Stake tokenını, ödül tokenını ve günlük ödülü girin</p></figcaption></figure>

* **Başlangıç zamanı**: faiz bu saatten itibaren işlemeye başlar, gelecekteki bir tarih seçilebilir.
* **Madencilik süresi (gün)**: havuzun kaç gün çalışacağı.
* **Stake tokenı**: kullanıcıların yatıracağı ERC-20 token adresi.
* **Ödül tokenı**: kullanıcıların kazandığı ödül tokenının adresi. Sayfa adı ve ondalık basamağı otomatik okur.
* **Sahip adresi**: havuz yöneticisi; proje bilgilerini ve kilit süresini değiştirebilir. Varsayılan olarak mevcut cüzdandır.
* **Günlük ödül**: günde kaç ödül tokenı dağıtılacağı; ondalık desteklenir.

### 3. İsteğe bağlı sınırlar

<figure><img src="../.gitbook/assets/en-ft-staking-limits.png" alt=""><figcaption><p>Kilit süresi ve adres başına üst sınır gibi isteğe bağlı sınırları ayarlayın</p></figcaption></figure>

* **En çok stake**: her adresin en fazla ne kadar stake edebileceğini sınırlar.
* **En az stake**: her adresin en az ne kadar stake etmesi gerektiğini sınırlar.
* **Referans getirisi (%)**: davet eden, alt seviyesinin madencilik gelirinden pay alır.
* **Kilit süresi (gün)**: kullanıcı stake ettikten sonra stake çözmek için bu kadar gün beklemelidir; 0 yazarsanız kilit uygulanmaz.

Sayfa «toplam ödül miktarını» anlık hesaplar; göndermeden önce bunun cüzdandaki ödül tokenı bakiyesiyle örtüştüğünü kontrol edin.

### 4. Ücretleri kontrol edip oluşturun

Sayfanın altında dağıtım hizmet ücreti gösterilir. Parametreleri onayladıktan sonra `Stake madenciliği oluşturmayı onayla`ya tıklayın ve cüzdanda ödül tokenı onayını verip dağıtım ücreti ile gas’ı ödeyin. Onay tutarı yeterliyse onay adımı atlanır ve doğrudan dağıtıma geçilir.

<figure><img src="../.gitbook/assets/en-ft-staking-submit.png" alt=""><figcaption><p>Dağıtım ücretini kontrol edip havuzu oluşturun</p></figcaption></figure>

## Sonuç ve önemli notlar

* Havuz [stake madenciliği listesinde](https://www.gtokentool.com/miningList) görünür; kullanıcılar stake tokenı adresine göre arama yapıp stake sayfasına girebilir.
* Havuz sayfası katılımcı sayısını, toplam stake miktarını, başlangıç ve bitiş zamanlarını, toplam dağıtımı, kilit süresini ve stake/ödül tokenlarını gösterir. Kullanıcılar burada stake eder, stake çözer ve ödül talep eder.

<figure><img src="../.gitbook/assets/en-ft-staking-pool-data.png" alt=""><figcaption><p>Havuz sayfasında gösterilen zincir üstü veriler</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-ft-staking-pool-stake.png" alt=""><figcaption><p>Kullanıcıların stake etmesi ve ödül talep etmesi</p></figcaption></figure>

* Sahip [havuz yönetiminde](https://www.gtokentool.com/mining/info?chainId=56) şunları yapabilir:
  * proje adı, kısa açıklama, web sitesi, Telegram, Twitter ve YouTube bilgilerini değiştirmek; stake sayfası bu bilgileri gösterir;
  * kilit süresini değiştirmek; değişiklik kullanıcının son stake işleminden itibaren hesaplanır;
  * stake miktarı, ödül bakiyesi gibi zincir üstü bilgileri görmek.
* Proje bilgileri ve kilit süresi dışında ödül, süre, kota gibi parametreler oluşturmadan sonra değiştirilemez.

<figure><img src="../.gitbook/assets/en-ft-staking-console.png" alt=""><figcaption><p>Havuz yönetim sayfası</p></figcaption></figure>

## Sıkça sorulan sorular (SSS)

### S: Ödül nasıl hesaplanıyor?

**C:** Saniye bazında birikir. Havuzun günlük ödülü sabittir; kullanıcılar kendi stake miktarlarının toplam stake miktarına oranı kadar pay alır. Sayfada gösterilen talebe hazır ödül, zincir üstü anlık değerdir ve istendiği zaman talep edilebilir.

### S: Kullanıcıların stake ettiği tokenlar alınıyor mu?

**C:** Hayır. Stake süresince tokenlar havuz sözleşmesinde tutulur ve stake çözüldüğünde kullanıcıya geri verilir. Oluşturucunun hazırlaması gereken şey ödül tokenıdır, kullanıcıların stake tokenı değil.

### S: Kilit süresi içinde stake çözülebilir mi?

**C:** Hayır. Kilit süresi kullanıcının son stake işleminden itibaren hesaplanır ve ancak süre dolduktan sonra stake çözülebilir. Kilit süresi içinde biriken ödüller yine talep edilebilir.

### S: Oluşturduktan sonra günlük ödül veya madencilik süresi değiştirilebilir mi?

**C:** Hayır. Bu iki parametre sözleşmeye yazılır. Sahip yalnızca proje bilgilerini ve kilit süresini değiştirebilir; diğer parametreler için havuzu yeniden oluşturmanız gerekir.

### S: Ödül havuzu biterse ne olur?

**C:** Havuza yine stake edilebilir, ancak yeni ödül üretilmez; proje ekibi ödül tokenı ekledikten sonra dağıtım devam eder.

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
