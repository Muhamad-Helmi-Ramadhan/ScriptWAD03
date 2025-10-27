File: controller/cartController.js — Line-by-line

1  | const cartService = require('../service/cartService');
   - Mengimpor service cart.

2  |
3  | // 1. POST Add Item To Cart
4  | exports.addItemToCart = async (req, res) => {
5  |     const { username } = req.params; // Sudah divalidasi oleh authMiddleware
6  |     const { productId, quantity } = req.body;
7  |
8  |     try {
9  |         // PERBAIKAN: Validasi Input dipindahkan dari Service
10 |         const parsedQuantity = parseInt(quantity, 10);
11 |         if (!productId || isNaN(parsedQuantity) || parsedQuantity <= 0) {
12 |             return res.status(400).json({ 
13 |                 error: 'Product ID dan kuantitas yang valid harus disediakan.' 
14 |             });
15 |         }
16 |         
17 |         // PERBAIKAN: Memanggil Service dengan AWAIT
18 |         const cartItem = await cartService.addItemToCart(username, productId, parsedQuantity);
19 |         
20 |         res.status(201).json({ 
21 |             message: 'Produk berhasil ditambahkan ke keranjang.', 
22 |             data: cartItem 
23 |         });
24 |
25 |     } catch (err) {
26 |         let statusCode = 400; 
27 |
28 |         if (err.name === 'NotFoundError') {
29 |             statusCode = 404;
30 |         } 
31 |
32 |         res.status(statusCode).json({ 
33 |             error: err.message 
34 |         });
35 |     }
36 | };
   - addItemToCart: validasi input, panggil service, map NotFoundError ke 404.

37 |
38 | // 2. GET Cart Items
39 | exports.getCartItems = async (req, res) => { 
40 |     const { username } = req.params;
41 |
42 |     try {
43 |         const cartItems = await cartService.getCartItems(username);
44 |         
45 |         res.status(200).json(cartItems);
46 |     } catch (err) {
47 |         let statusCode = 400;
48 |         
49 |         if (err.name === 'NotFoundError') {
50 |             statusCode = 404;
51 |         }
52 |         
53 |         res.status(statusCode).json({ 
54 |             error: err.message 
55 |         });
56 |     }
57 | };
   - getCartItems: kembalikan list; tangani NotFoundError.

58 |
59 | // 3. POST Remove Item From Cart
60 | exports.removeItemFromCart = async (req, res) => { 
61 |     const { username } = req.params; 
62 |     const { productId } = req.body;
63 |
64 |     try {
65 |         // PERBAIKAN: Validasi Input dipindahkan dari Service
66 |         if (!productId) {
67 |             return res.status(400).json({ 
68 |                 error: 'Product ID harus disediakan.' 
69 |             });
70 |         }
71 |         
72 |         await cartService.removeItemFromCart(username, productId); 
73 |         
74 |         res.status(200).json({
75 |             message: `Produk ID ${productId} berhasil dihapus dari keranjang ${username}.`
76 |         });
77 |     } catch (err) {
78 |         let statusCode = 400;
79 |         
80 |         if (err.name === 'NotFoundError') {
81 |             statusCode = 404;
82 |         }
83 |         
84 |         res.status(statusCode).json({ 
85 |             error: err.message 
86 |         });
87 |     }
88 | };
   - removeItemFromCart: validasi presence productId, panggil service, tangani not found.

Notes:
- Controller melakukan validasi input sederhana dan mengubah exception domain menjadi HTTP response.
