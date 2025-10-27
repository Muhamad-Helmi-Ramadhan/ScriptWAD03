File: models/cartModel.js

Tujuan file:
- Mendefinisikan model `Cart` yang menyimpan item keranjang per user dan relasinya ke `User` dan `Product`.

Potongan inti:
module.exports = (sequelize) => {
  const Cart = sequelize.define('Cart', {
    id: { type: DataTypes.INTEGER, autoIncrement: true, primaryKey: true },
    userId: { type: DataTypes.STRING, allowNull: false },
    productId: { type: DataTypes.STRING, allowNull: false },
    quantity: { type: DataTypes.INTEGER, allowNull: false, defaultValue: 1 }
  }, {
    tableName: 'carts',
    timestamps: true,
    indexes: [{ unique: true, fields: ['userId','productId'] }]
  });

  const { Product, User } = sequelize.models;
  Cart.belongsTo(User, { foreignKey: 'userId', targetKey: 'id', as: 'User' });
  Cart.belongsTo(Product, { foreignKey: 'productId', targetKey: 'id', as: 'Product' });

  return Cart;
}

Penjelasan mendetail:
- `id` integer autoincrement: primary key teknis untuk tabel carts.
- `userId` dan `productId` bertipe STRING karena id User/Produk disimpan sebagai string di model masing-masing.
- `indexes` unik pada kombinasi `userId` dan `productId` memastikan satu user tidak menyimpan item yang sama dua baris terpisah. Repository memanfaatkan ini dengan pola upsert (menambah quantity bila item sudah ada).
- Associations (`belongsTo`) membuat eager loading lebih mudah: `Cart.findAll({ include: [{ model: Product, as: 'Product' }] })` akan mengambil detail produk pada saat query.

Catatan:
- Pastikan `sequelize.models` sudah memuat `User` dan `Product` saat file ini dipanggil (urutan pendaftaran model pada `database.js` memengaruhi ini). Karena semua models di-register satu per satu di `database.js`, ini bekerja.
