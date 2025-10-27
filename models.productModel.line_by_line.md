File: models/productModel.js — Line-by-line

1  | const{DataTypes} = require('sequelize');
   - Mengimpor `DataTypes`.

2  | 
3  | module.exports = (sequelize) => {
   - Factory model menerima instance `sequelize`.

4  |     const Product = sequelize.define('Product', {
   - Mulai definisi model `Product`.

5  |         id: {
6  |             type: DataTypes.STRING, autoIncerment: true, primaryKey: true},
   - `id` bertipe STRING, primaryKey. Ada typo `autoIncerment`. Untuk ID custom (prefix+number) autoIncrement tidak dipakai.

7  |         name: {
8  |             type: DataTypes.STRING, allowNull: false},
   - `name` field produk (dimasukkan dari `productName` di service/controller).

9  |         slug: {
10 |             type: DataTypes.STRING, allowNull: false, unique: true},
   - `slug` unik berguna untuk URL-friendly lookup.

11 |         category: {
12 |             type: DataTypes.STRING, allowNull: false},
   - `category` untuk pengelompokan produk.

13 |         price: {
14 |             type: DataTypes.FLOAT, allowNull: false},
   - `price` bertipe float. Pastikan validasi non-negatif di service.

15 |         owner: {
16 |             type: DataTypes.STRING, allowNull: false},
   - `owner`: menyimpan username pemilik (dipakai untuk generate ID prefix).

17 |     }, {
18 |         tableName: 'products',
19 |         timestamps: true
20 |     });

21 |     return Product;
22 | }

Notes:
- Jika ingin enforce numeric price >= 0, tambahkan `validate: { min: 0 }` di definisi price.
- Perbaiki typo `autoIncerment` untuk konsistensi.
