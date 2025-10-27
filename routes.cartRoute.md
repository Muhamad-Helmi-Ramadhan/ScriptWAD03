File: routes/cartRoute.js

Tujuan file:
- Mendefinisikan endpoint keranjang: melihat keranjang (`GET /:username`), menambah item (`POST /:username/add`), menghapus item (`POST /:username/remove`).

Detail mapping:
- `GET /:username` -> `cartController.getCartItems` (lihat seluruh item user tersebut).
- `POST /:username/add` -> `authMiddleware.isBuyer` -> `cartController.addItemToCart`.
- `POST /:username/remove` -> `authMiddleware.isBuyer` -> `cartController.removeItemFromCart`.

Catatan:
- `authMiddleware.isBuyer` memastikan bahwa username di params memang milik user dengan role 'buyer'. Ini mencegah orang lain menulis ke keranjang user.
