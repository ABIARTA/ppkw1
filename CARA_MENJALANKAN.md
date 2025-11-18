# Cara Menjalankan Website

## ⚠️ PENTING: Ada 2 hal yang harus berjalan!

### 1. MongoDB (Database) - HARUS BERJALAN DULUAN
### 2. Server Node.js (Aplikasi) - JALANKAN SETELAH MONGODB

---

## 📊 LANGKAH 1: Menjalankan MongoDB (Database)

### Opsi A: MongoDB Lokal (Sudah Terinstall)

**Windows:**
```bash
# Cek apakah MongoDB sudah berjalan sebagai service
# Buka Services (Win+R → ketik: services.msc)
# Cari "MongoDB" → Pastikan statusnya "Running"

# Atau jalankan manual:
mongod
```

**Jika MongoDB belum terinstall:**
1. Download dari: https://www.mongodb.com/try/download/community
2. Install MongoDB Community Server
3. MongoDB akan otomatis berjalan sebagai Windows Service

### Opsi B: MongoDB Atlas (Cloud - RECOMMENDED untuk Pemula)

1. Daftar di: https://www.mongodb.com/cloud/atlas
2. Buat cluster gratis
3. Dapatkan connection string
4. Update file `.env`:
   ```
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/climbing_rental
   ```

---

## 🚀 LANGKAH 2: Menjalankan Server Node.js

Setelah MongoDB berjalan, jalankan server:

```bash
# Install dependencies (hanya pertama kali)
npm install

# Jalankan server
npm start

# Atau untuk development (auto-reload saat ada perubahan)
npm run dev
```

Server akan berjalan di: **http://localhost:3000**

---

## ✅ Checklist Sebelum Menjalankan

- [ ] MongoDB sudah berjalan (cek di Services atau MongoDB Atlas)
- [ ] File `.env` sudah dibuat dengan MONGODB_URI yang benar
- [ ] Dependencies sudah diinstall (`npm install`)
- [ ] Port 3000 tidak digunakan aplikasi lain

---

## 🔍 Cara Mengecek Apakah MongoDB Berjalan

### Windows (MongoDB Lokal):
1. Buka **Task Manager** (Ctrl+Shift+Esc)
2. Cari proses `mongod.exe` → Jika ada, berarti MongoDB berjalan
3. Atau buka **Services** (Win+R → `services.msc`)
4. Cari "MongoDB" → Status harus "Running"

### Test Koneksi MongoDB:
```bash
# Buka terminal baru, jalankan:
mongo
# Atau jika menggunakan MongoDB 6+:
mongosh
```

Jika berhasil connect, berarti MongoDB berjalan dengan baik.

---

## 🐛 Troubleshooting

### Error: "MongoDB connection error"
**Penyebab:** MongoDB tidak berjalan
**Solusi:** 
- Jalankan MongoDB terlebih dahulu
- Atau gunakan MongoDB Atlas (cloud)

### Error: "Port 3000 already in use"
**Penyebab:** Port 3000 sudah digunakan
**Solusi:**
- Ganti port di file `.env`: `PORT=3001`
- Atau stop aplikasi lain yang menggunakan port 3000

### Error: "Cannot find module"
**Penyebab:** Dependencies belum diinstall
**Solusi:**
```bash
npm install
```

---

## 📝 Ringkasan Command

```bash
# 1. Install dependencies (hanya sekali)
npm install

# 2. Pastikan MongoDB berjalan (cek di Services atau gunakan Atlas)

# 3. Jalankan server
npm start

# 4. Buka browser: http://localhost:3000
```

---

## 💡 Tips

- **Untuk pemula:** Gunakan MongoDB Atlas (cloud) - lebih mudah, tidak perlu install MongoDB lokal
- **Untuk development:** Gunakan `npm run dev` agar server auto-reload saat ada perubahan
- **Cek log:** Selalu lihat terminal untuk melihat error atau pesan sukses

