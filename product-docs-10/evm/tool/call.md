---
description: "Sözleşme adresini ve ABI’yi yapıştırın; herhangi bir sözleşme metodunu okuyun veya yazın, tek seferlik ya da tekrarlı çalıştırın."
---

# Sözleşme çağrı aracı: ABI yapıştırıp herhangi bir sözleşmeyi okuyup yazma

**[Aracı aç](https://www.gtokentool.com/tr/tool/call?chainId=56)** <!-- tool-cta -->

Sözleşme adresini ve ABI’yi yapıştırın; sayfa ABI’ye göre tüm okunabilir ve yazılabilir metotları otomatik listeler. Okuma metotlarında parametreleri girip doğrudan sonucu alırsınız, imza gerekmez. Yazma metotlarında çalıştırma sayısı ve aralık ayarlanabilir: 1 girerseniz tek çağrı, N girerseniz sırayla N kez tekrar eder.

## Önkoşullar

1. Sözleşme çağrı aracını açın: [https://www.gtokentool.com/tool/call?chainId=56](https://www.gtokentool.com/tool/call?chainId=56), üst çubuktan sözleşmenin bulunduğu ağa geçin.
2. Sözleşme adresini ve **JSON biçimindeki ABI**’yi hazırlayın: blok gezgininin Contract sekmesinden olduğu gibi kopyalayabilirsiniz, biçimi elle değiştirmeyin.
3. Salt okunur metotlar için cüzdan gerekmez; yazma metotları için cüzdanı bağlayın (her işlemi onaylarsınız) veya yerel özel anahtar girin (işlem başına onay istemez); gas için yeterli yerel coin bulundurun.

## Adımlar

### 1. Sözleşme adresini ve ABI’yi girip ayrıştırın

«Sözleşme ve ABI» kartına adresi girin, ABI’yi yapıştırın ve `ABI’yi ayrıştır`a tıklayın. Ayrıştırma başarılı olduğunda altında `Okunabilir metot X · Yazılabilir metot Y` görünür. Ayrıştırılan sözleşmeler bu tarayıcıdaki «Kayıtlı sözleşmeler» açılır listesine eklenir; sonraki sefer doğrudan seçebilirsiniz.

<figure><img src="../../.gitbook/assets/en-tool-call-abi.png" alt=""><figcaption><p>ABI’yi yapıştırıp okunabilir / yazılabilir metot sayılarını görün</p></figcaption></figure>

### 2. Çağırmak istediğiniz metodu seçin

«Metot seç» kartı salt okunur ve yazma olmak üzere iki gruba ayrılır; düğmelerin üzerinde tam imza yazar, örneğin `balanceOf(address)`, `transfer(address,uint256)`.

<figure><img src="../../.gitbook/assets/en-tool-call-methods.png" alt=""><figcaption><p>Salt okunur ve yazma metotları iki grupta listelenir</p></figcaption></figure>

### 3. Parametreleri girip okuyun

Salt okunur bir metot seçtikten sonra alan ipuçlarına göre parametreleri girin (dizileri virgülle ayırın) ve `Oku`ya tıklayın. Sonuç «Yürütme sonucu» kartında görünür: `Toplam 1 kez: başarılı 1 · başarısız 0`; altında kaçıncı çağrı olduğu, durum ve dönüş değeri yer alır.

<figure><img src="../../.gitbook/assets/en-tool-call-read.png" alt=""><figcaption><p>balanceOf okunduktan sonra ham uint256 değeri döner</p></figcaption></figure>

Dönüş değeri zincirdeki ham değerdir, ondalık basamağa göre çevrilmez: ERC-20 bakiyesini kendiniz `10^decimals` değerine bölmelisiniz; görseldeki sayıyı 10^18’e bölerseniz token miktarını elde edersiniz.

### 4. Yazma metotları: sayı ve aralık ayarlayın

Yazma metodu seçtiğinizde «Çağrı biçimi» kartı da açılır: `Çağrı sayısı` alanına 1 yazarsanız tek çağrı olur, en fazla 50 girilebilir; `Turlar arası bekleme (ms)` alanına 0 yazarsanız bir tur biter bitmez sonraki başlar, en fazla 60000 ms. İmzalama yöntemi iki seçenekten biri: `Bağlı cüzdan (her işlemde onay)` veya `Yerel özel anahtar (işlem başına onay yok)`.

<figure><img src="../../.gitbook/assets/en-tool-call-loop.png" alt=""><figcaption><p>Yazma metotlarında sayı, aralık ve imzalama yöntemi ayarlanabilir</p></figcaption></figure>

Yazmadan önce `Statik çağrı (gas harcamaz)` ile bir kez deneyip dönüş değerini veya somut hata nedenini görebilirsiniz; sorun yoksa `İşlemi gönder` veya `İşlemi N kez tekrarla`ya tıklayın. Döngü sırasında `Durdur`a basmak yalnızca sonraki turları etkiler; gönderilmiş işlemler geri alınamaz.

## Sonuç ve önemli notlar

* Her tur bir önceki turun makbuzunu bekleyip sonra gönderir, sıra zincirdekiyle aynıdır. Bir tur başarısız olursa varsayılan olarak hemen durur; tüm turları tamamlamak istiyorsanız «Bir tur başarısız olursa devam et» kutusunu işaretleyin.
* Çağrı sayısı en fazla 50, turlar arası bekleme en fazla 60000 ms; aralık dışındaki değerler düğmeye basıldığında engellenir.
* Özel anahtar yalnızca açık sayfanın belleğinde imzalama için kullanılır; yüklenmez, yerel depoya yazılmaz, sayfa yenilendiğinde silinir. Döngü kullanacaksanız yalnızca bu iş için ayırdığınız geçici bir cüzdan girin.
* Metot `payable` ise `Tur başına eklenecek yerel coin` her işlemle birlikte gönderilir; sayı × tutar bakiyeden düşer.
* Salt okunur metotlar her zaman tek okuma yapar; sayı ve aralık ayarı yoktur, gas da tüketmez.

## Sıkça sorulan sorular (SSS)

### S: Açık kaynağı olmayan, doğrulanmamış sözleşmeler çağrılabilir mi?

**C:** Evet. Bu araç yalnızca ABI’ye bakar, sözleşmenin doğrulanmış olmasını şart koşmaz; ABI ile sözleşmenin gerçek metotları uyuşmazsa çağrı başarısız olur.

### S: Okuma sonucu neden uzun bir sayı olarak geliyor?

**C:** O değer ham `uint256` değeridir. Token bakiyesi, toplam arz gibi sayıları token ondalık basamağına göre (genelde 18) okunabilir miktara çevirmeniz gerekir.

### S: 50 kez döngü aynı anda mı gönderiliyor?

**C:** Hayır. Her tur bir öncekinin makbuzunu bekler ve nonce sırasına göre çalışır; aralık ayarı iki tur arasındaki bekleme süresini belirler.

### S: Girdiğim özel anahtar yükleniyor mu?

**C:** Hayır. Özel anahtar yalnızca tarayıcıda yerel olarak imzalar; yüklenmez, diske yazılmaz, sayfayı yenilediğinizde veya kapattığınızda yok olur. Büyük tutarlı fonların durduğu cüzdanı kullanmayın.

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
