File: database.js

Ringkasan:
File ini membuat instance Sequelize yang menghubungkan ke database PostgreSQL, memanggil factory model untuk mendaftarkan model ke instance, kemudian mengekspor object `db` yang berisi `sequelize` dan model-model. Penjelasan di bawah membahas setiap baris/konsep.

Baris 1: import
const { Sequelize } = require('sequelize');

- Penjelasan: import class `Sequelize` dari paket `sequelize`. Kita membutuhkan class ini untuk membuat instance koneksi.

Baris 2-4: import factory model
const Usermodel = require('./models/userModel');
const Productmodel = require('./models/productModel');
const Cartmodel = require('./models/cartModel');

- Penjelasan: tiap model diekspor sebagai fungsi (factory) yang membutuhkan instance `sequelize`. Ini memisahkan definisi model dari instance koneksi.

Baris 6: inisialisasi koneksi
const sequelize = new Sequelize('postgres://postgres:postgres@localhost:5432/wad03_hambaallah');

- Penjelasan: membuat koneksi ke Postgres menggunakan URI yang di-hardcode. Risiko: kredensial terlihat di kode. Praktik baik: gunakan `process.env.DATABASE_URL`.

Baris 8-10: mendaftarkan model
const User = Usermodel(sequelize);
const Product = Productmodel(sequelize);
const Cart = Cartmodel(sequelize);

- Penjelasan: memanggil factory model agar Sequelize membuat struktur tabel/field di dalam instance.

Baris 12-17: ekspor db
const db = {};
db.Sequelize = Sequelize;
db.sequelize = sequelize;
db.User = User;
db.Product = Product;
db.Cart = Cart;

module.exports = db;

- Penjelasan: mengekspor objek `db` memudahkan file lain (repository) mengimpor model dan instance.

Catatan tambahan:
- Jika kamu ingin memakai environment-specific config, ubah inisialisasi `Sequelize` menjadi: `new Sequelize(process.env.DATABASE_URL || 'sqlite::memory:')`.
