# IKAPI Jawa Barat API — Modul 11 Tugas Akhir

API Laravel 13 dan Sanctum untuk profil penerbit dan katalog buku. Relasi data: akun memiliki satu profil penerbit; penerbit memiliki banyak buku.

## Menjalankan

1. Ikuti [SETUP.md](SETUP.md), buat database `db_ikapi_modul11`, lalu jalankan `composer install` dan `php artisan migrate --seed`.
2. Jalankan `php artisan serve --host=0.0.0.0 --port=8000`.
3. Impor [Postman Collection](postman/Collection-Modul11.json).

Akun demo: `demo@ikapijabar.test` / `praktikum123`. Repo prototipe IKAPI tim hanya menjadi referensi domain dan UI/UX.
