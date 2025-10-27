File: repository/productRepository.js — Line-by-line

1  | const { Product } = require('../database');
   - Mengimpor model `Product`.

2  | const { Op } = require('sequelize');
   - Mengimpor operator Sequelize.

3  | // PERBAIKAN: Hapus import fs dan path
   - Komentar: kode sebelumnya diubah untuk menggunakan Sequelize alih-alih file I/O.

4  |
5  | const findAll = async () => {
6  |   // PERBAIKAN: Menggunakan Sequelize
7  |   return await Product.findAll();
8  | };
   - Mengambil semua product (tidak membatasi atribut di sini).

9  |
10 | const findBySlug = async (slug) => {
11 |   // PERBAIKAN: Menggunakan Sequelize
12 |   return await Product.findOne({
13 |     where: { slug }
14 |   });
15 | };
   - Cari produk berdasarkan slug.

16 |
17 | const findByID = async (id) => {
18 |   // PERBAIKAN: Menggunakan Sequelize
19 |   return await Product.findOne({
20 |     where: { id }
21 |   });
22 | };
   - Cari produk berdasarkan ID.

23 |
24 | // FUNGSI BARU: Mencari ID terbesar berdasarkan prefix owner
25 | const findMaxIdByOwnerPrefix = async (prefix) => {
26 |   const product = await Product.findOne({
27 |     attributes: ['id'],
28 |     where: {
29 |       id: {
30 |         [Op.startsWith]: prefix
31 |       }
32 |     },
33 |     order: [
34 |       [Product.sequelize.literal('CAST(SUBSTRING("id", 3) AS INTEGER)'), 'DESC']
35 |     ],
36 |     limit: 1
37 |   });
38 |   return product ? product.id : null;
39 | };
   - Cari ID terbesar dimulai dengan prefix (ownerPrefix). Maka substring dimulai dari posisi 3 karena ID format `PR###` (2 huruf prefix + angka).

40 |
41 | const save = async (newProduct) => {
42 |   // PERBAIKAN: Menggunakan Sequelize
43 |   const product = await Product.create(newProduct);
44 |   return product.toJSON();
45 | };
   - Simpan produk baru dan kembalikan plain object.

46 |
47 | module.exports = {
48 |   findAll,
49 |   findBySlug,
50 |   findByID,
51 |   findMaxIdByOwnerPrefix,
52 |   save
53 | };

Notes:
- `findMaxIdByOwnerPrefix` bergantung pada format ID konsisten.
- Jika format berubah, fungsi ini harus disesuaikan.
