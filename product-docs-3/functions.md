---
description: "GTokenTool mengubah alur operasional on-chain \"terbitkan token → tambah pool → kunci → distribusi massal → operasional kapitalisasi pasar\" menjadi alat siap pakai: pilih chain, langsung jalan."
---

# Ringkasan fitur

### BNB Chain (www.gtokentool.com)

| Kategori | Fitur | Ringkasan | Masuk |
| ------- | -------------- | ------------------------------------------------------- | ------------------------------------------------------------------------- |
| Penerbitan | Terbitkan token sekali klik | Standar / dividen black hole / buyback marketing / dividen pemegang / LP tambah pool / bunga pemegang / dividen NFT — 7 jenis | [tokenfactory](https://www.gtokentool.com/tokenfactory) |
| Peluncuran baru | Buat peluncuran (Rune / Inscription) | Harga satuan tetap, airdrop burn, dan batas pembelian | [createInscription](https://www.gtokentool.com/createInscription) |
| Peluncuran baru | Peluncuran baru | Rebut token baru dengan harga satuan tetap di on-chain, lihat harga, progres, dan jumlah per slot secara real-time | [fwlist](https://www.gtokentool.com/fwlist) |
| Likuiditas | Tambah / tarik likuiditas V2 | Tambah dan tarik pool biasa | [addliquidity](https://www.gtokentool.com/addliquidity) |
| Likuiditas | Buat stable pool V3 | Buat pool rentang sempit PancakeSwap V3 dengan satu token | [stableSwap](https://www.gtokentool.com/stableSwap) |
| Likuiditas | Buat pool sekaligus snipe beli | Pembuatan pool dan pembelian pertama dalam blok yang sama | [createLiquidityAndBuy](https://www.gtokentool.com/createLiquidityAndBuy) |
| Pasar internal / trading | Pasar internal Flap | Buat di pasar internal dan beli massal | [flap](https://www.gtokentool.com/flap) |
| Pasar internal / trading | Zona Four | Buat di Four.meme dan bundling buy | [bundle](https://www.gtokentool.com/bundle) |
| Pasar internal / trading | Jual sekali klik | Jual bundling banyak alamat dalam blok yang sama, mendukung FOUR / V2 / V3 | [FourSell](https://www.gtokentool.com/FourSell) |
| Massal | Transfer massal / airdrop | Kirim token ke hingga 200 alamat sekaligus | [sendertoken](https://www.gtokentool.com/sendertoken) |
| Massal | Kumpulkan aset massal | Kumpulkan aset dari banyak dompet ke satu alamat | [collection](https://www.gtokentool.com/collection) |
| Massal | Kirim NFT massal | Kirim banyak NFT sekaligus | [sendernft](https://www.gtokentool.com/sendernft) |
| Kunci | Kunci token | Kunci token sendiri secara berkala / linear | [tokenlock](https://www.gtokentool.com/tokenlock) |
| Kunci | Kunci likuiditas LP | Kunci pool sebagai bukti tidak akan kabur | [lplock](https://www.gtokentool.com/lplock) |
| Kunci | Riwayat kunci saya | Lihat riwayat kunci milik sendiri | [lockrecords](https://www.gtokentool.com/lockrecords) |
| Staking mining | Buat staking mining | Reward harian, masa kunci, dan bonus referral | [mining](https://www.gtokentool.com/mining) |
| Staking mining | Daftar staking mining | Lihat token staking, reward, dan jumlah peserta | [miningList](https://www.gtokentool.com/miningList) |
| Staking mining | Buat staking NFT | Gabungkan mining NFT dengan token reward | [pledgeNFT](https://www.gtokentool.com/pledgeNFT) |
| Staking mining | Daftar staking NFT | Reward dan peserta pool NFT | [miningListnft](https://www.gtokentool.com/miningListnft) |
| Operasional | Manajemen kapitalisasi pasar (bot) | Otomatis membuat volume / kapitalisasi pasar; keanggotaan dan bonus referral bisa dilihat | [bot](https://www.gtokentool.com/bot) |
| Operasional | IDO pra-penjualan | Atur waktu, kuota, kurs, dan bonus referral | [idov2](https://www.gtokentool.com/idov2) |
| Operasional | Tambah alamat pemegang | Menambah jumlah alamat pemegang lewat mekanisme | [increaseAddr](https://www.gtokentool.com/increaseAddr) |
| Dompet | Alat dompet | Buat massal, dompet vanity, cek saldo massal, transfer privat | [wallet](https://www.gtokentool.com/wallet) |
| Aset | Manajemen token | Kelola token yang sudah diterbitkan | [managetokens](https://www.gtokentool.com/managetokens) |
| Alat | Buat NFT | Terbitkan NFT sekali klik | [nft](https://www.gtokentool.com/nft) |
| Alat | Vanity kontrak | Hasilkan alamat kontrak yang mudah diingat | [tool/vanity](https://www.gtokentool.com/tool/vanity) |

### Solana (sol.gtokentool.com)

| Kategori | Fitur | Ringkasan | Masuk |
| --- | ------------------------------- | ------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| Penerbitan | Terbitkan token sekali klik | Standar / token pajak Token-2022 / dividen pemegang | [Token/createToken](https://sol.gtokentool.com/Token/createToken) |
| Penerbitan | Kloning token | Meniru token yang sudah ada | [Token/cloneToken](https://sol.gtokentool.com/Token/cloneToken) |
| Penerbitan | Manajemen otoritas | Mint, perbarui metadata, ubah otoritas, freeze, burn, tarik biaya | [Token/management](https://sol.gtokentool.com/Token/management) |
| Penerbitan | Snapshot / audit token | Snapshot pemegang, audit kontrak | [Token/Snapshot](https://sol.gtokentool.com/Token/Snapshot) · [Token/audit](https://sol.gtokentool.com/Token/audit) |
| NFT | Mint NFT | Mint NFT sekali klik | [nft-mint](https://sol.gtokentool.com/nft-mint) |
| Likuiditas | Buat / tarik pool | Buat pool, tarik satu per satu atau massal | [liquidityManagement](https://sol.gtokentool.com/liquidityManagement/CreatePool) |
| Kunci | Buat kunci | Kunci token | [locks/createLock](https://sol.gtokentool.com/locks/createLock) |
| Massal | Transfer / kumpulkan massal | Kirim massal, kumpulkan massal | [batchTransfer](https://sol.gtokentool.com/batchTool/batchTransfer) · [gather](https://sol.gtokentool.com/batchTool/gather) |
| Dompet | Buat dompet massal / vanity / migrasi aset / transfer relay / WSOL | Kelola banyak akun dan migrasi aset | [walletManagement](https://sol.gtokentool.com/walletManagement) |
| IDO | Pra-penjualan | Penerbitan dan pembelian | [ido](https://sol.gtokentool.com/ido) |
| Operasional | Kapitalisasi pasar / targeted buy / copy-sell / auto-freeze | Alat market making dan trading di Raydium / Pump / Jup, dll. | [market](https://sol.gtokentool.com/market) |
| Operasional | Set alat Pump | Bundling buy / sell / migrasi dan beli / micro trading / buy untuk volume | [pump](https://sol.gtokentool.com/pump) |

### Jaringan lain (ringkas)

* **Ethereum / Arbitrum / Base / Core / OKB (X Layer)/ Polygon / CFX**: memakai alat penerbitan dan massal yang sama dengan situs utama, cukup ganti jaringan di bagian atas. Penerbitan langsung: [Ethereum](https://www.gtokentool.com/tokenfactory?chainId=1) · [Arbitrum](https://www.gtokentool.com/tokenfactory?chainId=42161) · [Base](https://www.gtokentool.com/tokenfactory?chainId=8453) · [Core](https://www.gtokentool.com/tokenfactory?chainId=1116) · [OKB (X Layer)](https://www.gtokentool.com/tokenfactory?chainId=196) · [Polygon](https://www.gtokentool.com/tokenfactory?chainId=137) · [CFX](https://www.gtokentool.com/tokenfactory?chainId=1030)
* **TRON** ([tron.gtokentool.com](https://tron.gtokentool.com)): [terbitkan token (termasuk open source)](https://tron.gtokentool.com/createToken) · [kirim massal](https://tron.gtokentool.com/batchSender) · [kumpulkan massal](https://tron.gtokentool.com/collect) · [sewa energi](https://tron.gtokentool.com/energy)
* **TON** ([ton.gtokentool.com](https://ton.gtokentool.com)): [terbitkan token](https://ton.gtokentool.com/create) · [kirim multi-signature](https://ton.gtokentool.com/send?tab=0) · [buat dompet massal](https://ton.gtokentool.com/send?tab=2) · [kumpulkan massal](https://ton.gtokentool.com/collection) · [likuiditas](https://ton.gtokentool.com/fluidity/create)
* **SUI** ([sui.gtokentool.com](https://sui.gtokentool.com)): [terbitkan token](https://sui.gtokentool.com/Token/createToken) · [mint](https://sui.gtokentool.com/Token/mint) · [manajemen otoritas / lepas](https://sui.gtokentool.com/Token/management) · [burn](https://sui.gtokentool.com/Token/burn) · [blokir / freeze](https://sui.gtokentool.com/Token/block) · [transfer massal](https://sui.gtokentool.com/batchTool/batchTransfer) · [buat pool dan LP](https://sui.gtokentool.com/LiquidityManagement/createPool) · [bot volume](https://sui.gtokentool.com/market)

### Batasan dukungan chain

* **Alat permainan di situs utama (pasar internal Flap, Zona Four, beli / jual dalam blok yang sama, manajemen kapitalisasi pasar, IDO, peluncuran baru, mining, dll.) hanya tersedia di mainnet BNB Chain**; pada chain yang tidak mendukung, halaman tetap bisa dibuka tetapi tombol operasi dinonaktifkan dan menampilkan saran untuk berganti jaringan.
* Solana punya set alat kapitalisasi pasar / Pump **tersendiri**, terpisah dari yang ada di BNB.
* Setiap alat bisa langsung dibuka ke jaringan EVM tertentu dengan `?chainId=`, misalnya `?chainId=56` (BNB), `?chainId=8453` (Base).

### Biaya

Lihat halaman [Biaya layanan](https://docs.gtokentool.com/fu-wu-fei-yong); angka yang berlaku adalah yang tampil real-time di platform.

### Mulai dari mana

* Terbitkan token di BNB → [tokenfactory](https://www.gtokentool.com/tokenfactory)
* Terbitkan token di Solana → [Token/createToken](https://sol.gtokentool.com/Token/createToken)
* Sudah punya token dan ingin membuka pasar → [tambah likuiditas](https://www.gtokentool.com/addliquidity) (BNB)· [buat pool](https://sol.gtokentool.com/liquidityManagement/CreatePool) (Solana)
