---
description: "Kara delik temettülü token: işlem vergisinin bir kısmı yakılır, bir kısmı yakanlara ödül olarak gider; BSC dağıtım ücreti 0.01 BNB."
---

# Kara delik temettülü token çıkarma rehberi

**[Aracı aç](https://www.gtokentool.com/tr/tokenfactory?chainId=56)** <!-- tool-cta -->

Kara delik temettülü token, alım satım işlemlerinden işlem ücreti alır: bir kısmı kara delik adresine aktarılıp yakılır, bir kısmı da tokenını kara delik adresine bizzat gönderen sahiplere ödül olarak dağıtılır. Temettünün hangi tokenla ödeneceği ve verginin nasıl paylaştırılacağı dağıtım sırasında belirlenir; temettü tokenı dağıtımdan sonra değiştirilemez.

Temettü gerçek işlem hacmine ve kullanıcıların kendi isteğiyle yaptığı yakma işlemlerine dayanır; kendiliğinden oluşmaz. Bu tür sözleşmelerin mantığı karmaşıktır ve işlem gas’ı yüksektir; ETH gibi gas’ı pahalı zincirlerde kullanılması önerilmez.

## Video rehberi

{% embed url="https://www.youtube.com/watch?v=N_6A1fiSdr8" %}

## Önkoşullar

1. Bir EVM cüzdanı: MetaMask veya hedef ağı destekleyen herhangi bir tarayıcı cüzdanı. Kurulum adımları için [MetaMask cüzdan kurulum rehberi](../fu-zhu-xin-xi/metamask-installation.md).
2. Ücret: BSC’de kara delik temettülü tokenın platform dağıtım ücreti **0.01 BNB**’dir; diğer ağlarda oluşturma sayfasında gösterilen tutar geçerlidir. Zincir üstü gas ayrıca ödenir.
3. Token bilgileri: ad, sembol, ondalık basamak (varsayılan 18) ve toplam arz. Ondalık basamak ve toplam arz zincire yazıldıktan sonra değiştirilemez.
4. Pazarlama cüzdanı: pazarlama işlem ücretlerini alacak adres; «Geçerli cüzdanı kullan» ile hızlıca doldurabilirsiniz.
5. Temettü ayarları: borsa/yönlendirici, taban havuz tokenı ve temettü tokenı. Taban havuz tokenı ve temettü tokenı için standart, vergisiz ERC-20 kullanın; temettü tokenı dağıtımdan sonra değiştirilemez.

## Adımlar

### 1. Ağı seçin ve cüzdanı bağlayın

Token çıkarma sayfasını [https://www.gtokentool.com/tokenfactory?chainId=56](https://www.gtokentool.com/tokenfactory?chainId=56) açın, üst kısımdaki ağ menüsünden ağı seçin, sağ üstteki «Cüzdanı bağla»ya tıklayıp **Injected** seçeneğini (MetaMask gibi tarayıcı eklentisi cüzdanları) seçin.

<figure><img src="../.gitbook/assets/en-bsc-network-2026-12.png" alt=""><figcaption><p>Ağı üst kısımdaki ağ menüsünden seçin</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-bsc-connect-2026-12.png" alt=""><figcaption><p>Cüzdanı bağlarken Injected seçeneğini seçin</p></figcaption></figure>

### 2. Kara delik temettüsünü seçin ve temel bilgileri girin

«Token türünü seç» bölümünde **Kara delik temettüsü** seçeneğine tıklayın, ardından token adını, sembolünü, ondalık basamağını, toplam arzı ve pazarlama cüzdanı adresini doldurun.

<figure><img src="../.gitbook/assets/en-blackhole-form1-2026-12.png" alt=""><figcaption><p>Kara delik temettüsünü seçin ve temel bilgileri doldurun</p></figcaption></figure>

### 3. İşlem çiftini ve temettüyü girin

«İşlem çifti ve temettü» bölümünde borsa/yönlendiriciyi, taban havuz tokenını ve temettü tokenını seçin; örneğin PancakeSwap V2 + BNB + BNB.

Aşağıdaki «Özellik seçenekleri»ni ihtiyacınıza göre açın; her anahtar açıldığında kendi ayrıntılı ayarlarını gösterir:

* **Açılış ayarları**: hemen açılış veya planlanan saat; açılmazsa token çıkarıldıktan sonra alım satım kapalı kalır, konsoldan daha sonra açabilirsiniz.
* **Alım/satım işlem ücreti ayarları**: alım ve satım vergisi ayrı ayrı ayarlanır ve oransal olarak pazarlama cüzdanına, kara deliğe, likidite havuzuna ve temettüye paylaştırılır.
* **Bot engelleme**: açılıştan sonra belirlenen saniye içinde işlem yapan adresler kara listeye alınır.
* **Token sahibi adresi ekleme**: her işlemde rastgele birkaç adrese en küçük birimden token dağıtılır.
* **Alım limiti**: tek işlemdeki alım satımı ve tek adresin maksimum pozisyonunu sınırlar.
* **Transfer işlem ücreti**: cüzdanlar arası transferlerden de vergi kesilir (varsayılan olarak vergi yalnızca DEX alım satımında kesilir).
* **Referans iadeleri**: kullanıcı, üst kaydını bağlamak için bu tokendan 1 adet transfer eder ve kademeye göre iade alır.

<figure><img src="../.gitbook/assets/en-blackhole-form2-2026-12.png" alt=""><figcaption><p>İşlem çiftini ve temettü tokenını seçin, özellik seçeneklerini ihtiyaca göre açın</p></figcaption></figure>

### 4. Ücreti kontrol edin ve dağıtın

Sayfada «Dağıtım» bölümüne inin, platform dağıtım hizmet ücretinin **0.01 BNB** olduğunu doğrulayın; cüzdanın ağ ücreti ayrıca hesaplanır. «Token oluştur»a tıklayın, cüzdanınızda ağı, platform ücretini ve gas’ı kontrol edip işlemi onaylayın ve zincire yazılmasını bekleyin.

<figure><img src="../.gitbook/assets/en-blackhole-fee-2026-12.png" alt=""><figcaption><p>Platform ücretini kontrol edip «Token oluştur»a tıklayın</p></figcaption></figure>

### 5. Dağıtım tamamlandıktan sonra

Sayfa sözleşme adresini ve «Token yönetimi» girişini gösterir. Token oluşturulduktan sonra yalnızca transfer edilebilir, henüz alınıp satılamaz; alım satım için havuz oluşturma aracından likidite eklemeniz gerekir.

## Sonuç ve önemli notlar

* Temettü tokenı dağıtım sırasında sabitlenir, sonradan değiştirilemez.
* Kara delik adresinin özel anahtarı yoktur (`0x000000000000000000000000000000000000dEaD`); yakma işlemi geri alınamaz.
* Varsayılan olarak vergi yalnızca DEX alım satımında kesilir; transfer işlem ücretini açarsanız cüzdanlar arası transferlerden de kesilir.
* Temettü gerçek işlem hacmine ve yakma davranışına bağlıdır; hacim düşükken temettü çok az olur.
* Mantığı karmaşık olduğu için işlem gas’ı standart tokendan yüksektir; gas’ı pahalı zincirlerde kullanılması önerilmez.

## Sıkça sorulan sorular

### S: Temettü nasıl hesaplanıyor?

**C:** Kullanıcının yaktığı miktarın ağ genelindeki toplam yakma miktarına oranına göre ağırlıklı dağıtım yapılır; ne kadar çok yakarsanız payınız o kadar yükselir. Temettü tokenı ve dağıtım oranları dağıtım sırasında belirlenir.

### S: Temettü tokenını değiştirebilir miyim?

**C:** Hayır. Temettü tokenı dağıtım sırasında sözleşmeye yazılır ve dağıtımdan sonra değiştirilemez.

### S: Transferden vergi kesilir mi?

**C:** Varsayılan olarak vergi yalnızca DEX alım satımında kesilir, cüzdanlar arası transferlerde kesilmez. «Transfer işlem ücreti»ni açarsanız transferlerden de kesilir.

### S: Çıkardıktan hemen sonra alım satım yapılabilir mi?

**C:** Hayır. Önce havuz oluşturma aracından likidite eklemeniz gerekir; ancak o zaman token alınıp satılabilir.

## GTokenTool ile bağlantı <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
