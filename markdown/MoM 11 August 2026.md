# 📝 MoM Refreshment Sistem Reklame / SKPD

**Phase III:** Case Additional & Re-modelling</br>
**Tanggal:** Selasa, 11 Agustus 2026  

---

## 🎯 1. Main Topic: Additional & Re-modelling

### 🔄 Re-modelling akan di-extend dari Additional

Untuk penyederhanaan proses, **Re-modelling akan menggunakan dan di-extend dari flow Additional**.

Sebelumnya terdapat perbedaan konsep:

| Process             | Konsep                                                 |
| ------------------- | ------------------------------------------------------ |
| 🆕 **Additional**   | Penambahan reklame baru                                |
| 🔄 **Re-modelling** | Perubahan reklame existing, seperti ukuran atau posisi |

Namun secara proses bisnis, keduanya memiliki inti yang sama karena **sama-sama membutuhkan pendaftaran reklame baru**, baik dari sisi:

* 🏛️ Perizinan
* 💰 Pajak reklame

### 🔄 Kondisi Existing Re-modelling

Pada saat Re-modelling:

1. Reklame **existing** akan menjadi **Inactive**.
2. Reklame hasil Re-modelling akan didaftarkan sebagai reklame baru.
3. Reklame baru tersebut akan menjadi **Active** setelah proses selesai.

> 💡 **Konsep utama:** Re-modelling diperlakukan sebagai **Additional Reklame**, dengan tambahan proses untuk menonaktifkan reklame existing.

---

# 🏪 2. Perbedaan NSO vs Additional / Re-modelling

Perbedaan utama bukan pada proses reklamenya, tetapi pada **kondisi Store**.

| Process             | Kondisi Store                                                     |
| ------------------- | ----------------------------------------------------------------- |
| 🏗️ **NSO**         | Store **belum pernah ada sebelumnya**                             |
| 🆕 **Additional**   | Store **sudah existing** dan menambahkan reklame                  |
| 🔄 **Re-modelling** | Store **sudah existing** dan melakukan perubahan terhadap reklame |

Dengan demikian:

> **NSO = Store baru**
> **Additional / Re-modelling = Store existing**

---

# 🆕 3. Flow Additional Reklame

## 3.1 📝 Store Request

Store mengajukan request Additional kepada **Tim Reklame**.

Data awal yang perlu diberikan:

* 📸 Foto kondisi sebelum pemasangan

  * Lokasi masih kosong / belum terdapat reklame.
* 🎨 Design reklame
* 📐 Estimasi ukuran
* 📍 Titik / lokasi pemasangan
* 🔢 Jumlah reklame
* 📄 Formulir dari Dinas dalam kondisi kosong

### 🏛️ Informasi dari Dinas

Sebelum request, Store biasanya sudah melakukan komunikasi awal dengan Dinas sehingga dapat memperoleh:

* 📄 Formulir dari Dinas
* ❓ Informasi apakah diperlukan pendaftaran izin
* 💰 Informasi terkait pajak reklame
* ☎️ Contact Person (CP) Dinas

Formulir tersebut kemudian diberikan kepada Tim Reklame untuk ditindaklanjuti.

---

## 3.2 🔔 Notification

Setelah Store melakukan request:

> 🔔 **Sistem mengirimkan notifikasi kepada Tim Reklame.**

Tim Reklame kemudian dapat melihat request dan melanjutkan proses administrasi.

---

# 📄 4. Dokumen dari Dinas

Formulir dari Dinas dapat tersedia dalam dua bentuk:

### 🗂️ Physical Document

Jika formulir diberikan secara fisik:

> Store → Scan → Upload ke sistem

### 💻 Digital Document

Jika formulir tersedia secara digital:

> Store → Download → Upload ke sistem

---

## 📑 Dokumen yang Biasanya Diberikan Store

Store biasanya memberikan:

1. 📄 **Surat Permohonan**
2. 📄 **Surat Pernyataan**
3. 📋 **Informasi Persyaratan**

Selain persyaratan, informasi dari Dinas juga dapat mencakup:

* ☎️ Contact Person (CP) Dinas
* 📝 Keterangan tambahan

Jika **CP Dinas tidak tersedia**, maka informasi tersebut perlu diisi pada kolom **Keterangan**.

### ☎️ Contact Person Dinas

Tim Reklame akan menggunakan informasi CP untuk melakukan konfirmasi kepada Dinas.

Contoh:

> **CP Dinas:** [Nomor / Nama CP]

> 💡 Detail CP perlu disimpan dalam sistem agar Tim Reklame dapat melakukan follow-up tanpa harus meminta informasi kembali kepada Store.

