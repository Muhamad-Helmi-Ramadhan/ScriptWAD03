File: service/cartService.js — Line-by-line

1  | const cartRepository = require('../repository/cartRepository');
   - Mengimpor repository cart.

2  | const productRepository = require('../repository/productRepository'); 
   - Mengimpor repository product untuk cek eksistensi product.

3  | const userRepository = require('../repository/userRepository');
   - Mengimpor repository user untuk cek eksistensi user.

4  |
5  | class NotFoundError extends Error {
6  |     constructor(message) {
7  |         super(message);
8  |         this.name = 'NotFoundError'; 
9  |     }
10 | }
   - Definisi error khusus `NotFoundError` yang dibuang saat resource tidak ditemukan.

11 |
12 | // 1. ADD ITEM TO CART
13 | const addItemToCart = async (username, productId, quantity) => {
14 |     // 1. Validasi Input (Dihapus)
15 |     
16 |     // 2. Cek Eksistensi Product (Cari berdasarkan ID)
17 |     // Product ID dikirim di body, kita asumsikan productRepository punya findById
18 |     const product = await productRepository.findByID(productId); 
19 |     if (!product) {
20 |         throw new NotFoundError(`Produk dengan ID ${productId} tidak ditemukan.`);
21 |     }
22 |
23 |     // 3. Cek Eksistensi User & Dapatkan User ID
24 |     // User dicari berdasarkan username (dari params)
25 |     const user = await userRepository.findByUsername(username); 
26 |     if (!user) {
27 |         throw new NotFoundError(`User ${username} tidak ditemukan.`);
28 |     }
29 |
30 |     // 4. Proses Simpan/Update Cart Item
31 |     const newItemData = { 
32 |         userId: user.id, // Menggunakan ID User (U001)
33 |         productId: product.id, // Menggunakan ID Product (Pxx001)
34 |         quantity: quantity
35 |     };
36 |     
37 |     return await cartRepository.saveItem(newItemData);
38 | };
   - Alur menambahkan item: cek product, cek user, panggil repository untuk upsert.

39 |
40 | // 2. GET CART ITEMS
41 | const getCartItems = async (username) => {
42 |     // 1. Dapatkan User ID
43 |     const user = await userRepository.findByUsername(username); 
44 |     if (!user) {
45 |         throw new NotFoundError(`Keranjang untuk user ${username} tidak ditemukan.`);
46 |     }
47 |     
48 |     // 2. Ambil Item Cart dari Repository
49 |     return await cartRepository.findByUserId(user.id); 
50 | };
   - Ambil cart items dengan detail product.

51 |
52 | // 3. REMOVE ITEM FROM CART
53 | const removeItemFromCart = async (username, productId) => { 
54 |     // 1. Dapatkan User ID
55 |     const user = await userRepository.findByUsername(username); 
56 |     if (!user) {
57 |         throw new NotFoundError(`User ${username} tidak ditemukan.`);
58 |     }
59 |
60 |     // 2. Hapus Item di Repository
61 |     const wasDeleted = await cartRepository.deleteItem(user.id, productId);
62 |
63 |     if (wasDeleted === 0) {
64 |         throw new NotFoundError(`Produk ID ${productId} tidak ditemukan di keranjang user ${username}.`);
65 |     }
66 | };
   - Hapus item dan cek hasil; jika 0 berarti tidak ada yang dihapus.

67 |
68 | module.exports = {
69 |     addItemToCart,
70 |     getCartItems,
71 |     removeItemFromCart
72 | };

Notes:
- Service bertanggung jawab memeriksa eksistensi resource dan menyiapkan data; ia tidak mengembalikan HTTP codes.
- Untuk operasi sensitif concurrency gunakan transaction atau upsert DB.
