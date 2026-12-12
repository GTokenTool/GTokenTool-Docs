---
description: "GTokenTool’un 7 token türü arasındaki mekanizma farkları ve seçim önerileri: standart, kara delik temettüsü, pazarlama geri dönüşü, sahiplere temettü, LP temettüsü, bileşik faiz, NFT temettüsü."
---

# Token türleri (7)

Türü, oluşturma sayfasındaki «Token türünü seç» bölümünde bir kez seçersiniz; tür, sözleşmenin işlem mekanizmasını ve ücret yapısını belirler. Yanlış tür seçilirse tek çözüm yeniden dağıtmaktır, bu yüzden önce aşağıdaki tabloyla ihtiyacınızı netleştirin.

## Video rehberi

{% embed url="https://youtu.be/ez5duspVQEc" %}

| Tür | Mekanizma | Kimler için | BSC ücreti | Dikkat |
| --- | --- | --- | --- | --- |
| [Standart token](../evm/start/duo-lian-zhi-chi.md) | İşlem vergisi ve ek mekanizma yok, sözleşme temiz | Genel amaçlı sözleşme isteyen, sonrasında kendi yöneteceği projeler | 0.05 BNB | Cüzdanlar, DEX’ler ve blok gezginleri tarafından standart token olarak tanınır |
| [Kara delik temettüsü](black-hole-dividends.md) | İşlem ücreti kara delik adresine gönderilip yakılır, sahiplere temettü ağırlığına dönüşür | Deflasyonist model kurmak, işlem hacmiyle token sahiplerini desteklemek isteyenler | 0.01 BNB; işlemlerde 0.25% kesilir | Mantığı karmaşık, işlem gas’ı yüksek; gas’ı pahalı zincirlerde kullanılması önerilmez |
| [Pazarlama geri dönüşü](liquidity-generator-token.md) | İşlem vergisi pazarlama cüzdanına akar ve otomatik geri alımla likiditeye eklenir | Uzun vadeli tanıtım bütçesi olan, sürekli operasyon fonuna ihtiyaç duyan projeler | 0.05 BNB | Alım ve satım vergisi ayrı ayrı ayarlanabilir |
| [Sahiplere temettü](baby-token.md) | İşlem vergisi, sahiplik payına göre ana akım bir tokenla sahiplere dağıtılır | Topluluk odaklı projeler, uzun vadeli elde tutmayı teşvik edenler | 0.05 BNB | Başlangıç eşiği ve minimum elde tutma miktarı ayarlanabilir; gas yüksek |
| [Havuz ekleme (LP temettüsü)](add-pool-lp-dividend-token.md) | İşlem vergisi oransal olarak LP sahiplerine dağıtılır | Havuzu derinleştirmek, kaymayı (slippage) azaltmak isteyenler | 0.05 BNB | Temettü dağıtılacak LP olması için kullanıcıların önce likidite eklemesi gerekir |
| [Bileşik faiz (sahiplere faiz)](interest-bearing-token.md) | Cüzdanda tutulan bakiye otomatik olarak bileşiklenir, bakiye zamanla büyür | Uzun vadeli elde tutmayı teşvik eden, hemen satmayı düşünmeyen projeler | 0.05 BNB | Faiz başlamadan önce parametreler değiştirilebilir, başladıktan sonra kilitlenir; faiz kapatılırsa getiri oluşmaz, sonra yeniden açılabilir |
| [NFT temettüsü + LP temettüsü](nft-dividend-token.md) | İşlem vergisi hem NFT sahiplerine hem LP’lere dağıtılır | NFT topluluğu olan, NFT’yi tokena bağlamak isteyenler | 0.05 BNB | Önce bir NFT sözleşmesi gerekir; NFT ve LP temettü ağırlıkları ayarlanabilir |

Tablodaki tutarlar BSC standart token içindir. ETH, Base ve Arbitrum 0.02 ETH, X Layer 0.2 OKB, Core 1 CORE; diğer zincirler ve diğer türler için oluşturma sayfasında gösterilen tutar geçerlidir, zincir üstü gas ayrıca hesaplanır. 7 türün her zincirde gerçekte hangi seçeneklerle sunulduğu oluşturma sayfasına bağlıdır.

## Nasıl seçilir: önce üç soruyu yanıtlayın

1. **İşlem vergisi gerekiyor mu?** Gerekmiyorsa standart tokenı seçin; sözleşme daha basit olur, sonradan araç bağlarken de kısıtlama yaşamazsınız.
2. **Vergi kime gidecek?** Token sahiplerine gidecekse sahiplere temettü, tanıtıma dönecekse pazarlama geri dönüşü, havuzu derinleştirecekse LP temettüsü, deflasyon hedefliyorsanız kara delik temettüsü.
3. **Elinizde başka bir varlık var mı?** NFT topluluğunuz varsa NFT temettüsünü üstüne ekleyebilirsiniz; bileşik büyümeyle oynamak istiyorsanız bileşik faizli tokenı seçin.

## Ücretler platformun komisyonu değildir

Kara delik temettüsünde işlem tutarı üzerinden kesilen 0.25%, token sözleşmesi tarafından uygulanır ve platform hizmet ücretiyle ilgisi yoktur. Platform hizmet ücreti yalnızca dağıtım sırasında bir kez alınır; tutar için [Hizmet ücretleri](../fu-wu-fei-yong.md) sayfasına bakın.

## Sıkça sorulan sorular

### S: Vergili bir tür seçtim, vergi oranını sonradan değiştirebilir miyim?

Bu, seçtiğiniz türün sözleşmesinde değişiklik girişi olup olmamasına bağlıdır; oluşturma sayfası bunu belirtir. Değişiklik girişi olmayan türlerde vergi oranı dağıtım sırasında sabitlenir.

### S: Bileşik faizli tokenda parametreler ne zaman kilitleniyor?

Faiz başlamadan önce dağıtım parametrelerini değiştirebilirsiniz; faiz başladığı anda parametreler kilitlenir ve artık değiştirilemez. Faizi kapatmak yalnızca getiri üretimini durdurur, sonrasında yeniden açabilirsiniz.

### S: Aynı zincirde hem standart hem temettülü token çıkarabilir miyim?

Evet. İki ayrı dağıtım yaparsınız, birbiriyle ilgisi olmayan iki sözleşme elde edersiniz ve her biri için platform hizmet ücreti ayrıca alınır.

### S: Tür ile zinciri nasıl birleştireceğim?

Türler tüm EVM zincirlerinde geçerlidir ve akış aynıdır. Önce bu sayfada türü seçin, ardından [zincire göre tek tıkla token çıkarma rehberlerinden](biao-zhun-dai-bi/README.md) zinciri ve giriş noktasını belirleyin.

