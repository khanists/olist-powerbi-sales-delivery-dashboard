# Olist Sales & Delivery Dashboard (Power BI)

Dashboard interaktif Power BI untuk menganalisis penjualan dan ketepatan pengiriman e-commerce Olist (Brasil). Proyek ini membangun ulang dashboard versi Excel dengan **data model berelasi, measure DAX, dan tabel kalender**.

![Dashboard Olist](dashboard.png)

## Ringkasan

Pertanyaan bisnis yang dijawab:
- Bagaimana tren revenue per bulan?
- Kategori produk dan state mana yang menyumbang revenue terbesar?
- Seberapa sering pesanan tiba lebih lambat dari estimasi, dan kapan lonjakannya?

| KPI | Nilai |
|---|---|
| Total Revenue | R$ 13,2 juta |
| Jumlah Pesanan | ±96 ribu |
| Rata-rata per Pesanan | R$ 137,04 |
| Persen Pesanan Terlambat | 6,8% |

## Dataset

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle). Lima tabel dipakai: `orders`, `order_items`, `customers`, `products`, dan `product_category_name_translation`. Hanya pesanan berstatus **delivered** yang dianalisis. Nilai uang dalam Real Brasil (R$). Periode data: Sep 2016 - Agu 2018.

## Data model

Tabel tidak digabung menjadi satu, tetapi dihubungkan dengan relasi:

| Dari (sisi one) | Ke (sisi many) |
|---|---|
| `orders[order_id]` | `items[order_id]` |
| `customers[customer_id]` | `orders[customer_id]` (1:1, filter Both) |
| `products[product_id]` | `items[product_id]` |
| `translation[product_category_name]` | `products[product_category_name]` |
| `Kalender[Date]` | `orders[order_purchase_timestamp]` |

`items` berperan sebagai fact table. Tabel `Kalender` dibuat dengan DAX dan ditandai sebagai date table.

## Measure DAX

```
Total Revenue = SUM(items[price])

Jumlah Pesanan = DISTINCTCOUNT(items[order_id])

Rata-rata per Pesanan = DIVIDE([Total Revenue], [Jumlah Pesanan])

Pesanan Terlambat =
CALCULATE(
    DISTINCTCOUNT(items[order_id]),
    FILTER(
        orders,
        orders[order_delivered_customer_date] > orders[order_estimated_delivery_date]
    )
)

Persen Terlambat = DIVIDE([Pesanan Terlambat], [Jumlah Pesanan])

Revenue Bulan Lalu = CALCULATE([Total Revenue], DATEADD(Kalender[Date], -1, MONTH))

Pertumbuhan MoM = DIVIDE([Total Revenue] - [Revenue Bulan Lalu], [Revenue Bulan Lalu])

Revenue YTD = TOTALYTD([Total Revenue], Kalender[Date])
```

## Temuan

- Revenue memuncak pada Nov 2017 (R$ 987.765), lalu bertahan tinggi sepanjang 2018.
- Tiga kategori teratas: `health_beauty`, `watches_gifts`, `bed_bath_table`.
- SP menyumbang R$ 5,07 juta, atau 38,3% dari total revenue.
- Pesanan terlambat 6,8% secara total, tetapi mencapai 19% pada Mar 2018, hampir tiga kali rata-rata. Penyebab lonjakan ini belum diselidiki.

## Excel vs Power BI

Proyek ini adalah versi Power BI dari [dashboard Excel](https://github.com/khanists/olist-excel-sales-delivery-dashboard) dengan data yang sama. Angka KPI di kedua versi cocok.

| Aspek | Excel | Power BI |
|---|---|---|
| Struktur data | Satu tabel gabungan hasil merge di Power Query | Lima tabel terpisah dengan relasi |
| Perhitungan | Measure di Data Model | Measure DAX di tabel `Ukuran` |
| Dimensi waktu | Pivot per bulan | Tabel `Kalender` dan time intelligence |
| Interaksi | Pivot Table dan slicer | Slicer yang memfilter semua visual |

## Catatan teknis

1. **Locale angka.** Pengaturan regional Indonesia membuat `price` terbaca 5890, bukan 58,90. Diperbaiki dengan *Change Type Using Locale* (English - United States) di Power Query.
2. **Date vs Date/Time.** Persen terlambat sempat 8,1% di Power BI dan 6,8% di Excel. Penyebabnya, `order_estimated_delivery_date` hanya berisi tanggal sedangkan tanggal pengiriman punya jam. Setelah kolom diubah ke tipe **Date**, hasilnya sama (6,8%): pesanan yang tiba di hari estimasi dihitung tepat waktu.
3. **Arah filter.** Measure pesanan dihitung dari sisi `items` (bukan `COUNTROWS(orders)`), supaya angkanya ikut berubah saat difilter berdasarkan kategori produk.
4. **Filter delivered.** `orders` difilter ke status delivered, lalu `items` disamakan lewat *Merge Queries* (Inner join) agar totalnya konsisten.

## Keterbatasan

- Data 2016 sangat sedikit (Nov 2016 tidak punya pesanan delivered), sehingga persen MoM di awal periode ekstrem. Chart persen terlambat dibatasi ke 2017-2018.
- Definisi terlambat: tanggal pengiriman ke pelanggan lebih lambat dari tanggal estimasi.
- Dashboard bersifat deskriptif, belum menganalisis penyebab keterlambatan.

## Isi repo

- `olist-dashboard.pbix`: file Power BI (buka dengan Power BI Desktop, Windows)
- `dashboard.png`: tangkapan layar dashboard
- `README.md`

## Tools

Power BI Desktop, Power Query, DAX.
