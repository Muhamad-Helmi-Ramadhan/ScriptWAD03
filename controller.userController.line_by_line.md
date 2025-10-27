File: controller/userController.js — Line-by-line

1  | const userService = require('../service/userService');
   - Mengimpor layanan user.

2  |
3  | exports.createUser = async (req, res) => {
4  |     try {
5  |         const { username, name, email, role } = req.body;
6  |         
7  |         // PERBAIKAN: Validasi Input (dipindahkan dari Service)
8  |         if (!username || !name || !email || !role) {
9  |             return res.status(400).json({ 
10 |                 error: 'Semua properti harus diisi' 
11 |             });
12 |         }
13 |
14 |        // PERBAIKAN: Mengirim data yang sudah divalidasi
15 |        const newUser = await userService.createNewUser({ username, name, email, role });
16 |        
17 |        res.status(201).json({ 
18 |            message: 'User berhasil dibuat', 
19 |            data: newUser 
20 |        });
21 |
22 |    } catch (err) {
23 |        let statusCode = 400; 
24 |
25 |        if (err.name === 'UsernameConflictError') {
26 |            statusCode = 409; 
27 |        } 
28 |        
29 |        res.status(statusCode).json({ 
30 |            error: err.message 
31 |        });
32 |    }
33 | };
   - createUser: validasi input, panggil service, map error ke status code.

34 |
35 | exports.getAllUsers = async (req, res) => {
36 |     // PERBAIKAN: Menambah AWAIT
37 |     const users = await userService.getAllUsers();
38 |     res.status(200).json(users);
39 | };
   - getAllUsers: panggil service dan kembalikan JSON.

40 |
41 | exports.getUserByUsername = async (req, res) => {
42 |     const { username } = req.params;
43 |     // PERBAIKAN: Menambah AWAIT
44 |     const user = await userService.getUserByUsername(username);
45 |
46 |     if (!user) {
47 |         return res.status(404).json({ 
48 |             error: 'User tidak ditemukan' 
49 |         });
50 |     }
51 |
52 |     res.status(200).json(user);
53 | };
   - getUserByUsername: ambil param, panggil service, tangani not found.

Notes:
- Controller memisahkan concerns: HTTP (validasi minimal, status codes) vs business logic (service).
