File: controller/userController.js

Tujuan file:
- Menangani HTTP request terkait user: membuat user, daftar user, dan mengambil user berdasarkan username.

Fungsi utama dan rincian:

1) createUser(req, res)
- Ambil `{ username, name, email, role }` dari `req.body`.
- Validasi: pastikan semua field ada. Jika tidak, return 400 dengan pesan.
- Panggil `userService.createNewUser` dan kembalikan 201 + object user jika sukses.
- Tangani `UsernameConflictError` → return 409.

2) getAllUsers(req, res)
- Panggil `userService.getAllUsers()` dan kembalikan hasil 200.

3) getUserByUsername(req, res)
- Ambil `username` dari `req.params`.
- Panggil service `getUserByUsername(username)`; jika null -> 404.

Penjelasan peran:
- Controller bertindak sebagai penghubung antara konteks HTTP dan service. Ia melakukan validasi input yang bersifat HTTP-level (presence, tipe) dan memetakan exception domain ke HTTP status code.

Rekomendasi:
- Pertimbangkan middleware validasi (mis. Joi atau express-validator) untuk memisahkan validasi rutin dari controller.
