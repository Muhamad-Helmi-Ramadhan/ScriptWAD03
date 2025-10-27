File: server.js — Line-by-line

Below is the file content with line numbers and an explanation for each line or small block. Use this as a teleprompter or teaching script.

1  | const express = require('express');
   - Mengimpor paket Express. Diperlukan untuk membuat HTTP server dan router.

2  | const app = express();
   - Membuat instance Express. `app` adalah objek pusat tempat kita mendaftarkan middleware dan route.

3  | const PORT = 3000;
   - Menentukan port server. Dalam production gunakan `process.env.PORT || 3000`.

4  | // inisialisasi database
   - Komentar penanda blok berikutnya.

5  | const db = require('./database');
   - Mengimpor modul `database.js` yang mengekspor instance Sequelize dan model-model.

6  |
   - Baris kosong untuk keterbacaan.

7  | app.use(express.json());
   - Memasang middleware bawaan Express untuk parsing JSON body pada request.

8  | app.use(express.urlencoded({ extended: true }));
   - Memasang middleware untuk parsing body urlencoded (form submissions).

9  |
   - Pemisah visual.

10 | const aboutUsRoute = require('./routes/aboutUsRoute');
   - Mengimpor router untuk `/aboutus`.

11 | const greetingRoutes = require('./routes/greetingRoutes');
   - Mengimpor router untuk `/greeting`.

12 | const userRoutes = require('./routes/userRoute');
   - Mengimpor router untuk `/users`.

13 | const productRoutes = require('./routes/productRoute');
   - Mengimpor router untuk `/products`.

14 | const cartRoutes = require('./routes/cartRoute');
   - Mengimpor router untuk `/cart`.

15 |
   - Pemisah.

16 | app.use('/aboutus', aboutUsRoute);
   - Mount router `aboutUsRoute` pada path `/aboutus`.

17 | app.use('/greeting', greetingRoutes);
   - Mount router `greetingRoutes`.

18 | app.use('/users', userRoutes);
   - Mount router `userRoutes`.

19 | app.use('/products', productRoutes);
   - Mount router `productRoutes`.

20 | app.use('/cart', cartRoutes);
   - Mount router `cartRoutes`.

21 |
   - Kosong.

22 | app.get('/', (req, res) => {
23 |   res.send('<h1>Hello World!</h1>');
24 | });
   - Route root untuk health-check sederhana. Berguna untuk verifikasi cepat server berjalan.

25 |
   - Kosong.

26 | (async () => {
   - Memulai IIFE async (self-invoking function) agar kita bisa await operasi async pada startup.

27 |   try {
   - Mulai blok try untuk menangani error startup.

28 |     await db.sequelize.authenticate();
   - Memeriksa koneksi ke database. Jika gagal, throw dan masuk ke catch.

29 |     console.log('Connection has been established successfully.');
   - Log sukses koneksi DB.

30 |
31 |     await db.sequelize.sync({ alter: true });
   - Sinkronisasi model dengan skema DB. `{ alter: true }` menyesuaikan tabel; berguna di dev, berisiko di prod.

32 |     console.log("Tables have been synchronized.");
   - Log setelah sync selesai.

33 |
34 |     app.listen(PORT, () => {
35 |       console.log(`Server running at http://localhost:${PORT}`);
36 |     });
   - Menjalankan server setelah DB siap. Ini mencegah request masuk saat DB belum siap.

37 |   } catch (err) {
38 |     console.error('Database connection failed:', err);
39 |   }
40 | })(); // Panggil fungsi untuk memulai server
   - Tangani error startup dan akhiri IIFE.

Notes:
- Ingat untuk mengganti nilai hard-coded (PORT dan DB connection) ke environment variables pada deployment.
- Untuk produksi gunakan migration, bukan `sync({ alter: true })`.
