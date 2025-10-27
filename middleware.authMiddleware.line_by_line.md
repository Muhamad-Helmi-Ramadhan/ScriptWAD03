File: middleware/authMiddleware.js — Line-by-line

1  | const userRepository = require('../repository/userRepository');
   - Mengimpor repository user.

2  |
3  | exports.isSeller = async (req, res, next) => {
4  |   const { owner } = req.body; 
5  |   
6  |   
7  |   if (!owner) {
8  |     req.user = null; 
9  |     return next();
10 |   }
11 |   
12 |   // PERBAIKAN: Menambah AWAIT
13 |   const user = await userRepository.findByUsername(owner);
14 |   
15 |   if (user) {
16 | 
17 |     req.user = user; 
18 |   } else {
19 | 
20 |     req.user = null;
21 |     return next();
22 |   }
23 |
24 |   if (!req.user || !req.user.role) {
25 | 
26 |     return res.status(401).json({ message: 'Anda harus login untuk mengakses sumber daya ini.' });
27 |   }
28 |   
29 | 
30 |   if (req.user.role === 'seller') {
31 |     next(); 
32 |   } else {
33 | 
34 |     return res.status(403).json({ message: 'Akses terlarang. Hanya Seller yang bisa menambah produk.' });
35 |   }
36 |
37 | };
38 |
39 | exports.isBuyer = async (req, res, next) => {
40 |   const owner = req.params.username; 
41 |   
42 |   
43 |   if (!owner) {
44 |     return res.status(400).json({ message: 'URL tidak valid. Username pemilik keranjang diperlukan.' });
45 |   }
46 |   
47 |   // PERBAIKAN: Menambah AWAIT
48 |   const user = await userRepository.findByUsername(owner);
49 |   
50 | 
51 |   if (!user) {
52 | 
53 |     return res.status(401).json({ message: 'Akses ditolak. User tidak terdaftar.' });
54 |   }
55 | 
56 |   
57 |   req.user = user; 
58 |   
59 | 
60 |   if (req.user.role === 'buyer') {
61 |     next(); 
62 |   } else {
63 | 
64 |     return res.status(403).json({ message: 'Akses terlarang. Hanya Buyer yang bisa memodifikasi keranjang.' });
65 |   }
66 |
67 | };

Notes:
- Middleware saat ini menggunakan username dari params/body untuk validasi role. Untuk produksi, autentikasi berbasis token/session yang mem-populate `req.user` lebih aman.
