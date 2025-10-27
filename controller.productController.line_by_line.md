File: controller/productController.js — Line-by-line

1  | const productService = require('../service/productService');
   - Mengimpor service produk.

2  |
3  | exports.createProduct = async (req, res) => {
4  |   try {
5  |     const { productName, category, price, owner } = req.body;
6  |     
7  |     if (!productName || !category || !price || !owner) {
8  |         return res.status(400).json({
9  |             error: "Semua field harus diisi!" 
10 |         });
11 |     }
12 |     
13 |     const newProduct = await productService.createNewProduct({ productName, category, price, owner });
14 |
15 |
16 |     res.status(201).json({
17 |       message: "Produk berhasil dibuat",
18 |       data: newProduct
19 |     });
20 |
21 |   } catch (err) {
22 |     let statusCode = 400;
23 |
24 |     if (err.name === 'NotFoundError') {
25 |       statusCode = 404;
26 |     } else if (err.name === 'ProductConflictError') {
27 |       statusCode = 409;
28 |     }
29 |
30 |     res.status(statusCode).json({ 
31 |       error: err.message 
32 |     });
33 |   }
34 | };
   - createProduct: validasi body, panggil service, map domain errors.

35 |
36 | exports.getAllProducts = async (req, res) => {
37 |   const products = await productService.getAllProducts();
38 |
39 |   res.status(200).json(products);
40 | };
   - getAllProducts: kembalikan list produk.

41 |
42 | exports.getProductByName = async (req, res) => {
43 |   const { product_name } = req.params;
44 |   const product = await productService.getProductBySlug(product_name);
45 |
46 |
47 |   if (!product) {
48 |     return res.status(404).json({ 
49 |       error: 'Produk tidak ditemukan.' 
50 |     });
51 |   }
52 |
53 |
54 |   res.status(200).json(product);
55 |   
56 | }
57 | ;
   - getProductByName: menggunakan slugify di service untuk mencari produk.

Notes:
- Pastikan `price` divalidasi formatnya (number, >=0) sebelum dikirim ke service.
