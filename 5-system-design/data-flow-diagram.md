# Data Flow Diagram (DFD) - Sistem Deteksi Anomali APBD

## 1. Sumber Data
- Dokumen APBD Provinsi (PDF)
- Data Pengadaan Barang & Jasa (LPSE/SIRUP) *Opsional*

## 2. Alur Data Utama
    1. Input Data
       Dokumen APBD dan data pengadaan dimasukkan ke sistem 
       dalam format mentah (PDF/CSV/Excel).

    2. Proses Ekstraksi 
       Data keuangan diekstrak dari dokumen PDF menjadi tabel
       terstruktur (pendapatan dan belanja).

    3. Validasi & Normalisasi
       - Pengecekan kesesuaian angka
       - Penyamaan format dan satuan
       - Penandaan tahun anggaran
    
    4. Rule-Based Processing
       Data yang telah bersih diproses oleh rule engine untuk 
       mendeteksi indikator anomali struktural, pengadaan, dan perilaku waktu.

    5. Output Sistem
       - Indikator rasio
       - Status flag (Normal/Warning/High Risk)
       - Grafik dan tabel ringkasan

## 3. Catatan
- Sistem tidak mengubah data asli
- Semua proses dapat ditelusuri kembali (traceable)