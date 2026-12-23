> Versi: v1.0.1 | Status: draft | Menggantikan: bagian yang disebut di bawah dari v1.0.0 `BRD/00-ikhtisar.md`

# BRD 00 — Ikhtisar TitipO

Kategori: **Community Commerce**

## Core bisnis

TitipO menghubungkan ibu rumah tangga dan siapa pun yang memasak di rumah dengan pedagang keliling yang mereka sukai dan percaya, untuk menitipkan belanjaan.

## Masalah yang diselesaikan

Rumah tangga bergantung pada pedagang keliling langganan, tetapi tidak bisa memastikan barang tersedia. Pedagang berjualan tanpa tahu apa yang akan dibeli besok.

## Pengguna

| Pengguna | Manfaat |
|---|---|
| Rumah tangga yang memasak | menitip belanjaan ke pedagang langganan tanpa keluar rumah |
| Pedagang keliling, warung, dan dapur rumahan | menerima titipan pasti sebelum berangkat, sehingga risiko sisa dagangan berkurang |
| Admin kurasi | menjaga hanya vendor terpercaya yang aktif |

## Kebutuhan bisnis inti

- CB-001 TitipO wajib menempatkan hubungan rumah tangga dengan pedagang pilihannya sebagai inti layanan, bukan sekadar pengantaran barang.
- CB-002 Rumah tangga wajib bisa memilih vendor dan menitip daftar belanja untuk diantar pada jadwal yang jelas.
- CB-003 Setiap vendor wajib lolos kurasi sebelum menerima titipan.
- CB-004 Bantuan AI, misalnya rekomendasi vendor, bersifat membantu memilih dan tidak pernah membuat pesanan sendiri.

Kode `CB` (core bisnis) dipakai agar tidak bentrok dengan nomor `BR` di v1.0.0.

## Batas fase MVP

- Barang titipan terbatas pada katalog Lumbung.
- Pesan maksimal pukul 20.00, serah besok pukul 06.00 sampai 08.00, vendor dalam radius 5 km.
- Satu pesanan untuk satu vendor, maksimal 20 kg.

Menitip barang dagangan milik vendor di luar katalog Lumbung termasuk core bisnis, tetapi belum masuk MVP dan belum dijadwalkan.

## Sumber pendapatan

Vendor menerima 12% dari total item ditambah Rp4.000 ongkir. TitipO menerima sisa harga jual setelah fee vendor dan pokok Lumbung, ditambah Rp1.000 ongkir. Rinciannya di v1.0.0 `BRD/30-keuangan-fee.md`.

## Hubungan dengan divisi lain

- Lumbung memasok barang.
- Pedaree mengirim anjuran belanja `pedaree.stok.v1`; keputusan memesan tetap di tangan pengguna.
- Titeny membaca transaksi dan memberi prediksi permintaan ke vendor.

TitipO tetap punya core bisnis sendiri. Hubungan antar-divisi memperkuat layanannya, bukan menggantikannya.

## Belum diputuskan

- Jika barang dijual seharga pokok Lumbung, TitipO rugi sebesar fee vendor 12%. Besar dan cara menampilkan mark-up ke pembeli perlu diputuskan agar sejalan dengan misi tanpa mark-up tersembunyi.
- Masa berlaku JWT di v1.0.0 PRD 10 adalah 24 jam, sedangkan pedoman organisasi menetapkan akses 15 menit dan refresh 7 hari.

## Yang tetap berlaku dari v1.0.0

Semua nomor `BR`, angka, metrik, dan aturan autentikasi v1.0.0 tetap berlaku sebagai batas MVP. Dokumen ini hanya menggantikan cara menjelaskan core bisnis dan penggunanya di bagian Konteks.
