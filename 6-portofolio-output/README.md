# Audit Struktur APBD & Desain Sistem Deteksi Anomali
## Studi Kasus: Provinsi Nusa Tenggara Timur (2023-2024)

## Latar Belakang
Pengelolaan Anggaran Pendapatan dan belanja daerah (APBD)
memerlukan transparansi dan pemantauan berkelanjutan,
khususnya dalam konteks keterbatasan ruang fisikal daerah

Project ini bertujuan untuk menganalisis struktur fisikal
Provinsi Nusa Tenggara Timur (NTT) secara deskriptif
serta merancang sistem deteksi dini berbasis teknologi 
untuk mendukung pengawasan anggaran secara preventif.

---

## Tujuan Project
1. Mengidentifikasi perubahan struktur pendapatan dan belanja daerah
2. menganalisis implikasi fisikal dari pergeseran komposisi anggaran
3. Mendesain sistem IT berbasis rule-based untuk deteksi dini potensi anomali pengadaan

| Komponen             | Penjelasan Berbasis Data                                                                                                       |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------|
| Fakta Data (TA 2024) | Belanja Barang & Jasa (barjas) mencapai Rp1,33 Triliun, mengonsumsi 35,6% dari total Belanja Operasi.                          |
| Tren Perubahan       | Terdapat kenaikan Belanja Barjas sebesar Rp79,3 Miliar di saat Belanja Modal justru turun signifikan sebesar Rp178 Miliar.     |
| Risiko Teknis        | Volume transaksi yang besar dan tersebar di berbagai OPD menciptakan kompleksitas pengawasan manual yang tinggi (Reaktif).     |
| Solusi Sistem        | Implementasi Rule-Based Anomaly  Detection untuk melakukan pengawasan preventif terhadap pola pecah paket dan monopoli vendor. |

---

## Ruang Lingkup
- Data APBD agregat Provinsi NTT tahun 2023 dan 2024
- Analisis deskriptif (tanpa penilaian hukum)
- Desain sistem konseptual (bukan implementasi aplikasi)

---

## Metodologi
1. Pengumpulan data APBD resmi (PDF & dataset tersturktur)
2. Ekstraksi data ke format terstruktur (Excel)
3. Analisis deskriptif:
   - Sturktur pendapatan
   - Struktur belanja
   - Tren Belanja Barang & Jasa
4. Visualisasi data
5. Perancangan sistem deteksi dini berbasisi aturan (rule-based)

---

## Output Utama
- Analisis sturktur fisikal APBD NTT 2023-2024
- Grafik komposisi pendapatan dan belanja
- Dokumen desain sistem
  - Arsitektur sistem
  - Alur data
  - Kontrol akses (RBAC)
  - Aturan  deteksi anomali 

---

## Hasil Analisis Visual & Insight

Berikut adalah visualisasi kunci yang mendasari kebutuhan pengembangan sistem deteksi dini:

### 1. Tren Pergeseran Alokasi Belanja (2023-2024)
![Grafik Gap Belanja](4-Visualisasi/grafik-gap-alokasi.png)
Insight: Terjadi fenomena "gunting anggaran" di mana kapasitas pembangunan (**Belanja Modal**) menurun tajam sebesar **Rp178 Miliar**, sementara biaya operasional meningkat. Hal ini memperkuat urgensi pengawasan sistem IT pada sektor belanja rutin.

### 2. Proporsi Belanja Barang & Jasa 2024
![Donut Chart Barjas](4-Visualisasi/donut-proporsi-barjas.png)
Insight: Belanja Barang & Jasa menguasai **35,6%** dari total belanja operasi. Dengan nilai mencapai **Rp1,33 Triliun**, area ini menjadi prioritas utama penerapan fitur *Rule-Based Detection* untuk mencegah inefisiensi.

---

## Nilai Tambah
- Pendekatan non-normatif dan defensible
- Integrasi analisis fisikal dengan perspektif IT & Cyber Security
- Relevan untuk konteks ASN IT, GovTech, dan pengawasan internal

---

## Catatan
Proyek ini menggunakan data publik dan bersifat akademik. 
Seluruh temuan merupakan indikasi awal (early warning) dan tidak
dimaksudkan sebagai pembuktian pelanggaran hukum.