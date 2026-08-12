# 📝 MoM Refreshment Sistem Reklame / SKPD

**Tanggal:** Rabu, 12 Agustus 2026  
**Main Topic:** 🔄 Flow Inactive & 🆕 Store NSO

---

## 1. 🔄 Flow Inactive Reklame

### 📌 Background

Selain **Additional** dan **Re-modelling**, case **Existing** juga dapat berkaitan dengan **Reklame Inactive**.

**Contoh:**

* Store memiliki **10 Reklame**.
* Pada periode perpanjangan berikutnya, Store hanya memperpanjang **8 Reklame**.
* **2 Reklame** yang tidak diperpanjang akan masuk ke proses **Inactive**.
* Proses penonaktifan tetap melibatkan **Pemda/Dinas terkait**.

> **Catatan:** Jika status Reklame sudah **Inactive**, berarti Reklame tersebut sudah atau akan dicopot oleh Store.

---

### 🔄 Flow Proses Inactive

**1️⃣ Store mengajukan Inactive**

* Store mengisi form pada **Sistem Reklame**.
* Store memilih Reklame yang akan dinonaktifkan.

**2️⃣ Store Upload Dokumen & Foto**

* Store meng-upload attachment yang dibutuhkan.
* Attachment Store berupa **1 file PDF** yang mencakup:

  * 📄 Surat Permohonan
  * 📸 Foto Sebelum & Sesudah
  * 📑 Lampiran SKPD

Sistem perlu memberikan keterangan/instruction bahwa **1 PDF wajib mencakup ketiga dokumen tersebut**.

**3️⃣ Tim Reklame Menyediakan Draft Surat**

* Tim Reklame menyediakan **draft formulir/surat Inactive**.
* Secara technical, Store cukup:

  * Memilih Reklame yang akan dinonaktifkan.
  * Upload **foto sesudah pencopotan**.

**4️⃣ Generate & Download Draft**

* Foto **sebelum pencopotan** dapat mengambil dari foto Existing yang sudah tersedia di sistem.
* Data Reklame juga otomatis dimasukkan ke draft.

🎯 **Tujuan:**
Store tidak perlu mengetik ulang data secara manual di Microsoft Word. Store cukup **download draft yang datanya sudah terisi**, kemudian melengkapi/menyerahkan dokumen tersebut kepada Dinas.

**5️⃣ Pengajuan ke Dinas**
Store menyerahkan dokumen kepada Dinas/Pemda untuk proses penonaktifan.

**6️⃣ Dinas Memberikan Konfirmasi**
Dinas memberikan:

* 📄 Tanda Terima, atau
* 📄 Surat Konfirmasi Inactive Reklame.

**7️⃣ Upload Surat Konfirmasi**

* Store meng-upload Tanda Terima/Surat Konfirmasi ke sistem.
* Setelah dokumen diterima/di-upload, Reklame dapat difinalisasi menjadi:

> 🔴 **Inactive**

---

## 2. 📄 Dokumen Inactive

### Attachment dari Store

Store cukup meng-upload **1 PDF** dengan isi:

| Dokumen             | Keterangan                            |
| ------------------- | ------------------------------------- |
| 📄 Surat Permohonan | Surat permohonan penonaktifan Reklame |
| 📸 Foto Sebelum     | Kondisi Reklame sebelum dicopot       |
| 📸 Foto Sesudah     | Kondisi Reklame setelah dicopot       |
| 📑 Lampiran SKPD    | Dokumen SKPD terkait                  |

### 🛠️ Technical Approach

Untuk **draft surat Inactive**:

* Data Reklame → diambil dari sistem.
* Foto sebelum → mengambil dari **Existing Reklame**.
* Foto sesudah → di-upload oleh Store.
* Store memilih Reklame yang akan di-Inactive.
* Sistem generate draft dengan data yang sudah tersedia.

---

# 3. 💰 Status Pajak Reklame

Terminologi status pajak perlu dibuat lebih konsisten.

### 📊 Status Utama

#### ⏳ Pajak yang Belum Diperpanjang

Digunakan untuk pajak yang belum diproses perpanjangannya.

Status ini memiliki 2 kondisi:

1. ⚠️ **Mendekati Jatuh Tempo**
2. 🚨 **Melewati Jatuh Tempo**

