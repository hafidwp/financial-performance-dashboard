# Financial & Sales Performance Dashboard (Power BI)

## 📌 Project Overview
Dashboard ini dibuat untuk membantu tim eksekutif dan manajemen dalam memantau pergerakan keuntungan (*Profit*), volume penjualan (*Units Sold*), serta memetakan kontribusi performa produk di berbagai negara dan segmen pasar secara real-time. 

Dengan visualisasi yang interaktif, stakeholders dapat dengan cepat mengambil keputusan strategis berbasis data terkait produk mana yang paling menguntungkan dan pasar mana yang perlu dioptimalkan.

---

## 📊 Dashboard Preview
![Financial Dashboard](Dashboard_Financial.png)

---

## 🛠️ Data Preparation & Cleaning (Power Query)
Sebelum melakukan visualisasi, proses *Data Profiling* dan *Cleaning* dilakukan menggunakan **Power Query** untuk memastikan integritas data:
* **Data Quality Check:** Menggunakan fitur *Column Quality* untuk memastikan kebersihan data (100% Valid, 0% Error, 0% Empty).
* **Data Type Adjustment:** Mengubah tipe data pada kolom finansial (*Sales, Profit, COGS*) menjadi format *Currency ($)* untuk menjaga konsistensi standar pelaporan keuangan.
* **Date Hierarchy Setup:** Mengonfigurasi kolom *Date* agar terstruktur berdasarkan hierarki waktu (Tahun & Bulan) guna mempermudah analisis tren.

---

## 💡 Key Business Insights
Berdasarkan analisis data pada dashboard, berikut adalah beberapa temuan penting (*Key Insights*):
1. **Top Profit Contributor:** Prancis (*France*) memimpin sebagai negara penyumbang keuntungan terbesar bagi perusahaan dengan total profit mencapai **$3.8M**, disusul erat oleh Jerman.
2. **Dominant Market Segment:** Segmen *Government* (Pemerintah) menjadi pasar yang paling masif menghasilkan profit bagi bisnis dengan total **$11.4M**, jauh mengungguli segmen ritel atau *Enterprise*.
3. **Seasonality & Trends:** Terjadi lonjakan profit yang sangat signifikan pada bulan **Oktober**, namun diikuti oleh penurunan tajam pada bulan **November**. Hal ini mengindikasikan adanya tren musiman (*seasonality*) yang memerlukan strategi pemasaran khusus di akhir tahun.

---

## 🚀 Features & Interactivity
* **Executive KPI Cards:** Menampilkan metrik makro instan (*Total Sales, Total Units Sold, Total Profit*).
* **Global Slicer / Filter:** Pengguna dapat menyaring seluruh data dashboard berdasarkan *Segment* pasar secara dinamis dengan satu klik.
* **Cross-Filtering:** Mengklik elemen pada satu grafik (misal: negara tertentu) akan otomatis menyaring dan mengupdate grafik lainnya secara *real-time*.

---

## 📂 File Structure
* `Financial_Performance_Dashboard.pbix` : File project utama Power BI.
* `dashboard_screenshot.png` : Gambar pratinjau dashboard untuk dokumentasi.

---
📫 **Connect with Me:**
* **LinkedIn:** https://www.linkedin.com/in/mochammad-hafidh/
* **Email:** hafifh790@gmail.com
