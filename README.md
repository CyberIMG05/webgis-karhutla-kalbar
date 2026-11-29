# SDSS Pemodelan Bahaya & Dampak Asap 💨 | Provinsi Kalimantan Barat

**Spatial Decision Support System (SDSS)** berbasis WebGIS untuk pemantauan kejadian kebakaran hutan dan lahan (karhutla), pemodelan dispersi polutan PM<sub>2.5</sub> (HYSPLIT), dinamika meteorologi angin & curah hujan, serta analisis risiko dan paparan terhadap penduduk maupun fasilitas vital di Provinsi Kalimantan Barat (periode kajian **1 Agustus – 31 Oktober 2026**, `92` hari harian).

Dikembangkan oleh **Kelompok 5 — Mata Kuliah GD4103 Sistem Informasi Geografis (ITB)**.

🌐 **Live Demo:** [https://cyberimg05.github.io/webgis-karhutla-kalbar/](https://cyberimg05.github.io/webgis-karhutla-kalbar/)

---

## Fitur Utama

1. **Integrasi Data Spasial & Meteorologi Multi-Sumber**
   - **Sebaran PM<sub>2.5</sub> Harian & Grid Kontinu `0,05°` (HYSPLIT):** Poligon zona ISPU harian (`asap_pm25_harian_ispu.geojson`) untuk visualisasi peta yang cepat (`Baik`, `Sedang`, `Tidak Sehat`, `Sangat Tidak Sehat`, `Berbahaya`), dipadukan dengan grid kontinu `0,05°` terindeks (`PM25_HYSPLIT_Kalbar_2026_Indexed.json`) untuk perhitungan nilai unik per Kabupaten/Kota (`mean`, `max`, sel melebihi ambang) serta lookup piksel O(1) pada perbandingan kuantitatif model.
   - **Medan Angin Reanalisis ERA5 (Darat + Laut + Buffer):** Grid `0,25°` (`106,0°–117,0° BT`, `-5,5°–4,5° LS`) dalam format terindeks (`ERA5_Wind_UV_Kalbar_Buffer_2026_Indexed.json`) dengan animasi *streamlines* kanvas, *outline* batas domain ERA5, serta telemetri arah dan kecepatan rata-rata khusus daratan Kalimantan Barat (`km/jam` & `m/s`).
   - **Curah Hujan Harian Gabungan (CHIRPS + ERA5-Land):** Data curah hujan harian `1 Agt – 30 Sep 2026` dari **UCSB CHIRPS Daily** (`0,05°`) yang dilanjutkan `1–31 Okt 2026` menggunakan **ECMWF ERA5-Land** (`0,1°`), tersaji dalam format JSON terindeks ringan (`Curah_Hujan_Kalbar_2026_Indexed.json`) dengan agregasi otomatis per Kabupaten/Kota dan dukungan *fallback* CSV (`CHIRPS_Curah_Hujan_Kalbar_2026_WebGIS.csv`).
   - **Titik Api & FRP (VIIRS 375 m):** Data terindeks `Hotspot_VIIRS_Kalbar_2026_Indexed.json` (gabungan sensor NOAA-20, NOAA-21, dan Suomi-NPP) dengan *fallback* otomatis ke 3 berkas GeoJSON (`hotspot_viirs_*.geojson`), tersaring mengikuti tanggal aktif pada *time-slider*.
   - **Lintasan Partikel HYSPLIT & Estimasi Vektor Angin:** Mendukung hirarki **Trajektori HYSPLIT Aktual Harian** (`trajektori_hysplit_harian.geojson`, opsional) → **Trajektori HYSPLIT Aktual Mingguan** (`trajektori_hysplit_mingguan.geojson`) pada tiga ketinggian (`20 m`, `500 m`, dan `1.000 m AMSL`) dari klaster FRP tertinggi → **Estimasi Vektor Angin** (*fallback* ERA5 / simulasi manual) dengan pembedaan label aktual vs estimasi pada legenda & popup.
   - **Area Terbakar (*Burned Area*):** Poligon bekas area terbakar dari produk NASA MODIS MCD64A1 v061 periode **Agustus – September 2026**.
   - **Lahan Gambut (KHG) & Batas Administrasi BPS:** Poligon Kesatuan Hidrologis Gambut (KHG) Kalimantan Barat serta batas administrasi 14 Kabupaten/Kota lengkap dengan data kepadatan (`KEPADATAN`) dan jumlah penduduk (`JML_PDDK`) BPS.
   - **Infrastruktur & Objek Vital (HOTOSM):** Pemetaan terpisah untuk **Fasilitas Kesehatan**, **Fasilitas Pendidikan**, **Bandara & Helipad** (titik, poligon area, dan garis landasan pacu), serta **Pelabuhan & Dermaga** (`layer_dampak/seaports_kalbar.geojson`).
   - **Data Pembanding Satelit & Reanalisis:** Layer pembanding `CAMS PM2.5 (Agt–Okt)`, seri mingguan `MERRA-2 PM2.5 (Mingguan)`, dan `MODIS AOD (Mingguan)`.

2. **Filter Wilayah Administrasi Terpadu & *ROI Spotlight Mask***
   - Pemilihan per Kabupaten/Kota (14 wilayah) otomatis mengarahkan tampilan peta (*fly-to bounds*), menyorot batas administrasi terpilih, mengaktifkan *ROI Spotlight Mask* (penggelapan area di luar fokus), serta menyaring seluruh layer, telemetri curah hujan, dan statistik secara *real-time*.

3. **Kontrol Layer Terstruktur, Performa Halus & Mode Hemat Daya**
   - Pengelompokan *dropdown accordion* (*Fasilitas & Objek Vital*, *Gambut, Trajektori & Batas*, dan *Data Pembanding Satelit*) dengan penghitung layer aktif serta **Legenda Peta Dinamis**.
   - *Welcome Modal* berbasis progres pemuatan dataset inti dengan indikator error & tombol coba ulang, *lazy rendering*, indikator *loading* pada proses spasial/ekspor berat, tombol **Mode Hemat Daya** (menjeda animasi kanvas latar & menampilkan vektor angin statis), serta tombol **Fokus Peta**.

4. **Time-Slider Temporal Dua Tingkat, Kecepatan Putar & Pintasan Keyboard**
   - **Mode Harian (`1 Agt – 31 Okt`):** Memantau dinamika musiman 92 hari, dilengkapi tombol langkah harian (`‹` / `›`), *Play/Pause*, pilihan kecepatan putar (`0.5x`, `1x`, `2x`), serta pintasan keyboard (`←`, `→`, `Space`).
   - **Mode Episode Puncak (`26 Agt – 3 Sep`):** Fokus harian pada episode puncak kabut asap akhir Agustus – awal September 2026.

5. **Kalkulator Paparan *On-The-Fly* & Top 5 Wilayah Terdampak (Turf.js)**
   - Menghitung luas zona yang melampaui ambang batas bahaya PM<sub>2.5</sub> (default `55 µg/m³`), estimasi populasi terpapar berbasis irisan spasial kepadatan penduduk BPS per Kab/Kota, jumlah sekolah, faskes, bandara/helipad, dan pelabuhan/dermaga terdampak, grafik sebaran luas per kategori ISPU, serta peringkat otomatis **Top 5 Wilayah Terdampak** menggunakan nilai rata-rata & maksimum kontinu per wilayah.

6. **Indeks Risiko Bencana (BNPB / IPCC) & Skenario Mitigasi (*What-If*)**
   - Menghitung skor risiko ternormalisasi (`0,00 – 1,00`) dari perkalian komponen **Bahaya (*H*)** dan **Kerentanan & Keterpaparan (*V&E*)**.
   - Simulasi *what-if* reduksi emisi hotspot (`0% – 80%`) serta *override* arah dan kecepatan angin manual (dilengkapi keterangan metodologis sebagai translasi skematis *plume*).

7. **Perbandingan Kuantitatif Model, Instrumen Aksi BPBD/Dinkes & Ekspor Laporan**
   - **Perbandingan Kuantitatif Model vs Pembanding:** Menghitung metrik *N*, Korelasi Pearson (*r*), R², *Bias* (ME), dan RMSE antara keluaran model HYSPLIT terhadap MERRA-2, MODIS AOD, dan CAMS lengkap dengan **Scatter Plot Kesesuaian terhadap Garis Referensi 1:1 (`y = x`)**.
   - **Instrumen Aksi BPBD & Dinkes Dinamis:** Menyusun rekomendasi penanganan otomatis sesuai tingkat bahaya wilayah aktif disertai tombol **Salin Briefing Cepat** ke *clipboard*.
   - **Panel Statistik, Ekspor CSV & Cetak Laporan A4 Portrait:** Menyajikan 4 grafik Chart.js (termasuk tren harian gabungan PM<sub>2.5</sub> Maks, Titik Api VIIRS, dan Curah Hujan serta Scatter Plot 1:1), 4 tabel ringkasan, unduh **CSV** 14 Kab/Kota, serta cetak laporan **A4 Portrait** lengkap (Halaman Cover, Ringkasan Eksekutif visual SVG, verifikasi kelengkapan tile basemap pada tangkapan layar peta, dan Bagian 1–7B).

---

## Teknologi yang Digunakan

- **Arsitektur:** *Single-file* WebGIS (HTML5, CSS3, Vanilla JavaScript ES6+)
- **Peta Interaktif:** [Leaflet.js v1.9.4](https://leafletjs.com/) (`preferCanvas: true` + *custom Canvas wind streamlines*)
- **Analisis Geospasial Client-Side:** [Turf.js v6](https://turfjs.org/) (indeks grid spasial `0,25°`, irisan poligon BPS, *exposure duration grid* `0,05°`, dan *Uint16Array* lookup grid kontinu `0,05°`)
- **Visualisasi Grafik:** [Chart.js v4.4.1](https://www.chartjs.org/)

---

## Struktur Repositori

```text
webgis-karhutla-kalbar/
├── index.html                                         # Aplikasi utama WebGIS (single-file HTML/CSS/JS)
├── README.md                                          # Dokumentasi proyek
├── Batas_KabKota_KalimantanBarat.geojson              # Batas administrasi 14 Kab/Kota Kalbar & data BPS
├── CAMS_PM25.geojson                                  # Data pembanding konsentrasi PM2.5 CAMS (Agt–Okt)
└── data_pjbl/
    ├── asap_pm25_harian_ispu.geojson                  # Poligon zona ISPU harian model HYSPLIT
    ├── PM25_HYSPLIT_Kalbar_2026_Indexed.json          # Grid kontinu 0,05° & ringkasan Kab/Kota PM2.5 HYSPLIT (92 hari)
    ├── burned_area_modis_mcd64a1.geojson              # Poligon area terbakar MODIS MCD64A1 (Agt–Sep 2026)
    ├── khg_gambut_kalbar.geojson                      # Poligon Kesatuan Hidrologis Gambut (KHG)
    ├── ERA5_Wind_UV_Kalbar_Buffer_2026_Indexed.json   # Grid angin ERA5 darat+laut+buffer terindeks
    ├── Curah_Hujan_Kalbar_2026_Indexed.json           # Curah hujan harian terindeks (CHIRPS + ERA5-Land)
    ├── CHIRPS_Curah_Hujan_Kalbar_2026_WebGIS.csv      # Dataset CSV curah hujan harian (fallback)
    ├── trajektori_hysplit_mingguan.geojson            # Lintasan partikel NOAA HYSPLIT mingguan
    ├── trajektori_hysplit_harian.geojson              # Lintasan partikel NOAA HYSPLIT harian (opsional)
    ├── hotspot/                                       # Data titik api VIIRS 375 m (1 Agt – 30 Okt 2026)
    │   ├── Hotspot_VIIRS_Kalbar_2026_Indexed.json     # Dataset titik api VIIRS terindeks (utama)
    │   ├── hotspot_viirs_noaa20.geojson               # Fallback GeoJSON NOAA-20
    │   ├── hotspot_viirs_noaa21.geojson               # Fallback GeoJSON NOAA-21
    │   └── hotspot_viirs_snpp.geojson                 # Fallback GeoJSON Suomi-NPP
    ├── layer_dampak/                                  # Infrastruktur & objek vital (HOTOSM)
    │   ├── airport_point.geojson
    │   ├── airport_polygon.geojson
    │   ├── airport_polyline.geojson
    │   ├── education_point.geojson
    │   ├── education_polygon.geojson
    │   ├── health_point.geojson
    │   ├── health_polygon.geojson
    │   └── seaports_kalbar.geojson                    # Layer pelabuhan & dermaga Kalbar
    ├── merra2_mingguan/                               # Data pembanding NASA MERRA-2 PM2.5 mingguan
    │   └── MERRA2_PM25_<periode>.geojson
    └── MODIS_mingguan/                                # Data pembanding NASA MODIS AOD 550 nm mingguan
        └── MODIS_AOD_<periode>.geojson
```