---

### 🔄 Pajak yang Sudah Diperpanjang

Status berubah menjadi **Pajak yang Sudah Diperpanjang** ketika proses perpanjangan sudah dilakukan.

---

### 💵 Pajak yang Sudah Dibayar

Status menjadi **Pajak yang Sudah Dibayar** berdasarkan **`GP_DATE`** yang muncul ketika pembayaran sudah diterima dari sistem **Paytrax**.

> ⚠️ Status **tidak berdasarkan apakah SSPD sudah tersedia atau belum**.

---

### ❌ Pajak yang Dibatalkan / Dinonaktifkan

Terminologi yang perlu dipertimbangkan:

* **Pajak yang Dibatalkan**
* atau
* **Pajak yang Dinonaktifkan**

Status ini digunakan untuk pajak yang memang tidak dilanjutkan.

---

### 🏪 Store Close

Digunakan untuk kondisi ketika **Store sudah Close**.

---

### 🚫 Pajak yang Tidak Dibayarkan

Status ini digunakan untuk menunjukkan kondisi internal ketika suatu Reklame **tidak dibayarkan oleh Store**.

**Contoh:**

Store Artha Gading memiliki **15 Reklame**:

* 5 Reklame → dibayarkan.
* 10 Reklame → tidak dibayarkan.

Contoh Reklame yang tidak dibayarkan:

* Plang **Drive Thru**.
* Reklame tertentu yang secara internal dinegosiasikan untuk tidak dibayarkan.

⚠️ Meskipun saat ini tidak dibayarkan, terdapat kemungkinan pajak tersebut **akan ditagihkan di kemudian hari**.

---

# 4. 🆕 Status Store NSO

Terdapat status khusus:

> 🆕 **Store NSO**

Status ini digunakan untuk **Store baru** yang belum masuk ke siklus reguler perpanjangan pajak Reklame.

### 📌 Contoh Case

Misalnya:

* Store baru dibuka pada **August 2026**.
* Store mengajukan Reklame pada **September 2026**.
* Store mendapatkan SSPD dan melakukan pembayaran pertama.

Walaupun sudah memiliki:

* Reklame,
* SSPD,
* dan pembayaran,

Store **masih berstatus NSO**.

Status baru berubah menjadi **Reguler** setelah Store memasuki **periode pembayaran pajak Reklame ke-2**.

Dengan demikian:

```text
Store Baru
    ↓
🆕 Store NSO
    ↓
Pengajuan Reklame
    ↓
SSPD / Pembayaran Pertama
    ↓
🆕 Tetap NSO
    ↓
Periode Pajak Reklame ke-2
    ↓
🔄 Masuk Status Reguler
    ↓
Pajak yang Belum Diperpanjang
Pajak yang Sudah Diperpanjang
Pajak yang Sudah Dibayar
dst.
```

---

# 5. 💳 Tipe Pembayaran

Di sistem terdapat **2 tipe pembayaran**:

1. 💰 **Biaya Pokok**
2. ⚠️ **Biaya Denda**

Selain itu terdapat tipe objek pada SKPD:

* 📢 **Reklame**
* 🏳️ **Spanduk** → **Need further discussion**

---

# 6. 📋 Form & Master Data

Secara struktur form, proses **Inactive** memiliki beberapa kesamaan dengan case **Additional Reklame**.

Namun, terdapat **konfigurasi awal Master Data Store** yang harus dipastikan sudah tersedia sebelum proses dapat dilakukan.

### 🔧 Dependency

```text
Master Data Store
       ↓
Store tersedia di sistem
       ↓
Konfigurasi Reklame
       ↓
Store dapat melakukan proses
Additional / Inactive / NSO
```

---

## 🎯 Key Point

> **Flow Inactive** pada dasarnya adalah proses untuk menonaktifkan sebagian Reklame Existing yang tidak lagi digunakan, dengan tetap melibatkan Dinas/Pemda dan membutuhkan bukti penonaktifan.

> **Store NSO** adalah status khusus untuk Store baru. Meskipun Store sudah memiliki Reklame, SSPD, dan pembayaran pertama, Store tetap NSO sampai memasuki **periode pembayaran Reklame ke-2**, setelah itu baru mengikuti status pajak reguler.
