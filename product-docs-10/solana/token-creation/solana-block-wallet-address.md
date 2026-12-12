---
description: "Tokenın dondurma yetkisiyle tek bir hesabı ya da sahip hesaplarını toplu hâlde dondurun veya dondurmayı kaldırın."
---

# Solana’da hesap dondurma rehberi

**[Aracı aç](https://sol.gtokentool.com/tr/Token/management/actions/freeze)** <!-- tool-cta -->

Hesap dondurma aracı, dondurma yetkisini (Freeze Authority) elinde tutan proje ekiplerinin belirli kullanıcıların token hesaplarını kilitlemesini sağlar. Hesap dondurulduğunda o token ne o hesaba gönderilebilir ne de hesaptan çıkarılabilir; bu, zincir üstünde “karalisteye alma” gibi çalışır. Dondurma daha sonra her an kaldırılabilir. SPL ve Token-2022 tokenları desteklenir.

Yaygın kullanım: hack veya token hırsızlığı durumunda çalınan varlıkları dondurup transferi durdurmak; kötü niyetli kullanıcıların ve botların proje tokenı üzerindeki işlemlerini sınırlamak. Araç tek adresle çalışmayı desteklediği gibi, önce sahip hesaplarını filtreleyip toplu işlem de yapabilir.

## Önkoşullar

1. Token oluşturulurken dondurma yetkisi elinizde tutulmuş olmalı ve şu anda bağlı cüzdan dondurma yetkisinin adresi olmalı. Dondurma yetkisinden vazgeçildiyse bu özellik kullanılamaz.
2. Dondurulacak (veya dondurması kaldırılacak) hedef adres: sahip cüzdan adresi ya da token hesabı adresi olabilir.
3. Cüzdanda ücretleri ve zincir üstü ağ ücretini karşılayacak yeterli SOL bulunmalı. Sayfanın sağındaki “İşlem özeti” bu işlemin ücretini gösterir (ekran görüntüsünde tek dondurma 0.05 SOL, toplu dondurma adres başına 0.0001 SOL; geçerli olan sayfada görünen değerdir).

## Adımlar

### 1. “Hesap dondur” sayfasını açın ve cüzdanı bağlayın

Hesap dondurma sayfasını açın: [https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze](https://sol.gtokentool.com/zh-CN/Token/management/actions/freeze)

Cüzdanı bağlayın ve ağ düğümü olarak **Main** (ana ağ) seçin.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-connect-modal.png" alt=""><figcaption><p>Cüzdanı bağlama ve ağ seçimi</p></figcaption></figure>

### 2. İşlem yöntemini seçin: tek dondurma / dondurmayı kaldırma

Sayfanın üstünde iki yöntem var: “Dondur / dondurmayı kaldır” tek adres için kullanılır; “Toplu dondur / dondurmayı kaldır” ise sahip adreslerini filtreleyip toplu işlem yapar (4. adıma bakın).

Tek işlem için “Dondur / dondurmayı kaldır”a tıklayın. Bu, bir sahip cüzdanını veya token hesabını dondurur ya da dondurmasını kaldırır. Dondurulmuş hesap o tokenı ne alabilir ne de gönderebilir.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-single.png" alt=""><figcaption><p>Tek dondurma</p></figcaption></figure>

### 3. Adresi girin, “Dondur” veya “Dondurmayı kaldır”ı çalıştırın

Önce “Token adresi” alanına token adresini girin. Yükleme tamamlandığında sağdaki “İşlem özeti” dondurma yetkisi adresini ve bağlı cüzdanın yetkiye sahip olup olmadığını gösterir (yalnızca “Bağlı cüzdan yetkiye sahip” yazdığında devam edebilirsiniz).

<figure><img src="../../.gitbook/assets/en-soltok-freeze-token.png" alt=""><figcaption><p>Token adresi girme</p></figcaption></figure>

Ardından “İşlem adresi” bölümünde sırasıyla şunları tamamlayın:

1. **Adres türü**: “Sahip cüzdan adresi” veya “Token hesabı adresi”ni seçin.
2. **Adres**: İşlem yapılacak adresi girin.
3. **Yapılacak işlem**: “Dondur” veya “Dondurmayı kaldır”ı seçin.

Doldurduktan sonra sağdaki işlem özeti token sembolünü, hedef adresin bakiyesini ve dondurma durumunu gösterir. Kontrol ettikten sonra sağdaki düğmeye tıklayın ve işlemi cüzdanda onaylayın.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-target.png" alt=""><figcaption><p>Adres türünü seçme, adresi girme ve yapılacak işlemi seçme</p></figcaption></figure>

### 4. Toplu dondurma / dondurmayı kaldırma

Aynı anda birden fazla adresi işlemek gerektiğinde “Toplu dondur / dondurmayı kaldır”a tıklayın. Araç önce sahip adreslerini filtreler, sonra seçilen hesaplarda dondurma veya dondurmayı kaldırma işlemini topluca uygular.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk.png" alt=""><figcaption><p>Toplu dondurma</p></figcaption></figure>

**① Token adresini girin**: Tek işlemde olduğu gibi önce token adresini girin.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-token.png" alt=""><figcaption><p>Token adresi girme</p></figcaption></figure>

**② Adres türünü ve yapılacak işlemi seçin**: Adres türü olarak “Sahip cüzdan adresi” veya “Sahip hesabı adresi” seçilebilir; yapılacak işlem için “Dondur” ya da “Dondurmayı kaldır”ı seçin.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-type.png" alt=""><figcaption><p>Adres türü ve yapılacak işlemi seçme</p></figcaption></figure>

**③ Filtre koşullarını ayarlayın (isteğe bağlı)**: “Pozisyon değeri” (≥ kaç SOL) ve “Token bakiyesi” (≥ kaç) alanlarını doldurabilirsiniz. Pozisyon değeri güncel fiyata göre token miktarına çevrilir; iki alan da doldurulursa koşullardan birini sağlayan adresler listede kalır.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-filters.png" alt=""><figcaption><p>Pozisyon değeri ve token bakiyesi isteğe bağlı</p></figcaption></figure>

**④ Beyaz listeyi girin (isteğe bağlı)**: Her satıra bir cüzdan adresi yazın. Beyaz listedeki adresler dondurulmaz.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-allowlist.png" alt=""><figcaption><p>Beyaz liste (hariç tutulanlar)</p></figcaption></figure>

**⑤ Dondurma listesini oluşturun**: “Sahip cüzdan adreslerini sorgula”ya tıklayın; koşulları sağlayan adresler “karalisteye” eklenir ve adres sayısı gösterilir. Listeyi tek tek kontrol edin, ardından toplu işlemi gönderin ve işlemi cüzdanda onaylayın.

<figure><img src="../../.gitbook/assets/en-soltok-freeze-bulk-query.png" alt=""><figcaption><p>Sahip cüzdan adreslerini sorgulama ve dondurma listesini oluşturma</p></figcaption></figure>

## Sonuç ve önemli notlar

* İşlem tamamlandıktan sonra tek işlem bölümünde adresi yeniden girip sağdaki “Dondurma durumu” alanından sonucu kontrol edebilirsiniz.
* Dondurma yalnızca dondurulan hesabı etkiler, tokenın genel dolaşımını etkilemez.
* Toplu dondurmadan önce karalisteyi ve beyaz listeyi dikkatle kontrol edin; normal kullanıcıları yanlışlıkla dondurmayın. Yanlışlıkla dondurulan hesabın dondurması “Dondurmayı kaldır” ile geri alınabilir.

## Sıkça sorulan sorular (SSS)

### Q: Karalisteye alma (dondurma) özelliği nedir?

**A:** Hesap dondurma, bir hesabın o tokenla giriş ve çıkışını geçici olarak sınırlamak demektir. Dondurulmuş hesap, dondurma kaldırılana kadar tokenı alamaz, gönderemez ve işlem yapamaz.

### Q: Hangi cüzdanlar hesap dondurabilir?

**A:** Dondurma işlemini yalnızca o tokenın Freeze (dondurma) yetkisini elinde tutan cüzdan yapabilir.

### Q: Dondurulmuş hesap token alabilir mi?

**A:** Hayır. Dondurulmuş hesap o tokenı ne alabilir ne de gönderebilir.

### Q: Hesap dondurulduktan sonra dondurma nasıl kaldırılır?

**A:** Freeze yetkisini elinde tutan cüzdan bu sayfadan istediği zaman dondurmayı kaldırabilir: yapılacak işlem olarak “Dondurmayı kaldır”ı seçin.

### Q: Hesap dondurmak tokenın normal dolaşımını etkiler mi?

**A:** Yalnızca dondurulan hesabı etkiler, tokenın genel dolaşımını etkilemez.

## GTokenTool’a bağlanın <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram topluluğu**: [Resmi gruba katılın](https://t.me/gtokentool)
* **Twitter (X)**: [Son gelişmeleri takip edin](https://x.com/gtokentool)
* **Resmi belgeler**: [GitBook belgelerini görüntüleyin](https://docs.gtokentool.com/)
* **Açık kaynak**: [GitHub deposunu ziyaret edin](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **Video rehberleri**: [YouTube kanalına abone olun](https://www.youtube.com/@GTokenTool)

> **Risk uyarısı ve feragatname**
>
> GTokenTool bu duyuruyu önceden haber vermeden, dilediği zaman ve tamamen kendi takdirine bağlı olarak değiştirme veya iptal etme hakkını saklı tutar.
>
> Yukarıdaki bilgiler yalnızca referans amaçlıdır. GTokenTool bu platformdaki hiçbir sanal varlık, ürün veya kampanya için tavsiye ya da garanti vermez. Sanal varlıkların fiyatları büyük dalgalanmalar gösterir; sanal varlıklarda işlem yapmak yüksek risk taşır. **Lütfen dikkatli yatırım yapın.**
