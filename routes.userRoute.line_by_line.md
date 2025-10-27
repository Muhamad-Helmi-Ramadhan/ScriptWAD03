File: routes/userRoute.js — Line-by-line

1  | const express = require('express');
   - Mengimpor Express untuk membuat router.

2  | const router = express.Router();
   - Membuat instance router terpisah (modular route).

3  | const userController = require('../controller/userController');
   - Mengimpor controller yang berisi handler endpoint.

4  |
5  | router.post('/', userController.createUser);
   - Definisikan endpoint POST /users untuk membuat user. Controller bertanggung jawab validasi dan response.

6  | router.get('/', userController.getAllUsers);
   - Definisikan endpoint GET /users untuk mendapatkan daftar user.

7  | router.get('/:username', userController.getUserByUsername);
   - Definisikan endpoint GET /users/:username untuk mendapatkan detail user.

8  |
9  | module.exports = router;
   - Mengekspor router untuk dipasang di `server.js`.

Notes:
- Routes hanya memetakan URL ke controller; tidak mengandung business logic.
