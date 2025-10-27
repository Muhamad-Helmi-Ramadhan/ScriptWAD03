File: routes/greetingRoutes.js

Tujuan file:
- Menyediakan route GET sederhana yang merespons greeting berdasarkan jam dan optional query `name`.

Rincian:
- Menghitung jam saat ini (`new Date().getHours()`), menentukan greeting (`Good morning/afternoon/evening`), membaca `req.query.name` (fallback 'stranger'), dan mengembalikan string yang berisi greeting dan hari.

Catatan:
- Route ini berguna untuk demo parameter query dan logika server-side yang bergantung pada waktu.
