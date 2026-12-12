---
description: "Birden fazla ara cüzdan üzerinden, rastgele tutar ve aralıklarla başlangıç fonu dağıtın; doğrudan transfer bağlantısını koparın."
---

# Gizli transfer

**[Aracı aç](https://www.gtokentool.com/tr/wallet/distribute?chainId=56)** <!-- tool-cta -->

Gizli transfer, fon sahibi bir adresten bir grup yeni cüzdana başlangıç sermayesi gönderir; ama aynı adres her cüzdana doğrudan transfer yapmaz. Para birkaç ara adresten geçer, tutarlar ve zaman aralıkları rastgeleleştirilir ve her adrese ayrı bir işlem gider. Böylece «tek transferle hepsi aynı yere bağlanıyor» izlenimi zayıflar.

Üç adım: ara cüzdanları oluştur → parayı gönder → ilerlemeyi izle.

## Önkoşullar

1. Bir EVM cüzdan araçları sayfası: [https://www.gtokentool.com/wallet/distribute?chainId=56](https://www.gtokentool.com/wallet/distribute?chainId=56).
2. Parayı gönderen cüzdanın özel anahtarı. Cüzdanda gönderilecek tutarı, hizmet ücretini ve her aktarımın gas ücretini karşılayacak kadar BNB bulunsun.
3. Başlangıç fonunu alacak adresler.
4. Ara cüzdan sayısı: genelde 1–5 tane. Tutar büyükse ve daha güvenli olmasını istiyorsanız artırabilirsiniz; ancak her ek ara cüzdan bir gas ücreti ve bir bekleme daha demektir.

## Adımlar

### 1. Ara cüzdanları oluşturun

STEP 01 bölümünde ara cüzdan sayısını girin ve «1 ara cüzdan oluştur»a ya da adet kadar oluştur düğmesine basın. Ara cüzdanlar yerel olarak oluşturulur, ayrıca hazırlamanız gerekmez.

<figure><img src="../../.gitbook/assets/wallet-distribute-step1.png" alt=""><figcaption><p>STEP 01: ara cüzdan sayısını girip ara cüzdanları oluşturun</p></figcaption></figure>

Oluşturduktan sonra sayfa kurtarma ifadesini gösterir. Çevrimdışı kaydettiğinizden emin olun, «Kurtarma ifadesini kaydettim» kutusunu işaretleyin ve sonraki adıma geçin.

<figure><img src="../../.gitbook/assets/wallet-distribute-generated.png" alt=""><figcaption><p>Ara cüzdanlar oluşturulduktan sonra kurtarma ifadesini kaydedin</p></figcaption></figure>

### 2. Parayı gönderin

STEP 02 bölümüne geçip şunları doldurun:

* **Ödeme cüzdanının özel anahtarı**: Parayı elinde tutan adres.
* **Gönderilecek tutar**: Bu cüzdandan ne kadar gönderileceği; «Tümünü gönder»e basarsanız cüzdan boşaltılır.
* **Alıcı adres**: Fonu en son alacak cüzdan veya borsa yatırma adresi.

Sayfa ara cüzdan gas ücretini, hizmet ücretini, ödeme cüzdanının gas ücretini ve tahmini ulaşacak tutarı gösterir.

<figure><img src="../../.gitbook/assets/wallet-distribute-step2.png" alt=""><figcaption><p>STEP 02: ödeme cüzdanını, tutarı ve alıcı adresi girin</p></figcaption></figure>

### 3. İlerlemeyi izleyin

«Para göndermeyi başlat»a tıklayın ve sayfadaki yönergelere göre işlemleri tek tek onaylayın. STEP 03 bölümünde her aktarımın ilerlemesini ve işlem durumunu görebilirsiniz.

## Sonuç ve önemli notlar

* Eklenen her ara adres için 0.0001 BNB alınır; her aktarımın gas ücreti ayrıca hesaplanır. Diğer ağlarda ara adres başına 0.0001 ana coin alınır.
* Ara cüzdan sayısı arttıkça transferlerin birbirine bağlanması zorlaşır, ama işlem yavaşlar ve pahalanır; genelde 1–5 tane yeterlidir.
* Bu yöntem yalnızca «doğrudan transfer» bağlantısını zayıflatır; zincirde mutlak anonimlik yoktur. Zamanlama ve tutar alışkanlıkları yine de analiz edilebilir.
* Ara cüzdanların kurtarma ifadesini mutlaka çevrimdışı saklayın; kaybolursa işlem yarıda kalabilir ve fonlar ara adreste sıkışabilir.

## Sıkça sorulan sorular (SSS)

### S: Tamamen izlenemez olduğu garanti edilir mi?

**C:** Hayır. Yalnızca en belirgin doğrudan transfer bağlantısını zayıflatır; zincir analizi başka özelliklerle yine kümeleme yapabilir.

### S: Kaç katman ara adres gerekir?

**C:** Varsayılan tek katman yeterlidir: para önce ara cüzdana girer, oradan dağıtılır. Katman arttıkça işlem yavaşlar ve pahalanır.

### S: Ücret nasıl hesaplanıyor?

**C:** Eklenen her ara adres için 0.0001 BNB, her aktarımın gas ücreti ayrıca; diğer ağlarda ara adres başına 0.0001 ana coin.

### S: Kurtarma ifadesini kaybedersem ne olur?

**C:** İşlem yarıda kalabilir ve fonlar ara adreste sıkışabilir. Oluşturduktan hemen sonra çevrimdışı kaydedin, yalnızca tarayıcıda bırakmayın.

## GTokenTool ile bağlantı

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeler için bizi takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına bak](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret et](https://github.com/GTokenTool/GTokenTool-Docs)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, dilediği zaman ve dilediği gerekçeyle değiştirme, güncelleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alıp satmak büyük risk taşır. **Yatırımınızı dikkatli yapın.**
