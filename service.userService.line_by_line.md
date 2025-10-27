File: service/userService.js — Line-by-line

1  | const userRepository = require('../repository/userRepository');
   - Mengimpor `userRepository` untuk operasi DB terkait user.

2  |
3  | const throwConflictError = (message) => {
4  |     const error = new Error(message);
5  |     error.name = 'UsernameConflictError'; 
6  |     throw error;
7  | };
   - Helper untuk membuat error dengan nama khusus yang dapat dikonsumsi controller.

8  |
9  | // FUNGSI BARU: Membuat ID user otomatis (U001, U002, dst)
10 | const generateNewUserId = async () => {
11 |     const prefix = 'U';
12 |
13 |     const maxId = await userRepository.findMaxId();
14 |
15 |     let nextNumber = 1;
16 |     if (maxId) {
17 |         const numberString = maxId.substring(prefix.length); 
18 |         nextNumber = parseInt(numberString) + 1;
19 |     }
20 |
21 |     const formattedNumber = nextNumber.toString().padStart(3, '0');
22 |
23 |     return `${prefix}${formattedNumber}`;
24 | };
   - Fungsi untuk menghitung ID berikutnya berdasarkan maxId yang ada.

25 |
26 | const createNewUser = async (userData) => { 
27 |     const { username, name, email, role } = userData;
28 |     
29 |     // Validasi Input telah dipindahkan ke Controller
30 |
31 |     const existingUser = await userRepository.findByUsername(username); 
32 |     if (existingUser) {
33 |         throwConflictError('Username sudah digunakan');
34 |     }
35 |
36 |     const existingEmail = await userRepository.findByEmail(email); 
37 |     if (existingEmail) {
38 |         throwConflictError('Email sudah digunakan, anda hanya bisa membuat satu akun');
39 |     }
40 |
41 |     // PERBAIKAN: Generate ID baru
42 |     const newId = await generateNewUserId();
43 |
44 |     // PERBAIKAN: Menambahkan ID ke objek newUser
45 |     const newUser = { id: newId, username, name, email, role };
46 |     return await userRepository.save(newUser); 
47 | };
   - Alur pembuatan user: cek duplikat, generate id, simpan.

48 |
49 | const getAllUsers = async () => { 
50 |     return await userRepository.findAll(); 
51 | };
   - Mengambil semua user.

52 |
53 | const getUserByUsername = async (username) => { 
54 |     const user = await userRepository.findByUsername(username);
55 |     
56 |     if (!user) {
57 |         return null; 
58 |     }
59 |
60 |     return user;
61 | };
   - Mengambil user per username dan mengembalikan null jika tidak ada.

62 |
63 | module.exports = {
64 |     createNewUser,
65 |     getAllUsers,
66 |     getUserByUsername
67 | };

Notes & edge cases:
- Race condition saat dua request buat user bersamaan: unique constraint di DB akan mencegah duplikasi username/email; tangani duplicate-key error.
