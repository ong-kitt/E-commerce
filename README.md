# E-Commerce — Laravel + AJAX jQuery

Starter kit e-commerce menggunakan Laravel (backend + Blade) dan jQuery AJAX untuk interaksi tanpa reload halaman (add to cart, update qty, filter katalog, live search, checkout).

## Fitur

- Homepage dengan kategori & produk unggulan
- Katalog produk dengan filter (kategori, harga) & sort — AJAX partial reload
- Detail produk + produk terkait
- Keranjang belanja: tambah, update qty, hapus — semua via AJAX
- Live search produk di navbar (debounce)
- Checkout dengan submit AJAX
- Struktur siap dikembangkan untuk halaman admin

## Instalasi

Project ini berisi kode aplikasi (models, controllers, migrations, views, routes).
Untuk menjalankannya, install dulu kerangka Laravel lalu salin file-file ini ke dalamnya:

```bash
composer create-project laravel/laravel nama-project
cd nama-project

# salin folder app/, database/, resources/, routes/, public/js dari starter ini ke sini (timpa yang ada)

composer require laravel/breeze --dev
php artisan breeze:install blade
npm install && npm run build

cp .env.example .env
php artisan key:generate
```

Atur koneksi database di `.env`, lalu:

```bash
php artisan migrate
php artisan storage:link
php artisan serve
```

## Struktur Utama

```
app/Models/          → Category, Product, Cart, CartItem, Order, OrderItem
app/Http/Controllers → ProductController, CartController, CheckoutController
database/migrations  → skema tabel categories, products, carts, orders
resources/views      → layout + halaman (home, products, cart, checkout)
public/js/app.js     → semua logika AJAX jQuery (add to cart, update, search, filter)
routes/web.php       → definisi seluruh route
```

## Alur AJAX Penting

| Aksi                        | Endpoint                  | Method |
|-----------------------------|----------------------------|--------|
| Tambah ke keranjang          | `/cart/add`                | POST   |
| Update jumlah item cart      | `/cart/update/{item}`      | PUT    |
| Hapus item cart              | `/cart/remove/{item}`      | DELETE |
| Cek jumlah cart (badge)      | `/cart/count`               | GET    |
| Filter/sort katalog          | `/produk` (request AJAX)   | GET    |
| Live search navbar           | `/search`                  | GET    |
| Submit checkout              | `/checkout/process`        | POST   |

Semua request AJAX otomatis menyertakan header `X-CSRF-TOKEN` (lihat `public/js/app.js`).

## Langkah Selanjutnya

- Tambahkan halaman admin (kelola produk, kategori, pesanan) menggunakan resource controller + middleware `role:admin`
- Integrasi payment gateway (Midtrans/Xendit) di `CheckoutController@process`
- Tambahkan review/rating produk
- Seeder & factory untuk data dummy produk
