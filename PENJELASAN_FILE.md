# Penjelasan File dan Cara Kerja

## 📁 File yang Dijalankan di Terminal

### ❌ BUKAN File HTML
File HTML **TIDAK** dijalankan langsung di terminal.

### ✅ File yang Dijalankan: `server.js`

```bash
npm start
```

Command ini akan menjalankan file **`server.js`** yang ada di root folder.

---

## 🔄 Cara Kerja

```
┌─────────────────┐
│   Terminal      │
│  npm start      │  ← Anda jalankan ini
└────────┬─────────┘
         │
         ▼
┌─────────────────┐
│   server.js     │  ← File ini yang dijalankan
│  (Node.js)      │
└────────┬─────────┘
         │
         ├───► Menyajikan file HTML dari folder public/
         │
         └───► Menghubungkan ke MongoDB (database)
```

---

## 📂 Struktur File HTML

Semua file HTML ada di folder `public/`:

```
public/
├── index.html      → Halaman Beranda
├── login.html      → Halaman Login
├── register.html   → Halaman Daftar
├── equipment.html  → Halaman Peralatan
├── dashboard.html  → Halaman Dashboard
├── styles.css      → File CSS (styling)
├── auth.js         → JavaScript untuk authentication
├── app.js          → JavaScript untuk halaman utama
├── equipment.js    → JavaScript untuk halaman peralatan
└── dashboard.js    → JavaScript untuk dashboard
```

---

## 🌐 Cara Mengakses File HTML

Setelah menjalankan `npm start`, buka browser:

| File HTML | URL di Browser |
|-----------|----------------|
| `index.html` | `http://localhost:3000/` atau `http://localhost:3000/index.html` |
| `login.html` | `http://localhost:3000/login.html` |
| `register.html` | `http://localhost:3000/register.html` |
| `equipment.html` | `http://localhost:3000/equipment.html` |
| `dashboard.html` | `http://localhost:3000/dashboard.html` |

---

## 💡 Penjelasan Detail

### 1. File `server.js` (Yang Dijalankan)

File ini adalah **server Node.js** yang:
- Menyajikan file HTML dari folder `public/`
- Menyediakan API untuk backend (login, register, dll)
- Menghubungkan ke database MongoDB

**Baris penting di server.js:**
```javascript
// Baris 13: Menyajikan semua file dari folder public/
app.use(express.static('public'));

// Baris 30-32: Halaman utama (/) akan menampilkan index.html
app.get('/', (req, res) => {
  res.sendFile(path.join(__dirname, 'public', 'index.html'));
});
```

### 2. File HTML (Tidak Dijalankan Langsung)

File HTML adalah file yang **dibuka di browser**, bukan di terminal.

- File HTML berisi tampilan website
- File JavaScript (`.js`) menangani logika dan koneksi ke API
- File CSS (`.css`) menangani styling/tampilan

---

## 🚀 Langkah-Langkah Lengkap

1. **Jalankan Server:**
   ```bash
   npm start
   ```
   Ini menjalankan `server.js`

2. **Buka Browser:**
   - Ketik: `http://localhost:3000`
   - Browser akan menampilkan `index.html`

3. **Navigasi:**
   - Klik link "Masuk" → membuka `login.html`
   - Klik link "Daftar" → membuka `register.html`
   - Dll.

---

## ❓ FAQ

**Q: Apakah saya perlu menjalankan setiap file HTML secara terpisah?**  
A: **TIDAK**. Cukup jalankan `npm start` sekali, semua file HTML bisa diakses melalui browser.

**Q: Bisa langsung buka file HTML tanpa server?**  
A: Bisa, tapi **tidak akan berfungsi penuh** karena:
- Tidak bisa connect ke database
- API tidak akan bekerja
- Fitur login/register tidak akan berfungsi

**Q: File mana yang paling penting?**  
A: 
- `server.js` → WAJIB dijalankan
- `index.html` → Halaman utama (otomatis dibuka saat akses `/`)

---

## 📝 Kesimpulan

- **Terminal:** Jalankan `npm start` → menjalankan `server.js`
- **Browser:** Buka `http://localhost:3000` → menampilkan `index.html`
- **File HTML:** Semua ada di folder `public/`, diakses melalui browser

