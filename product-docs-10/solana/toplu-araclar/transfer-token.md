---
description: 'Solana toplu transfer: tek imza ile birçok adrese SOL veya SPL token gönderin.'
icon: list
---

# Solana toplu transfer rehberi

GTokenTool toplu transfer aracı, **tek bir cüzdandan** birçok adrese SOL veya SPL token gönderir: tokeni girin, alıcıları ve tutarları yapıştırın/yükleyin, onaylayın ve partiler halinde imzalayın. Airdrop, ödül dağıtımı ve çoklu cüzdan fonlaması için uygundur.

Platform ücreti **işlem başına 0.004 SOL**. SOL işlem başına en fazla **19** adres; SPL en fazla **8**. Uzun listeler birden fazla işleme bölünür ve birden fazla imza ister.

## Video eğitim

{% embed url="https://youtu.be/ohBvBowS-yQ" %}

## Hazırlık

1. Bir Solana cüzdanı ([Phantom cüzdan kurulum rehberi](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. Göndereceğiniz SOL veya SPL tokenler ve alıcı adres listesi.
3. Yeterli SOL bırakın: hizmet ücreti ve ağ ücretleri; SOL alan yeni adresler ayrıca yaklaşık **0.001 SOL** rent ister.
4. Ağ olarak **Mainnet (Main)** seçin. Demo ekran görüntüleri gerçek bağlantı olmadan 「Connect」 gösterebilir — cüzdanı bağlayıp mainnet kullanın.

## Adımlar

### 1. Toplu transferi açın ve cüzdanı bağlayın

Açın: [https://sol.gtokentool.com/tr/batchTool/batchTransfer](https://sol.gtokentool.com/tr/batchTool/batchTransfer)

Sağ üstte **Solana Mainnet** seçip 「Connect」e tıklayın. Bağlandıktan sonra onay panelinde bakiyeler görünür.

<figure><img src="../../.gitbook/assets/01-batch-transfer-form.png" alt="Toplu transfer formu (varlık / alıcı / onay)"><figcaption><p>Toplu transfer formu (varlık / alıcı / onay)</p></figcaption></figure>

### 2. Gönderilecek varlığı seçin

「Varlık transferi」 alanına token Mint adresini yapıştırın; **SOL göndermek için boş bırak**. Girince bakiye görünür. SPL Token-2022 ücretli tokenler desteklenir.

İlk kez SOL alan yeni adres \~**0.001 SOL** rent ister; yeni adrese SOL gönderirken **0.002 SOL** üstü önerilir.

### 3. Alıcı adresleri ve tutarları girin

「Alıcı」 düzenleyicide her satıra bir alıcı:

```
adres,tutar
```

Yalnızca adres yapıştırıp 「Tutarı otomatik doldur」ye de basabilirsiniz.

* **Dosya yükle**: adres veya `adres,tutar` listelerini içe aktarın
* **Temizle**: düzenleyiciyi temizle
* **+ Rastgele adres**: örnek rastgele adresler üret (gerçek gönderimden önce değiştirin)

Yinelenenler temizlenir ve 「Toplam cüzdan」 gösterilir. Sağdaki 「Onayla」 toplam, bakiye ve adres sayısını özetler.

### 4. Tutarları otomatik doldur (isteğe bağlı)

「Tutarı otomatik doldur」ye tıklayıp seçin:

* **Tümüne aynı tutar**: tüm adresler için aynı tutar
* **Aralıkta rastgele**: her adres için min/max arasında rastgele tutar

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-modal.png" alt="Otomatik doldurma: aynı tutar"><figcaption><p>Otomatik doldurma: aynı tutar</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/01-batch-transfer-autofill-random-range.png" alt="Otomatik doldurma: aralıkta rastgele"><figcaption><p>Otomatik doldurma: aralıkta rastgele</p></figcaption></figure>

### 5. Kontrol edip gönderin

Sağ özeti kontrol edin, 「Connect」 yanındaki gönder düğmesine basın. Her partiyi cüzdanda onaylayın.

* SOL: işlem başına en fazla 19 adres
* SPL: işlem başına en fazla 8 adres

Sınırı aşarsanız birden fazla imza gerekir. Bitince sonuç görünür.

{% hint style="info" %}
Özel anahtarlar ve imzalar tarayıcıda kalır; platform özel anahtarınızı saklamaz. Tereddütte küçük bakiyeli yeni cüzdan kullanın.
{% endhint %}

## Sonuçlar ve notlar

* Sayfada başarı ve [Solscan](https://solscan.io) kaydı (tx hash veya alıcı) partinin zincirde olduğunu gösterir.
* Ücret ve limitler sayfa altındaki uyarıya göredir (şu an 0.004 SOL/tx; SOL 19, SPL 8).
* Yeni SOL alıcıları rent öder; çok küçük tutarlar adresi sonra kullanmayı zorlaştırabilir.

## SSS

### S: Her adres farklı tutar alabilir mi?

**A:** Evet. Satır satır `adres,tutar` yazın veya 「Aralıkta rastgele」 kullanın.

### S: Alıcıları nasıl içe aktarırım?

**A:** Elle yapıştırın veya dosya yükleyin. Yalnız adres listeleri ve `adres,tutar` desteklenir.

### S: Adres ve bakiye doğru, neden başarısız?

**A:** Çoğunlukla düğüm/ağ kaynaklıdır. RPC değiştirip yenileyin; hizmet ve ağ ücreti için SOL olduğundan emin olun.

## GTokenTool ile bağlantı

* **Telegram**: [Resmi gruba katıl](https://t.me/gtokentool)
* **Twitter (X)**: [Güncellemeleri takip et](https://x.com/gtokentool)
* **Docs**: [GitBook belgelerini aç](https://docs.gtokentool.com/)
* **GitHub**: [GitHub deposu](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **YouTube**: [YouTube’a abone ol](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu önceden haber vermeden istediği zaman değiştirebilir veya iptal edebilir.
>
> Bilgiler yalnızca referans içindir. GTokenTool hiçbir sanal varlık, ürün veya kampanyayı tavsiye etmez veya garanti etmez. Fiyatlar çok oynaktır, risk yüksektir. **Dikkatli yatırım yapın.**
