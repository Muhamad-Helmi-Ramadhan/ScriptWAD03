File: database.js — Line-by-line

1  | const { Sequelize } = require('sequelize');
   - Mengimpor class `Sequelize` dari paket `sequelize`.

2  | const Usermodel = require('./models/userModel');
   - Mengimpor factory model `userModel` (fungsi yang menerima `sequelize`).

3  | const Productmodel = require('./models/productModel');
   - Mengimpor factory model `productModel`.

4  | const Cartmodel = require('./models/cartModel');
   - Mengimpor factory model `cartModel`.

5  | // Inisialisasi Sequelize dengan koneksi ke database PostgreSQL`
   - Komentar.

6  | const sequelize = new Sequelize('postgres://postgres:postgres@localhost:5432/wad03_hambaallah');
   - Membuat instance Sequelize yang terhubung ke Postgres melalui connection URI (hard-coded). Sebaiknya gunakan env var.

7  | // register models
   - Komentar penanda blok pendaftaran model.

8  | const User = Usermodel(sequelize);
   - Memanggil factory `Usermodel` dengan instance `sequelize` sehingga model ter-define.

9  | const Product = Productmodel(sequelize);
   - Mendaftarkan model Product.

10 | const Cart = Cartmodel(sequelize);
   - Mendaftarkan model Cart.

11 |
   - Kosong.

12 | const db = {};
   - Membuat objek `db` untuk menampung exports.

13 | db.Sequelize = Sequelize;
   - Menyertakan class Sequelize jika diperlukan oleh kode lain.

14 | db.sequelize = sequelize;
   - Menyertakan instance koneksi.

15 | db.User = User;
16 | db.Product = Product;
17 | db.Cart = Cart;
   - Menyertakan model-model agar file lain dapat menggunakannya melalui `require('./database')`.

18 | module.exports = db;
   - Mengekspor `db`.

Notes & rekomendasi:
- Ganti connection string ke environment variable.
- Pastikan model factories (userModel, productModel, cartModel) mengimpor `DataTypes` di atas file mereka.
