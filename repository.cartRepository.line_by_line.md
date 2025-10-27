File: repository/cartRepository.js — Line-by-line

1  | const { Cart, Product, User } = require('../database');
   - Mengimpor model `Cart`, `Product`, dan `User` dari `database.js`.

2  | const { Op } = require('sequelize');
   - Mengimpor operator Sequelize (tidak digunakan banyak di file ini, tapi tersedia jika diperlukan).

3  |
4  | // Fungsi untuk menyimpan atau mengupdate item keranjang (UPSERT)
5  | const saveItem = async (newItem) => {
6  |     const { userId, productId, quantity } = newItem;
7  |     
8  |     const existingCart = await Cart.findOne({
9  |         where: { userId, productId }
10 |     });
11 |
12 |     if (existingCart) {
13 |         existingCart.quantity += quantity;
14 |         await existingCart.save();
15 |         return existingCart.toJSON();
16 |     } else {
17 |         const newCart = await Cart.create({ userId, productId, quantity });
18 |         return newCart.toJSON();
19 |     }
20 | };
   - `saveItem` melakukan cek apakah item sudah ada; jika ada tambahkan quantity, jika tidak buat baru.

21 |
22 | // Fungsi untuk mengambil semua item keranjang user (JOIN Product)
23 | const findByUserId = async (userId) => {
24 |     // Eager loading (JOIN) ke tabel Product
25 |     const cartItems = await Cart.findAll({
26 |         where: { userId },
27 |         include: [{ 
28 |             model: Product, 
29 |             as: 'Product',
30 |             attributes: ['id', 'name', 'slug', 'category', 'price', 'owner'] 
31 |         }],
32 |         attributes: ['quantity', 'createdAt'] 
33 |     });
34 |     
35 |     // Map hasil untuk output yang bersih
36 |     return cartItems.map(item => {
37 |         const itemObj = item.toJSON();
38 |         return {
39 |             productId: itemObj.Product.id,
40 |             productName: itemObj.Product.name,
41 |             category: itemObj.Product.category,
42 |             price: itemObj.Product.price,
43 |             owner: itemObj.Product.owner,
44 |             quantity: itemObj.quantity,
45 |             addedAt: itemObj.createdAt
46 |         };
47 |     });
48 | };
   - `findByUserId` melakukan eager loading Product sehingga response menyertakan detail produk.

49 |
50 | // Fungsi untuk menghapus item keranjang
51 | const deleteItem = async (userId, productId) => {
52 |     const result = await Cart.destroy({
53 |         where: { userId, productId }
54 |     });
55 |     return result; 
56 | };
   - `deleteItem` menghapus baris yang cocok dan mengembalikan jumlah row yang dihapus.

57 |
58 | module.exports = {
59 |     saveItem,
60 |     findByUserId,
61 |     deleteItem,
62 | };

Notes:
- Untuk konkuren writes, pola upsert ini rentan race condition; consider DB-level upsert (ON CONFLICT) atau transactions.
