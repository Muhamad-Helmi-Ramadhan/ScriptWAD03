File: repository/userRepository.js — Line-by-line

1  | const { User } = require('../database');
   - Mengimpor model `User` dari modul `database.js`.

2  | const { Op } = require('sequelize');
   - Mengimpor operator Sequelize untuk kueri kompleks (dipakai di findMaxId).

3  |
4  | const findAll = async () => {
5  |     // PERBAIKAN: Menggunakan Sequelize dan menyertakan 'id'
6  |     return await User.findAll({
7  |         attributes: ['id', 'username', 'name', 'email', 'role']
8  |     });
9  | };
   - `findAll` mengambil semua user dengan atribut terpilih (menghindari field yang tidak perlu).

10 |
11 | const findByUsername = async (username) => {
12 |     // PERBAIKAN: Menggunakan Sequelize
13 |     const user = await User.findOne({ 
14 |         where: { username },
15 |         attributes: ['id', 'username', 'name', 'email', 'role']
16 |     });
17 |     return user ? user.toJSON() : null;
18 | };
   - `findByUsername` mengembalikan plain object atau null.

19 |
20 | const findByEmail = async (email) => {
21 |     // PERBAIKAN: Menggunakan Sequelize
22 |     const user = await User.findOne({ 
23 |         where: { email },
24 |         attributes: ['id', 'username', 'name', 'email', 'role']
25 |     });
26 |     return user ? user.toJSON() : null;
27 | };
   - `findByEmail` mirip dengan `findByUsername`.

28 |
29 | const findMaxId = async () => {
30 |     // FUNGSI BARU: Mencari ID terbesar dengan prefix 'U'
31 |     const prefix = 'U';
32 |     const user = await User.findOne({
33 |         attributes: ['id'],
34 |         where: {
35 |             id: {
36 |                 [Op.startsWith]: prefix
37 |             }
38 |         },
39 |        order: [
40 |            [User.sequelize.literal('CAST(SUBSTRING("id", 2) AS INTEGER)'), 'DESC'] 
41 |        ],
42 |        limit: 1
43 |     });
44 |     return user ? user.id : null;
45 | };
   - `findMaxId` mencari ID terbesar untuk menghitung ID berikutnya. Menggunakan SQL literal untuk meng-cast substring ke integer.

46 |
47 | const save = async (newUser) => {
48 |     // PERBAIKAN: Menggunakan Sequelize
49 |     const user = await User.create(newUser);
50 |     return user.toJSON();
51 | };
   - `save` membuat instance baru di DB dan mengembalikan plain object.

52 |
53 | module.exports = {
54 |     findAll,
55 |     findByUsername,
56 |     findByEmail,
57 |     findMaxId, 
58 |     save };

Notes:
- Repositori mengembalikan plain objects agar service tidak bergantung pada methods Sequelize.
- Perhatikan race condition: `findMaxId` + `save` dapat menyebabkan konflik ID jika dua request bersamaan; fix di service/DB.
