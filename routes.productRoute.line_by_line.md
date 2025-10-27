File: routes/productRoute.js — Line-by-line

1  | const express = require("express");
   - Mengimpor Express.

2  | const router = express.Router();
   - Membuat router instance.

3  | const productController = require("../controller/productController");
   - Mengimpor controller produk.

4  | const authMiddleware = require('../middleware/authMiddleware'); 
   - Mengimpor middleware otorisasi.

5  |
6  | // POST /products/
7  | router.post("/",authMiddleware.isSeller /*<-- Middleware Otorisasi*/, productController.createProduct)
   - Endpoint POST `/products` diproteksi oleh `isSeller` sehingga hanya seller yang dapat menambah produk.

8  |
9  | // GET /products/
10 | router.get("/", productController.getAllProducts);
   - Endpoint GET untuk mengambil semua produk.

11 |
12 | // GET /products/:product_name
13 | router.get("/:product_name", productController.getProductByName);
   - Endpoint GET per produk berdasarkan nama/slug.

14 |
15 | module.exports = router;
   - Ekspor router.

Notes:
- Middleware `isSeller` memeriksa `owner` di body untuk menentukan role; ini cocok untuk demo tapi pada aplikasi nyata gunakan autentikasi token.
