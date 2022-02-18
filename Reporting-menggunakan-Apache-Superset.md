## Useful links

* [instalasi menggunakan docker](https://hub.docker.com/r/apache/superset)

## Row level security

Kita bisa membatasi hak akses seseorang sampai dilevel baris data dari hasil query. Contohnya kita akan membatasi hak akses `penjualan_psi` hanya bisa melihat data untuk customer category `Customer - Tier 2` saja.

Buka menu Settings ➡️ Row Level Security. Kemudian isikan field-field dibawah ini:
1. Filter type: regular
1. Tables: public.hr_sales
1. Roles: penjualan_psi
1. Clause: `customer_category='Customer - Tier 2'`

![row level security](https://drive.google.com/uc?export=view&id=1CX-hb8arlck6Rz_wBhLrqFGwRpciXO1R)

Untuk mengujinya, login dengan role `penjualan_psi` lalu buat query seperti dibawah ini:
1. dataset: public.hr_sales
2. metric: count(customer)
3. group by: `customer_category` `customer`

Perhatikan bahwa field filter tidak ada isisnya, tapi superset otomatis menambahkan filter `customer_category='Customer - Tier 2'` sehingga customer_category yang terlihat hanya Customer - Tier 2 saja.

![row level security](https://drive.google.com/uc?export=view&id=1BN-0inJqc9hciwQPVIQLkoD6ZOFoGm6A)