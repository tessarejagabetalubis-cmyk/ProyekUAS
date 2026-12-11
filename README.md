# Kasir Tarif Parkir Berbasis CLI (TypeScript)

Proyek UAS Pemrograman Dasar, Program Studi Teknologi Informasi, Fakultas Vokasi, Universitas Brawijaya.

**Kelas / Kelompok:** T1D / Kelompok 6
**Dosen Pengampu:** Salnan Ratih Asriningtias, ST., MT.

## Deskripsi

Program terminal berbasis TypeScript ini dibuat untuk petugas kasir area parkir. Setiap kendaraan yang keluar dicatat sebagai transaksi dan disimpan sementara di memori dalam bentuk array. Biaya parkir dihitung otomatis dari jenis kendaraan, hari, durasi parkir, dan status member. Petugas juga bisa menambah, melihat, mengubah, menghapus, dan mencari transaksi (CRUD + Search), sehingga riwayat parkir tidak perlu dihitung dan dicatat manual lagi.

Proyek ini merupakan pengembangan dari proyek UTS "Kasir Tarif Parkir", yang sebelumnya hanya menghitung satu transaksi.

## Fitur

| Menu | Fitur | Penjelasan |
|---|---|---|
| 1 | **Create** | Menambah transaksi dengan ID otomatis (`TRX-001`, `TRX-002`, dst.) dan validasi input |
| 2 | **Read (semua)** | Menampilkan seluruh transaksi dalam tabel beserta jumlah transaksi dan total pendapatan |
| 3 | **Read (detail)** | Menampilkan rincian satu transaksi berdasarkan ID |
| 4 | **Update** | Mengubah transaksi berdasarkan ID. Data lama tampil dulu, Enter melewati kolom, total dihitung ulang |
| 5 | **Delete** | Menghapus transaksi berdasarkan ID dengan konfirmasi y/t |
| 6 | **Search** | Mencari berdasarkan kata kunci plat nomor (tidak membedakan huruf besar/kecil), dengan filter jenis kendaraan dan status member |
| 0 | Keluar | Menghentikan program |

Penanganan kasus tepi: pesan khusus saat data kosong, saat ID tidak ditemukan, dan saat input tidak valid (kosong, bukan angka, negatif, di luar rentang). Program tidak berhenti ketika input salah.

<<<<<<< HEAD
## Aturan Tarif
=======
| Nama | Akun GitHub | Fitur / Bagian Kode yang Dikerjakan | Link Pull Request Utama |
|------|-------------|--------------------------------------|--------------------------|
| Tessa Reja Gabeta Lubis | @tessarejagabetalubis-cmyk | Fitur Delete, fitur Search (kata kunci dan filter tambahan), integrasi operator dan materi pemrograman, serta penyusunan README.md. | https://github.com/tessarejagabetalubis-cmyk/ProyekUAS/pull/26 |
| Aditiya Dwi Paramita | @ditaparamita | Fitur Read (menampilkan seluruh data dan detail berdasarkan ID), fitur Update, pengujian kedua fitur, serta pembuatan flowchart menu utama. |  https://github.com/tessarejagabetalubis-cmyk/ProyekUAS/pull/24 |
| Elsha Putri Rahmadani | @elsharmdn | Setup repository GitHub, struktur project, desain struktur data dan properti, menu utama (loop), fitur Create, serta validasi input.| (Menyusul) |  
>>>>>>> origin/develop

| Kendaraan | Jam pertama | Jam berikutnya |
|---|---|---|
| Motor | Rp2.000 | Rp1.000 |
| Mobil | Rp4.000 | Rp2.000 (Rp1.500 jika parkir lebih dari 5 jam) |
| Bus | Rp8.000 | Rp4.000 |

- Lama parkir dihitung per jam dan dibulatkan ke atas (maksimal 10080 menit atau 7 hari).
- Biaya tambahan hari: Senin-Jumat Rp0, Sabtu Rp2.000, Minggu Rp4.000 (bus di hari Minggu ditambah lagi Rp4.000).
- Mobil dengan status member di hari kerja yang parkir lebih dari 5 jam mendapat jam pertama gratis.
- Diskon member: 10%, atau 15% jika total sebelum diskon minimal Rp15.000.

## Cara Instal dan Menjalankan

Prasyarat: [Node.js](https://nodejs.org) versi 18 atau lebih baru.

```bash
git clone https://github.com/tessarejagabetalubis-cmyk/ProyekUAS.git
cd ProyekUAS
npm install
npx ts-node src/index.ts
```

Program menampilkan menu utama. Ketik angka 0 sampai 6, lalu ikuti petunjuk di layar.

## Struktur Proyek

```
ProyekUAS/
├── src/
│   └── index.ts        # seluruh kode program
├── docs/
│   ├── UAS_T1D_Kelompok-06.docx   # laporan akhir
│   ├── flowchart_menu_utama.png   # flowchart menu utama
│   └── screenshots/               # tangkapan layar hasil pengujian
├── package.json
├── tsconfig.json
└── README.md
```

`src/index.ts` dibagi per bagian: struktur data dan fungsi bantu (validasi input), `hitungBiaya`, Create, Read dan Update, Delete dan Search, lalu data awal dan menu utama.

## Screenshot

**Menu utama**

![Menu utama](docs/screenshots/menu-utama.png)

**Create**

![Create](docs/screenshots/create.png)

**Read**

![Read](docs/screenshots/read.png)

**Update**

![Update](docs/screenshots/update.png)

**Delete**

![Delete](docs/screenshots/delete.png)

**Search**

![Search](docs/screenshots/search.png)

## Anggota dan Kontribusi

| Nama | NIM | Akun GitHub | Fitur / Bagian Kode yang Dikerjakan | Pull Request Utama |
|---|---|---|---|---|
| Tessa Reja Gabeta Lubis | 263140701111054 | [@tessarejagabetalubis-cmyk](https://github.com/tessarejagabetalubis-cmyk) | Setup repository GitHub, fitur Delete, fitur Search (kata kunci dan filter tambahan), integrasi operator dan materi pemrograman, serta penyusunan README.md | [ganti link PR](https://github.com/tessarejagabetalubis-cmyk/ProyekUAS/pull/29) |
| Aditya Dwi Paramita | 263140701111045 | [@ditaparamita](https://github.com/ditaparamita) | Fitur Read (menampilkan seluruh data dan detail berdasarkan ID), fitur Update, pengujian kedua fitur, serta pembuatan flowchart menu utama | [ganti link PR](https://github.com/tessarejagabetalubis-cmyk/ProyekUAS/pull/24) |
| Elsha Putri Rahmadani | 263140701111040 | [@elsharmdn](https://github.com/elsharmdn) | Struktur project, desain struktur data dan properti, menu utama (loop), fitur Create, serta validasi input | [ganti link PR](https://github.com/tessarejagabetalubis-cmyk/ProyekUAS/pull/22) |

## Alur Kerja Git

Setiap fitur dikerjakan di branch `feature/...`, digabung ke `develop` lewat Pull Request yang di-review anggota lain, lalu `develop` digabung ke `main` pada tiap batas progress.