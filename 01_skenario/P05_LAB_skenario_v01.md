# Lembar Skenario Use Case Studi Kasus Laboratorium (LAB)
Mata Kuliah: Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)  
NIM: 2306166  
Pertemuan: 5 — Skenario Use Case: Dari Diagram ke Langkah Kegiatan  
Acuan Diagram: P04_2306166_LAB_usecase_v01.drawio

---

## 1. Tabel Penelusuran Studi Kasus LAB (12 Use Case)

| ID & Nama Use Case | Tabel Skenario | Relasi yang Ditelusur | Hasil Pencocokan terhadap Diagram P04 |
| :--- | :--- | :--- | :--- |
| LAB-UC01 Lihat Ketersediaan Peralatan | Tabel 5.3 | Asosiasi dengan aktor umum Peminjam (generalisasi dari Mahasiswa dan Dosen). | Sesuai. Nama, ID, dan aktor sama persis. Berlaku untuk Mahasiswa dan Dosen. |
| LAB-UC03 Ajukan Peminjaman | Tabel 5.1 | Asosiasi Peminjam; «include» ke LAB-UC04; «extend» dari LAB-UC05; realisasi oleh LAB-CO01. | Sesuai. Include masuk ke Skenario Normal (langkah 2), extend masuk Skenario Alternative (langkah 11–12) dengan condition & extension point lengkap, collaboration disebut di keterangan. |
| LAB-UC04 Periksa Ketersediaan | Tabel 5.4 | Relasi «include» dari LAB-UC03. Tidak ada asosiasi langsung dengan aktor. | Sesuai. Berjalan di dalam UC03 sebagai sub-alur pemeriksaan ketersediaan. |
| LAB-UC05 Cetak Bukti Pengajuan | Tabel 5.5 | Asosiasi khusus ke Mahasiswa; relasi «extend» ke LAB-UC03 ([mahasiswa memilih cetak], EP: Bukti pengajuan tersedia). | Sesuai. Hanya berlaku untuk aktor Mahasiswa dan memenuhi syarat condition serta extension point. |
| LAB-UC02 Kelola Data Peralatan | Tabel 5.6 | Asosiasi Petugas Laboratorium; Generalization induk dari LAB-UC08, LAB-UC09, dan LAB-UC10. | Sesuai. Memuat alur pengelolaan umum yang dirujuk oleh ketiga use case turunannya. |
| LAB-UC08 Tambah Data Peralatan | Tabel 5.7 | Generalization anak dari LAB-UC02. | Sesuai. Hanya memuat perilaku pembeda (tambah data baru) dan merujuk ke UC02. |
| LAB-UC09 Ubah Data Peralatan | Tabel 5.8 | Generalization anak dari LAB-UC02. | Sesuai. Hanya memuat perilaku pembeda (ubah data) dan merujuk ke UC02. |
| LAB-UC10 Hapus Data Peralatan | Tabel 5.9 | Generalization anak dari LAB-UC02. | Sesuai. Memuat perilaku pembeda (hapus data dengan syarat tidak sedang dipinjam/ada pengajuan aktif) dan merujuk ke UC02. |
| LAB-UC06 Proses Keputusan Peminjaman | Tabel 5.10 | Asosiasi dengan Petugas Laboratorium. Tidak ada relasi antar use case. | Sesuai. Berdiri sendiri, mencakup jalur persetujuan (Normal) dan penolakan (Alternative). |
| LAB-UC07 Lihat Laporan Peminjaman | Tabel 5.11 | Asosiasi tunggal dengan Kepala Laboratorium. Tanpa include, extend, generalization, atau realization. | Sesuai. Satu-satunya use case Kepala Laboratorium dan berdiri sendiri sesuai catatan pemeriksaan. |
| LAB-UC11 Catat Pengembalian Peralatan | Tabel 5.12 | Asosiasi Petugas Laboratorium; «include» ke LAB-UC12; realisasi oleh LAB-CO02. | Sesuai. Include UC12 dirujuk pada langkah 6 tanpa menyalin langkahnya; collaboration disebut pada keterangan. |
| LAB-UC12 Periksa Kondisi Peralatan | Tabel 5.13 | Relasi «include» dari LAB-UC11. Tidak ada interaksi langsung dengan aktor. | Sesuai. Berjalan di dalam UC11 untuk mencatat kondisi (Baik, Rusak Ringan, Rusak Berat). |

