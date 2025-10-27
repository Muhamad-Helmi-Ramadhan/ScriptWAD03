File: middleware/authMiddleware.js

Tujuan file:
- Menyediakan middleware otorisasi sederhana: `isSeller` dan `isBuyer`.

Rincian fungsi:

1) isSeller(req, res, next)
- Baca `owner` dari body (dipakai pada endpoint create product).
- Jika `owner` tidak ada: set `req.user = null` lalu `next()` (ini berarti route mungkin melakukan validasi sendiri).
- Ambil user via `userRepository.findByUsername(owner)`.
- Jika user tidak ada -> set req.user = null dan `next()` (beberapa implementasi mungkin menolak langsung dengan 401/403).
- Jika user ditemukan dan `user.role === 'seller'` -> `next()`.
- Jika role bukan 'seller' -> return 403.

2) isBuyer(req, res, next)
- Ambil username dari `req.params.username`.
- Jika tidak ada username -> return 400.
- Cari user via `userRepository.findByUsername(username)`.
- Jika tidak ada -> return 401.
- Jika user.role === 'buyer' -> `next()` else 403.

Catatan keamanan dan perbaikan:
- Middleware saat ini mengandalkan username ditulis di body atau param; lebih aman jika authentication (JWT/session) memberikan `req.user` yang dipercaya.
- Untuk produksi, middleware harus mengautentikasi user (mis. memverifikasi token) bukan hanya melihat username di body/params.
