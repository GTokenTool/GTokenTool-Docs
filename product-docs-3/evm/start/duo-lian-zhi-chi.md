---
description: 14 jaringan EVM yang didukung GTokenTool, dan fitur mana yang bisa dipakai lintas chain
---

# Dukungan multi-chain

Halaman pembuatan dan sebagian besar alat GTokenTool mengikuti pemilih jaringan di bagian atas halaman: cara pakai di BNB Chain sama dengan di Ethereum, Base, Arbitrum, dan jaringan lain. Sedikit fitur yang hanya terbuka di chain tertentu dirangkum di bawah.

Cara menerbitkan token dan setiap langkahnya dijelaskan di [Token standar](../../chuang-jian-dai-bi/standard-token.md).

## Jaringan EVM (14)

Ganti jaringan lewat menu jaringan di atas; alamat dengan `?chainId=` juga bisa langsung membuka jaringan terkait.

| Jaringan | chainId | Keterangan |
| --- | --- | --- |
| BNB Chain (BSC) | 56 | BEP-20, jaringan utama untuk penerbitan token dan hampir semua alat |
| Ethereum | 1 | ERC-20 |
| Base | 8453 | L2 Ethereum dari Coinbase |
| Arbitrum One | 42161 | L2 Ethereum |
| Polygon | 137 | Jaringan EVM |
| opBNB | 204 | L2 dari BNB Chain |
| Core | 1116 | Kompatibel EVM |
| X Layer (OKB chain) | 196 | Jaringan EVM dari OKX |
| Conflux eSpace | 1030 | Ruang kompatibel EVM dari Conflux |
| ApeChain | 33139 | Jaringan EVM |
| Morph | 2818 | Jaringan EVM |
| ARC | 5042 | Jaringan EVM |
| Robinhood | 4663 | Jaringan EVM |
| BNB Chain Testnet | 97 | Testnet, tokennya tidak bernilai nyata |

Gas publik memakai koin native masing-masing chain; biaya deploy platform berbeda per jaringan dan jenis token (token standar: BSC 0,05 BNB, ETH/Base/ARB 0,02 ETH, Core 1 CORE, X Layer 0,2 OKB, Conflux 200 CFX). Selebihnya mengikuti tampilan halaman pembuatan.

## Fitur yang mendukung multi-chain

Mengikuti pemilih jaringan di atas dan langsung bisa dipakai setelah ganti chain:

* Penerbitan dan manajemen token (7 jenis token)
* Pembuatan pool dan likuiditas: tambah/hapus likuiditas V2, buat likuiditas dan beli
* Alat massal: kirim massal, banyak ke banyak, NFT massal, tambah alamat pemegang, cek saldo massal, kumpulkan aset massal
* Kunci: kunci token, kunci LP, riwayat kunci
* Alat dompet: buat massal, dompet vanity, cek saldo, transfer privat, migrasi aset
* Alat on-chain: manajemen otoritas, vanity kontrak, panggil massal, inscribe, snapshot token, unggah gambar
* Situs web, IDO, NFT, mining, peluncuran baru

## Fitur khusus BNB Chain

* **Stable pool V3**: hanya mainnet dan testnet BNB Chain.
* **Pasar internal dan bundling**: pembuatan, bundling buy, dan jual sekali klik FOUR / Flap hanya di mainnet BNB Chain.
* **Bot kapitalisasi pasar, copy trading**: bot mengikuti menu jaringan dan bisa dipakai di setiap chain; **keanggotaan market cap** hanya bisa dibuka di BNB Chain, setelah itu berlaku di semua chain.

Jika salah memilih chain, halaman tetap bisa dibuka, tetapi operasi dinonaktifkan atau menampilkan saran untuk berganti.

## FAQ

### Q: Mengapa sebagian fitur tidak bisa dipakai setelah pindah ke chain lain?

**A:** Stable pool V3 serta pasar internal dan bundling hanya tersedia di BNB Chain; keanggotaan market cap harus dibuka di BNB Chain. Fitur lainnya mengikuti pemilih jaringan.

### Q: Apakah biayanya sama setelah ganti jaringan?

**A:** Tidak. Biaya deploy platform berbeda per jaringan dan jenis token, dan gas on-chain juga berbeda di setiap chain. Patokan resminya adalah tampilan halaman dan halaman konfirmasi dompet.
