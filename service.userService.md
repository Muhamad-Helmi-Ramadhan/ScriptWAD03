File: service/userService.js

Tujuan file:
- Implementasi aturan bisnis terkait User: pembuatan ID, validasi unik (username/email) melalui repository, dan operasi read.

Rincian fungsional:

1) generateNewUserId
- Ambil `maxId` dari repository (format 'U###').
- Jika tidak ada `maxId`, mulai dari 1.
- Format hasil: `U` + nomor 3-digit (ex: U001).

2) createNewUser(userData)
- Langkah:
  - Cek apakah username sudah ada (`userRepository.findByUsername`). Jika iya, lempar `UsernameConflictError`.
  - Cek email duplicate (`userRepository.findByEmail`). Jika ada, lempar error.
  - Generate new ID.
  - Buat object baru `{ id, username, name, email, role }` dan simpan via repository.

3) getAllUsers, getUserByUsername
- Panggil repository dan return plain object.

Catatan desain:
- Service fokus pada aturan domain. Validasi HTTP minimal (presence) dilakukan di controller. Service lempar error domain-specific agar controller bisa memutuskan status code yang tepat.

Edge cases & rekomendasi:
- Race condition ketika dua request membuat user baru hampir bersamaan; solusi: gunakan transaksi DB atau kunci unik di DB (unique constraint sudah ada di username/email), dan tangani error duplicate key dari DB.
