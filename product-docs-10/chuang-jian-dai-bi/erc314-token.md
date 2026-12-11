---
description: "Dünya çapında ses getiren yeni bir model: swap olmadan takas, işlem bekleme süresiyle önden alım koruması."
---

# ERC314 token

## Video rehberi

{% embed url="https://youtu.be/EJruZv9vP_w" %}

## 1. Giriş

314 protokolü deneysel bir token standardıdır; amacı kullanıcıların işlem sırasında ödediği yüksek ücretleri ve zahmetli onay akışlarını azaltmaktır. Klasik swap işlemlerinden farklı olarak 314 protokolü «transfer aynı zamanda işlemdir» mantığını getirir.

* Token alma: kullanıcı BNB’yi sözleşme adresine transfer eder ve token alır
* Token satma: kullanıcı tokenı sözleşme adresine transfer eder ve BNB alır
* İşlem bekleme süresi: kullanıcı 30S içinde yalnızca bir işlem yapabilir
* Havuz kilidi: belirlenen blok aralığında proje ekibi havuzu çekemez

## 2. Adımlar

İpucu: Önce MetaMask eklentisini kurun, rehber: [https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

### (1) Cüzdanı bağlayın

Oluşturma sayfasına gidin: [https://token.gtokentool.com/#/](https://token.gtokentool.com/#/), sağ üst köşeye tıklayıp MetaMask cüzdanını bağlayın ve ana ağa geçin (burada BSC test ağını örnek alıyoruz).

Not: Blok zinciri varsayılan olarak cüzdanın bulunduğu zincirdir.

Bağlantı tamamlandığında «cüzdan adresinizi» görürsünüz, aşağıdaki gibi:

<figure><img src="https://lh7-us.googleusercontent.com/2gNL5Tmk66SC-5n-yP0q19PqA9mMByVVBFVPL06RtlpuPGp4dEzc1c7pNFsAV9SFE-9jfi-XGST3CXL4XZ524Jd2rHHPLsjaObZ-2doNmmVO4DZvMmjZDrlrcwKdYdLDnH4a9hUHSpjFIUreeHG3dF4" alt=""><figcaption><p>Cüzdanı bağlayın</p></figcaption></figure>

### (2) Token modunu seçin

Açılır listeye tıklayın ve «ERC314» seçeneğini seçin.

<figure><img src="https://lh7-us.googleusercontent.com/qvc8KnVqywG9WzZDdcABeWpjHI5qO6CEHBQbDGj4r3lxOMc7HRcIUpQeqBqp-OecfoB6W6m2fbnxEX1OuJfHmIPE1PKqx_9oI9DZGUrUTJfRWHC-2dmQi6oOytQRWcorwnctEYmX3mEAlXYV5Pd4PlI" alt=""><figcaption><p>ERC314 seçeneğini seçin</p></figcaption></figure>

### (3) Token bilgilerinizi doldurun

Token bilgilerini sırasıyla doldurun; örnek olarak «G TOKEN» adında bir token oluşturduğumuzu varsayalım:

* **Token tam adı:**&#x47; TOKEN
* **Token kısa adı:**&#x47; T
* **Ondalık basamak:**&#x31;8 (virgülden sonraki hane sayısı)
* **Toplam arz:**&#x31;0000 (token miktarı)
* **Pazarlama işlem ücreti (%):**&#x32; (tam sayı olmalı)
* **Yakma işlem ücreti (%):**&#x32; (tam sayı olmalı)
* **Pazarlama cüzdanı adresi:**&#x30;x89ed16F6BCb78d05d38E4765C10CF89e2a782D77
* **Likidite token bakiyesi:**&#x32;000 (havuza eklenecek token miktarı; toplam arzı aşmamalı)
* **N saat kilitle:**&#x33;7025
* **Sahiplere temettü işlem ücreti (%):**&#x33; (tam sayı olmalı)
* **Minimum temettü için token miktarı:**&#x31;000
* **Saatlik taban havuz yakımı (‰):**&#x35;

<figure><img src="https://lh7-us.googleusercontent.com/8b8YwuccKdRGR7aP1j0k-ae-xjdyBDw7Ylspd1UZQxkG86WRUVu49i5MNrK_ELZVMN3nT9rgsuXcSGAar794UxHt2rLLULRwZ9ovb1BLUmQFREvBTo2qtaAOWrej4rQOCxFalzf9LgOJfAACh_KEaHk" alt="" width="563"><figcaption><p>Token bilgilerini doldurun</p></figcaption></figure>

Bilgileri girdikten sonra `Token oluştur` düğmesine tıklayıp ağ ücretini (gas) ödeyin; işlem tamamlanır.

## Sıkça sorulan sorular (SSS)

### S: Neden transfer yapabiliyorum ama alım satım yapamıyorum?

**C:** Token oluşturulduktan sonra yalnızca transfer edilebilir, henüz alınıp satılamaz. Alım satımın çalışması için PancakeSwap’te bir likidite havuzu oluşturmanız gerekir. Rehber: [https://docs.gtokentool.com/qu-zhong-xin-hua-jiao-yi/create-liquidity](https://docs.gtokentool.com/qu-zhong-xin-hua-jiao-yi/create-liquidity)

### S: Pazarlama cüzdanı ve sahiplere temettü hangi tokenla ödeniyor?

**C:** Pazarlama cüzdanı ve sahiplere temettü, o zincirin gas coin’iyle ödenir (BNB Chain’de BNB).

### S: Sahiplikten vazgeçtikten sonra pazarlama cüzdanı işlevi devam eder mi?

**C:** Pazarlama cüzdanı ile yetki cüzdanı aynıysa, sahiplikten vazgeçmeniz pazarlama cüzdanı işlevini etkilemez; havuz eklemeye, havuz çekmeye ve likiditeyi yönetmeye devam edebilirsiniz.

### S: Başlangıç token fiyatı nasıl hesaplanıyor?

**C:** Başlangıç fiyatı = «likidite token bakiyesi» : «ilk gönderilen BNB miktarı»

### S: 314 protokolünde USDT veya WBNB ile işlem yapılabilir mi ya da eşleştirilebilir mi?

**C:** Desteklenmez. 314 protokolünde işlemler yalnızca BNB ile yapılabilir.

### S: Ave neden mum grafiği göstermiyor?

**C:** Ave gecikmeli veri sağladığı için havuz oluşturulduktan sonra birkaç işlem gerçekleşmeden mum grafiği görünmez.

### GTokenTool ile bağlantı <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeler için bizi takip et](https://x.com/gtokentool)
* **Resmi dokümantasyon**: [GitBook dokümanlarına bak](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret et](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberler**: [YouTube kanalına abone ol](https://www.youtube.com/@GTokenTool)

> Risk uyarısı ve feragatname
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, herhangi bir zamanda ve herhangi bir gerekçeyle değiştirme, güncelleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlık fiyatları yüksek dalgalanma gösterir; sanal varlık alıp satmak büyük risk taşır. **Yatırımınızı dikkatli yapın.**
