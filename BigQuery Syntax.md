# BigQuery-Syntax-Final-Task-Kimia-Farma---Project-Based-Internship
This contain my BigQuery Syntax

-- Membuat atau mengganti tabel analisis utama bernama `kf_analisa`
CREATE OR REPLACE TABLE `rakamin-kf-analytics-476809.kimia_farma.kf_analisa` AS

-- Bagian SELECT: memilih kolom dan membuat kolom baru hasil perhitungan
SELECT
  -- ID unik transaksi
  t.transaction_id,

  -- Tanggal transaksi dilakukan
  t.date,

  -- ID cabang untuk menghubungkan ke tabel kantor cabang
  t.branch_id,

  -- Nama cabang diambil dari tabel kantor cabang
  c.branch_name,

  -- Kota tempat cabang berada
  c.kota,

  -- Provinsi tempat cabang berada
  c.provinsi,

  -- Rating cabang (dari tabel kantor cabang)
  c.rating AS rating_cabang,

  -- Nama pelanggan yang melakukan transaksi
  t.customer_name,

  -- ID produk yang dibeli
  t.product_id,

  -- Nama produk diambil dari tabel produk
  p.product_name,

  -- Harga asli produk sebelum diskon
  t.price AS actual_price,

  -- Persentase diskon yang diberikan pada transaksi
  t.discount_percentage,

  -- Menghitung estimasi persentase gross laba berdasarkan rentang harga produk
  CASE
    WHEN t.price <= 50000 THEN 10
    WHEN t.price > 50000 AND t.price <= 100000 THEN 15
    WHEN t.price > 100000 AND t.price <= 300000 THEN 20
    WHEN t.price > 300000 AND t.price <= 500000 THEN 25
    WHEN t.price > 500000 THEN 30
  END AS persentase_gross_laba,

  -- Menghitung nilai penjualan bersih setelah diskon
  (t.price - (t.price * t.discount_percentage / 100)) AS nett_sales,

  -- Menghitung keuntungan bersih berdasarkan harga setelah diskon dan margin laba
  ((t.price - (t.price * t.discount_percentage / 100)) *
   (CASE
    WHEN t.price <= 50000 THEN 0.10
    WHEN t.price > 50000 AND t.price <= 100000 THEN 0.15
    WHEN t.price > 100000 AND t.price <= 300000 THEN 0.20
    WHEN t.price > 300000 AND t.price <= 500000 THEN 0.25
    ELSE 0.30 END)) AS nett_profit,

  -- Rating transaksi (penilaian pelanggan terhadap transaksi)
  t.rating AS rating_transaksi

-- Melakukan JOIN antar tabel untuk menyatukan seluruh informasi transaksi
FROM `rakamin-kf-analytics-476809.kimia_farma.kf_final_transaction` t

-- Join tabel produk untuk mendapatkan nama produk berdasarkan product_id
JOIN `rakamin-kf-analytics-476809.kimia_farma.kf_product` p
  ON t.product_id = p.product_id

-- Join tabel kantor cabang untuk mendapatkan nama cabang, kota, dan provinsi
JOIN `rakamin-kf-analytics-476809.kimia_farma.kf_kantor_cabang` c
  ON t.branch_id = c.branch_id;
