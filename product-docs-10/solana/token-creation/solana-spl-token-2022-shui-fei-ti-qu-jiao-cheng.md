---
description: "Çekim yetkisi cüzdanıyla, Token-2022 transferlerinden hesaplarda bekletilen ücretleri kendi hesabınıza çekin."
---

# Solana SPL Token 2022 transfer ücretlerini çekme rehberi

Transfer ücreti eklentisi olan Token-2022 tokenlarında her transferde alınan ücret doğrudan hesabınıza gelmez; sahip hesaplarında bekletilir. Ücret çekme aracı bu bekleyen bakiyeleri tarar ve çekim yetkisi cüzdanı adına olan token hesabınıza aktarır.

Bu araç yalnızca transfer ücreti eklentisi olan Token-2022 tokenları için geçerlidir. Standart SPL tokenlar, eski tokenlar ve ücret eklentisi olmayan Token-2022 tokenlar için adres yüklendiğinde desteklenmediği bildirilir: bu tokenlar ücret bekletmez, çekilecek tutar yoktur. Ücretli token oluşturma yöntemi için [Solana SPL Token 2022 ücretli token oluşturma rehberi](token-2022-creation.md) sayfasına bakın.

## Önkoşullar

Başlamadan önce iki şeyi doğrulayın:

* **Bağlı cüzdan, tokenın mevcut çekim yetkisi (withdraw withheld authority) olmalı.** Çekim yetkisinden vazgeçilmiş veya yetki hiç tanımlanmamışsa bekleyen ücretler serbest bırakılamaz ve sahip hesaplarında kalır; transfer ücreti yapılandırmasını da yalnızca mevcut yetki cüzdanı değiştirebilir.
* **Cüzdanda en az 0.052 SOL bulunmalı.** Araç taramaya başlamadan önce ağ ücretini ve öncelik ücretini ödemek zorundadır; 0.05 SOL’luk hizmet ücreti ise son çekim işlemine eklenir.

## Adımlar

### 1. Tokenı seçin

“Ücret çekme”yi açın, cüzdandaki token listesinden bir Token-2022 tokenı seçin veya token adresini doğrudan yapıştırın. Sayfa mint’i zincir üzerinde okur ve transfer ücreti yapılandırması olup olmadığını kontrol eder.

<figure><img src="../../.gitbook/assets/en-soltokb-fee-address.png" alt=""><figcaption><p>Token-2022 tokenı girme</p></figcaption></figure>

### 2. Çekim yetkisini elinde tutan cüzdanı bağlayın

Çekim yetkisini elinde tutan cüzdanı bağlayın. Sayfada gösterilen çekim yetkisi adresi, bağlı cüzdanın adresiyle aynı olmalıdır.

<figure><img src="../../.gitbook/assets/image (290).png" alt=""><figcaption><p>Çekim yetkisi adresi ile mevcut cüzdan adresinin aynı olması</p></figcaption></figure>

### 3. Tarayın ve çekin

Taramaya tıklayın ve çekimi onaylayın. Araç tokenın tüm token hesaplarındaki bekleyen bakiyeleri (havuz kasaları ve program hesapları dahil) tarar, yalnızca bekleyen tutarı 0’dan büyük olan hesapları işleme paketler ve sayfada eşleşen hesap sayısını gösterir.

<figure><img src="../../.gitbook/assets/image (294).png" alt=""><figcaption><p>Taramaya tıklayıp çekme</p></figcaption></figure>

* Her işlem en fazla 30 hesap içerir; tüm işlemler tek bir blockhash kullanır, tek imzayla sırayla gönderilir ve her biri ayrı ayrı onaylanır.
* Bekleyen ücretler, sizin adınıza olan ve bu tokena ait ilişkili token hesabına aktarılır. Hesap yoksa ilk işlemde otomatik oluşturulur; kirası yaklaşık 0.00204 SOL’dur ve hesap sonradan kapatılarak geri alınabilir.
* Sayfa sonunda son işlemin bağlantısını verir.

## Sonuç nasıl okunur

* Çekim yeni token basmaz ve toplam arzı değiştirmez: ücret her transferde ödeyen taraftan zaten kesilmiştir; çekim yalnızca bekleyen bakiyeyi hesabınıza aktarır.
* Gerçek tutar, “transfer tutarı × ücret oranı” hesabından farklı çıkabilir: ücret oranı hem baz puan oranına hem de işlem başına üst sınıra bağlıdır; bekleyen bakiye birçok transferin toplamıdır ve oran değişikliklerinin öncesine ve sonrasına yayılabilir.
* “Çekilecek ücret yok” uyarısı genellikle transfer ücreti açıldıktan sonra henüz transfer yapılmadığı veya ücretlerin zaten çekildiği anlamına gelir. Havuza ya da program hesaplarına yapılan transferler de ücrete tabidir ve bekleyen tutara eklenir.
* Ücretleri başka bir cüzdana çekemezsiniz: çekim işlemi yetki cüzdanı tarafından imzalanır ve yalnızca onun kendi token hesabına aktarılır. Başka bir adrese çekmek için önce çekim yetkisini o adrese devretmeniz gerekir.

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
