File: controller/productController.js

Tujuan file:
- Menghubungkan HTTP request untuk produk dengan service: create product, list produk, ambil produk berdasarkan nama (slug).

Fungsi utama:

1) createProduct(req, res)
- Ambil `{ productName, category, price, owner }` dari body.
- Validasi: jika salah satu undefined/null -> return 400.
- Panggil `productService.createNewProduct({ productName, category, price, owner })`.
- Tangani `NotFoundError` -> 404 (owner tidak ditemukan), `ProductConflictError` -> 409 (slug/produk sudah ada).

2) getAllProducts(req, res)
- Panggil `productService.getAllProducts()` lalu return 200.

3) getProductByName(req, res)
- Ambil param `product_name`, panggil `productService.getProductBySlug(product_name)`.
- Jika null -> return 404.

Catatan:
- Controller tidak melakukan transformasi ID. Semua transformasi/hukum bisnis didefinisikan di service.