---

## 2. Checklist Evaluasi Studi Kasus LAB

- [x] Seluruh field tabel terisi: Nama use case, Aktor, Tujuan, Deskripsi, kolom Kegiatan dan Respon sistem, Skenario Normal, Skenario Alternative, dan Skenario Akhir.
- [x] Langkah ditulis berurutan, satu aksi per langkah, dan penomoran berlanjut dari Skenario Normal ke Skenario Alternative tanpa pengulangan nomor.
- [x] Kolom Kegiatan hanya berisi aksi aktor dan kolom Respon sistem hanya berisi tanggapan sistem.
- [x] Data yang dimasukkan dan data yang ditampilkan disebut secara eksplisit, termasuk nama field, nilai, atau status.
- [x] Relasi include ditulis sebagai langkah rujukan pada Skenario Normal dengan nama, ID, dan tabel skenario use case yang disertakan, tanpa menyalin langkahnya.
- [x] Relasi extend ditulis sebagai cabang bersyarat pada Skenario Alternative lengkap dengan condition dan extension point, serta sebagai rujukan ke tabel skenario use case tambahan.
- [x] Generalization aktor diterapkan: skenario aktor umum ditulis satu kali ditambah catatan aktor khusus yang berlaku; tidak ada tabel ganda untuk aktor khusus yang perilakunya sama.
- [x] Generalization use case diterapkan: skenario umum memuat perilaku bersama, skenario khusus memuat perilaku pembeda dan merujuk ke skenario umum.
- [x] Collaboration disebut pada keterangan tabel use case yang direalisasikannya dan tidak diberi langkah kegiatan sendiri.
- [x] Setiap tabel mempunyai Skenario Alternative dan Skenario Akhir, termasuk untuk use case yang jalurnya tampak sederhana.
- [x] Nama, ID, aktor, condition, dan extension point sama persis dengan diagram kumulatif Pertemuan 4.
- [x] Catatan pemeriksaan untuk aktor Kepala Laboratorium: aktor ini hanya mempunyai satu use case, yaitu LAB-UC07 Lihat Laporan Peminjaman, dan LAB-UC07 tidak mempunyai relasi lain. Tabel skenario UC07 karena itu berdiri sendiri dan tidak memuat langkah include, extend, generalization, atau realization.
- [x] Berkas diagram P04 tidak diubah; dokumen skenario disimpan pada folder 01_skenario dengan nama dan versi yang benar.

---

## 3. Logbook Praktikum Pertemuan 5

| Tahap / Deliverable | Rincian Kegiatan | Status |
| :--- | :--- | :--- |
| 1. Telaah Studi Kasus LAB (P05_2306166_LAB_skenario_v01.md) | Menelaah 12 tabel skenario (Tabel 5.1 & Tabel 5.3–5.13), mencocokkan aktor, relasi (include, extend, generalization, realization), dan catatan LAB-UC07 terhadap diagram P04_2306166_LAB_usecase_v01.drawio, serta melengkapi checklist C.4. | Selesai (12/12 tabel terverifikasi) |
| 2. Penyusunan Tugas SIA (P05_2306166_SIA_skenario_v01.drawio) | Menyusun 7 tabel skenario (SIA-UC07 s.d. SIA-UC13) mengacu pada diagram P04_2306166_SIA_usecase_v01.drawio, menerapkan generalization aktor (Civitas Akademika), generalization use case (SIA-UC10–UC13), serta mencantumkan collaboration (SIA-CO01 & SIA-CO02). | Selesai (7/7 tabel tersusun) |
| 3. Verifikasi Berkas & Folder | Memastikan diagram P04 tidak diubah dan kedua dokumen disimpan pada folder 01_skenario/ dengan penamaan sesuai aturan. | Selesai |