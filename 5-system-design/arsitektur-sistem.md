# Arsitektur Sistem Deteksi Dini Anomali APBD

## 1. Tujuan Sistem
Sistem ini dirancang sebagai alat bantu analisis dan pemantauan strukrur pendapatan
dan belanja daerah berbasis data APBD untuk mendukung fungsi pengawasan dan perencanaan fisikal.
Sistem ini bersifat deteksi dini (early warning), bukan sistem audit hukum atau penegakan.

## 2. Posisi Sistem
Sistem berada pada lapisan analitik (analytical layer), di antara sumber data keuangan daerah
dan pengguna (analisi/pengawas).
Sistem tidak mengubah data sumber, hanya membaca, mengolah, dan menampilkan  indikator resiko.

## 3. Komponen Utama Sistem
    1. Data Source Layer
       - Dokumen APBD (PDF)
       - Data pengadaan (LPSE/SIRUP) *jika tersedia*

    2. Data Processing Layer
       - Modul ekstraksi data
       - Modul validasi & normalisasi
       - Rule-Based Anomaly Engine

    3. Application Layer
       - Modul Perhitungan indikator
       - Modul flagging anomali

    4. Presentation Layer
       - Dashboard indikator
       - Laporan visual & tabel ringkasan

## 4. Prinsip Desain
- Transparan
- Reproducible
- Modular
- Non-normatif (tidak menyimpulkan pelanggaran)

## 5. Batasan Sistem
- Tidak melakukan audit kepatuhan
- Tidak menilai individu atau OPD tertentu
- Bergantung pada ketersediaan dan kualitas data 
       
       