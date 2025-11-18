# Troubleshooting Guide

## Error: "Terjadi kesalahan. Silakan coba lagi."

Jika Anda mendapatkan error ini saat registrasi, berikut beberapa kemungkinan penyebab dan solusinya:

### 1. Server Tidak Berjalan
**Gejala:** Error muncul segera setelah submit form
**Solusi:**
- Pastikan server Node.js sudah berjalan
- Jalankan: `npm start` atau `npm run dev`
- Cek terminal untuk melihat apakah ada error

### 2. MongoDB Tidak Terhubung
**Gejala:** Error di console server tentang koneksi MongoDB
**Solusi:**
- Pastikan MongoDB sudah terinstall dan berjalan
- Atau gunakan MongoDB Atlas (cloud)
- Update file `.env` dengan connection string yang benar:
  ```
  MONGODB_URI=mongodb://localhost:27017/climbing_rental
  ```
- Untuk MongoDB Atlas:
  ```
  MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/climbing_rental
  ```

### 3. Email Sudah Terdaftar
**Gejala:** Error "Email sudah terdaftar" atau "User already exists"
**Solusi:**
- Gunakan email yang berbeda
- Atau hapus user yang sudah ada dari database

### 4. Validasi Error
**Gejala:** Error tentang field yang tidak valid
**Solusi:**
- Pastikan semua field diisi dengan benar
- Email harus format valid
- Password minimal 6 karakter
- Semua field wajib diisi

### 5. CORS Error
**Gejala:** Error di browser console tentang CORS
**Solusi:**
- Pastikan server sudah dikonfigurasi dengan CORS
- Cek file `server.js` apakah sudah ada `app.use(cors())`

## Cara Mengecek Error

1. **Buka Browser Console (F12)**
   - Lihat tab "Console" untuk error JavaScript
   - Lihat tab "Network" untuk melihat request/response

2. **Cek Terminal Server**
   - Lihat apakah ada error di terminal tempat server berjalan
   - Error biasanya menunjukkan masalah database atau kode

3. **Cek Database Connection**
   - Pastikan MongoDB berjalan
   - Test koneksi dengan menjalankan: `npm run seed`

## Langkah Debugging

1. Restart server:
   ```bash
   # Stop server (Ctrl+C)
   npm start
   ```

2. Cek apakah MongoDB berjalan:
   ```bash
   # Windows
   net start MongoDB
   
   # Atau cek di Services
   ```

3. Test koneksi database:
   - Buka MongoDB Compass atau mongo shell
   - Coba connect ke database

4. Cek file `.env`:
   - Pastikan file `.env` ada di root folder
   - Pastikan formatnya benar (tanpa spasi di sekitar `=`)

5. Install ulang dependencies:
   ```bash
   rm -rf node_modules
   npm install
   ```

## Error Umum

### "Cannot find module 'middleware/auth'"
**Solusi:** File `middleware/auth.js` harus ada. Jika tidak ada, buat ulang file tersebut.

### "MongoDB connection error"
**Solusi:** 
- Install MongoDB jika belum
- Atau gunakan MongoDB Atlas
- Update MONGODB_URI di `.env`

### "Port 3000 already in use"
**Solusi:**
- Ganti port di file `.env`: `PORT=3001`
- Atau stop aplikasi lain yang menggunakan port 3000

