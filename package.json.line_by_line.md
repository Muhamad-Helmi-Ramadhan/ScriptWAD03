File: package.json — Line-by-line

1  | {
2  |   "name": "wad03_hambaallah",
   - Nama package; berguna untuk publikasi atau referensi lokal.

3  |   "version": "1.0.0",
   - Versi package.

4  |   "description": "",
   - Deskripsi package (kosong).

5  |   "main": "index.js",
   - Field `main` menunjuk `index.js` namun repo menggunakan `server.js` sebagai entrypoint. Tidak fatal tetapi membingungkan.

6  |   "scripts": {
7  |     "test": "echo \"Error: no test specified\" && exit 1"
8  |   },
   - Hanya skrip `test` tersedia; sebaiknya tambahkan `start` script `node server.js`.

9  |   "repository": {
10 |     "type": "git",
11 |     "url": "git+https://github.com/farisyah09/WAD03_HambaAllah.git"
12 |   },
   - Metadata repository.

13 |   "keywords": [],
14 |   "author": "",
15 |   "license": "ISC",
   - Metadata tambahan.

16 |   "bugs": {
17 |     "url": "https://github.com/farisyah09/WAD03_HambaAllah/issues"
18 |   },
19 |   "homepage": "https://github.com/farisyah09/WAD03_HambaAllah#readme",
   - Link terkait.

20 |   "dependencies": {
21 |     "express": "^5.1.0",
22 |     "pg": "^8.16.3",
23 |     "pg-hstore": "^2.3.4",
24 |     "sequelize": "^6.37.7",
25 |     "sqlite3": "^5.1.7"
26 |   }
27 | }

Notes & rekomendasi:
- Tambahkan skrip `start` dan perbarui `main` jika ingin agar `node .` bekerja.
- `sqlite3` ada di dependencies tetapi DB digunakan Postgres; mungkin leftover dari prototyping.
