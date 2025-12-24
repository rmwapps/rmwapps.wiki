# **Panduan Operator – Broadcast Pesan Pop-Up (Android & iOS)**

## Fungsi

Mengirim **pesan pop-up / notifikasi** ke user aplikasi Android & iOS.

---

## Langkah Kirim Broadcast

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/2e705501-14ea-4583-93d9-df2a4c305f10" />

### 1. Masuk Menu

* **Menu Admin → Pesan Broadcast**
* Klik **Buat Pesan Broadcast**

---

## Form Broadcast

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/223ed282-99f9-4846-9396-6d8b4e1c3901" />

### 2. Target Penerima

* Pilih **Semua User App Android & iOS**
  (jangan ubah jika broadcast umum)

---

### 3. Jenis Broadcast

* **Dengan Gambar** → jika ada banner
* **Tanpa Gambar** → teks saja

---

### 4. Judul

* Opsional
* Muncul hanya untuk **Hanya Notifikasi**

Contoh:

```
Selamat Pagi Mitra
```

---

### 5. Isi Pesan (WAJIB)

Gunakan parameter jika perlu:

```
[namareseller] [saldo] [poin] [namagroup]
```

Contoh:

```
Hi [namareseller]
Saldo kamu: [saldo]
Yuk transaksi hari ini!
```

---

### 6. Upload Gambar (Opsional)

* Format: **PNG / JPG**
* Tinggi maksimal **500px**

---

### 7. Link Saat Gambar Di-tap (Opsional)

* Isi jika ingin user diarahkan ke halaman tertentu
* Kosongkan jika hanya tampil gambar

---

### 8. Target Link

* **Buka dalam app (Web Wrapper)** → default
* **Buka di browser HP** → jika link eksternal

---

### 9. Tombol

* **Text Tombol 1**
  → muncul jika link diisi
* **Text Tombol 2**
  → default `OK` (menutup pop-up)

---

### 10. Target Level

* Pilih **Semua Level** (umum)
* Atur jika broadcast khusus level tertentu

---

### 11. Jenis Notifikasi

* **Hanya Notifikasi**
  → muncul sebagai pop-up

---

## Kirim Pesan

* Cek ulang isi & target
* Klik **Submit / Kirim**
