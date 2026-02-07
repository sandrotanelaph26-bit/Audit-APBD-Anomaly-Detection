# Aturan Deteksi Anomali (Rule-Based Engine)

Sistem ini menggunakan pendekatan rule-based untuk mendeteksi
indikator awal anomali dalam struktur fisikal dan pengadaan.
indikator bersifat deteksi dini (early warning), bukan pembuktiaan hukum.

---

## 1. Anomali Struktur Fisikal (Macro Level)
(Berdasarkan data APBD agregat tahunan)

### Rule 1.1: Penurunan Drastis Belanja Modal
Kondisi:
Jika proporsi **Belanja Modal** turun >20% dibandingkan tahun sebelumnya, 
sementara **Belanja Operasi** meningkat.

Threshold:
Penurunan real alokasi aset tetap terhadap total belanja.

Trigger:
Flag **High Risk** pada dashboard keberlanjutan pembangunan.

### Rule 1.2: Ketergantungan Transfer Kritis 
Kondisi: 
Jika rasio transfer Pemerintah Pusat terhadap total pendapatan >75%.

Trigger:
Flag **Yellow** pada indikator kemandirian fisikal.

---

## 2. Anomali Pengadaan Barang & Jasa (Micro Level)
(Berlaku jika data transaksi pengadaan tersedia)

### Rule 2.1: Deteksi Pecah Paket (Aggregation Alert)
Logika:
Sistem mencari paket pekerjaan sejenis (kode akun sama) dalam satu OPD yang dilakukan berulang kali.

Kondisi:
Ditemukan >3 paket pekerjaan sejenis dengan nilai satuan di bawah ambang batas lelang
(misal: <Rp200 Juta) yang jika diakumulasi melampaui batas lelang.

Tujuan:
Mendeteksi potensi penghindaran mekanisme tender terbuka.

### Rule 2.2: Monopoli & Afiliasi Vendor (Network Analysis)
Logika: 
Sistem memetakan hubungan antar pemenang kontrak.

Kondisi:
Satu vendor (atau grup vendor dengan alamat/pengurus yang sama) memenangkan >40% total 
nilai pengadaan pada satu OPD tertentu dalam satu tahun anggaran.

Tujuan:
Mengidentifikasi konsentrasi pengadaan yang tidak sehat dan potensi pembatasan kompetisi.

### Rule 2.3: Variansi Harga Satuan (Outlier Detection)
Logika:
Perbandingan harga satuan lintas sektor.

Kondisi:
Selisih harga satuan barang/jasa >20% dibandingkan dengan OPD lain untuk item 
yang sama atau terhadap harga acuan e-Katalog.

Tujuan:
Deteksi dini potensi ketidakwajaran harga (mark-up).

---

## 3. Anomali Perilaku waktu (Behavioral Level)
(Berlaku jika data waktu transaksi tersedia)

### Rule 3.1: Penumpukan Akhir Tahun
Kondisi:
Lebih dari 50% Belanja Barang & Jasa dieksekusi pada Triwulan IV.

Tujuan: 
Identifikasi resiko Pengadaan terburu-buru.

### Rule 3.2: Kecepatan Tender Tidak Wajar
Kondisi:
Proses evaluasi tender <48 jam untuk paket dengan nilai >Rp1 miliar.

Tujuan:
Deteksi potensi pengaturan pemenang.

## Catatan Batasan
- Rule pada level mikro perilaku bersifat konseptual
- Implementasi membutuhkan data transaksi LPSE/SIRUP
- Sistem tidak menarik kesimpulan hukum atau audit kepatuhan

---

## Penanganan False Positive
Sistem menyediakan kolom **"Justifikasi Manajerial"**. Jika sebuah flag muncul, pengguna (OPD terkait) dapat memberikan penjelasan administratif (misalnya: kondisi darurat bencana atau perubahan kebijakan pusat) untuk menurunkan status risiko dari "High" menjadi "Resolved".