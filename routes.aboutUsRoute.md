File: routes/aboutUsRoute.js

Tujuan file:
- Menyajikan konten statis dari JSON (`aboutUs.json`) berdasarkan `:id` parameter.

Rincian alur:

- File membaca `aboutUs.json` dan `error.json` saat modul di-load (`fs.readFileSync(...)`). Ini berarti file JSON dimuat ke memori sekali saat server start.
- Route `GET /:id` mengambil `req.params.id`, menurunkan ke huruf kecil, dan melakukan lookup di object `aboutUsData`.
- Jika `user` ditemukan -> `res.send(`${user.name}<br>${user.nim}`)`.
- Jika tidak -> kirim pesan error dari file `error.json`.

Catatan:
- Pembacaan file synchronous (readFileSync) saat import tidak masalah untuk file kecil; untuk performa besar, prefer membaca async atau memuat sekali di startup.
- Output berupa HTML sederhana, bukan JSON — sesuai tujuan pedagogis.
