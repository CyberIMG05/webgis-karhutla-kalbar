# SDSS Pemodelan Bahaya & Dampak Asap 💨 | Provinsi Kalimantan Barat

**Spatial Decision Support System (SDSS)** berbasis WebGIS untuk pemantauan kejadian kebakaran hutan dan lahan (karhutla), pemodelan dispersi polutan PM<sub>2.5</sub> (HYSPLIT), dinamika meteorologi angin & curah hujan, atribusi asap lintas batas, serta analisis risiko dan paparan terhadap penduduk maupun fasilitas vital di Provinsi Kalimantan Barat (periode kajian **1 Agustus – 31 Oktober 2026**, `92` hari harian).

Dikembangkan oleh **Kelompok 5 — Mata Kuliah GD4103 Sistem Informasi Geografis (ITB)**.

🌐 **Live Demo:** [https://cyberimg05.github.io/webgis-karhutla-kalbar/](https://cyberimg05.github.io/webgis-karhutla-kalbar/)

---

## Fitur Utama

1. **Integrasi Data Spasial & Meteorologi Multi-Sumber**
   - **Sebaran PM<sub>2.5</sub> Harian, Grid Kontinu `0,05°` & Lintas Batas (HYSPLIT):** Poligon zona ISPU harian (`asap_pm25_harian_ispu.geojson`) untuk visualisasi peta (`Baik`, `Sedang`, `Tidak Sehat`, `Sangat Tidak Sehat`, `Berbahaya`), dipadukan dengan grid kontinu `0,05°` terindeks (`PM25_HYSPLIT_Kalbar_2026_Indexed.json`) untuk agregasi unik per Kabupaten/Kota (`mean`, `max`, sel melebihi ambang), lookup piksel O(1), serta pemisahan kontribusi asap internal Kalbar (`pm25_kalbar_harian.tif`) vs total seluruh sumber (`pm25_harian.tif`) pada 14 Kab/Kota dan 6 titik reseptor (termasuk Kuching, Sarawak).
   - **Medan Angin Reanalisis ERA5 (Darat + Laut + Buffer):** Grid `0,25°` (`106,0°–117,0° BT`, `-5,5°–4,5° LS`) dalam format terindeks (`ERA5_Wind_UV_Kalbar_Buffer_2026_Indexed.json`) dengan animasi *streamlines* kanvas, *outline* batas domain ERA5, serta telemetri arah dan kecepatan rata-rata khusus daratan Kalimantan Barat (`km/jam` & `m/s`).
   - **Curah Hujan Harian Gabungan (CHIRPS + ERA5-Land):** Data curah hujan harian `1 Agt – 30 Sep 2026` dari **UCSB CHIRPS Daily** (`0,05°`) yang dilanjutkan `1–31 Okt 2026` menggunakan **ECMWF ERA5-Land** (`0,1°`), tersaji dalam format JSON terindeks (`Curah_Hujan_Kalbar_2026_Indexed.json`, `196` titik daratan `0,25°`) dengan agregasi otomatis per Kabupaten/Kota dan dukungan *fallback* CSV (`CHIRPS_Curah_Hujan_Kalbar_2026_WebGIS.csv`).
   - **Titik Api & FRP (VIIRS 375 m):** Data terindeks `Hotspot_VIIRS_Kalbar_2026_Indexed.json` (gabungan sensor NOAA-20, NOAA-21, dan Suomi-NPP) dengan *fallback* otomatis ke 3 berkas GeoJSON (`hotspot_viirs_*.geojson`), tersaring mengikuti tanggal aktif pada *time-slider*.
   - **Lintasan Partikel HYSPLIT Harian (`92` Hari Penuh) & Estimasi Vektor Angin:** Menggunakan hirarki **Trajektori HYSPLIT Aktual Harian** (`trajektori_hysplit_harian.geojson`, `825` lintasan untuk `1 Agt – 31 Okt 2026`) → **Trajektori HYSPLIT Aktual Mingguan** (`trajektori_hysplit_mingguan.geojson`) pada tiga lapisan ketinggian (`20 m AGL`/permukaan, `500 m`, dan `1.000 m`) dari klaster FRP tertinggi → **Estimasi Vektor Angin** (*fallback* ERA5 / simulasi manual) dengan pembedaan label aktual vs estimasi pada legenda & popup.
   - **Area Terbakar (*Burned Area*) & Lahan Gambut (KHG):** Poligon bekas area terbakar NASA MODIS MCD64A1 v061 (`burned_area_modis_mcd64a1.geojson`, `926,85 km²`) dan Kesatuan Hidrologis Gambut (`khg_gambut_kalbar.geojson`, `178` poligon) yang luasnya terpotong otomatis per batas Kab/Kota (`turf.intersect`) saat difilter.
   - **Batas Administrasi & Populasi BPS:** Batas administrasi 14 Kabupaten/Kota (`Batas_KabKota_KalimantanBarat.geojson`, total luas poligon `147.018,06 km²`) lengkap dengan jumlah penduduk (`JML_PDDK` = `5.766.030 jiwa`) dan kepadatan (`KEPADATAN`).
   - **Infrastruktur, Objek Vital & Jaringan Jalan Utama (HOTOSM):** Pemetaan terpisah untuk **Fasilitas Kesehatan**, **Fasilitas Pendidikan**, **Bandara & Helipad** (titik, poligon area, dan garis landasan pacu), **Pelabuhan & Dermaga** (`layer_dampak/seaports_kalbar.geojson`), serta **Jaringan Jalan Utama** (`layer_dampak/roads_kalbar_utama.geojson` — `3.776` segmen / `8.469,4 km` teroptimasi dari `140.116` ruas mencakup kelas `trunk`, `primary`, `secondary`, `tertiary` beserta penghubungnya).
   - **Data Pembanding Satelit & Reanalisis:** Layer pembanding `CAMS PM2.5 (Agt–Okt)`, seri mingguan `MERRA-2 PM2.5 (Mingguan)`, dan `MODIS AOD (Mingguan)`.

2. **Filter Wilayah Administrasi Terpadu & *ROI Spotlight Mask***
   - Pemilihan per Kabupaten/Kota (14 wilayah) otomatis mengarahkan tampilan peta (*fly-to bounds*), menyorot batas administrasi terpilih, mengaktifkan *ROI Spotlight Mask* (penggelapan area di luar fokus), serta menyaring seluruh layer, telemetri curah hujan, dan statistik secara *real-time*.

3. **Kontrol Layer Terstruktur, Performa Halus & Mode Hemat Daya**
   - Pengelompokan *dropdown accordion* (*Fasilitas & Objek Vital* `0/5`, *Gambut, Trajektori & Batas* `0/5`, dan *Data Pembanding Satelit* `0/3`) dengan *lazy Canvas rendering*, **Legenda Peta Dinamis** (termasuk hierarki garis kelas jalan), *Welcome Modal* berbasis progres pemuatan dataset, tombol **Mode Hemat Daya**, dan **Fokus Peta**.

4. **Time-Slider Temporal Dua Tingkat, Kecepatan Putar & Pintasan Keyboard**
   - **Mode Harian (`1 Agt – 31 Okt`):** Memantau dinamika musiman 92 hari, dilengkapi tombol langkah harian (`‹` / `›`), *Play/Pause*, pilihan kecepatan putar (`0.5x`, `1x`, `2x`), serta pintasan keyboard (`←`, `→`, `Space`).
   - **Mode Episode Puncak (`26 Agt – 3 Sep`):** Fokus harian pada episode puncak kabut asap akhir Agustus – awal September 2026.

5. **Kalkulator Paparan *On-The-Fly*, Grafik Tren 3 Bulan & Top 5 Wilayah Terdampak**
   - Menghitung luas zona asap yang dipotong ketat ke dalam batas 14 Kab/Kota Kalbar (`≤ 147.018,06 km²`) melebihi ambang bahaya PM<sub>2.5</sub> (default `55 µg/m³`), estimasi populasi terpapar berbasis *areal-weighted overlay* per 5 kategori ISPU, jumlah sekolah, faskes, bandara/helipad, pelabuhan/dermaga, dan panjang **Jaringan Jalan Utama (`km` & ruas)** terdampak, serta peringkat otomatis **Top 5 Wilayah Terdampak**.
   - **Modal Grafik Tren Harian (3 Bulan / 92 Hari):** Menampilkan 4 ringkasan puncak dan 8 grafik deret waktu interaktif (Luas Terpapar, Warga, Sekolah, Faskes, Bandara, Pelabuhan, Jalan Utama `km`, dan Titik Api VIIRS) lengkap dengan kalkulasi bertahap (*chunked*) dan cache.

6. **Indeks Risiko Bencana (BNPB / IPCC) & Skenario Mitigasi (*What-If*)**
   - Menghitung skor risiko ternormalisasi (`0,00 – 1,00`) dari perkalian komponen **Bahaya (*H*)** dan **Kerentanan & Keterpaparan (*V&E*)** (struktur mengacu Perka BNPB No. 2/2012 & IPCC, ambang PM<sub>2.5</sub> mengacu ISPU Permen LHK P.14/2020 & BMKG, serta bobot/kelas skor dikalibrasi melalui *expert judgment* tim).
   - Simulasi *what-if* reduksi emisi hotspot (`0% – 80%`) serta *override* arah dan kecepatan angin manual (translasi skematis *plume* yang terintegrasi hingga kalkulasi tren 3 bulan dan ekspor CSV).

7. **Atribusi Lintas Batas, Perbandingan Pembanding, Aksi BPBD & Ekspor Laporan**
   - **Analisis Kontribusi Asap Lintas Batas:** Membandingkan porsi asap sumber internal Kalbar vs transpor masuk dari luar Kalbar pada 14 Kab/Kota serta 6 titik reseptor (`Kuching`, `Pontianak`, `Singkawang`, `Ketapang`, `Sintang`, `Putussibau`).
   - **Perbandingan Kuantitatif Model vs Pembanding:** Menghitung metrik *N*, Korelasi Pearson (*r*), R², *Bias* (ME), dan RMSE terhadap MERRA-2, MODIS AOD, dan CAMS lengkap dengan **Scatter Plot 1:1 (`y = x`)**.
   - **Instrumen Aksi BPBD & Dinkes Dinamis:** Menyusun rekomendasi penanganan otomatis (BDR sekolah, masker N95/KF94, faskes, navigasi udara, pelayaran/sungai, transportasi darat jalan utama, serta patroli hotspot) disertai tombol **Salin Briefing Cepat**.
   - **Panel Statistik, Ekspor CSV & Cetak Laporan A4 Portrait:** Menyajikan 4 grafik Chart.js, **5 tabel ringkasan**, unduh **CSV** (`15` baris: Provinsi + 14 Kab/Kota, `68` kolom), serta cetak laporan **A4 Portrait** lengkap (Halaman Cover, Ringkasan Eksekutif visual SVG, tangkapan layar peta terverifikasi, dan **Bagian 1–8B**).

---

## Teknologi yang Digunakan

- **Arsitektur:** *Single-file* WebGIS (HTML5, CSS3, Vanilla JavaScript ES6+)
- **Peta Interaktif:** [Leaflet.js v1.9.4](https://leafletjs.com/) (`preferCanvas: true` + *custom Canvas wind streamlines*)
- **Analisis Geospasial Client-Side:** [Turf.js v6](https://turfjs.org/) (indeks grid spasial `0,25°`, irisan poligon BPS/KHG/MODIS, *exposure duration grid* `0,05°`, dan *Uint16Array* lookup grid kontinu `0,05°`)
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
    ├── PM25_HYSPLIT_Kalbar_2026_Indexed.json          # Grid kontinu 0,05°, Kab/Kota & atribusi lintas batas (92 hari)
    ├── burned_area_modis_mcd64a1.geojson              # Poligon area terbakar MODIS MCD64A1 (Agt–Sep 2026)
    ├── khg_gambut_kalbar.geojson                      # Poligon Kesatuan Hidrologis Gambut (KHG)
    ├── ERA5_Wind_UV_Kalbar_Buffer_2026_Indexed.json   # Grid angin ERA5 darat+laut+buffer terindeks
    ├── Curah_Hujan_Kalbar_2026_Indexed.json           # Curah hujan harian terindeks (CHIRPS + ERA5-Land)
    ├── CHIRPS_Curah_Hujan_Kalbar_2026_WebGIS.csv      # Dataset CSV curah hujan harian (fallback)
    ├── trajektori_hysplit_harian.geojson              # Lintasan partikel NOAA HYSPLIT harian (92 hari, 825 fitur)
    ├── trajektori_hysplit_mingguan.geojson            # Lintasan partikel NOAA HYSPLIT mingguan (fallback)
    ├── hotspot/                                       # Data titik api VIIRS 375 m (1 Agt – 31 Okt 2026)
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
    │   ├── roads_kalbar_utama.geojson                 # Jaringan jalan utama (trunk–tertiary, 3.776 segmen)
    │   └── seaports_kalbar.geojson                    # Layer pelabuhan & dermaga Kalbar (55 fitur)
    ├── merra2_mingguan/                               # Data pembanding NASA MERRA-2 PM2.5 mingguan
    │   └── MERRA2_PM25_<periode>.geojson
    └── MODIS_mingguan/                                # Data pembanding NASA MODIS AOD 550 nm mingguan
        └── MODIS_AOD_<periode>.geojson
```
