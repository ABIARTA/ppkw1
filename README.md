# Website Penyewaan Alat Pendaki - ClimbRent

Website modern untuk penyewaan alat pendaki dengan sistem login/register dan database menggunakan Node.js.

## Fitur

- ✅ Sistem Autentikasi (Login & Register)
- ✅ Manajemen Peralatan Pendakian
- ✅ Sistem Penyewaan
- ✅ Dashboard Pengguna
- ✅ UI Modern & Responsive
- ✅ Database MongoDB

## Teknologi

- **Backend**: Node.js, Express.js
- **Database**: MongoDB dengan Mongoose
- **Frontend**: HTML, CSS, JavaScript (Vanilla)
- **Authentication**: JWT (JSON Web Token)

## Instalasi

1. Install dependencies:
```bash
npm install
```

2. Setup MongoDB:
   - Install MongoDB di komputer Anda, atau
   - Gunakan MongoDB Atlas (cloud)
   - Update `MONGODB_URI` di file `.env`

3. Buat file `.env`:
```
PORT=3000
MONGODB_URI=mongodb://localhost:27017/climbing_rental
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
```

4. Jalankan server:
```bash
npm start
```

Untuk development dengan auto-reload:
```bash
npm run dev
```

5. Buka browser dan akses:
```
http://localhost:3000
```

## Struktur Project

```
├── models/          # Database models (User, Equipment, Rental)
├── routes/          # API routes (auth, equipment, rentals)
├── middleware/      # Middleware (authentication)
├── public/          # Frontend files
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── equipment.html
│   ├── dashboard.html
│   ├── styles.css
│   └── *.js
├── server.js        # Main server file
└── package.json
```

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register user baru
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user (protected)

### Equipment
- `GET /api/equipment` - Get all equipment
- `GET /api/equipment/:id` - Get equipment by ID
- `POST /api/equipment` - Create equipment (admin only)
- `PUT /api/equipment/:id` - Update equipment (admin only)
- `DELETE /api/equipment/:id` - Delete equipment (admin only)

### Rentals
- `GET /api/rentals` - Get rentals (user's own or all for admin)
- `POST /api/rentals` - Create new rental
- `PATCH /api/rentals/:id/status` - Update rental status (admin only)

## Penggunaan

1. **Daftar Akun**: Klik "Daftar" dan isi formulir
2. **Login**: Masuk dengan email dan password
3. **Lihat Peralatan**: Browse peralatan yang tersedia
4. **Sewa Peralatan**: Pilih peralatan dan isi detail penyewaan
5. **Dashboard**: Lihat riwayat penyewaan di dashboard

## Catatan

- Pastikan MongoDB sudah berjalan sebelum menjalankan server
- Untuk production, ganti `JWT_SECRET` dengan secret key yang kuat
- File `.env` tidak di-commit ke git (sudah ada di `.gitignore`)

## License

ISC


