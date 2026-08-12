# 📝 MoM Refreshment Sistem Reklame / SKPD

**Phase I:** Tipe Dokumen SKPD</br>
**Tanggal:** Senin, 3 Agustus 2026  

---

## ⏰ 1. List & Sistem Reminder Jatuh Tempo

- 📋 **Daftar Reklame/SKPD:** Ditampilkan dan diurutkan berdasarkan tanggal pembayaran SKPD terakhir.
- 🔔 **Notifikasi H-90:** Sistem mengirimkan pengingat otomatis saat H-90 sebelum jatuh tempo SKPD kepada:
  - **Penerima Utama:** Store, Operational Controller (OC), Operational Manager (OM)
  - **CC:** Tim Reklame
- 🛑 **Penghentian Reminder:** Pengiriman reminder otomatis berhenti setelah SKPD di-submit (khusus status *Belum Diperpanjang*).
- 🚫 **Pembatalan SKPD oleh Store:** Store dapat membatalkan SKPD melalui tombol khusus di sistem. Aksi ini akan memicu notifikasi ke Tim Reklame untuk mengubah status menjadi **Non Aktif**.

---

## 📤 2. Alur Pengajuan (Submission) & Ketentuan Berkas

- 💻 **Pengajuan Langsung via Sistem:** Store/Restoran mengunggah SKPD dan Foto langsung melalui Sistem Reklame (tidak lagi menggunakan email).
- 📧 **Email Notifikasi:** Tim Reklame akan menerima email pemberitahuan otomatis setiap kali ada pengajuan baru dari Store.
- 📷 **Ketentuan Format Berkas:**
  - **Dokumen SKPD:** Format `.pdf`
  - **Foto Reklame:** Format `.gif`
  - 🔄 **Konversi Otomatis:** Sistem akan secara otomatis mengonversi format foto apa pun yang diunggah menjadi `.gif` untuk menghemat ukuran penyimpanan (*file size*).
- 🖼️ **Skema Jumlah Foto & Daerah:**
  - **Prinsip Utama:** Wajib (*mandatory*) 1 foto per 1 reklame.
  - **1 SKPD = 1 Foto:** Berlaku di wilayah seperti Jakarta, Tangsel, Bogor, dll.
  - **1 SKPD = Multi-Reklame (Dynamic Photo):** Jumlah foto bersifat dinamis sesuai kebutuhan daerah, seperti Tangerang Kota, Tegal, dll.

---

## 📑 3. Variasi Tipe Dokumen & Klasifikasi Pengunggahan

- 📂 **Jenis Dokumen yang Didukung:**
  - **SKPD** (Nota Pembayaran)
  - **Jabong** (Jaminan Bongkar)
  - **SKRD**
  - **SSPD** (Surat Setoran Pajak Daerah – mencakup data Reklame + Setoran)
  - **Kode Billing** (Muncul sebelum SKPD; berupa dokumen PDF atau sekadar nomor billing)
- 🏷️ **Pilihan Jenis Pengajuan saat Unggah Foto:**
  - **Reklame Additional Eksisting:** Tidak wajib menyertakan foto.
  - **NSO (New Store Opening):** **Wajib** menyertakan foto.

---

## 🔍 4. Alur Kode Billing & Integrasi Data

- 🎯 **Pengembangan Fitur Pencarian Kode Billing (Tanpa List Reklame):**
  - *Kondisi Eksisting:* Meminta file Excel manual ke Pemda berdasarkan No. Kohir.
  - *Rencana Alur Baru:* Sistem akan mencocokkan data berdasarkan **3 Parameter Utama**:
    1. **Store**
    2. **Nominal / Jumlah**
    3. **Masa Tahun Pajak**
  - *Fallback:* Jika kombinasi 3 parameter tidak memunculkan data rekomendasi, proses akan kembali ke cara konvensional (mengontak Pemda untuk dokumen Excel).
- 🔄 **Integrasi System SDC Reklame:**
  - Data historis (SKPD, SSPD, dll.) yang saat ini berada di sistem SDC Reklame akan di-extract untuk ditampilkan di sistem baru.
  - ⚠️ *Catatan:* Ekstraksi data dilakukan melalui migrasi/integrasi sistem standar (tanpa penggunaan AI).

---

## 💳 5. Alur Pembayaran, PO, & Invoice

- 📩 **Notifikasi PO:** Store akan menerima notifikasi setelah penerimaan *Purchase Order* (PO) sebelum proses pembuatan *Virtual Account* (VA).
- ⏳ **Ketergantungan Invoice (Paytrax 2.0):**
  - Pengajuan/Submit Invoice bersifat **dependent** terhadap Request VA.
  - Jika data dari **Paytrax 2.0** belum diterima, maka proses **Submit Invoice tidak dapat dilakukan**.