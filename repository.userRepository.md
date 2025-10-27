File: repository/userRepository.js

Tujuan file:
- Mengabstraksi akses database untuk entitas User. Semua operasi DB terkait User di-enkapsulasi di sini.

Fungsi-fungsi utama:

1) findAll
- Kueri: `User.findAll({ attributes: ['id','username','name','email','role'] })`
- Penjelasan: mengambil semua user, memilih kolom penting agar response tidak memuat data sensitif.

2) findByUsername(username)
- Kueri: `User.findOne({ where: { username }, attributes: [...] })`
- Penjelasan: mencari user berdasarkan username; mengembalikan `user.toJSON()` jika ada, atau `null`.

3) findByEmail(email)
- Mirip findByUsername tapi untuk email.

4) findMaxId
- Logika: cari user dengan ID paling besar yang dimulai huruf 'U' menggunakan `User.findOne` dengan order berdasarkan cast substring id -> integer.
- Penjelasan: membantu service menghitung ID berikutnya (U001 → next U002).

5) save(newUser)
- Kueri: `User.create(newUser)` dan kembalikan `toJSON()`.

Catatan implementasi & alasan detail:
- Repository bertanggung jawab atas query yang efisien dan murni DB. Ia tidak melakukan validasi HTTP atau aturan bisnis yang kompleks. Ia mengembalikan plain objects agar service tidak bergantung pada method-model Sequelize.
