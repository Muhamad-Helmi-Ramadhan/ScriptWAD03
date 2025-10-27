File: routes/productRoute.js

Tujuan file:
- Mendefinisikan endpoint produk: pembuatan produk (dilindungi `isSeller`), daftar semua produk, dan detail produk berdasarkan nama (slug).

Mapping routes -> middleware -> controller:
- `POST /` -> `authMiddleware.isSeller` -> `productController.createProduct`.
- `GET /` -> `productController.getAllProducts`.
- `GET /:product_name` -> `productController.getProductByName`.

Penjelasan detail:
- `authMiddleware.isSeller` membaca `owner` dari `req.body` dan memastikan user tersebut berperan 'seller'. Ini adalah bentuk otorisasi sederhana (bukan autentikasi/authorization berbasis token), cocok untuk demo tetapi kurang aman untuk produksi.
