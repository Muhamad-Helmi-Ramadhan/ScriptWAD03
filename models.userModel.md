File: models/userModel.js

Tujuan file:
Mendefinisikan struktur tabel `users` yang digunakan oleh Sequelize. Model ini menentukan fields, tipe data, dan constraints (unique, allowNull, dsb.).

Bagian atas: ekspor factory
module.exports = (sequelize) => {
  const User = sequelize.define('User', {
    id: { type: DataTypes.STRING, autoIncerment: true, primaryKey: true },
    username: { type: DataTypes.STRING, allowNull: false, unique: true },
    name: { type: DataTypes.STRING, allowNull: false },
    email: { type: DataTypes.STRING, allowNull: false, unique: true },
    role: { type: DataTypes.STRING, allowNull: false }
  }, { tableName: 'users', timestamps: true });
  return User;
};

Penjelasan detail:
- `module.exports = (sequelize) => { ... }` : model sebagai fungsi sehingga `sequelize` bisa di-inject.
- `DataTypes.STRING` untuk `id`: proyek memilih menyimpan `id` sebagai string karena ID dibentuk sebagai 'U001' dst.
- Typo `autoIncerment`: salah penulisan — seharusnya `autoIncrement`. Karena `id` bertipe string dan diisi manual oleh service, properti autoIncrement tidak dipakai; namun perbaikilah untuk konsistensi.
- `username` dan `email` diberi `unique: true` untuk mencegah duplikat di DB — constraint ini di-level DB.
- `timestamps: true` membuat Sequelize otomatis menambah `createdAt` dan `updatedAt`.

Mengapa field `id` string berguna?
- ID custom memudahkan pembacaan (mis. U001) dan sinkronisasi dengan aturan bisnis yang ada di service.

Rekomendasi perbaikan:
- Tambahkan `const { DataTypes } = require('sequelize');` di baris atas (jika belum ada) untuk menjamin DataTypes terdefinisi.
