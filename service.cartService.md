File: service/cartService.js

Tujuan file:
- Mengimplementasikan aturan bisnis untuk operasi keranjang: menambah item, mengambil item, menghapus item.

Fungsi utama dan urutan logika:

1) addItemToCart(username, productId, quantity)
- Langkah:
  - Cari product via `productRepository.findByID(productId)` — jika tidak ada, lempar `NotFoundError`.
  - Cari user via `userRepository.findByUsername(username)` — jika tidak ada, lempar `NotFoundError`.
  - Siapkan object `newItemData = { userId: user.id, productId: product.id, quantity }`.
  - Panggil `cartRepository.saveItem(newItemData)` untuk melakukan upsert/insert.

2) getCartItems(username)
- Langkah:
  - Ambil user via `userRepository.findByUsername(username)` — jika tidak ada, lempar `NotFoundError`.
  - Kembalikan `cartRepository.findByUserId(user.id)` yang sudah memuat detail product.

3) removeItemFromCart(username, productId)
- Langkah:
  - Cari user via repository.
  - Panggil `cartRepository.deleteItem(user.id, productId)`. Jika hasil 0, berarti item tidak ditemukan — lempar `NotFoundError`.

Catatan implementasi:
- Service memperlakukan productId yang dikirim client sebagai ID internal product. Pastikan controller melakukan validasi tipe/format sebelum memanggil service.
- Transaksi dan atomicity: operasi upsert pada cartRepository dapat berisiko race condition. Pertimbangkan transaksi jika situasi konkurensi tinggi.
