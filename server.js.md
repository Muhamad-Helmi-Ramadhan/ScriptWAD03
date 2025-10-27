File: server.js

Pendahuluan singkat:
File ini adalah entrypoint atau titik awal aplikasi. Di sini Express di-inisialisasi, middleware body-parsing dipasang, route di-mount, dan koneksi database dicoba sebelum server mulai mendengarkan. Penjelasan berikut membongkar file ini menjadi potongan logis dan menjelaskan tujuan masing-masing baris/blok.

Baris 1-3: Import & inisialisasi
const express = require('express');
const app = express();
const PORT = 3000;

- Penjelasan: mengimpor Express, membuat instance `app` yang menjadi pusat konfigurasi (middleware, route, error handler), dan menentukan port tetap (hard-coded 3000). Dalam proyek nyata biasanya gunakan `process.env.PORT || 3000`.

Baris 5: Inisialisasi DB
const db = require('./database');

- Penjelasan: mengimpor modul `database.js` yang mengekspos instance Sequelize dan model. Ini penting agar server dapat menunggu koneksi ke database sebelum menerima request.

Baris 7-8: Body parser
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

- Penjelasan: middleware built-in Express untuk parsing JSON dan form-encoded body. Memungkinkan `req.body` berisi objek JS.

Baris 10-15: Import dan mounting routes
const aboutUsRoute = require('./routes/aboutUsRoute');
const greetingRoutes = require('./routes/greetingRoutes');
const userRoutes = require('./routes/userRoute');
const productRoutes = require("./routes/productRoute");
const cartRoutes = require('./routes/cartRoute');

app.use('/aboutus', aboutUsRoute);
app.use('/greeting', greetingRoutes);
app.use('/users', userRoutes);
app.use('/products', productRoutes);
app.use('/cart', cartRoutes);

- Penjelasan: import tiap router lalu mount ke path spesifik. Router memisahkan definisi endpoint dari logika handler sehingga struktur kode modular.

Baris 18-20: Root route
app.get('/', (req, res) => {
  res.send('<h1>Hello World!</h1>');
});

- Penjelasan: route sederhana untuk verifikasi server 'up'. Berguna saat testing manual.

Baris 22-34: Startup async (authenticate + sync + listen)
(async () => {
  try {
    await db.sequelize.authenticate();
    console.log('Connection has been established successfully.');

    await db.sequelize.sync({ alter: true });
    console.log("Tables have been synchronized.");

    app.listen(PORT, () => {
      console.log(`Server running at http://localhost:${PORT}`);
    });
  } catch (err) {
    console.error('Database connection failed:', err);
  }
})();

- Penjelasan baris demi baris:
  - `authenticate()` memastikan Sequelize dapat terhubung ke DB (cek credential/network).
  - `sync({ alter: true })` memaksa sinkronisasi model dengan tabel (menambah/ubah kolom bila diperlukan). Baik untuk development; hindari di production.
  - `app.listen` dipanggil hanya jika DB siap, mencegah request masuk ketika DB belum tersedia.

Catatan perbaikan:
- Gunakan environment variables untuk pengaturan port dan DB.
- Tangani error startup dengan restart policy (mis. process manager) atau exit process bila DB wajib.
