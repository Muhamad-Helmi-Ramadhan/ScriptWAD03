File: repository/cartRepository.js

Tujuan file:
- Menangani operasi DB untuk entitas Cart: simpan/update item keranjang (upsert), ambil semua item keranjang pengguna dengan detail produk, dan hapus item.

Fungsi utama:

1) saveItem(newItem)
- Alur:
  - Cari apakah ada `Cart.findOne({ where: { userId, productId } })`.
  - Jika ditemukan, tambahkan `existingCart.quantity += quantity` lalu `existingCart.save()` dan kembalikan `toJSON()`.
  - Jika tidak, buat `Cart.create({ userId, productId, quantity })` dan `toJSON()`.

- Mengapa: kombinasi index unik `userId+productId` mencegah baris duplikat; logika ini mengupdate quantity bila item sudah ada.

2) findByUserId(userId)
- Alur:
  - `Cart.findAll({ where: { userId }, include: [{ model: Product, as: 'Product', attributes: [...] }], attributes: ['quantity','createdAt'] })`.
  - Mapping: ubah hasil Sequelize instances ke bentuk JSON bersih yang menampilkan `productId`, `productName`, `category`, `price`, `owner`, `quantity`, `addedAt`.

3) deleteItem(userId, productId)
- Kode: `await Cart.destroy({ where: { userId, productId } })` — mengembalikan jumlah row yang dihapus.

Catatan performa & konsistensi:
- Untuk skala besar, upsert sebaiknya dilakukan di level DB (mis. ON CONFLICT DO UPDATE) untuk mengurangi race condition. Implementasi saat ini memerlukan transaksi jika ada kemungkinan concurrent writes dari banyak user/requests.
