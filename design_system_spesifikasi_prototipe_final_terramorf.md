# DOKUMEN DESAIN SISTEM & SPESIFIKASI PROTOTIPE FINAL (TUGAS 6)

**Kelompok:** Kelompok 2  
**Program Studi:** Bisnis Digital — Fakultas Ekonomi dan Bisnis, Universitas Jambi  
**Nama Brand:** TerraMorf (`terramorf.id`)  
**Bidang Usaha:** Peralatan Rumah Tangga dan Gaya Hidup Ramah Lingkungan (*Eco-Living*)  
**Konsep Brand:** Produk fungsional berdesain modern dengan pemanfaatan material daur ulang (*rPP/rPET*), komposit alami (serat bambu & sekam gandum), serta material *biodegradable*.  
**Tema Desain:** Minimalis, Skandinavia, dan Japandi (*Warm Organic Minimalism*)  

---

## 1. Identitas Visual & Sistem Desain (*Design Tokens*)

### A. Palet Warna (*Color Palette*)
Palet warna mengusung nuansa bumi (*earth tones*) untuk menciptakan kesan tenang, bersih, dan autentik tanpa kesan *greenwashing*, dengan kontras keterbacaan standar aksesibilitas.

| Peran Antarmuka | Nama Warna | Kode HEX | RGB | Penerapan Komponen |
| :--- | :--- | :--- | :--- | :--- |
| **Background Utama** | Krem (*Warm Cream*) | `#F5F1E8` | `245, 241, 232` | Latar belakang utama halaman (*canvas*). |
| **Surface / Kartu** | *Soft Alabaster* | `#FCFBF7` | `252, 251, 247` | Latar kartu produk, *header*, modal, dan formulir *checkout*. |
| **Primary Accent** | Hijau Sage (*Sage Leaf*) | `#8FA998` | `143, 169, 152` | Tombol utama (*CTA*), filter aktif, sorotan lencana ramah lingkungan. |
| **Primary Hover** | *Deep Sage* | `#74917E` | `116, 145, 126` | Status *hover* tombol utama dan penekanan interaksi. |
| **Secondary / Heading** | Cokelat Tanah (*Earth Bark*) | `#7C5E46` | `124, 94, 70` | Judul utama, logo merek, *footer*, dan kategori aktif. |
| **Neutral / Border** | Abu-Abu Hangat (*Warm Grey*) | `#A6A29A` | `166, 162, 154` | Teks sekunder, label SKU, *placeholder*, dan garis pembatas. |
| **Text Body** | *Charcoal Soil* | `#2D2A26` | `45, 42, 38` | Teks paragraf utama dan deskripsi produk. |
| **Status Lunas / Sukses** | *Forest Matcha* | `#4A7C59` | `74, 124, 89` | Status `LUNAS (PAID)` pada *e-invoice*, indikator stok, dan tahap pelacakan selesai. |
| **Status Peringatan** | *Terracotta Clay* | `#C86D51` | `200, 109, 81` | Status `UNPAID` / menunggu bayar dan notifikasi validasi input. |

### B. Tipografi (*Typography*)
* **Font Judul (*Headings & Display*):** `Plus Jakarta Sans` (SemiBold 600 / Bold 700) — memberikan kesan modern geometris khas desain Skandinavia.
* **Font Teks (*Body & UI*):** `Inter` (Regular 400 / Medium 500) — menjamin keterbacaan optimal pada layar ponsel kecil (*mobile-first*).
* **Font Monospace (Harga, SKU, Kode VA & Invoice):** `JetBrains Mono` — memastikan angka harga, nomor *invoice* (`INV/2026/TM-...`), dan nomor resi tampil presisi dan mudah dipindai.

---

## 2. Konfigurasi *Site Map* Toko Online (Materi 06)

Arsitektur situs disusun mengikuti struktur standar *e-commerce* (Beranda, Katalog, Transaksi, Akun, dan Informasi) untuk meminimalkan jumlah klik menuju pembayaran:

```text
                                 [ BERANDA ]
                                      |
      +------------------+------------+------------+------------------+
      |                  |                         |                  |
 [ KATALOG ]        [ TRANSAKSI ]               [ AKUN / ADMIN ]   [ INFORMASI ]
  ├── Semua Produk   ├── Keranjang Belanja      ├── Lacak Kiriman  ├── Tentang TerraMorf
  ├── Dapur          ├── Checkout & Ongkir      ├── Riwayat Order  ├── Panduan Material
  ├── Ruang Makan    ├── Payment Gateway        └── Panel Back-    ├── Kebijakan Legal:
  ├── Kamar Mandi    │   (Sandbox QRIS/VA)          Office &          ├── Syarat & Ketentuan
  └── Meja Kerja     └── Konfirmasi & E-Invoice     Rekonsiliasi      ├── Kebijakan Privasi (UU PDP)
                                                                      └── Kebijakan Retur (3x24 Jam)
```

---

## 3. Rancangan *Wireframe* Halaman Beranda & Alur Pengguna

