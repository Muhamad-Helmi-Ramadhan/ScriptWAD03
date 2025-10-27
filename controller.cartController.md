File: controller/cartController.js

Tujuan file:
- Menangani endpoint keranjang: menambah item, mengambil item, dan menghapus item dari keranjang user.

Fungsi utama dan detail baris:

1) addItemToCart(req, res)
- Ambil `username` dari params, `{ productId, quantity }` dari body.
- Parse `quantity` ke integer (`parseInt(quantity, 10)`), lalu cek `isNaN` dan >0.
- Jika invalid -> return 400.
- Panggil `await cartService.addItemToCart(username, productId, parsedQuantity)`.
- Return 201 + message + data jika sukses.
- Exception: jika service melempar `NotFoundError` -> return 404; default -> 400.

2) getCartItems(req, res)
- Ambil `username`, panggil `cartService.getCartItems(username)`, return 200.

3) removeItemFromCart(req, res)
- Ambil `productId` dari body, validasi presence.
- Panggil `await cartService.removeItemFromCart(username, productId)`.
- Jika berhasil, return 200 + message. Jika item tidak ada, service melempar `NotFoundError` -> 404.

Catatan dan rekomendasi:
- Controller memindahkan validasi tipe dari service sehingga service tetap berfokus pada aturan domain.
- Untuk mendukung API yang lebih eksplisit, pertimbangkan untuk mengembalikan objek yang lebih terstruktur pada response (mis. `data` berisi `cart summary`).
