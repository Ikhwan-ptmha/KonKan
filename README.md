[README.md](https://github.com/user-attachments/files/28328548/README.md)
# 📋 Konversi Data Kandidat

Web app sederhana untuk mengkonversi data kandidat dari format **multi-baris menjadi satu baris per kandidat** — langsung di browser, tanpa install apapun.

---

## ✨ Fitur

- **Upload CSV** drag & drop atau klik
- **Deteksi otomatis** kolom yang berulang (data keluarga, riwayat, dll.)
- **Preview** hasil konversi langsung di halaman
- **Download CSV** hasil konversi
- **Download Excel (.xlsx)** dengan header berwarna dan lebar kolom otomatis
- Berjalan **100% di browser** — data tidak dikirim ke server manapun

---

## 🚀 Cara Pakai

1. Buka aplikasi di browser
2. Upload file CSV kandidat (drag & drop atau klik area upload)
3. Pilih **kolom ID kandidat** (biasanya terdeteksi otomatis)
4. Centang **kolom yang berulang** antar baris (sudah terdeteksi otomatis)
5. Klik **"Konversi Sekarang"**
6. Download hasilnya dalam format **CSV** atau **Excel**

---

## 📂 Format Data yang Didukung

File CSV dengan struktur di mana **satu kandidat bisa memiliki beberapa baris** karena data historis seperti:

- Data anggota keluarga
- Riwayat pendidikan
- Riwayat pekerjaan

Contoh — sebelum konversi:

| Candidate ID | Nama | Hubungan Keluarga | Nama Keluarga |
|---|---|---|---|
| 001 | Budi | Ibu | Siti |
| 001 | Budi | Ayah | Hasan |
| 001 | Budi | Anak | Rina |

Setelah konversi:

| Candidate ID | Nama | Hubungan Keluarga_1 | Nama Keluarga_1 | Hubungan Keluarga_2 | Nama Keluarga_2 | Hubungan Keluarga_3 | Nama Keluarga_3 |
|---|---|---|---|---|---|---|---|
| 001 | Budi | Ibu | Siti | Ayah | Hasan | Anak | Rina |

---

## 🔒 Privasi

Semua proses berjalan **lokal di browser kamu**. File CSV yang diupload **tidak dikirim ke server manapun**.

---

## 🛠️ Teknologi

- HTML + CSS + JavaScript (vanilla)
- [SheetJS](https://sheetjs.com/) untuk export Excel

---

*Dibuat untuk kebutuhan internal HR & Rekrutmen.*
