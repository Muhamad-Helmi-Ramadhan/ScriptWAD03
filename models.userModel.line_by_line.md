File: models/userModel.js — Line-by-line

1  | const {DataTypes} = require('sequelize');
   - Mengimpor `DataTypes` dari paket sequelize. `DataTypes` menyediakan tipe kolom (STRING, INTEGER, dst.).

2  | 
3  | module.exports = (sequelize) => {
   - Model diekspor sebagai fungsi factory yang menerima instance `sequelize`.

4  |     const User = sequelize.define('User', {
   - Mulai definisi model `User`.

5  |         id: {
6  |             type: DataTypes.STRING, autoIncerment: true, primaryKey: true
7  |         },
   - Field `id`: tipe STRING, diset primaryKey. Ada typo `autoIncerment` (seharusnya `autoIncrement`). Karena ID string diisi oleh service, autoIncrement tidak relevan.

8  |         username: {
9  |             type: DataTypes.STRING, allowNull: false, unique: true
10 |         },
   - `username`: wajib dan unik. Unik di level DB mencegah duplikat.

11 |         name: {
12 |             type: DataTypes.STRING, allowNull: false
13 |         },
   - `name`: wajib.

14 |         email: {
15 |             type: DataTypes.STRING, allowNull: false, unique: true
16 |         },
   - `email`: wajib dan unik.

17 |         role: {
18 |             type: DataTypes.STRING, allowNull: false
19 |         },}, {
   - `role`: menyimpan peran user (mis. 'buyer' atau 'seller').

20 |         tableName: 'users',
21 |         timestamps: true
22 |     });
   - Option model: `tableName` memaksa nama tabel 'users'; `timestamps:true` menambahkan createdAt/updatedAt.

23 |
24 |     return User;
25 | };
   - Mengembalikan model User.

Notes:
- Perbaiki typo `autoIncerment` jika ingin menggunakan autoIncrement; jika tidak, hapus properti itu untuk menghindari kebingungan.
- Pertimbangkan menambah validasi seperti `validate: { isEmail: true }` di field email, namun validasi domain tetap di service.
