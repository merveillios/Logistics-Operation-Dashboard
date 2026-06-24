# Logistics Operation Dashboard

![Logistics Dashboard](dashboard.png)

## Deskripsi Proyek

Proyek ini berfokus pada pembuatan dashboard interaktif menggunakan Microsoft Power BI untuk menganalisis kinerja operasional logistik berdasarkan dataset Logistics Operations. Tujuan utama proyek ini adalah menghasilkan insight yang dapat membantu pengambilan keputusan terkait performa pengiriman, tingkat keterlambatan, utilisasi armada, dan aktivitas logistik melalui pendekatan analisis deskriptif.

## Tujuan Proyek

- Menganalisis performa pengiriman berdasarkan status shipment.
- Mengukur tingkat pengiriman tepat waktu dan keterlambatan.
- Mengidentifikasi lokasi dengan volume pengiriman tertinggi.
- Mengevaluasi tingkat utilisasi armada.
- Menganalisis penyebab utama keterlambatan pengiriman.

## Visualisasi yang Digunakan

- KPI Cards – Total Shipments, On-Time Delivery Rate, Delayed Shipments Rate, Transaction Amount, dan Fleet Utilization.
- Line Chart – Analisis tren status pengiriman.
- Bar Chart – Top Locations berdasarkan volume pengiriman.
- Line Chart – Fleet Utilization berdasarkan Truck.
- Doughnut Chart – Distribusi penyebab keterlambatan pengiriman.
- Slicer – Filter berdasarkan Location, Truck, dan Year-Month.

## Dataset yang Digunakan

Dataset Logistics Operations yang berisi informasi terkait:

- Pengiriman (Shipment)
- Armada (Truck)
- Utilisasi Armada
- Lokasi
- Nilai Transaksi
- Keterlambatan Pengiriman
- Penyebab Keterlambatan

## Pertanyaan Bisnis

### Shipment
- Berapa persentase pengiriman tepat waktu dan terlambat?
- Bagaimana tren status pengiriman selama periode analisis?

### Fleet
- Truck mana yang memiliki utilisasi tertinggi?
- Apakah terdapat armada yang kurang optimal digunakan?

### Delay
- Apa penyebab utama keterlambatan pengiriman?
- Faktor apa yang paling memengaruhi keterlambatan?

### Location
- Kota mana yang memiliki volume pengiriman tertinggi?
- Wilayah mana yang menjadi pusat aktivitas logistik?

## Tools yang Digunakan

- Microsoft Power BI – Power Query, Data Modeling, DAX, dan Dashboard Development.
- GitHub – Dokumentasi dan publikasi proyek.

## Insight Utama

- Total 1.000 shipment berhasil diproses selama periode analisis.
- Tingkat Delayed Shipments (56,6%) lebih tinggi dibandingkan On-Time Delivery (43,4%).
- Total nilai transaksi mencapai $299.055.
- Fleet Utilization berada pada kisaran 80%, menunjukkan pemanfaatan armada yang cukup baik.
- El Paso, Dallas, Columbus, Nashville, dan Phoenix menjadi lokasi dengan volume pengiriman tertinggi.
- Weather, Traffic, dan Mechanical Failure merupakan penyebab utama keterlambatan pengiriman.