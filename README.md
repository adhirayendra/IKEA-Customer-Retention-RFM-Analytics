# 📊 Customer Retention & RFM Analytics: Diagnosing 50.86% Churn & Revenue Concentration

![Tools](https://img.shields.io/badge/Tools-SQL%20%7C%20Power%20BI%20%7C%20Python-blue)
![Focus](https://img.shields.io/badge/Focus-IKEA%20Customer%20Retention%20%26%20RFM%20Analytics-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 📌 Project Overview
Analisis ini mengevaluasi perilaku belanja dan tingkat retensi pada dataset ritel internasional periode **2009–2011**, yang mencakup **5.881 pelanggan aktif** dengan total pendapatan kumulatif sebesar **$17,69 juta** (rata-rata nilai pelanggan **$3.007**).

Meskipun pendapatan perusahaan tergolong solid, tingkat kehilangan pelanggan (*churn rate*) mencapai angka kritis sebesar **50,86%**—yang berarti lebih dari separuh pelanggan tidak kembali berbelanja. Proyek ini bertujuan mengintegrasikan serta membersihkan data transaksi menggunakan **SQL**, melakukan pemodelan segmentasi perilaku pelanggan menggunakan **Python (RFM Analysis)**, dan membangun dashboard pemantauan interaktif 2 halaman menggunakan **Power BI**.

> **Disclaimer:** Dataset yang digunakan merupakan data publik transaksi ritel untuk keperluan studi kasus dan portofolio analisis data. Tema visual bergaya IKEA diterapkan semata-mata untuk inspirasi desain UI/UX dashboard.

---

## 🎯 Key Business Questions
1. **High-Value Customers:** Siapa saja pelanggan paling berharga, dan seberapa besar kontribusi pendapatan aktual yang mereka berikan bagi bisnis?
2. **Churn Vulnerability:** Segmen pelanggan mana saja yang sudah tidak aktif dan memiliki risiko berhenti berbelanja tertinggi?
3. **Temporal Trends:** Bagaimana tren nilai pelanggan dan tingkat retensi bergerak dari waktu ke waktu, baik secara bulanan, kuartalan, maupun tahunan?
4. **Geographic Disparities:** Bagaimana perbedaan nilai belanja dan risiko *churn* di berbagai pasar geografis yang dilayani?
5. **Actionable Strategy:** Tindakan konkret apa yang harus diambil bisnis untuk setiap segmen pelanggan yang telah diidentifikasi?

---

## 🗂️ Data Architecture & Methodology
Analisis dilakukan melalui alur pemrosesan data terstruktur (*end-to-end pipeline*):

* **Data Integration & Cleaning (`SQL`):** Menggabungkan tabel transaksi multi-tahun (`2009–2010` dan `2010–2011`) menggunakan `UNION ALL`, standardisasi tipe tanggal/harga dengan `TRY_CONVERT`, serta penghapusan data duplikat menggunakan `ROW_NUMBER()`.
* **RFM Modeling & Churn Flagging (`Python`):** Menghitung skor kuantil (skala `1–5`) berdasarkan **Recency** (hari sejak transaksi terakhir terhadap tanggal patokan `2011-12-10`), **Frequency** (jumlah *invoice* unik), dan **Monetary** (total nilai belanja).
* **Interactive Visualization (`Power BI`):** Pemodelan measure DAX (`Total Customers`, `Total Revenue`, `Churned %`, `Avg Customer Value`) yang dilengkapi *Bookmark Navigator* dan slicer lintas halaman.

**Aturan Analitis Utama:**
* Perhitungan pendapatan dan pemodelan RFM hanya menyertakan transaksi valid (`customer_id` tidak kosong dan `quantity > 0`), mengecualikan transaksi batal/retur.
* Pelanggan diklasifikasikan ke dalam **6 segmen perilaku**: *Champions, Loyal, At Risk, New, Needs Attention,* dan *Lost*.
* Status **`IsChurned`** ditetapkan bagi pelanggan yang tidak melakukan transaksi lebih dari **90 hari** dari tanggal snapshot terakhir.

---

## 🔍 Key Analytical Findings

### 1. Konsentrasi Pendapatan Pareto pada Segmen Champions (66,9%)
* Hanya dari **1.291 pelanggan** (~22% dari total basis pelanggan), segmen **Champions** menyumbang **$11,84 juta** atau hampir **67%** dari total pendapatan perusahaan (`Avg R: 4,71`, `Avg F: 4,88`).
* Segmen **Loyal** menjadi penopang utama kedua dengan **1.416 pelanggan** yang menghasilkan **$2,70 juta** (~15,3% kontribusi pendapatan).

### 2. Tingginya Pendapatan Berisiko pada Segmen *At Risk* (100% Churned)
* Segmen **At Risk** (**821 pelanggan | $1,59 juta**) menunjukkan tingkat **churn 100%** dengan skor *Recency* sangat rendah (`1,72`), meskipun secara historis memiliki frekuensi belanja tinggi (`Avg F: 3,92`). Kelompok ini merupakan aset pendapatan yang paling mendesak untuk diselamatkan.
* Segmen **Needs Attention** (**387 pelanggan | $0,20 juta**) terbelah hampir seimbang antara pelanggan aktif (**187**) dan *churn* (**200**), sedangkan **Lost** menyumbang jumlah kepala terbesar (**1.524 pelanggan**) dengan nilai kontribusi rendah (**$0,65 juta**).

### 3. Penurunan Tajam Akhir Tahun & Lonjakan Churn di Bulan Desember
* Pendapatan dan jumlah pelanggan aktif memuncak pada **Oktober–November** (di mana tingkat *churn* bulanan membaik hingga **23,41%**), lalu anjlok tajam pada bulan **Desember**.
* Penurunan omzet akhir tahun ini berkorelasi langsung dengan lonjakan tingkat *churn* bulanan ke angka **32,62% di Desember** dan berlanjut pada kuartal pertama (**42,06% di Maret**). Secara tahunan, angka *churn* sempat memuncak di **56,30% (2010)** sebelum membaik signifikan ke **31,52% (2011)**.

### 4. Disparitas Pasar Geografis: Volume UK vs. Retensi Eropa
* **United Kingdom** mendominasi skala pasar dengan **1.163 pelanggan** dan total pendapatan **$14,29 juta** (~80,8% pangsa pendapatan), tetapi memiliki skor keterbaruan belanja yang moderat (`Avg R: 3,00`) sehingga rentan terhadap risiko *churn*.
* **EIRE (Irlandia)** mencatatkan rata-rata nilai per pelanggan tertinggi (**~$131 ribu/pelanggan**), jauh melampaui **Singapore ($21,2 ribu)** dan **Netherlands ($20,1 ribu)**—mengindikasikan karakter pembeli grosir/B2B bernilai besar.
* Pasar Eropa daratan seperti **France** (`Avg R: 4,40`, `Avg F: 4,57`) dan **Germany** (`Avg R: 4,10`, `Avg F: 4,29`) menunjukkan loyalitas transaksi berulang yang jauh lebih sehat dibanding UK.

---

## 💡 Strategic Recommendations
* **Kampanye *Win-Back* Terpersonalisasi (`At Risk`):** Luncurkan penawaran voucher berbatas waktu berdasarkan riwayat kategori produk favorit bagi 821 pelanggan *At Risk*. Memulihkan 15%–20% dari segmen ini berpotensi mengembalikan **$240K–$320K** pendapatan.
* **Program Loyalitas VIP Non-Diskon (`Champions` & `Loyal`):** Hentikan pemberian diskon massal yang menggerus margin; alihkan ke akses awal produk baru, poin loyalitas, dan insentif *referral* untuk menjaga **>82% total pendapatan ($14,54M)**.
* **Otomasi Retensi Pasca-Desember & 30 Hari Pertama (`New` & `Needs Attention`):** Terapkan insentif pembelian kedua otomatis dalam 30 hari setelah transaksi perdana serta kampanye reaktivasi Q1 untuk meredam lonjakan *churn* periode Desember–Maret.
* **Manajemen Akun B2B & Replikasi Strategi Eropa (`EIRE` & `UK`):** Sediakan dukungan akun khusus (*dedicated account support*) untuk pelanggan bernilai tinggi di EIRE dan terapkan strategi retensi pasar Prancis/Jerman untuk mendongkrak frekuensi belanja ulang di pasar utama UK.

---

## 🖥️ Power BI Dashboard Preview
Dashboard interaktif terdiri dari **2 halaman utama** dengan navigasi filter dinamis (*Month, Quarter, Year, Country, Segment, IsChurned*):

* **Business Overview:** Ringkasan KPI utama (*Total Customers, Total Revenue, Churned %, Avg Customer Value*), kontribusi & retensi per segmen, serta tren bulanan, kuartalan, dan tahunan dengan tombol *switcher* `Revenue | Customer`.
* **RFM Analysis:** Kartu skor RFM (*Avg R, F, M Scores*) per segmen maupun per negara (*switcher* `Segment | Country`), peringkat 5 negara dengan rata-rata nilai pelanggan tertinggi, serta grafik tren persentase *churn* lintas periode.

---

## 🔗 Project Links & Contact
* 📊 **Interactive Power BI Dashboard:** [klik disini](https://drive.google.com/file/d/1EDQ6u0SvOi2G95R8MI7DQRO8H_uEGFZx/view?usp=drive_link)
* 💻 **SQL & Python Analytical Scripts:** [klik disini](https://drive.google.com/drive/folders/1ysa5wEobmQowWugya_QQP25yUxLeUcLk?usp=drive_link)
* 📑 **Presentation Slide Deck (PDF):** [klik disini](https://docs.google.com/presentation/d/1pH0OQ_iCmDZ0uafetTfd3XMm_oV7ujF7/edit?usp=drive_link&ouid=113963515543284728138&rtpof=true&sd=true)
* 💼 **LinkedIn:** [klik disini](https://www.linkedin.com/in/adhirayendra/)
