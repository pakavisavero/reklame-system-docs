# 📝 MoM Refreshment Sistem Reklame / SKPD

**Phase II:** SKPD & Reklame Process</br>
**Tanggal:** Jum'at, 7 Agustus 2026  

---

## 👥 1. User & Role

### 👤 RGM

* RGM memiliki akun/login untuk menginput dan mengelola data terkait **SKPD**.
* RGM dapat menunjuk **PIC tertentu** sebagai pihak yang bertanggung jawab untuk input data SKPD.
* Setelah data SKPD perlu ditindaklanjuti, sistem akan mengirimkan **🔔 notifikasi/reminder kepada Tim Reklame**.
* Notifikasi/email dapat berisi:

  * 📄 Informasi SKPD.
  * 👤 PIC SKPD dari Store.
  * 🔗 Direct link menuju halaman SKPD terkait di portal.

### 🏪 Store

* Store bertanggung jawab menentukan status SKPD:

  * ✅ Ditindaklanjuti / diperpanjang.
  * ❌ Inactive.
  * 🔄 Status lainnya sesuai proses.
* Setelah Store melakukan submit pengajuan SKPD, sistem mengirimkan 🔔 **notifikasi kepada Tim Reklame**.

### 👔 OC & OM

* OC dan OM juga perlu memiliki akun.
* Salah satu kebutuhan utama adalah mendukung **📅 perencanaan dan monitoring notifikasi pengeluaran Store**, terutama:

  1. 🔄 Perpanjangan reklame.
  2. ⏰ Reminder ketika masa berlaku reklame mendekati/akan habis.

---

## 🔔 2. Notification & Reminder

Sistem perlu menyediakan konfigurasi reminder untuk SKPD/Reklame.

### ⏰ Reminder Period

Contoh konfigurasi:

* 🔴 H-90
* 🟠 H-60
* 🟡 H-30

Reminder dapat dikirim beberapa kali sebelum tanggal jatuh tempo pajak reklame.

### 📢 Notification Channel

Perlu terdapat pengaturan mengenai:

* 👥 Siapa penerima notifikasi.
* ⚙️ Jenis notifikasi yang dikirim.
* 📧 Email.
* 🔔 Portal notification.
* 📧 + 🔔 Keduanya.

Email reminder sebaiknya menyediakan **🔗 direct link** menuju data SKPD/Reklame terkait.

---

## 📄 3. Existing SKPD Input Process

### 🆕 New Reklame

Apabila SKPD berkaitan dengan reklame baru:

1. 📥 User menerima dokumen SKPD.
2. 🔍 Data pada dokumen dibaca dan diekstraksi secara manual.
3. ✍️ Data dimasukkan ke sistem SDC Reklame.

### 🔄 Existing / Annual Reklame

Apabila reklame sudah existing dan proses dilakukan rutin setiap tahun:

* 📋 Data tahun sebelumnya dapat digunakan sebagai referensi.
* 📑 User dapat **copy data tahun sebelumnya**.
* ✏️ Dilakukan adjustment terhadap data yang berubah.

### 📊 Perubahan Data SKPD

Perubahan yang paling umum:

1. 💰 **Kenaikan harga pajak**
2. 📐 **Perubahan dimensi reklame**

> 💡 Perubahan harga lebih sering terjadi dibandingkan perubahan dimensi.

---

## 🔄 4. Automatic SKPD Creation for Next Year

Apabila SKPD tahun sebelumnya sudah **dibayarkan dan ditindaklanjuti**:

* ⚙️ Sistem otomatis membuat SKPD untuk tahun berikutnya.
* 🏪 SKPD menjadi pekerjaan yang harus ditindaklanjuti oleh Store.
* Store menentukan apakah SKPD:

  * ✅ Dilanjutkan.
  * 🔄 Diperpanjang.
  * ❌ Inactive.
  * 📝 Status lainnya.

Setelah Store melakukan submit:

**Store → Submit → 🔔 Tim Reklame Notified**

---

## ❌ 5. SKPD Inactive Process

### 📌 Example

Store memiliki **10 SKPD**:

* ✅ 8 SKPD → OK / dilanjutkan.
* ❌ 2 SKPD → Inactive.

### 🔄 Process

1. 🏪 Store submit status **Inactive**.
2. 🔔 Sistem mengirimkan notifikasi kepada Tim Reklame.
3. 👥 Tim Reklame membuat **Draft Inactive**.
4. 📥 Draft dapat didownload oleh Store.
5. ✍️ Store melengkapi dokumen.
6. 🏛️ Store menyerahkan dokumen ke dinas/Pemda.
7. 📜 Store menerima **Tanda Terima Pemda**.
8. 📤 Store mengupload kembali dokumen ke sistem.
9. 📸 Upload:

   * **Before Photo** — reklame masih terpasang.
   * **After Photo** — reklame sudah dicopot.
10. ✅ SKPD dapat diproses menjadi **Inactive**.

### 📎 Required Documents

* 📜 Draft Inactive
* 📜 Tanda Terima Pemda
* 📸 Foto sebelum reklame dicopot
* 📸 Foto sesudah reklame dicopot

---

## 📅 6. SKPD Period & Equalization of Months