### A. *Wireframe* Halaman Beranda (*Desktop & Mobile-First*)
Tata letak halaman beranda mengimplementasikan 4 blok fungsional utama (Header, Banner Promo + CTA, Kategori & Grid Produk, serta Footer Legal & Pembayaran):

```text
+-----------------------------------------------------------------------------+
| [1. HEADER - Sticky Top]                                                    |
|  Logo TerraMorf | Menu: Beranda • Katalog (10) • Lacak • Legal | [Toko/Admin] | [Cart] |
+-----------------------------------------------------------------------------+
| [2. HERO BANNER] (Latar Krem #F5F1E8 + Ilustrasi Produk Japandi)            |
|  Headline : "Hidup Minimalis, Selaras dengan Alam."                         |
|  Sub-copy : Peralatan rumah tangga berbahan komposit bambu, gandum & rPP.   |
|  CTA      : [ Jelajahi Koleksi ]   [ Lacak Pengiriman & Invoice ]           |
|  Trust Bar: 100% Bebas BPA | Material Terukur | Kemasan Kardus Kraft        |
+-----------------------------------------------------------------------------+
| [3. FILTER INTERAKTIF & KATALOG 10 PRODUK]                                  |
|  Filter Ruangan : [Semua] [Dapur] [Ruang Makan] [Kamar Mandi] [Meja Kerja]  |
|  Filter Material: [Semua] [Serat Bambu] [Komposit Gandum] [rPP] [Biodegradable] |
|  Pencarian Cepat: [ Cari produk atau material...                          ] |
|                                                                             |
|  +----------------+  +----------------+  +----------------+  +-------------+|
|  | [Badge Bahan]  |  | [Badge Bahan]  |  | [Badge Bahan]  |  | [Badge]     ||
|  | [Ilustrasi]    |  | [Ilustrasi]    |  | [Ilustrasi]    |  | [Ilustrasi] ||
|  | Bento Box 2T   |  | Cutlery Set    |  | Toples 1200ml  |  | Mangkuk     ||
|  | Rp 95.000 ★4.9 |  | Rp 45.000 ★4.8 |  | Rp 78.000 ★4.9 |  | Rp 88.000   ||
|  | [+ Keranjang]  |  | [+ Keranjang]  |  | [+ Keranjang]  |  | [+Keranjang]||
|  +----------------+  +----------------+  +----------------+  +-------------+|
+-----------------------------------------------------------------------------+
| [4. FOOTER - Background Cokelat Tanah #7C5E46]                              |
|  Info Brand & Kontak | Legal: S&K • Privasi (UU PDP) • Retur | QRIS/VA/E-Wallet |
+-----------------------------------------------------------------------------+
```

### B. Alur Transaksi 7 Tahap (*End-to-End Customer Journey*)
Prototipe memfasilitasi alur lengkap dari sisi pelanggan, sisi *back-office*, dan integrasi sistem:
1. **Beranda:** Pengunjung melihat identitas merek, proposisi nilai bebas plastik, dan kode promo pengguna baru (`TERRABARU`).
2. **Katalog:** Pengunjung memfilter 10 produk berdasarkan kategori ruangan, jenis material, atau kolom pencarian langsung.
3. **Detail Produk:** Pengunjung membuka modal spesifikasi untuk memeriksa komposisi bahan, dimensi kapasitas, panduan perawatan, serta tautan konsultasi WhatsApp.
4. **Keranjang:** Pengunjung mengatur kuantitas barang, melihat subtotal otomatis, dan menerapkan kode voucer diskon ongkos kirim.
5. **Checkout:** Pengunjung mengisi data penerima (nama, WhatsApp, email pengiriman *invoice*, alamat), memilih kurir ekspedisi (JNE Reguler / SiCepat BEST / Instan Eco-Pack), dan memilih metode pembayaran digital.
6. **Bayar (*Sandbox* & *E-Billing*):** Sistem menerbitkan nomor tagihan (`INV/2026/TM-...`) berstatus `UNPAID`, menampilkan kode pembayaran (QRIS / Virtual Account / E-Wallet), dan menyediakan tombol simulasi verifikasi otomatis hingga status berubah menjadi `LUNAS (PAID)` serta menerbitkan *E-Invoice* resmi siap cetak/PDF.
7. **Lacak & Back-Office:** Pelanggan memantau 4 tahap progres pengiriman berdasarkan nomor *invoice*, sementara admin dapat memantau total pendapatan dan rekonsiliasi transaksi di tab **Back-Office**.

---

## 4. Pemetaan Kriteria Kelayakan Prototipe Final (Materi 07)

Tabel berikut memetakan seluruh standar kelayakan prototipe toko *online* beserta bukti implementasinya pada prototipe **TerraMorf**:

