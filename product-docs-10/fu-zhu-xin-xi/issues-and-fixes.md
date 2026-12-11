---
---

# Sık karşılaşılan hatalar ve çözümleri

Aşağıda sık karşılaşılan sorunları senaryolara göre listeledik; her biri için hızlı kontrol adımları ve uygulanabilir çözümler veriyoruz. Acil bir sorunla karşılaştığınızda önce bu sayfaya bakın; çözülmezse topluluktaki [resmi Telegram grubundan](https://t.me/gtokentool) yardım isteyin.

{% hint style="warning" %}
Herhangi bir «Reset» veya «Remove» işlemi yapmadan önce doğru kurtarma ifadesi/özel anahtar yedeğiniz olduğundan emin olun! Hatalı tek bir işlem varlıkların geri getirilemez biçimde kaybolmasına yol açabilir.
{% endhint %}

### 1. Cüzdan bağlantı sorunları

**Belirti:** Uygulama cüzdana bağlanmıyor / yetki penceresi açılmıyor.

**Kontrol adımları:** 1. Cüzdanın kilidinin açık ve doğru tarayıcıda (veya mobil uygulamada) çalıştığını doğrulayın. 2. Doğru ağda olduğunuzu kontrol edin (MetaMask'ın üst kısmındaki ağ seçimine bakın). 3. Tarayıcı eklentisini veya mobil uygulamayı kapatıp yeniden açın; sorun sürüyorsa RPC'yi değiştirmeyi deneyin (yedek bir genel düğüm kullanın). 4. Tarayıcı eklentisi kullanıyorsanız sayfa önbelleğini temizleyin ya da gizli modda veya başka bir tarayıcıda deneyin. 5. Reklam engelleyici veya gizlilik eklentilerinin pencereyi engelleyip engellemediğine bakın (devre dışı bırakıp yeniden deneyin).

### 2. İşlem başarısız / revert (sözleşme geri dönüşü)

**Belirti:** İşlem zincire alınıyor ama durumu başarısız (reverted) oluyor; revert ya da iç hata açıklaması görünüyor.

**Kontrol adımları:** 1. Blok gezgininde o tx'in ayrıntılı hata nedenine bakın (bazen revert mesajı döner). 2. Girdi parametrelerini kontrol edin: hedef adres, miktar ve sözleşme metot adı doğru mu. 3. ERC20 transferlerinde gönderenin sözleşmeye yeterli onay (approve) verdiğini doğrulayın. 4. İşlem bir sözleşme çağrısıysa sözleşme mantığını doğrulayın (örneğin beyaz liste, en az bakiye koşulu, duraklatma anahtarı vb.). Sözleşme geliştiricisiyle iletişime geçin veya sözleşmenin herkese açık belgelerine bakın. 5. Token oluşturma/dağıtma başarısız olduysa dağıtımın başlangıç parametrelerinin ve constructor'ın doğru olduğuna dikkat edin.

**Çözüm önerisi:**

* Önce test ağında tekrar üretin (kesinlikle öneririz).
* Sorun allowance ise önce approve çağırın, ardından transfer/takas işlemini yapın.
* Sözleşmenin kendi mantığından kaynaklanıyorsa geliştiricinin düzeltmesi ya da sözleşmenin istediği şekilde işlem yapılması gerekir.

### 3. Yetersiz gas / gas tahmininin başarısız olması

**Belirti:** İşlem gönderimi reddediliyor (insufficient funds), gas tahmini başarısız oluyor ya da işlem sürekli pending kalıyor.

**Kontrol adımları:** 1. Hesapta yeterli yerel token olduğunu doğrulayın (zincirin gas tokenı, örneğin ETH/BNB/OKB/XPL); token bakiyesi bu işi görmez. 2. Ödemeyi devretmeyi veya stabil coin ile ödemeyi destekleyen zincirlerde ek yerel token gerekip gerekmediğini kontrol edin. 3. İşlem uzun süre pending kaldıysa cüzdandaki «Speed up» (daha yüksek ücretle değiştirme) veya «Cancel» (aynı nonce ile daha yüksek gas'lı boş bir tx gönderip değiştirme) özelliğini kullanın. 4. Cüzdan gas tahmini yapamıyorsa RPC'yi değiştirip (geçici olarak Infura/Alchemy/genel düğüm) yeniden gönderin. 5. Tahmin hatası sık tekrarlanıyorsa sorun RPC düğümünde olabilir ya da sözleşmede çok fazla hesaplama olduğu için tahmin zaman aşımına uğruyordur; ücretli düğüm kullanmanız veya sözleşmeyi adım adım çağırmanız (tek seferdeki karmaşıklığı azaltmanız) önerilir.

### 4. İşlem pending durumunda takılıyor

**Belirti:** İşlem sürekli pending kalıyor; ne başarısız oluyor ne onaylanıyor.

**Kontrol adımları:** 1. Blok gezgininde işlemin gas price'ının zincirin ortalama gas price'ına göre düşük olup olmadığına bakın. 2. Düşükse cüzdanın Speed Up özelliğiyle daha yüksek gas price kullanarak değiştirin; gelişmiş cüzdanlarda «Replace transaction» (aynı nonce, daha yüksek ücret) seçeneğini kullanın. 3. İptal etmek istiyorsanız aynı nonce ve daha yüksek gas price ile, gerçek bir işlem yapmayan bir «iptal» işlemi gönderin (riski göze alın ve işlemden önce kurtarma ifadenizi yedeklediğinizden emin olun). 4. RPC düğümünde sorun varsa (düğüm senkron değilse) düğümü değiştirip yeniden sorgulayın.

### 5. Token transferi yapıldı ama bakiye görünmüyor / sözleşme doğrulanmamış

**Belirti:** tx başarılı görünüyor ama cüzdan sayfasında token bakiyesi görünmüyor ya da sözleşme gezginde doğrulanmamış.

**Kontrol adımları:** 1. Bakiyeye doğru ağda baktığınızı doğrulayın (bazen token başka bir zincire gönderilir). 2. Yeni bir tokensa cüzdanda elle «Token ekle»yi kullanın (sözleşme adresi ve zincirin token standardıyla). 3. Sözleşme doğrulanmamışsa: gezginde (Etherscan / BaseScan / BscScan / PlasmaScan) sözleşme adresini arayın; doğrulanmamışsa tokenı ihraç edenle iletişime geçin ya da gezginin yönlendirmesiyle kaynak kodu doğrulamaya gönderin. 4. Sözleşme adresi 0x... ise, işlem başarılı ve loglarda Transfer kaydı varsa zincirde transfer gerçekleşmiştir; yalnızca cüzdan bu tokenın meta verilerini göstermiyordur.

**Çözüm önerisi:**

* Token sözleşmesini ve ondalık basamak (decimals) bilgisini elle ekleyin.
* Proje ekiplerinin sözleşme kaynak kodunu zincirde yayımlayıp doğrulaması, kullanıcı güvenini artıracağı için önerilir.

### 6. Onay (approve) ve çalınma riski

**Belirti:** Sözleşmeye onay verdikten sonra geri alamıyorsunuz ya da çalınmasından endişe ediyorsunuz.

**Kontrol adımları ve öneriler:** 1. Revoke.cash / Etherscan Token Approvals üzerinden yüksek tutarlı veya artık kullanmadığınız onayları görüntüleyip iptal edin. 2. Tanımadığınız sözleşmelere unlimited (sınırsız) onay vermeyin; en küçük tutarı ya da tek seferlik onayı tercih edin. 3. Onay listenizi düzenli olarak kontrol edin, gerektiğinde yüksek riskli onayları iptal edin.

### 7. Cüzdan «ağ uyuşmuyor» diyor veya zincir parametreleri hatalı

**Belirti:** MetaMask «yanlış ağa bağlısınız» hatası veriyor ya da işlem başarısız olup chain ID uyuşmuyor uyarısı çıkıyor.

**Kontrol adımları:** 1. Cüzdan ağ ayarlarındaki RPC URL ve Chain ID'nin işlem yapacağınız zincirle aynı olup olmadığını kontrol edin. 2. Özel RPC kullanıyorsanız girilen RPC'nin Chain ID ve Symbol ile eşleştiğini doğrulayın. 3. Yeni zincirlerde (Plasma, X Layer gibi) ek gas tokenı gerekip gerekmediğini mutlaka kontrol edin (OKB, XPL vb.).

### 8. Donanım cüzdanı (Ledger/Trezor) sorunları

**Belirti:** İmza sürekli bekliyor / cihaz imza isteğini algılamıyor.

**Kontrol adımları:** 1. Donanım cüzdanının yazılımının ve yönetim uygulamasının (Ledger Live) en son sürümde olduğundan emin olun. 2. Donanım cüzdanını bağlarken resmi köprü yazılımını (Ledger Live veya ilgili tarayıcı eklentisi) kullanın. 3. İmza reddedildiyse donanım cüzdanı ekranında işlem ayrıntılarının (tutar, alıcı adresi, zincir) doğru göründüğünü kontrol edin. 4. Bazı karmaşık sözleşme çağrılarında ek verilerin donanım cüzdanında elle onaylanması gerekir; ekrandaki bilgileri dikkatle okuyup onaylayın.

### 9. Sık kullanılan hızlı kurtarma adımları (ileri düzey kullanıcılar)

* RPC değiştirin: cüzdan ağ ayarlarından kararlı bir düğüm (Infura/Alchemy/QuickNode) ekleyip ona geçin.
* MetaMask hesabını sıfırlayın (yalnızca yerel işlem geçmişini temizler, varlıkları silmez): «Settings → Advanced → Reset Account». Sıfırlamadan önce kurtarma ifadenizi mutlaka yedekleyin.
* Nonce'u görüntüleyip işlemi değiştirin: blok gezgininde en güncel nonce'a bakın ve aynı nonce ile yeni bir işlem göndererek eski işlemin üzerine yazın.

**Not:** GTokenTool kullanırken sorunların %90'ı **cüzdan yapılandırmasından** veya **ağ sorunlarından** kaynaklanır.

{% hint style="success" %}
1. Sayfayı yenileyin ve ağı değiştirin.
2. Cüzdan önbelleğini temizleyin (MetaMask: Settings > Advanced > Reset).
3. Tx Hash'in gezgindeki durumunu kontrol edin.
{% endhint %}

### Hata listesi ve çözümlere hızlı bakış

| Hata mesajı | Neden | Çözüm |
| :---: | :---: | :---: |
| **Out of Gas** | Gas Limit çok düşük | Gas Limit'i elle 500k ve üzerine çıkarın. GTokenTool'un varsayılanı güvenli değerdir. |
| **Nonce Too Low/High** | Nonce çakışması | Cüzdan önceki işlemin onaylanmasını bekliyordur; ya da bir sonraki Nonce'u elle girin (gezginden kontrol edin). |
| **Insufficient Funds** | Bakiye yetersiz | Gas tokenını (BNB/ETH/OKB) kontrol edin, 0.1 birim pay bırakın. |
| **Replacement Transaction** | İşlem tekrar imzalanıyor | Önceki işlemi iptal edin ya da hızlandırın (Priority Fee'yi artırın). |
| **RPC Error / Network Not Found** | RPC çalışmıyor | Yedek RPC kaynak listesindeki başka bir düğüme geçin. |
| **User Rejected** | İmza reddedildi | Açılan pencerenin doğru olduğunu kontrol edip cüzdanı yeniden bağlayın. |
| **Contract Deployment Failed** | Sözleşme kodunda sorun | Parametreleri kontrol edin (toplam arz >0, özel karakter yok). Test ağında doğrulayın. |
| **Low Gas Price** | Bahşiş çok düşük | Priority Fee'yi 1 Gwei ve üzerine çıkarın. |
| **Execution Reverted** | Sözleşme mantığı hatası | Tx ayrıntısına bakın; en sık nedeni LP havuzunun var olmamasıdır. |
| **MetaMask Stuck** | Gas tahmini hatası | «Advanced Gas» seçeneğini açıp değerleri elle girin. |

**Sorun hâlâ çözülmedi mi?** [Resmi Telegram grubuna](https://t.me/gtokentool) katılıp ekran görüntüsüyle yardım isteyin.

### GTokenTool'a bağlanın <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeler için bizi takip edin](https://x.com/gtokentool)
* **Resmi belgeler**: [GitBook belgelerine göz atın](https://docs.gtokentool.com/)
* **Açık kaynak kodu**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberleri**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> Risk uyarısı ve feragatname
>
> GTokenTool bu duyuruyu önceden bildirimde bulunmaksızın, herhangi bir zamanda tamamen kendi takdirine göre değiştirme, düzenleme veya yürürlükten kaldırma hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca genel bilgi amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük dalgalanma gösterir; sanal varlıklara yatırım yapmak ve işlem açmak ciddi risk taşır. **Lütfen dikkatli yatırım yapın.**
