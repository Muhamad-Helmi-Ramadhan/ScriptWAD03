File: repository/productRepository.js

Tujuan file:
- Menyediakan operasi DB untuk entitas Product: mencari semua produk, mencari berdasarkan slug atau id, mencari ID terbesar per owner, dan menyimpan produk baru.

Fungsi utama dan detail:

1) findAll
- Kode: `return await Product.findAll();`
- Penjelasan: mengembalikan array semua instance Product (Sequelize instances). Service umumnya akan menerima ini dan mengirimkannya ke controller.

2) findBySlug(slug)
- `Product.findOne({ where: { slug } })` — mencari produk URL-friendly.

3) findByID(id)
- `Product.findOne({ where: { id } })` — mencari berdasarkan ID internal.

4) findMaxIdByOwnerPrefix(prefix)
- Tujuan: menemukan ID terbesar yang dimulai dengan prefix (mis. 'FA').
- Implementasi: gunakan `Op.startsWith` dan order berdasarkan `CAST(SUBSTRING("id", 3) AS INTEGER)` untuk mengurutkan bagian numerik dari ID.

5) save(newProduct)
- Kode: `const product = await Product.create(newProduct); return product.toJSON();`

Catatan:
- Fungsi findMaxIdByOwnerPrefix mengandalkan format ID konsisten (prefix + number). Jika ada produk dengan format berbeda, fungsi bisa gagal atau mengabaikannya.