Pada satu Store, beberapa reklame biasanya memiliki **bulan perpanjangan yang sama**, tetapi tanggal dapat berbeda.

### 🏪 Example — Artha Gading

* 8 reklame existing → 🔄 perpanjangan bulan **Agustus**
* 1 reklame baru → 🆕 mulai **November**

Maka:

| Reklame  | Periode               |
| -------- | --------------------- |
| Existing | 📅 Agustus → Agustus  |
| New      | 📅 November → Agustus |

Namun, aturan periode tergantung **🏛️ kebijakan Pemda**:

* Ada Pemda yang memperbolehkan periode **< 1 tahun**.
* Ada Pemda yang mengharuskan periode **1 tahun penuh**.

### 🔗 Equalization / Persamaan Bulan

Apabila Pemda menyetujui penyamaan bulan:

1. 📝 Store mengajukan persamaan bulan.
2. 📤 Upload **Surat Persetujuan** dari Pemda.
3. ⚙️ Sistem mengubah periode/perpanjangan SKPD.
4. 📅 SKPD mengikuti bulan perpanjangan yang sama.

---

## 💰 7. SKPD Payment & Permit Process

Setelah SKPD dibayarkan, terdapat proses terkait **📜 izin reklame**.

### 📄 SIPR

Setelah pembayaran SKPD:

* 🔍 Perlu dilakukan pengecekan/penguploadan dokumen SIPR.
* 🏛️ Tidak semua wilayah/dinas membutuhkan SIPR.

Kemungkinan alur:

```text
🏛️ Bapenda
     │
     ▼
📄 SIPR
```

atau:

```text
📄 SIPR
     │
     ▼
🏛️ Bapenda
```

> ⚠️ Urutan proses masih perlu dikonfirmasi berdasarkan kebijakan wilayah/dinas.

---

## 💳 8. SKRD & Supporting Documents

Setelah **SKRD dibayarkan**, diperlukan dokumen pendukung.

### 📎 Supporting Documents

* 📄 SSPD
* 🏗️ PBG
* 🏢 SLF

Kebutuhan dokumen dapat berbeda berdasarkan wilayah/Pemda.

| 🏛️ Requirement | 📎 Documents |
| --------------- | ------------ |
| Wilayah A       | PBG / SLF    |
| Wilayah B       | PBG + SLF    |

---

## 📜 9. Reklame Permit Types

Jenis izin/dokumen yang digunakan:

1. 📄 **SIPR**
2. 🏗️ **PBG**
3. 🏢 **SLF**
4. 📜 **SIMR** — khusus Mojokerto

### 💰 Current Cost

| Permit  | Cost        |
| ------- | ----------- |
| 🏗️ PBG | 💰 Berbayar |
| 📄 SIPR | 🆓 Gratis   |
| 🏢 SLF  | 🆓 Gratis   |
| 📜 SIMR | 🆓 Gratis   |

### 💳 PBG Payment

Sebelum PBG dapat diterbitkan:

```text
📝 Pengajuan PBG / PBG-R
          │
          ▼
💳 Pembayaran
          │
          ▼
📜 PBG diterbitkan
```

---

## 🏛️ 10. Initial SKPD Issuance

Untuk pengajuan awal penerbitan SKPD, terdapat beberapa kemungkinan jalur:

1. 🏛️ **Dispemda**
2. ❓ **Alur kedua — masih perlu dikonfirmasi**

---

## 🗂️ 11. SKPD / Reklame Cases

Terdapat **5 case utama**:

| #   | Case                | Description                                                           |
| --- | ------------------- | --------------------------------------------------------------------- |
| 1️⃣ | 🏠 **Existing**     | Reklame yang sudah ada dan dilakukan perpanjangan/rutin setiap tahun. |
| 2️⃣ | ➕ **Additional**    | Penambahan reklame pada Store existing.                               |
| 3️⃣ | 🆕 **NSO**          | New Store Opening / Store baru.                                       |
| 4️⃣ | 🔧 **Re-modelling** | Perubahan pada reklame akibat perubahan/modifikasi Store existing.    |
| 5️⃣ | ❌ **Inactive**      | Reklame yang sudah tidak digunakan dan perlu dinonaktifkan.           |

---

# 🔀 12. High-Level Process

```text
📄 SKPD Created
       │
       ▼
🔔 Store receives notification
       │
       ▼
🔍 Store reviews SKPD
       │
       ├──────────────────────┐
       │                      │
       ▼                      ▼
   ✅ Continue             ❌ Inactive
       │                      │
       ▼                      ▼
🔄 Renewal              🔔 Reklame Team
       │                      │
       ▼                      ▼
📤 Submit SKPD           📝 Create Inactive
       │                      │
       ▼                      ▼
🔔 Reklame Team           📥 Store downloads
   notified                    │
                              ▼
                         ✍️ Store completes
                              │
                              ▼
                         🏛️ Submit to Pemda
                              │
                              ▼
                         📜 Tanda Terima
                              │
                              ▼
                         📤 Upload documents
                              │
                    ┌─────────┼─────────┐
                    ▼         ▼         ▼
                 📜 TT     📸 Before  📸 After
                              │
                              ▼
                         ❌ SKPD Inactive
```

