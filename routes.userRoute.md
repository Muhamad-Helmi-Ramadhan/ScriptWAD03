File: routes/userRoute.js

Tujuan file:
- Mendefinisikan endpoint untuk user: membuat user (`POST /`), daftar semua user (`GET /`), dan mendapatkan user berdasarkan username (`GET /:username`).

Rincian dan mapping ke controller:
- `router.post('/', userController.createUser);` -> controller melakukan validasi minimal dan memanggil `userService.createNewUser`.
- `router.get('/', userController.getAllUsers);` -> daftar semua user.
- `router.get('/:username', userController.getUserByUsername);` -> get user detail.

Catatan:
- Routes ini hanya mendaftarkan URL ke controller; otentikasi/otorisasi tidak diberlakukan di sini (kecuali jika diinginkan, middleware bisa ditambahkan).