---

# ✍️ 5. Pengisian & Pengajuan Formulir

Tim Reklame akan membantu:

* ✍️ Pengisian formulir
* 📄 Melengkapi dokumen
* 📤 Pengajuan dokumen kepada Dinas

Untuk proses tanda tangan, terdapat **nama yang diberi kuasa untuk melakukan TTD**.

### 🔐 Tanda Tangan

Tanda tangan menggunakan:

> **E-Materai**

Dasar pemberian kuasa:

> 📜 **SK Pemohon dari RSC**

---

# 📦 6. Upload & Update Dokumen

Tim Reklame dapat melakukan **upload dokumen beberapa kali**.

Hal ini diperlukan karena jenis dokumen memiliki karakteristik yang berbeda.

### 📌 Paket Dokumen Utama

Dokumen berikut biasanya dikirim sebagai **1 paket**:

* 📄 Surat Permohonan
* 📄 Surat Pernyataan
* 📜 Surat Kuasa / SK
* 🪪 KTP

### 📎 Dokumen Persyaratan

Dokumen persyaratan dapat:

* ➕ Ditambahkan
* 🔄 Di-update
* 📤 Di-upload beberapa kali

Karena dokumen tersebut dapat bergantung kepada:

* 🏛️ Dinas terkait
* 🏢 Vendor
* 🤝 Pihak ketiga lainnya

> 💡 **Dokumen persyaratan bersifat incremental**, sehingga sistem perlu mendukung upload/update berkali-kali.

---

# 🏪 7. Store Mengirimkan Dokumen ke Dinas

Setelah paket dokumen utama selesai:

1. 🏪 Store menerima formulir dari Tim Reklame.
2. 📦 Store mengirimkan paket awal ke Dinas.
3. 📎 Dokumen persyaratan lainnya dapat dikirimkan menyusul.

Biasanya Store sudah memiliki **CP Dinas** yang dapat digunakan untuk komunikasi secara digital.

### 💡 Tujuan

Dengan adanya CP:

> Store tidak perlu datang ke Dinas berkali-kali hanya untuk menyerahkan dokumen tambahan.

---

# 💰 8. SKPD & Dokumen Final

Pada saat awal request Additional, Store memberikan:

* 📸 Foto kondisi awal
* 🎨 Design
* 📐 Ukuran
* 📍 Lokasi
* 🔢 Jumlah
* 📄 Formulir

Setelah **SKPD terbit**, Store melengkapi:

* 💳 **Nomor VA**, atau
* 🏦 **Rekening Kas Daerah**, atau
* 🧾 **Kode Billing**
* 📸 **Final Photo**

### 📸 Final Photo

Jika foto kondisi asli / awal **sudah di-upload pada tahap request awal**, maka:

> ❌ Tidak perlu upload ulang foto yang sama pada saat pengajuan SKPD.

Namun, apabila yang dimaksud adalah **foto final setelah reklame terpasang**, maka foto tersebut tetap perlu di-upload sebagai **Final Photo**.

---

# 📏 9. Konsep Unit Reklame

Unit reklame ditentukan berdasarkan:

> **1 Lokasi + 1 Nama Reklame + 1 Ukuran**

### 📐 Perbedaan Ukuran

Jika reklame memiliki ukuran berbeda:

> ➡️ Menjadi **unit yang berbeda**

Jika reklame memiliki ukuran yang sama:

> ➡️ Dapat tergolong sebagai **1 unit / multi-unit**, tergantung SKPD setelah diterbitkan.

### 🧩 Contoh

Misalnya terdapat beberapa reklame:

| Lokasi        | Nama      | Ukuran  | Saat Pengajuan Store |
| ------------- | --------- | ------- | -------------------- |
| 📍 Location A | Reklame A | 2 × 3 m | Unit 1               |
| 📍 Location A | Reklame A | 2 × 3 m | Unit 2               |

Pada saat **pengajuan oleh Store**, keduanya tetap dianggap sebagai **2 unit**, walaupun memiliki ukuran yang identik.

Namun setelah **SKPD terbit**, klasifikasinya dapat berubah menjadi:

> **1 unit / multi-unit**, tergantung bagaimana reklame tersebut tercatat pada SKPD.

---

# 🚫 10. Approval Request Store

### ❗ Tim Reklame Tidak Menolak Request Store

Pengajuan Store kepada Tim Reklame **bukan merupakan approval request**.

Peran Tim Reklame lebih sebagai:

> 🌉 **Jembatan / fasilitator antara Store dengan Dinas**

