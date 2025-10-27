File: models/cartModel.js — Line-by-line

1  | const{DataTypes} = require('sequelize');
   - Mengimpor `DataTypes`.

2  | 
3  | module.exports = (sequelize) => {
   - Factory model untuk Cart.

4  |     const Cart = sequelize.define('Cart', {
   - Mulai definisi model `Cart`.

5  |         id: {
6  |             type: DataTypes.INTEGER, autoIncrement: true, primaryKey: true},
   - `id` adalah integer autoIncrement — primary key teknis untuk tabel carts.

7  |         userId: {
8  |             // PERBAIKAN: Foreign Key ke User.id (STRING)
9  |             type: DataTypes.STRING, allowNull: false}, 
   - `userId` menyimpan ID user (string, contoh 'U001').

10 |         productId: {
11 |             // PERBAIKAN: Foreign Key ke Product.id (STRING)
12 |             type: DataTypes.STRING, allowNull: false}, 
   - `productId` menyimpan ID product (string, contoh 'FA001').

13 |         quantity: {
14 |             type: DataTypes.INTEGER, allowNull: false, defaultValue: 1},
   - `quantity` menyimpan jumlah item; default 1.

15 |     }, {
16 |         tableName: 'carts',
17 |         timestamps: true,
18 |         indexes: [
19 |             {
20 |                 unique: true,
21 |                 fields: ['userId', 'productId']
22 |             }
23 |         ]
24 |     });
   - Menambahkan index unik pada kombinasi `userId` + `productId` untuk mencegah duplikat baris.

25 |
26 |     // PERBAIKAN: Menambahkan relasi (Associations) untuk JOIN
27 |     const { Product, User } = sequelize.models;
   - Mengambil model Product dan User dari registry `sequelize.models`.

28 |     Cart.belongsTo(User, { 
29 |         foreignKey: 'userId', targetKey: 'id', as: 'User' 
30 |     });
   - Menetapkan relasi: Cart belongsTo User.

31 |     Cart.belongsTo(Product, { 
32 |         foreignKey: 'productId', targetKey: 'id', as: 'Product' 
33 |     });
   - Menetapkan relasi: Cart belongsTo Product.

34 |
35 |     return Cart;
36 | }

Notes:
- Association memudahkan eager-loading di repository.
- Pastikan `User` dan `Product` sudah registered di `database.js` sebelum Cart mengakses `sequelize.models`.
