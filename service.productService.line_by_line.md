File: service/productService.js — Line-by-line

1  | const productRepository = require('../repository/productRepository');
   - Mengimpor repository product.

2  | const userRepository = require('../repository/userRepository');
   - Mengimpor repository user karena perlu validasi owner.

3  |
4  | // FUNGSI BANTU: Membuat slug dari nama produk
5  | function slugify(text) {
6  |   return text
7  |     .toString()
8  |     .toLowerCase()
9  |     .trim()
10 |     .replace(/\s+/g, "-") 
11 |     .replace(/[^\w\-]+/g, "") 
12 |     .replace(/\-\-+/g, "-"); 
13 | }
   - Fungsi slugify membuat string yang cocok dipakai di URL.

14 |
15 | // FUNGSI BARU: Membuat ID produk otomatis (P001, dll.)
16 | const generateNewProductId = async (ownerUsername) => {
17 |     const ownerPrefix = ownerUsername.substring(0, 2).toUpperCase();
18 |
19 |     const maxId = await productRepository.findMaxIdByOwnerPrefix(ownerPrefix);
20 |
21 |     let nextNumber = 1;
22 |     if (maxId) {
23 |         const numberString = maxId.substring(ownerPrefix.length); 
24 |         nextNumber = parseInt(numberString) + 1;
25 |     }
26 |
27 |     const formattedNumber = nextNumber.toString().padStart(3, '0');
28 |
29 |     return `${ownerPrefix}${formattedNumber}`;
30 | };
   - Generate ID produk berdasarkan dua huruf owner + nomor 3 digit.

31 |
32 | const throwConflictError = (message) => {
33 |   const error = new Error(message);
34 |   error.name = 'ProductConflictError'; 
35 |   throw error;
36 | };
   - Helper error untuk konflik produk.

37 |
38 | const createNewProduct = async (productData) => { // PERBAIKAN: Menambah ASYNC
39 |   const { productName, category, price, owner } = productData;
40 |   
41 |   // Validasi Input telah dipindahkan ke Controller
42 |   /*
43 |   if (!productName || !category || !price || !owner) {
44 |     throw new Error("Semua field harus diisi!");
45 |   }
46 |   */
47 |
48 |   const user = await userRepository.findByUsername(owner); // PERBAIKAN: Menambah AWAIT
49 |   if (!user) {
50 |     const error = new Error("Owner tidak ditemukan.");
51 |     error.name = 'NotFoundError'; 
52 |     throw error;
53 |   }
54 |   
55 |   
56 |   const slug = slugify(productName);
57 |   const productExists = await productRepository.findBySlug(slug); // PERBAIKAN: Menambah AWAIT
58 |   
59 |   if (productExists) {
60 |     throwConflictError("Produk dengan nama ini sudah ada.");
61 |   }
62 |
63 |   // PERBAIKAN: Generate ID baru
64 |   const newId = await generateNewProductId(owner);
65 |
66 |   // PERBAIKAN: Menambahkan ID dan mengubah productName -> name
67 |   const newProduct = { 
68 |       id: newId, 
69 |       name: productName, 
70 |       slug: slug, 
71 |       category: category, 
72 |       price: price, 
73 |       owner: owner 
74 |   };
75 |   return await productRepository.save(newProduct); // PERBAIKAN: Menambah AWAIT
76 | };
   - Alur buat produk: cek owner, cek slug unik, generate id, simpan.

77 |
78 | const getAllProducts = async () => { // PERBAIKAN: Menambah ASYNC
79 |   return await productRepository.findAll();
80 | };
   - Ambil semua products.

81 |
82 | const getProductBySlug = async (productName) => { // PERBAIKAN: Menambah ASYNC
83 |   const slugParam = slugify(productName);
84 |   
85 |   const product = await productRepository.findBySlug(slugParam);
86 |   return product || null; 
87 | };
   - Cari product berdasarkan slug (yang dibuat dari parameter productName).

88 |
89 | module.exports = {
90 |   createNewProduct,
91 |   getAllProducts,
92 |   getProductBySlug
93 | };

Notes & caveats:
- Owner username must be >= 2 characters for prefix extraction.
- Race condition possible when generating IDs; consider DB-level sequences if needed.