Tim Reklame membantu proses:

* 📄 Administrasi
* ✍️ Pengisian formulir
* 📤 Pengajuan ke Dinas
* 📎 Pengelolaan dokumen
* ☎️ Follow-up dengan Dinas

### 👔 Approval Internal Store

Approval seperti:

* Persetujuan Manager Store
* Approval internal lainnya
* Persetujuan pengajuan

dilakukan melalui **sistem internal lain**, bukan melalui sistem Reklame.

> 💡 Jadi, sistem Reklame **tidak menggantikan approval workflow internal Store**.

---

# 👤 11. Role & Delegation

Request dari Store dilakukan melalui role:

> 👤 **RGM (Restaurant General Manager)**

Namun RGM dapat mendelegasikan proses input kepada:

> 👥 **Assistant**

Meskipun input dapat didelegasikan:

> ⚠️ **Tanggung jawab tetap berada pada RGM.**

### 🔄 RGM Store Cycle

Perlu diperhatikan bahwa:

> ⚠️ **Siklus / penempatan RGM Store dapat berubah pada periode tertentu.**

Sehingga sistem perlu mempertimbangkan kemungkinan:

* RGM berpindah Store
* Pergantian RGM
* Delegasi kepada Assistant
* Perubahan PIC
* Historical ownership / responsibility

---

# 👥 12. User / Stakeholder

Terdapat tiga kelompok utama user yang terlibat:

| User                     | Responsibility                                               |
| ------------------------ | ------------------------------------------------------------ |
| 🏪 **Operation / Store** | Request, data reklame, dokumen awal, komunikasi dengan Dinas |
| 🛒 **Procurement**       | Code Item, PR, PO, surat-menyurat, dokumen persyaratan       |
| 💰 **Finance**           | Pembayaran dan bukti transfer                                |

### 🏪 Operation / Store

Bertanggung jawab terhadap:

* Request Additional
* Data lokasi
* Design
* Ukuran
* Jumlah
* Foto
* Formulir
* Komunikasi dengan Dinas

### 🛒 Procurement

Bertanggung jawab terhadap:

* 🔢 Code Item
* 📋 PR
* 📋 PO
* 📄 Surat-menyurat
* 📎 Dokumen persyaratan

### 💰 Finance

Bertanggung jawab terhadap:

* 💳 Pembayaran
* 🧾 Bukti transfer

---

# 🔄 13. High-Level Process

Secara sederhana, flow Additional dapat digambarkan sebagai:

```text
🏪 STORE
   │
   │ 1. Request Additional
   │    ├── 📸 Foto awal
   │    ├── 🎨 Design
   │    ├── 📐 Ukuran
   │    ├── 📍 Lokasi
   │    ├── 🔢 Jumlah
   │    └── 📄 Formulir Dinas
   │
   ▼
🔔 NOTIFICATION
   │
   ▼
📢 TIM REKLAME
   │
   │ 2. Review & Follow-up
   │    ├── ✍️ Pengisian formulir
   │    ├── 📄 Administrasi
   │    ├── 🔐 E-Materai
   │    ├── 📜 SK / Surat Kuasa
   │    └── ☎️ Konfirmasi Dinas
   │
   ▼
🏪 STORE
   │
   │ 3. Mengirim paket dokumen ke Dinas
   │
   ▼
🏛️ DINAS
   │
   │ 4. Proses perizinan / pajak
   │
   ▼
📄 SKPD TERBIT
   │
   │ 5. Upload dokumen final
   │    ├── 💳 VA / Rekening Kas Daerah / Billing
   │    └── 📸 Final Photo
   │
   ▼
✅ REKLAME REGISTERED / ACTIVE
```

---

## 📌 Summary

**Additional dan Re-modelling secara fundamental memiliki proses yang sama**, yaitu melakukan pendaftaran reklame baru melalui proses perizinan dan/atau pajak.

Perbedaannya terutama pada kondisi awal:

> 🆕 **Additional** → Store existing + tambah reklame baru
> 🔄 **Re-modelling** → Store existing + perubahan reklame existing → reklame lama inactive + reklame baru active
> 🏗️ **NSO** → Store belum existing

Sistem Reklame berfungsi sebagai **facilitator antara Store dan Dinas**, bukan sebagai sistem approval internal Store.

**Key stakeholders:**

> 🏪 Operation → Request & Store data</br>
> 🛒 Procurement → Procurement & document requirements</br>
> 💰 Finance → Payment & transfer evidence</br>
> 📢 Tim Reklame → Administration & liaison with Dinas