| No | Kriteria Kelayakan Prototipe | Standar Minimal Perkuliahan | Implementasi pada Prototipe TerraMorf | Status |
| :---: | :--- | :--- | :--- | :---: |
| **1** | **Alur Lengkap** | Beli dari beranda hingga bayar dan pelacakan pesanan. | Alur 7 tahap aktif: Beranda $\rightarrow$ Katalog (10 SKU) $\rightarrow$ Detail $\rightarrow$ Keranjang $\rightarrow$ Checkout $\rightarrow$ Bayar Sandbox $\rightarrow$ Lacak Pesanan. | Terpenuhi |
| **2** | **Desain Konsisten** | Tampilan responsif (*mobile-first*) dan identitas merek jelas. | Konsistensi palet Hijau Sage, Krem, Cokelat Tanah, Abu-Abu Hangat; tata letak adaptif untuk layar ponsel maupun desktop. | Terpenuhi |
| **3** | **Pembayaran Uji & E-Billing** | Simulasi *sandbox* berhasil dan *invoice* terbit otomatis. | Mendukung QRIS, Virtual Account, & E-Wallet dengan simulasi verifikasi otomatis 5 tahap dan penerbitan *E-Invoice* resmi (termasuk PPN 11% & fitur cetak PDF). | Terpenuhi |
| **4** | **Halaman Legal** | Tersedia S&K, Kebijakan Privasi, dan Kebijakan Retur. | Modal interaktif 3 tab di *footer* yang memuat S&K (PP 80/2019), Kebijakan Privasi (kepatuhan UU PDP), dan prosedur retur $3\times 24$ jam. | Terpenuhi |
| **5** | **SEO & Analitik** | *Meta tag*, struktur semantik, dan pelacakan terpasang. | *Meta title/description* terkonfigurasi pada struktur HTML, struktur semantik katalog, serta panel pemantauan metrik transaksi *Back-Office*. | Terpenuhi |
| **6** | **Demo & Dokumen** | Siap didemokan selama 10 menit beserta laporan lengkap. | Prototipe web mandiri satu file (`index.html`) siap dijalankan langsung saat presentasi tanpa ketergantungan koneksi server eksternal. | Terpenuhi |

---

## 5. Daftar 10 Produk Katalog Prototipe

1. `TM-001` — **TerraMorf Bento Box Japandi 2 Tingkat** (Ruang Makan | Serat Bambu | Rp95.000)
2. `TM-002` — **Set Alat Makan Travel (Sendok, Garpu, Sumpit)** (Ruang Makan | Komposit Gandum | Rp45.000)
3. `TM-003` — **Toples Penyimpanan Kedap Udara 1200ml** (Dapur | Daur Ulang rPP/rPET | Rp78.000)
4. `TM-004` — **Mangkuk Saji Minimalis Sage Series (Set 2 pcs)** (Ruang Makan | Serat Bambu | Rp88.000)
5. `TM-005` — **Sikat Cuci Piring Gagang Panjang Alami** (Dapur | Biodegradable | Rp38.000)
6. `TM-006` — **Spons Cuci Piring Serat Loofah Organik (3 pcs)** (Dapur | Biodegradable | Rp32.000)
7. `TM-007` — **Dispenser Sabun Cair Refillable 500ml** (Kamar Mandi | Komposit Gandum | Rp85.000)
8. `TM-008` — **Wadah Sikat Gigi & Kumur Minimalis** (Kamar Mandi | Komposit Gandum | Rp48.000)
9. `TM-009` — **Desk Organizer Sekat Alat Tulis Modular** (Meja Kerja | Daur Ulang rPP/rPET | Rp115.000)
10. `TM-010` — **Tatakan Gelas & Teko Serat Gabus (Set 4 pcs)** (Meja Kerja | Biodegradable | Rp55.000)

---

## 6. Checklist Quality Assurance (QA) & Dokumentasi Tugas 6

Sebelum mengumpulkan laporan Tugas 6 dan melaksanakan demo pertemuan ke-7, tim memastikan seluruh poin pengujian berikut lolos verifikasi:

* `[x]` **Uji Responsif Ponsel (*Mobile-First*):** Kartu katalog, filter kategori/material, *drawer* keranjang, dan modal *e-invoice* tampil proporsional pada lebar layar `375px` tanpa *horizontal scroll*.
* `[x]` **Uji Filter & Pencarian:** Kombinasi filter ruangan (Dapur, Ruang Makan, Kamar Mandi, Meja Kerja), filter material (Serat Bambu, Komposit Gandum, Daur Ulang, Biodegradable), dan pencarian kata kunci menampilkan hasil akurat.
* `[x]` **Uji Kalkulasi Keranjang & Voucer:** Penambahan/pengurangan kuantitas item memperbarui subtotal secara *real-time*, dan kode `TERRABARU` memotong biaya pengiriman sebesar Rp15.000.
* `[x]` **Uji Pembayaran Sandbox & Penerbitan E-Invoice:** Proses *checkout* menghasilkan nomor *invoice* unik, simulasi pembayaran memperbarui status menjadi `LUNAS (PAID)`, dan rincian PPN 11% terhitung tepat.
* `[x]` **Uji Sinkronisasi Back-Office & Pelacakan:** Transaksi yang baru dilunasi otomatis tercatat pada tabel rekonsiliasi *Back-Office* dan dapat dilacak status pengirimannya pada menu **Lacak Pesanan**.