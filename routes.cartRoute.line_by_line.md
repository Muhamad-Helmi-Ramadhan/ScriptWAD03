File: routes/cartRoute.js — Line-by-line

1  | const express = require('express');
   - Mengimpor Express.

2  | const router = express.Router();
   - Membuat instance router.

3  | const cartController = require('../controller/cartController');
   - Mengimpor controller cart.

4  | const authMiddleware = require('../middleware/authMiddleware');  
   - Mengimpor middleware otorisasi.

5  |
6  | router.get('/:username', cartController.getCartItems);
   - Endpoint GET `/cart/:username` untuk mengambil isi keranjang user itu.

7  |
8  | router.post('/:username/add', authMiddleware.isBuyer, cartController.addItemToCart);
   - Endpoint POST `/cart/:username/add` diproteksi `isBuyer` lalu panggil `addItemToCart`.

9  |
10 | router.post('/:username/remove', authMiddleware.isBuyer, cartController.removeItemFromCart);
   - Endpoint POST `/cart/:username/remove` untuk menghapus item juga diproteksi `isBuyer`.

11 |
12 | module.exports = router;
   - Eksport router.

Notes:
- Middleware `isBuyer` memastikan hanya owner buyer yang bisa memodifikasi keranjangnya.
