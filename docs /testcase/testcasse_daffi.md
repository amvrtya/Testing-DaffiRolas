# Test Case Black-Box: Modul Update (Ubah Data)

- **Tester:** Daffi
- **Aplikasi:** Open Source Point of Sale (https://github.com/opensourcepos/opensourcepos)
- **Menu yang diuji:** Customers
- **Fokus:** Pengambilan data lama berdasarkan ID, pembaruan data, dan eksekusi kueri UPDATE

**Prasyarat:** Sudah login sebagai admin dan ada data customer: First Name `Budi`, Last Name `Santoso`, Phone Number `081234567890`, Registration consent tercentang.

| ID | Skenario | Langkah Uji | Data Uji | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| BB-13 | Membuka halaman edit data yang sudah ada (pre-filled) | 1. Buka menu Customers<br>2. Cari "Budi"<br>3. Klik ikon edit | Customer Budi Santoso | Form edit terbuka dan terisi data lama | | |
| BB-14 | Mengubah data dengan nilai valid baru | 1. Buka form edit<br>2. Ubah Last Name dan Phone Number<br>3. Klik Submit | Last Name: `Pratama`<br>Phone: `089876543210` | Muncul pesan berhasil dan data baru tersimpan | | |
| BB-15 | Mengosongkan kolom wajib | 1. Buka form edit<br>2. Hapus isi First Name<br>3. Klik Submit | First Name: (kosong) | Muncul pesan First Name wajib diisi, data tidak tersimpan | | |
| BB-16 | Klik Update (Submit) tanpa mengubah apa pun | 1. Buka form edit<br>2. Langsung klik Submit | Tidak ada perubahan | Tidak ada error, data tetap sama, tidak ada data ganda | | |
| BB-17 | Membatalkan proses edit (Close) | 1. Buka form edit<br>2. Ubah First Name<br>3. Klik Close<br>4. Buka lagi form edit | First Name: `Andi` | Perubahan tidak tersimpan, First Name tetap `Budi` | | |
