---
---

# Sık kullanılan terimler

{% hint style="success" %}
**Açıklama:** Bu belgedeki örnekler BNB Chain esas alınarak hazırlanmıştır, ancak Base, Ethereum ana ağı, X Layer, Polygon ve diğer L2'ler dahil tüm EVM uyumlu zincirler için geçerlidir.

Bu ağların alt yapısı ve etkileşim biçimi büyük ölçüde aynıdır; yalnızca gerçekte kullandığınız zincire göre ağ yapılandırmasını ve yerel tokenı değiştirmeniz yeterlidir. Kavramları ve temel anlamlarını bu belgedeki açıklamalarla rahatça anlayabilirsiniz.
{% endhint %}

### Temel kavramlar

| Terim | Açıklama |
| --------------------------- | ----------------------------------- |
| İşlem (Tx) | Zincirde durum değiştiren işlem (transfer / sözleşme çağrısı). |
| **İşlem hash'i (Tx Hash)** | **İşlemin benzersiz numarası; durum sorgulamak için kullanılır.** |
| Nonce | Hesabın gönderdiği işlem sayısı; onaylanmamış bir işlemi aynı Nonce ve daha yüksek Gas ile değiştirebilirsiniz. |
| Gas / Gas Price / Gas Limit | Yürütme ücreti / birim fiyat / üst sınır; yaygın birim Gwei. |
| BNB birimleri | 1 BNB = 10^9 Gwei = 10^18 Wei. |
| RPC düğümü | Zincirle etkileşim girişi (HTTP/WS). |
| Onay sayısı | İşlemin üzerine eklenen blok sayısı; arttıkça güvenlik artar. |
| EOA / sözleşme hesabı | Dış hesaplar özel anahtarla, sözleşme hesapları kodla kontrol edilir. |

### Token ve standartlar

| Terim | Açıklama |
| ------------------ | ------------------------------------------------- |
| **BEP-20** | **BSC'nin değiştirilebilir token standardı (ERC-20'ye benzer).** |
| **BEP-721 / 1155** | **NFT ve karma standart (ERC-721/1155'e benzer).** |
| BEP-2 (Beacon zinciri) | BNB Beacon Chain'in token standardı (EVM dışı); BEP-20 ile uyumsuzdur, köprüyle dönüştürülmesi gerekir. |
| WBNB (Wrapped BNB) | Yerel BNB'yi BEP-20 tokenına sarar, sözleşmelerle etkileşimi kolaylaştırır. |
| Decimals (ondalık basamak) | Tokenın hassasiyeti, genellikle 18. |
| Mint / Burn | Token arzını artırma / yakma. |
| BEP-95 (işlem ücreti yakımı) | Ağ katmanı gas ücretinin bir kısmını anında yakar ve BNB'nin deflasyon mekanizmasını oluşturur (token sözleşmesiyle ilgisi yoktur). |
| Tokenomics | Vergi oranları, dağıtım, kilit açma gibi token ekonomisi tasarımı. |

### İşlem ve onay

| Terim | Açıklama |
| -------------------------- | --------------------------- |
| Approve / Allowance (onay / kullanım limiti) | Sözleşmenin sizin adınıza token harcamasına izin verir; istediğiniz an Revoke ile iptal edebilirsiniz. |
| Permit (EIP-2612) | İmzayla onay verir, bir zincir üstü approve işleminden tasarruf sağlar. |
| Kayma (slippage) | Kabul edilebilir fiyat değişim aralığı. |
| İşlem değiştirme (Speed Up / Cancel) | Onaylanmamış işlemi daha yüksek Gas ve aynı Nonce ile geçersiz kılma. |
| Revert (geri dönüş) | Yürütme başarısız olur ama Gas yine de harcanır. |
| Batch / Multicall (toplu çağrı) | Birden çok adımı tek seferde yürütme. |

### DEX ve likidite (AMM)

| Terim | Açıklama |
| --------------------- | ------------------------------ |
| AMM | Otomatik piyasa yapıcı model (örneğin sabit çarpım modeli); emir defteri gerekmez. |
| Likidite havuzu (LP Pool) | İki varlığın oranlı olarak yatırıldığı, işlemler için kullanılan havuz. |
| LP tokenı | Havuzdaki payınızı ve işlem ücreti gelir hakkınızı temsil eder. |
| Router / Factory (yönlendirici / fabrika) | Takas girişini sağlayan ve işlem çiftini oluşturan sözleşmeler. |
| Çoklu atlama (Multi-Hop) | Birden çok havuz üzerinden daha iyi fiyatla takas. |
| Fiyat etkisi (Price Impact) | Emir büyüklüğünün havuz fiyatına anlık etkisi; etki büyüdükçe gerçekleşen fiyat beklentiden uzaklaşır. |
| Geçici kayıp (IL) | Likidite sağlamanın, varlığı elde tutmaya göre potansiyel kaybı. |

### Güvenlik: mutlaka okunmalı

| Terim | Açıklama |
| ---------------------------- | --------------------------------------------- |
| **Kurtarma ifadesi / özel anahtar** | **Varlıkların kök kimlik bilgisi; asla ekran görüntüsü almayın, yapıştırmayın, yüklemeyin.** |
| **Sınırsız onay riski** | **Maksimum onay kötüye kullanılabilir; sabit tutarlı onay verin ve düzenli olarak Revoke edin.** |
| Maksimum işlem / bakiye limiti (MaxTx / MaxWallet) | Bazı tokenlar tek işlem ve tek adres bakiyesine üst sınır koyar; sınır aşılırsa işlem başarısız olur ya da satış yapılamaz. Emir vermeden önce mevcut değerleri ve üst sınırları mutlaka kontrol edin. |
| Rug Pull | LP'nin çekilmesi ya da ek basım ardından satış yapılarak fiyatın çökertilmesi. |
| Kara liste / vergi oranı / işlem anahtarı | Yönetici değiştirebilir; sözleşme yetkilerini mutlaka kontrol edin. |
| Yükseltilebilir proxy (Proxy) | Mantık sözleşmesi değiştirilebilir; multisig + zaman kilidi gerektirir. |
| Sahte sözleşme adresi | Yalnızca yetkili kaynaklara ve resmi duyurulara güvenin. |
| MEV / sandviç saldırısı | Yüksek kayma nedeniyle işlemin önüne ve arkasına işlem yerleştirilmesi. |
| Airdrop / dust saldırısı (Airdrop / Dusting) | Tanımadığınız tokenlar küçük tutarlarla gönderilerek sizi işlem yapmaya veya onay vermeye yönlendirilir; kaynağı belirsiz tokenlarla işlem yapmayın, onay vermeyin. |

{% hint style="info" %}
**Asgari kontrol listesi:**

* Sözleşme doğrulanmış mı?
* Yetkiler vergi oranını, kara listeyi, duraklatmayı veya ek basımı değiştirebiliyor mu?
* LP kilitli mi?
* Multisig + zaman kilidi var mı?
{% endhint %}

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
