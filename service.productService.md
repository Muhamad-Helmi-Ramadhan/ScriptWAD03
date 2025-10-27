File: service/productService.js

Tujuan file:
- Menyediakan aturan bisnis untuk produk: membuat slug, memastikan owner ada, memeriksa konflik nama (slug), dan menghasilkan ID produk berdasarkan owner.

Bagian penting:

1) slugify(text)
- Transformasi: lowercase -> trim -> spasi -> '-' -> hapus non-alphanum -> compress '--'.
- Tujuan: menghasilkan identifier URL-friendly dari product name.

2) generateNewProductId(ownerUsername)
- Ambil dua huruf pertama owner (`ownerUsername.substring(0,2).toUpperCase()`), panggil `productRepository.findMaxIdByOwnerPrefix(prefix)`.
- Jika ada maxId, ambil bagian angka, increment 1, padStart(3,'0'), gabungkan ke prefix.

3) createNewProduct(productData)
- Alur lengkap:
  - Validasi input minimal dilakukan di controller (kesepakatan arsitektur).
  - Cek owner exist via `userRepository.findByUsername(owner)`; jika tidak ada, lempar `NotFoundError`.
  - Buat slug dan cek `productRepository.findBySlug(slug)`; jika ada, lempar `ProductConflictError`.
  - Generate new ID via `generateNewProductId`.
  - Simpan product lewat repository dan return hasil.

4) getAllProducts, getProductBySlug
- Fungsi pembantu untuk read operations.

Catatan dan hal-hal untuk diperhatikan:
- Penamaan file/service mengasumsikan owner username selalu minimal 2 karakter.
- Race condition saat generateNewProductId: dua seller yang sama menambahkan produk bersamaan bisa membuat konflik ID. Solusi: gunakan transaksi DB, kunci, atau biarkan DB yang generate id numeric kemudian gabungkan prefix secara konsisten.
