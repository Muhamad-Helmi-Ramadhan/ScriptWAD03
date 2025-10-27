File: models/productModel.js

Tujuan file:
- Mendefinisikan model `Product` dengan field field utama: id, name, slug, category, price, owner.

Potongan utama (ringkas):
module.exports = (sequelize) => {
  const Product = sequelize.define('Product', {
    id: { type: DataTypes.STRING, autoIncerment: true, primaryKey: true },
    name: { type: DataTypes.STRING, allowNull: false },
    slug: { type: DataTypes.STRING, allowNull: false, unique: true },
    category: { type: DataTypes.STRING, allowNull: false },
    price: { type: DataTypes.FLOAT, allowNull: false },
    owner: { type: DataTypes.STRING, allowNull: false }
  }, { tableName: 'products', timestamps: true });
  return Product;
}

Penjelasan rinci:
- `id` bertipe STRING: ID dibuat oleh service menggunakan format prefix+number (mis. 'FA001'). Typo `autoIncerment` muncul juga di sini — perbaiki ke `autoIncrement` bila ingin numeric autoincrement, namun untuk string ID ini tidak diperlukan.
- `slug` unik: berguna untuk lookup produk menggunakan URL-friendly string.
- `owner`: menyimpan username si penjual; service menggunakan `owner` untuk generate prefix ID.
- `price` bertipe FLOAT: representasi numerik. Pastikan validasi di controller/service untuk mencegah nilai negatif.

Praktik baik:
- Tambahkan validasi minimal di tingkat model jika diinginkan, mis. `validate: { min: 0 }` pada price, tetapi validasi domain tetap berada di service/controller.
