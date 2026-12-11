# Cheatsheet & Materi Lengkap Ujian Praktek WebGIS (Leaflet.js)

> **Target Ujian:** Membuat **SATU file HTML** menggunakan **text editor saja**, **tanpa internet**, **tanpa catatan**, dan **tanpa AI** untuk menampilkan **WebGIS Leaflet.js** berisi **Basemap**, **Titik (Point)**, dan **Poligon (Polygon)** dari data yang diberikan.
>
> Disusun berdasarkan seluruh materi praktikum SIG (Pertemuan 3: XYZ Tiles & Leaflet, Pertemuan 4: GeoJSON, Pertemuan 5: Leaflet.js & GeoJSON Interaktif, Pertemuan 7: Poligon Choropleth & Legenda, serta Pertemuan 10–11: GeoServer WMS).

---

## Daftar Isi

1. [Peta Hafalan Cepat (Urutan 6 Langkah Wajib)](#1-peta-hafalan-cepat-urutan-6-langkah-wajib)
2. [Struktur 1 File HTML & Import Leaflet (Offline vs Online)](#2-struktur-1-file-html--import-leaflet-offline-vs-online)
3. [Inisialisasi Peta & Pembatasan Wilayah (Zoom & MaxBounds)](#3-inisialisasi-peta--pembatasan-wilayah-zoom--maxbounds)
4. [Basemap (`L.tileLayer` — Online, Offline XYZ Tiles, Multiple Basemap, WMS)](#4-basemap-ltilelayer--online-offline-xyz-tiles-multiple-basemap-wms)
5. [Menampilkan Titik / Point (`L.marker`, `L.circleMarker`, `L.circle`, `L.divIcon`)](#5-menampilkan-titik--point-lmarker-lcirclemarker-lcircle-ldivicon)
6. [Menampilkan Poligon & Garis (`L.polygon`, `L.polyline`, `L.rectangle`)](#6-menampilkan-poligon--garis-lpolygon-lpolyline-lrectangle)
7. [6 Parameter Styling Wajib Hafal (Materi Pertemuan 5)](#7-6-parameter-styling-wajib-hafal-materi-pertemuan-5)
8. [Memuat Data GeoJSON (`L.geoJSON`) — Titik, Poligon, & Choropleth](#8-memuat-data-geojson-lgeojson--titik-poligon--choropleth)
9. [Popup, Tooltip, Event Hover/Click, & Navigasi Kamera](#9-popup-tooltip-event-hoverclick--navigasi-kamera)
10. [Kontrol Peta: Layer Switcher, Skala, & Legenda Custom](#10-kontrol-peta-layer-switcher-skala--legenda-custom)
11. [3 Template Lengkap 1 File HTML Siap Ketik dari Nol](#11-3-template-lengkap-1-file-html-siap-ketik-dari-nol)
    - [Template A — Minimalis & Cepat (Koordinat Manual / Array)](#template-a--minimalis--cepat-koordinat-manual--array)
    - [Template B — GeoJSON Eksternal via `fetch()` (Titik + Poligon Choropleth)](#template-b--geojson-eksternal-via-fetch-titik--poligon-choropleth)
    - [Template C — GeoJSON Inline (100% Aman Offline Tanpa CORS Error)](#template-c--geojson-inline-100-aman-offline-tanpa-cors-error)
12. [Kamus Case-Sensitivity & Jebakan Maut Saat Ujian](#12-kamus-case-sensitivity--jebakan-maut-saat-ujian)
13. [Latihan Drill 15 Menit Sebelum Ujian](#13-latihan-drill-15-menit-sebelum-ujian)

---

## 1. Peta Hafalan Cepat (Urutan 6 Langkah Wajib)

Formula WebGIS dari Modul Pertemuan 5:
> **WebGIS App = Basemap + Operational Layers (Titik & Poligon) + Interactive Tools (Popup, Kontrol Layer, Legenda)**

Saat membuka file kosong `index.html` di text editor, cukup ingat **6 blok berurutan ini**:

1. **Head (`<link>` CSS Leaflet + `<style>` `#map { height: 100vh; }`)**
2. **Body (`<div id="map"></div>` + `<script>` JS Leaflet)**
3. **Inisialisasi Map:** `var map = L.map('map').setView([lat, lng], zoom);`
4. **Basemap:** `L.tileLayer('URL_TILE', { ... }).addTo(map);`
5. **Layer Data (Poligon dulu, baru Titik agar titik tidak ketutupan!):**
   - Manual: `L.polygon([...], { style }).bindPopup(...).addTo(map)` & `L.marker([lat, lng]).bindPopup(...).addTo(map)` / `L.circleMarker(...)`
   - GeoJSON: `L.geoJSON(data, { style, pointToLayer, onEachFeature }).addTo(map)`
6. **Kontrol Tambahan:** `L.control.layers(baseMaps, overlayMaps).addTo(map)`, `L.control.scale({ imperial: false }).addTo(map)`, dan Legenda (`L.control`).

---

## 2. Struktur 1 File HTML & Import Leaflet (Offline vs Online)

Karena ujian **SATU file HTML**, taruh CSS di dalam `<style>...</style>` dan JavaScript di dalam `<script>...</script>` tepat sebelum `</body>`.

### A. Cara Import Leaflet.js

Cek dulu folder data ujian dari asdos:

**Opsi 1 — File Leaflet Lokal (Paling mungkin saat offline):**
Sesuaikan path dengan folder yang diberikan asdos (misal sejajar dengan HTML atau di dalam folder `leaflet/`):
```html
<!-- Di dalam <head> -->
<link rel="stylesheet" href="leaflet.css" />
<!-- atau jika di dalam folder leaflet/ -->
<link rel="stylesheet" href="leaflet/leaflet.css" />

<!-- Sebelum </body> -->
<script src="leaflet.js"></script>
<!-- atau -->
<script src="leaflet/leaflet.js"></script>
```

**Opsi 2 — CDN (Jika diminta tetap pakai CDN seperti di Praktikum 3 & 5):**
```html
<!-- Di dalam <head> -->
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />

<!-- Sebelum </body> -->
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
```
> **Catatan:** Atribut `integrity="..."` dan `crossorigin=""` boleh dilewati saat ujian tutup buku—cukup `href` dan `src` saja sudah jalan 100%!

### B. Checklist Setup Leaflet Offline (Jika Diberi Akses Internet Sebentar di Awal)

Jika komputer ujian full offline tetapi diberi waktu setup singkat sebelum internet diputus, lakukan langkah ini:

1. **Cara Resmi (Direkomendasikan — lengkap dengan ikon):**
   - Buka `https://leafletjs.com/download.html` lalu unduh file ZIP rilis terbaru (misal `leaflet.zip`).
   - Ekstrak ke dalam folder kerja ujian (misal folder `leaflet/`), pastikan di dalamnya ada `leaflet.css`, `leaflet.js`, dan folder `images/`.
   - Hubungkan di HTML dengan `href="leaflet/leaflet.css"` dan `src="leaflet/leaflet.js"`.
2. **Cara Cepat dari CDN (tanpa ekstrak ZIP):**
   - Buka `https://unpkg.com/leaflet@1.9.4/dist/leaflet.css` di browser → tekan `Ctrl+S` → simpan sebagai `leaflet.css` sejajar dengan `index.html`.
   - Buka `https://unpkg.com/leaflet@1.9.4/dist/leaflet.js` di browser → tekan `Ctrl+S` → simpan sebagai `leaflet.js` sejajar dengan `index.html`.
   - Gunakan `L.circleMarker(...)` untuk titik agar tidak butuh folder `images/` bawaan Leaflet.
3. **Cek Cepat Sebelum Internet Diputus:**
   - Buka `index.html` di browser → tekan `F12` → buka tab **Console** → ketik `L.version` lalu Enter. Jika muncul `"1.9.4"`, berarti Leaflet lokal sudah siap dipakai offline!
4. **Bagaimana dengan Basemap saat Full Offline?**
   - **Jika asdos memberi folder XYZ Tiles lokal** (berisi folder angka zoom `11/`, `12/`, dst.): arahkan ke `./{z}/{x}/{y}.png` (lihat Bagian 4B).
   - **Jika tidak ada folder tiles lokal:** tetap tulis URL standar `L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', ...)`. Saat offline area basemap wajar tampil abu-abu, tetapi **layer titik, poligon, popup, legenda, dan kontrol tetap tampil & bisa diuji**. Begitu file dinilai di komputer berinternet, basemap OSM otomatis muncul.

### C. Kerangka HTML + CSS Wajib (Jangan Lupa `height`!)

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>WebGIS Ujian SIG</title>

  <!-- 1. CSS Leaflet -->
  <link rel="stylesheet" href="leaflet/leaflet.css" />

  <!-- 2. CSS Internal (WAJIB kasih height ke #map!) -->
  <style>
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      font-family: Arial, sans-serif;
    }
    #map {
      width: 100%;
      height: 100vh; /* atau 100% jika html & body sudah 100% */
    }
  </style>
</head>
<body>

  <!-- 3. Wadah Peta -->
  <div id="map"></div>

  <!-- 4. JS Leaflet (HARUS SEBELUM script kode kita!) -->
  <script src="leaflet/leaflet.js"></script>

  <!-- 5. Script Peta Kita -->
  <script>
    // Kode Leaflet ditulis di sini
  </script>
</body>
</html>
```

> **Jebakan #1:** Jika lupa mengatur `height` pada `#map`, tingginya jadi `0px` dan layar akan putih kosong meskipun kodingan JS benar!

---

## 3. Inisialisasi Peta & Pembatasan Wilayah (Zoom & MaxBounds)

### A. Cara Cepat (`.setView`)
```js
// Format koordinat Leaflet: [LATITUDE, LONGITUDE]
var map = L.map('map').setView([-6.5950, 106.8060], 13);
```
- Bogor (Kota/IPB): `[-6.5950, 106.8060]`
- DKI Jakarta: `[-6.2088, 106.8456]`
- Indonesia (tengah): `[-2.5, 118.0]` dengan zoom `5`

### B. Cara Lengkap dengan Opsi (Zoom Limit & MaxBounds — Pertemuan 5)
```js
// Batas area (Bounding Box): [Sudut Barat Daya (SouthWest), Sudut Timur Laut (NorthEast)]
var bogorBounds = L.latLngBounds(
  L.latLng(-6.6600, 106.7400), // Selatan-Barat (lat terkecil, lng terkecil)
  L.latLng(-6.5400, 106.8600)  // Utara-Timur   (lat terbesar, lng terbesar)
);

var map = L.map('map', {
  center: [-6.5900, 106.8000],
  zoom: 14,               // Zoom awal saat peta dibuka
  minZoom: 12,            // Batas zoom-out terjauh
  maxZoom: 18,            // Batas zoom-in terdekat
  maxBounds: bogorBounds, // Kunci area geser (pan)
  maxBoundsViscosity: 1.0 // 1.0 = keras tidak bisa ditarik keluar bounds
});

// Opsional: pastikan tidak tergeser keluar batas saat di-drag
map.on('drag', function () {
  map.panInsideBounds(bogorBounds, { animate: false });
});
```

> **Perbedaan Konsep (Pertemuan 5):**
> - `zoom`: level perbesaran awal/aktif saat peta dimuat.
> - `minZoom`: batas zoom-out terjauh (angka lebih kecil = makin jauh).
> - `maxZoom`: batas zoom-in terdekat (angka lebih besar = makin dekat).
> - `setMaxBounds(bounds)`: bisa dipanggil terpisah setelah `L.map(...)` untuk mengunci area pandang.

### C. Auto-Zoom ke Data (`fitBounds`) — SANGAT BERGUNA SAAT UJIAN!
Jika tidak tahu koordinat pasti dari data yang diberikan asdos, cukup inisialisasi peta di mana saja (misal `[0, 0], 2` atau Bogor), lalu setelah layer poligon/titik dimuat, panggil:
```js
map.fitBounds(layerPoligon.getBounds());
```
Kamera peta akan **otomatis zoom dan centering tepat ke wilayah data**!

---

## 4. Basemap (`L.tileLayer` — Online, Offline XYZ Tiles, Multiple Basemap, WMS)

### A. OpenStreetMap (Standar — Paling Wajib Hafal)
```js
var osm = L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
  maxZoom: 19,
  attribution: '&copy; OpenStreetMap contributors'
}).addTo(map);
```
*(Bentuk dengan subdomain `https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png` juga valid — dipakai di Pertemuan 5 & 7).*

### B. Basemap Offline / Local XYZ Tiles (Materi Pertemuan 3 — MBTiles / QGIS)
Jika asdos memberikan folder tile lokal (berisi folder angka zoom seperti `11/`, `12/`, `13/`, `14/` berisi gambar PNG/JPG):
```js
var localTiles = L.tileLayer('./{z}/{x}/{y}.png', {
  minZoom: 11,
  maxZoom: 14,
  tms: false, // false untuk XYZ standar QGIS; ubah true jika gambar terbalik atas-bawah
  attribution: 'Offline Local Tiles'
}).addTo(map);
```
*(Jika folder tiles ada di dalam subfolder `tiles/`, ubah URL jadi `'./tiles/{z}/{x}/{y}.png'`.)*

### C. Variasi Basemap Populer (Jika Diminta Lebih dari 1 Basemap)
```js
// 1. OpenStreetMap Standard
var osm = L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
  maxZoom: 19,
  attribution: '&copy; OpenStreetMap'
});

// 2. Esri World Imagery (Satelit) — PERHATIKAN URUTAN: {z}/{y}/{x} !
var satellite = L.tileLayer(
  'https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}',
  {
    maxZoom: 19,
    attribution: 'Tiles &copy; Esri'
  }
);

// 3. CartoDB Positron (Terang / Minimalis)
var cartoLight = L.tileLayer(
  'https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}{r}.png',
  {
    maxZoom: 19,
    attribution: '&copy; CARTO'
  }
);

// 4. CartoDB Dark Matter (Gelap)
var cartoDark = L.tileLayer(
  'https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png',
  {
    maxZoom: 19,
    attribution: '&copy; CARTO'
  }
);

// 5. OpenTopoMap (Topografi / Kontur)
var topo = L.tileLayer('https://{s}.tile.opentopomap.org/{z}/{x}/{y}.png', {
  maxZoom: 17,
  attribution: '&copy; OpenTopoMap'
});

// Tambahkan HANYA SATU basemap default ke peta
osm.addTo(map);
```

### D. Bonus: Layer WMS dari GeoServer (Jika Menggunakan Local GeoServer — Pertemuan 10–11)
```js
var wmsLayer = L.tileLayer.wms('http://localhost:8080/geoserver/wms', {
  layers: 'workspace:nama_layer',
  format: 'image/png',
  transparent: true,
  attribution: 'GeoServer'
}).addTo(map);
```

---

## 5. Menampilkan Titik / Point (`L.marker`, `L.circleMarker`, `L.circle`, `L.divIcon`)

### A. Marker Standar (`L.marker`)
```js
var marker1 = L.marker([-6.5820, 106.8060])
  .addTo(map)
  .bindPopup('<b>Kampus IPB Cilibende</b><br>Sekolah Vokasi IPB');
```

> **TIPS PENTING UJIAN OFFLINE:** `L.marker()` secara default mencari gambar `images/marker-icon.png` relatif terhadap `leaflet.css`. Jika folder `images/` tidak ada, ikon pin bisa jadi gambar pecah! Untuk tampilan yang **100% anti-pecah saat offline**, gunakan **`L.circleMarker`** (vektor SVG, tidak butuh file gambar apapun!).

### B. Circle Marker (`L.circleMarker`) — Materi Utama Pertemuan 5
Radius menggunakan **piksel** (ukuran di layar tetap konstan saat di-zoom in/out):
```js
var titik = L.circleMarker([-6.5820, 106.8060], {
  radius: 8,
  fillColor: '#3b82f6',
  color: '#1d4ed8',
  weight: 2,
  opacity: 1,
  fillOpacity: 0.85
})
  .addTo(map)
  .bindPopup('<b>Kampus IPB Cilibende</b>')
  .bindTooltip('IPB Cilibende');
```

### C. Circle Geografis (`L.circle`) — Untuk Radius / Buffer dalam Meter
Radius menggunakan **meter** (ikut membesar/mengecil sesuai skala zoom):
```js
var buffer = L.circle([-6.5820, 106.8060], {
  radius: 500, // 500 meter
  color: 'red',
  fillColor: '#f03',
  fillOpacity: 0.25
}).addTo(map).bindPopup('Radius 500 meter');
```

### D. Banyak Titik dari Array Data (Jika Data Diberikan dalam Bentuk Tabel / CSV)
Misal soal memberikan daftar koordinat (seperti `gramedia_bekasi.csv` di Pertemuan 3):
```js
var daftarLokasi = [
  { nama: 'IPB Baranangsiang', kategori: 'Kampus', lat: -6.6035, lng: 106.8085 },
  { nama: 'IPB Cilibende',     kategori: 'Kampus', lat: -6.5820, lng: 106.8060 },
  { nama: 'SMAN 1 Bogor',      kategori: 'SMA',    lat: -6.5925, lng: 106.7905 }
];

var groupTitik = L.featureGroup();

daftarLokasi.forEach(function (item) {
  L.circleMarker([item.lat, item.lng], {
    radius: 8,
    fillColor: item.kategori === 'Kampus' ? '#2563eb' : '#10b981',
    color: '#ffffff',
    weight: 2,
    fillOpacity: 0.9
  })
    .bindPopup('<b>' + item.nama + '</b><br>Kategori: ' + item.kategori)
    .bindTooltip(item.nama)
    .addTo(groupTitik);
});

groupTitik.addTo(map);
```

### E. Custom Icon (Opsional)
**Custom Icon HTML (`L.divIcon`) — aman offline tanpa gambar:**
```js
var customPin = L.divIcon({
  className: 'pin-custom',
  html: '<div style="background:#e11d48;color:#fff;width:24px;height:24px;border-radius:50%;display:flex;align-items:center;justify-content:center;border:2px solid #fff;font-size:12px;font-weight:bold;">A</div>',
  iconSize: [24, 24],
  iconAnchor: [12, 12]
});
L.marker([-6.5820, 106.8060], { icon: customPin }).addTo(map);
```

**Custom Icon Gambar (`L.icon`):**
```js
var myIcon = L.icon({
  iconUrl: 'icon.png',
  iconSize: [32, 32],
  iconAnchor: [16, 32],
  popupAnchor: [0, -32]
});
L.marker([-6.5820, 106.8060], { icon: myIcon }).addTo(map);
```

---

## 6. Menampilkan Poligon & Garis (`L.polygon`, `L.polyline`, `L.rectangle`)

### A. Poligon Sederhana (`L.polygon`)
Array berisi daftar pasangan `[lat, lng]` yang membentuk area tertutup (Leaflet otomatis menutup titik terakhir kembali ke titik pertama):
```js
var areaKampus = L.polygon([
  [-6.5800, 106.8040],
  [-6.5800, 106.8090],
  [-6.5850, 106.8090],
  [-6.5850, 106.8040]
], {
  color: '#1d4ed8',       // warna garis tepi
  weight: 2,              // ketebalan garis
  opacity: 1,             // transparansi garis
  fillColor: '#60a5fa',   // warna isian poligon
  fillOpacity: 0.4        // transparansi isian (0.3 - 0.5 biar basemap tetap terbaca)
})
  .addTo(map)
  .bindPopup('<b>Zona Kampus</b><br>Luas area perkuliahan');
```

### B. Poligon Berlubang (Polygon with Hole) atau MultiPolygon Manual
```js
// Poligon dengan lubang: array 2 lapis -> [ringLuar, ringLubang]
var poligonBerlubang = L.polygon([
  [[-6.58, 106.79], [-6.58, 106.82], [-6.61, 106.82], [-6.61, 106.79]], // luar
  [[-6.59, 106.80], [-6.59, 106.81], [-6.60, 106.81], [-6.60, 106.80]]  // lubang
], { color: 'green', fillOpacity: 0.4 }).addTo(map);
```

### C. Garis / Rute (`L.polyline`) & Kotak (`L.rectangle`) — Jaga-jaga
```js
// Polyline (garis jalan / jalur)
var jalan = L.polyline([
  [-6.6035, 106.8085],
  [-6.5865, 106.8090],
  [-6.5820, 106.8060]
], {
  color: '#ef4444',
  weight: 4,
  dashArray: '6, 6' // opsional: garis putus-putus
}).addTo(map).bindPopup('Jalur Antar Kampus IPB');

// Rectangle (persegi panjang dari 2 sudut: [[south, west], [north, east]])
var kotak = L.rectangle([
  [-6.61, 106.79],
  [-6.58, 106.82]
], { color: '#ff7800', weight: 2 }).addTo(map);
```

---

## 7. 6 Parameter Styling Wajib Hafal (Materi Pertemuan 5)

Parameter `Path` berikut berlaku untuk `L.circleMarker`, `L.circle`, `L.polygon`, `L.polyline`, `L.rectangle`, dan `style` di `L.geoJSON`:

| Parameter | Tipe & Contoh | Fungsi |
| :--- | :--- | :--- |
| `radius` | Angka (`8`, `10`) | Jari-jari lingkaran: **piksel** untuk `circleMarker`, **meter** untuk `circle` |
| `fillColor` | String warna (`'#3b82f6'`, `'green'`) | Warna **isian** di dalam lingkaran/poligon |
| `color` | String warna (`'#000'`, `'white'`) | Warna **garis tepi (stroke/border)** |
| `weight` | Angka piksel (`1`, `2`, `3`) | **Ketebalan** garis tepi dalam piksel |
| `opacity` | Angka `0.0` – `1.0` (`1`) | Transparansi **garis tepi** (`1` = pekat, `0` = hilang) |
| `fillOpacity` | Angka `0.0` – `1.0` (`0.3` – `0.8`) | Transparansi **isian** (`0.3`–`0.5` agar label basemap di bawahnya tetap terlihat) |
| `dashArray` *(tambahan)* | String (`'5, 5'`, `'3'`) | Membuat garis tepi putus-putus |

---

## 8. Memuat Data GeoJSON (`L.geoJSON`) — Titik, Poligon, & Choropleth

### A. WAJIB INGAT: Perbedaan Urutan Koordinat GeoJSON vs Leaflet!

| Konteks | Urutan Koordinat | Contoh Bogor |
| :--- | :--- | :--- |
| **GeoJSON** (`coordinates`) | **`[longitude, latitude]`** (`[X, Y]`) | `[106.8060, -6.5820]` |
| **Leaflet** (`setView`, `marker`, `polygon`, `latLng`) | **`[latitude, longitude]`** (`[Y, X]`) | `[-6.5820, 106.8060]` |

> **Kabar baik:** Saat menggunakan `L.geoJSON(data, ...)`, Leaflet **otomatis membalik** `[lon, lat]` dari GeoJSON ke `[lat, lng]`!
> **Hati-hati:** Jika kamu mengambil koordinat manual dari `feature.geometry.coordinates`, ingat `coordinates[0]` adalah **Longitude** dan `coordinates[1]` adalah **Latitude**!

### B. Struktur Standar File GeoJSON (RFC 7946)

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "nama": "Kampus IPB Cilibende",
        "kategori": "Kampus"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [106.8060, -6.5820]
      }
    },
    {
      "type": "Feature",
      "properties": {
        "nama": "Zona Bogor Tengah",
        "populasi": 120000
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [[
          [106.7900, -6.5800],
          [106.8150, -6.5800],
          [106.8150, -6.6050],
          [106.7900, -6.6050],
          [106.7900, -6.5800]
        ]]
      }
    }
  ]
}
```
> **Catatan Polygon GeoJSON:**
> - `Polygon`: array **3 lapis** `[[[lon, lat], ...]]` dan titik awal = titik akhir!
> - `MultiPolygon`: array **4 lapis** `[[[[lon, lat], ...]]]`.

### C. Memuat GeoJSON **Titik (Point)** — Pola Pertemuan 5
Gunakan `pointToLayer` untuk mengubah titik menjadi `L.circleMarker` (kalau tidak pakai `pointToLayer`, Leaflet otomatis pakai `L.marker` biru standar).

```js
fetch('data/titik.geojson')
  .then(function (res) { return res.json(); })
  .then(function (data) {
    var layerTitik = L.geoJSON(data, {
      // Mengubah setiap Point menjadi circleMarker
      pointToLayer: function (feature, latlng) {
        return L.circleMarker(latlng, {
          radius: 8,
          fillColor: '#2563eb',
          color: '#ffffff',
          weight: 2,
          opacity: 1,
          fillOpacity: 0.9
        });
      },
      // Menambahkan popup, tooltip, dan event untuk setiap feature
      onEachFeature: function (feature, layer) {
        var p = feature.properties;
        layer.bindPopup('<b>' + p.nama + '</b><br>Kategori: ' + p.kategori);
        layer.bindTooltip(p.nama, { direction: 'top', offset: [0, -8] });
      }
    }).addTo(map);
  })
  .catch(function (err) { console.error('Gagal memuat GeoJSON titik:', err); });
```

### D. Memuat GeoJSON **Poligon (Statis maupun Choropleth)** — Pola Pertemuan 7
Gunakan `style` untuk mewarnai poligon dan `onEachFeature` untuk popup + hover highlight.

```js
// Fungsi warna Choropleth (berdasarkan nilai angka atribut)
function getColor(nilai) {
  return nilai > 1000000 ? '#800026' :
         nilai > 500000  ? '#BD0026' :
         nilai > 200000  ? '#E31A1C' :
         nilai > 100000  ? '#FC4E2A' :
         nilai > 50000   ? '#FD8D3C' :
                           '#FFEDA0';
}

// Atau warna kategori (jika atributnya string, misal jenis/zona)
function getCategoryColor(kategori) {
  if (kategori === 'Permukiman') return '#f59e0b';
  if (kategori === 'Hutan')      return '#10b981';
  if (kategori === 'Perairan')   return '#3b82f6';
  return '#94a3b8'; // warna default
}

var layerPoligon;

fetch('data/poligon.geojson')
  .then(function (res) { return res.json(); })
  .then(function (data) {
    layerPoligon = L.geoJSON(data, {
      style: function (feature) {
        return {
          fillColor: getColor(feature.properties.population),
          weight: 1.5,
          opacity: 1,
          color: 'white',
          fillOpacity: 0.7
        };
      },
      onEachFeature: function (feature, layer) {
        var p = feature.properties;
        layer.bindPopup(
          '<strong>' + p.nama + '</strong><br>' +
          'Populasi: ' + p.population
        );

        // Hover highlight & resetStyle
        layer.on({
          mouseover: function (e) {
            e.target.setStyle({
              weight: 3,
              color: '#000000',
              fillOpacity: 0.9
            });
            e.target.bringToFront();
          },
          mouseout: function (e) {
            layerPoligon.resetStyle(e.target);
          },
          click: function (e) {
            map.fitBounds(e.target.getBounds());
          }
        });
      }
    }).addTo(map);

    // Otomatis zoom ke area poligon
    map.fitBounds(layerPoligon.getBounds());
  });
```

### E. Menyaring Fitur GeoJSON dengan `filter`
Jika 1 file GeoJSON berisi **campuran Point dan Polygon**, kamu bisa memisahkannya jadi 2 layer berbeda memakai opsi `filter`:
```js
// Hanya ambil Polygon / MultiPolygon
var layerPoligon = L.geoJSON(dataCampuran, {
  filter: function (feature) {
    return feature.geometry.type === 'Polygon' || feature.geometry.type === 'MultiPolygon';
  },
  style: { color: '#1d4ed8', fillColor: '#93c5fd', weight: 2, fillOpacity: 0.5 }
}).addTo(map);

// Hanya ambil Point
var layerTitik = L.geoJSON(dataCampuran, {
  filter: function (feature) {
    return feature.geometry.type === 'Point';
  },
  pointToLayer: function (feature, latlng) {
    return L.circleMarker(latlng, { radius: 8, fillColor: '#ef4444', color: '#fff', weight: 2, fillOpacity: 0.9 });
  }
}).addTo(map);
```

### F. Mengakses Properti GeoJSON yang Mengandung Spasi (Contoh `IPB_Biodiversity.geojson` Pertemuan 4)
Jika di file GeoJSON nama field pakai spasi seperti `"Nama Pohon"` atau `"ID Obyek"`:
```js
// SALAH -> SyntaxError!
// feature.properties.Nama Pohon

// BENAR -> Pakai kurung siku ["..."]
var namaPohon = feature.properties["Nama Pohon"];
var idObyek   = feature.properties["ID Obyek"];
```

---

## 9. Popup, Tooltip, Event Hover/Click, & Navigasi Kamera

### A. Popup & Tooltip
```js
// Popup muncul saat DIKLIK
layer.bindPopup('<b>Judul</b><br>Keterangan', { maxWidth: 300 });
layer.openPopup(); // langsung buka popup otomatis

// Tooltip muncul saat DI-HOVER
layer.bindTooltip('Nama Objek', {
  direction: 'top',   // 'top' | 'bottom' | 'left' | 'right' | 'center' | 'auto'
  offset: [0, -8],
  sticky: true        // bagus untuk poligon: tooltip ikut gerak mouse
});
```

### B. Tampilkan Semua Atribut Properti Secara Otomatis (Trik Darurat Ujian!)
Kalau file GeoJSON dari asdos punya banyak kolom dan kamu tidak mau pusing mengetik satu-satu:
```js
onEachFeature: function (feature, layer) {
  if (feature.properties) {
    var html = '';
    for (var key in feature.properties) {
      html += '<b>' + key + ':</b> ' + feature.properties[key] + '<br>';
    }
    layer.bindPopup(html);
  }
}
```
> **Trik ini super ampuh!** Apapun nama kolom GeoJSON dari asdos, semuanya otomatis tampil rapi di popup tanpa risiko typo nama field!

### C. Event Penting di Leaflet
```js
// 1. Klik di peta -> tampilkan koordinat Lat, Lng
map.on('click', function (e) {
  L.popup()
    .setLatLng(e.latlng)
    .setContent('Koordinat: ' + e.latlng.lat.toFixed(5) + ', ' + e.latlng.lng.toFixed(5))
    .openOn(map);
});

// 2. Hover pada circleMarker
marker.on('mouseover', function () {
  this.setStyle({ radius: 12, weight: 3, fillOpacity: 1 });
});
marker.on('mouseout', function () {
  this.setStyle({ radius: 8, weight: 2, fillOpacity: 0.85 });
});
```

### D. Navigasi Kamera
```js
map.setView([-6.5950, 106.8060], 15);                 // Pindah langsung
map.flyTo([-6.5950, 106.8060], 16, { duration: 1.2 }); // Terbang halus
map.fitBounds(layer.getBounds());                     // Zoom pas ke seluruh layer
```

---

## 10. Kontrol Peta: Layer Switcher, Skala, & Legenda Custom

### A. Layer Control (`L.control.layers`) — Ganti Basemap & On/Off Titik/Poligon
```js
// Basemap (Radio Button — hanya bisa pilih 1)
var baseMaps = {
  'OpenStreetMap': osm,
  'Satelit Esri': satellite
};

// Overlay (Checkbox — bisa nyala/mati bersamaan)
var overlayMaps = {
  'Wilayah (Poligon)': layerPoligon,
  'Lokasi (Titik)': layerTitik
};

L.control.layers(baseMaps, overlayMaps, { collapsed: false }).addTo(map);
```
> **Penting saat pakai `fetch()` (Asynchronous):**
> Buat `L.layerGroup()` kosong dulu di awal, masukkan ke `overlayMaps` dan `L.control.layers(...)`, lalu di dalam `.then(data => ...)` masukkan `L.geoJSON(data, ...).addTo(groupPoligon)`! Dengan begitu Layer Control langsung berfungsi tanpa menunggu `fetch` selesai.

### B. Skala Peta (`L.control.scale`)
```js
L.control.scale({
  metric: true,
  imperial: false,
  position: 'bottomleft' // 'topleft' | 'topright' | 'bottomleft' | 'bottomright'
}).addTo(map);
```

### C. Legenda Custom (`L.control` + `L.DomUtil.create`)
```js
var legend = L.control({ position: 'bottomright' });

legend.onAdd = function (map) {
  var div = L.DomUtil.create('div', 'info legend');
  div.innerHTML =
    '<h4 style="margin:0 0 6px;">Legenda</h4>' +
    '<div><span style="display:inline-block;width:12px;height:12px;border-radius:50%;background:#2563eb;margin-right:6px;"></span>Titik Lokasi</div>' +
    '<div><span style="display:inline-block;width:12px;height:12px;background:#10b981;opacity:0.6;border:1px solid #047857;margin-right:6px;"></span>Area Poligon</div>';
  return div;
};

legend.addTo(map);
```
CSS tambahan untuk `.legend`:
```css
.legend {
  background: white;
  padding: 10px 14px;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
  font-size: 13px;
  line-height: 1.6;
}
```

---

## 11. 3 Template Lengkap 1 File HTML Siap Ketik dari Nol

### Template A — Minimalis & Cepat (Koordinat Manual / Array)
> Paling mudah dihafal dalam 5 menit. Cocok jika data berupa koordinat tertulis / tabel.

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>WebGIS Leaflet - Titik, Poligon, dan Basemap</title>
  <!-- Ganti ke path lokal jika disediakan asdos, misal: leaflet/leaflet.css -->
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <style>
    html, body {
      margin: 0;
      padding: 0;
      height: 100%;
      font-family: Arial, sans-serif;
    }
    #map {
      width: 100%;
      height: 100vh;
    }
    .legend {
      background: white;
      padding: 10px 14px;
      border-radius: 6px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.25);
      font-size: 13px;
      line-height: 1.6;
    }
  </style>
</head>
<body>
  <div id="map"></div>

  <!-- Ganti ke path lokal jika disediakan asdos, misal: leaflet/leaflet.js -->
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <script>
    // 1. Inisialisasi Peta [latitude, longitude], zoom
    var map = L.map('map').setView([-6.5950, 106.8060], 14);

    // 2. Basemap (Tambahkan 1 sebagai default ke map)
    var osm = L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
      maxZoom: 19,
      attribution: '&copy; OpenStreetMap contributors'
    }).addTo(map);

    var satellite = L.tileLayer(
      'https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}',
      {
        maxZoom: 19,
        attribution: 'Tiles &copy; Esri'
      }
    );

    // 3. Layer Poligon (tambahkan DULUAN agar tidak menutupi titik)
    var layerPoligon = L.featureGroup();

    L.polygon([
      [-6.5800, 106.8030],
      [-6.5800, 106.8110],
      [-6.5875, 106.8110],
      [-6.5875, 106.8030]
    ], {
      color: '#047857',
      weight: 2,
      opacity: 1,
      fillColor: '#10b981',
      fillOpacity: 0.35
    })
      .bindPopup('<b>Kawasan Pendidikan Cilibende</b><br>Area poligon contoh')
      .bindTooltip('Kawasan Pendidikan', { sticky: true })
      .addTo(layerPoligon);

    layerPoligon.addTo(map);

    // 4. Layer Titik (Point)
    var layerTitik = L.featureGroup();

    var dataTitik = [
      { nama: 'IPB Cilibende (SV)', info: 'Sekolah Vokasi IPB', lat: -6.5820, lng: 106.8060 },
      { nama: 'IPB Gunung Gede',    info: 'Science Techno Park', lat: -6.5865, lng: 106.8090 },
      { nama: 'IPB Baranangsiang',  info: 'Kampus Baranangsiang', lat: -6.6035, lng: 106.8085 }
    ];

    dataTitik.forEach(function (t) {
      L.circleMarker([t.lat, t.lng], {
        radius: 8,
        fillColor: '#2563eb',
        color: '#ffffff',
        weight: 2,
        opacity: 1,
        fillOpacity: 0.9
      })
        .bindPopup('<b>' + t.nama + '</b><br>' + t.info)
        .bindTooltip(t.nama, { direction: 'top', offset: [0, -8] })
        .addTo(layerTitik);
    });

    layerTitik.addTo(map);

    // 5. Layer Control (Basemap + Overlay)
    var baseMaps = {
      'OpenStreetMap': osm,
      'Esri Satellite': satellite
    };
    var overlayMaps = {
      'Poligon Wilayah': layerPoligon,
      'Titik Lokasi': layerTitik
    };
    L.control.layers(baseMaps, overlayMaps, { collapsed: false }).addTo(map);

    // 6. Skala & Legenda
    L.control.scale({ metric: true, imperial: false, position: 'bottomleft' }).addTo(map);

    var legend = L.control({ position: 'bottomright' });
    legend.onAdd = function () {
      var div = L.DomUtil.create('div', 'legend');
      div.innerHTML =
        '<b>Legenda</b><br>' +
        '<span style="display:inline-block;width:12px;height:12px;border-radius:50%;background:#2563eb;margin-right:6px;"></span>Titik Lokasi<br>' +
        '<span style="display:inline-block;width:12px;height:12px;background:#10b981;opacity:0.6;border:1px solid #047857;margin-right:6px;"></span>Poligon Wilayah';
      return div;
    };
    legend.addTo(map);
  </script>
</body>
</html>
```

---

### Template B — GeoJSON Eksternal via `fetch()` (Titik + Poligon Choropleth)
> Cocok jika asdos memberikan file eksternal seperti `titik.geojson` dan `poligon.geojson` dan dijalankan lewat Live Server / localhost.

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>WebGIS GeoJSON - Titik & Poligon</title>
  <link rel="stylesheet" href="leaflet/leaflet.css" />
  <style>
    html, body { margin: 0; padding: 0; height: 100%; font-family: Arial, sans-serif; }
    #map { width: 100%; height: 100vh; }
    .legend {
      background: white;
      padding: 10px 14px;
      border-radius: 6px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.25);
      font-size: 12px;
      line-height: 1.7;
    }
    .legend i {
      width: 14px;
      height: 14px;
      display: inline-block;
      margin-right: 6px;
      vertical-align: middle;
    }
  </style>
</head>
<body>
  <div id="map"></div>

  <script src="leaflet/leaflet.js"></script>
  <script>
    // 1. Inisialisasi Peta
    var map = L.map('map').setView([-6.5950, 106.8060], 13);

    // 2. Basemap (Online OSM + contoh Local XYZ Tiles)
    var osm = L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
      maxZoom: 19,
      attribution: '&copy; OpenStreetMap contributors'
    }).addTo(map);

    var localTiles = L.tileLayer('./tiles/{z}/{x}/{y}.png', {
      minZoom: 11,
      maxZoom: 15,
      tms: false,
      attribution: 'Local Tiles'
    });

    // 3. Siapkan wadah LayerGroup agar bisa langsung masuk Layer Control
    var groupPoligon = L.layerGroup().addTo(map);
    var groupTitik   = L.layerGroup().addTo(map);

    // Helper: buat isi popup otomatis dari semua properties
    function buildPopup(props) {
      var html = '';
      for (var key in props) {
        html += '<b>' + key + ':</b> ' + props[key] + '<br>';
      }
      return html;
    }

    // Fungsi warna Choropleth untuk Poligon
    function getColor(val) {
      return val > 100000 ? '#800026' :
             val > 50000  ? '#E31A1C' :
             val > 20000  ? '#FD8D3C' :
                            '#FED976';
    }

    // 4. Muat GeoJSON Poligon
    var geojsonPoligon;
    fetch('poligon.geojson')
      .then(function (res) { return res.json(); })
      .then(function (data) {
        geojsonPoligon = L.geoJSON(data, {
          style: function (feature) {
            return {
              fillColor: getColor(feature.properties.populasi || 0),
              color: '#ffffff',
              weight: 1.5,
              opacity: 1,
              fillOpacity: 0.65
            };
          },
          onEachFeature: function (feature, layer) {
            layer.bindPopup(buildPopup(feature.properties));
            layer.on({
              mouseover: function (e) {
                e.target.setStyle({ weight: 3, color: '#000', fillOpacity: 0.85 });
              },
              mouseout: function (e) {
                geojsonPoligon.resetStyle(e.target);
              }
            });
          }
        }).addTo(groupPoligon);

        // Otomatis zoom ke batas poligon
        if (geojsonPoligon.getBounds().isValid()) {
          map.fitBounds(geojsonPoligon.getBounds());
        }
      });

    // 5. Muat GeoJSON Titik
    fetch('titik.geojson')
      .then(function (res) { return res.json(); })
      .then(function (data) {
        L.geoJSON(data, {
          pointToLayer: function (feature, latlng) {
            return L.circleMarker(latlng, {
              radius: 7,
              fillColor: '#2563eb',
              color: '#ffffff',
              weight: 2,
              opacity: 1,
              fillOpacity: 0.9
            });
          },
          onEachFeature: function (feature, layer) {
            layer.bindPopup(buildPopup(feature.properties));
            if (feature.properties && feature.properties.nama) {
              layer.bindTooltip(feature.properties.nama, { direction: 'top' });
            }
          }
        }).addTo(groupTitik);
      });

    // 6. Layer Control & Skala
    L.control.layers(
      { 'OpenStreetMap': osm, 'Local Tiles': localTiles },
      { 'Poligon Wilayah': groupPoligon, 'Titik Lokasi': groupTitik },
      { collapsed: false }
    ).addTo(map);

    L.control.scale({ metric: true, imperial: false, position: 'bottomleft' }).addTo(map);

    // 7. Legenda Choropleth
    var legend = L.control({ position: 'bottomright' });
    legend.onAdd = function () {
      var div = L.DomUtil.create('div', 'legend');
      var grades = [0, 20000, 50000, 100000];
      div.innerHTML = '<b>Keterangan</b><br>';
      for (var i = 0; i < grades.length; i++) {
        div.innerHTML +=
          '<i style="background:' + getColor(grades[i] + 1) + '"></i> ' +
          grades[i] + (grades[i + 1] ? ' &ndash; ' + grades[i + 1] + '<br>' : '+<br>');
      }
      div.innerHTML += '<i style="background:#2563eb;border-radius:50%;"></i> Titik Lokasi';
      return div;
    };
    legend.addTo(map);
  </script>
</body>
</html>
```

---

### Template C — GeoJSON Inline (100% Aman Offline Tanpa CORS Error)
> **Gunakan pola ini** jika kamu membuka `index.html` dengan **double-click langsung (`file:///...`)** tanpa Live Server! Tinggal **copy-paste** isi file `.geojson` yang diberikan asdos ke dalam variabel JavaScript `var dataPoligon = ...;` dan `var dataTitik = ...;`.

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>WebGIS Single HTML (Offline Inline GeoJSON)</title>
  <link rel="stylesheet" href="leaflet/leaflet.css" />
  <style>
    html, body, #map { margin: 0; padding: 0; width: 100%; height: 100%; }
  </style>
</head>
<body>
  <div id="map"></div>

  <script src="leaflet/leaflet.js"></script>
  <script>
    var map = L.map('map').setView([-6.5950, 106.8060], 13);

    var osm = L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
      maxZoom: 19,
      attribution: '&copy; OpenStreetMap contributors'
    }).addTo(map);

    // PASTE isi file poligon.geojson langsung di sini (ingat GeoJSON = [lon, lat]):
    var dataPoligon = {
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "properties": { "nama": "Zona A", "luas_ha": 45 },
          "geometry": {
            "type": "Polygon",
            "coordinates": [[
              [106.7950, -6.5800],
              [106.8150, -6.5800],
              [106.8150, -6.6000],
              [106.7950, -6.6000],
              [106.7950, -6.5800]
            ]]
          }
        }
      ]
    };

    // PASTE isi file titik.geojson langsung di sini (ingat GeoJSON = [lon, lat]):
    var dataTitik = {
      "type": "FeatureCollection",
      "features": [
        {
          "type": "Feature",
          "properties": { "nama": "IPB Cilibende", "jenis": "Kampus" },
          "geometry": {
            "type": "Point",
            "coordinates": [106.8060, -6.5820]
          }
        }
      ]
    };

    // Render Poligon dulu
    var layerPoligon = L.geoJSON(dataPoligon, {
      style: function () {
        return { color: '#047857', fillColor: '#10b981', weight: 2, fillOpacity: 0.4 };
      },
      onEachFeature: function (feature, layer) {
        layer.bindPopup('<b>' + feature.properties.nama + '</b><br>Luas: ' + feature.properties.luas_ha + ' ha');
      }
    }).addTo(map);

    // Render Titik di atas Poligon
    var layerTitik = L.geoJSON(dataTitik, {
      pointToLayer: function (feature, latlng) {
        return L.circleMarker(latlng, {
          radius: 8,
          fillColor: '#ef4444',
          color: '#ffffff',
          weight: 2,
          fillOpacity: 0.9
        });
      },
      onEachFeature: function (feature, layer) {
        layer.bindPopup('<b>' + feature.properties.nama + '</b><br>' + feature.properties.jenis);
      }
    }).addTo(map);

    // Zoom otomatis ke area poligon
    map.fitBounds(layerPoligon.getBounds());

    // Kontrol Layer & Skala
    L.control.layers(
      { 'OpenStreetMap': osm },
      { 'Poligon': layerPoligon, 'Titik': layerTitik }
    ).addTo(map);

    L.control.scale({ metric: true, imperial: false }).addTo(map);
  </script>
</body>
</html>
```

---

## 12. Kamus Case-Sensitivity & Jebakan Maut Saat Ujian

JavaScript itu **case-sensitive** (huruf besar & kecil berbeda!). Tanpa autocomplete/AI, typo huruf kapital adalah penyebab error paling sering.

### A. Daftar Penulisan Kapitalisasi Wajib Benar

| Jangan Salah! | Penulisan BENAR |
| :--- | :--- |
| `l.map` / `L.Map` | `L.map('map')` |
| `L.tilelayer` | `L.tileLayer(...)` |
| `L.circlemarker` | `L.circleMarker(...)` |
| `L.geojson` / `L.GeoJson` | `L.geoJSON(...)` |
| `L.latlngbounds` | `L.latLngBounds(...)` |
| `L.layergroup` / `L.featuregroup` | `L.layerGroup(...)` / `L.featureGroup(...)` |
| `L.domutil.create` | `L.DomUtil.create('div', 'kelas')` |
| `pointtolayer` | `pointToLayer` |
| `oneachfeature` | `onEachFeature` |
| `fillcolor` / `fillopacity` | `fillColor` / `fillOpacity` |
| `bindpopup` / `bindtooltip` | `bindPopup` / `bindTooltip` |
| `addto` / `setview` | `addTo(map)` / `setView([lat, lng], zoom)` |
| `fitbounds` / `getbounds` | `fitBounds(...)` / `getBounds()` |
| `setstyle` / `resetstyle` | `setStyle(...)` / `resetStyle(...)` |
| `minzoom` / `maxzoom` | `minZoom` / `maxZoom` |

### B. Checklist Troubleshooting Cepat (Buka DevTools `F12` -> Tab `Console`!)

| Gejala Error | Penyebab Utama | Solusi Cepat |
| :--- | :--- | :--- |
| **Layar putih polos**, tidak ada error di Console | `#map` tidak punya `height` | Tambahkan `#map { height: 100vh; width: 100%; }` di `<style>` |
| **`L is not defined`** | File `leaflet.js` gagal dimuat atau urutan `<script>` terbalik | Pastikan path `leaflet.js` benar & ditaruh **SEBELUM** `<script>` kode peta |
| **`Map container not found`** | `<script>` berjalan sebelum `<div id="map">` dibuat | Pindahkan `<script>` ke bawah sebelum `</body>`, cek typo `id="map"` |
| **Titik/Poligon tidak kelihatan** (nyasar ke laut/negara lain) | Koordinat terbalik `[lon, lat]` vs `[lat, lng]` | Di Leaflet: `[lat, lng]` (Indonesia: lat negatif/kecil `-6.xx`, lng besar `106.xx`). Gunakan `map.fitBounds(layer.getBounds())` |
| **`CORS policy` / `fetch` gagal saat double-click HTML** | Browser memblokir `fetch()` pada protokol `file://` | Jalankan local server (`python -m http.server 8000` atau VS Code Live Server), **ATAU** tempel isi GeoJSON langsung ke variabel JS di `<script>` (Template C) |
| **Titik tidak bisa diklik** | Layer poligon ditambahkan **setelah** layer titik sehingga menutupi titik | Tambahkan `layerPoligon.addTo(map)` **DULU**, baru `layerTitik.addTo(map)` |
| **Basemap muncul `403 Access blocked` (OpenStreetMap)** | Membuka file HTML langsung via `file://` tidak mengirim header `Referer` (atau diblokir Brave Shields), sehingga ditolak server OSM | Ganti URL basemap ke Carto (`https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}.png`) atau Esri, **ATAU** jalankan lewat localhost (`python -m http.server 8000`) |
| **Basemap abu-abu kotak-kotak** | Tidak ada koneksi internet untuk memuat tile OSM | Wajar jika offline & pakai URL OSM; pastikan URL tile benar (`{z}/{x}/{y}.png`) atau pakai folder tile lokal `./{z}/{x}/{y}.png` jika disediakan asdos |
| **Ikon marker gambar pecah** | `L.marker()` butuh folder `images/` bawaan Leaflet saat offline | Ganti `L.marker(...)` dengan `L.circleMarker(...)` (berbasis SVG, 100% aman offline) |
| **Popup muncul `undefined`** | Nama atribut di `feature.properties` tidak cocok / huruf besar-kecil beda | Buka file GeoJSON-nya, cek persis nama key di `properties`, atau pakai loop `for (var key in props)` |

---

## 13. Latihan Drill 15 Menit Sebelum Ujian

Lakukan latihan ini **1–2 kali di Notepad / text editor polos** tanpa melihat catatan:
1. Buat file `latihan.html`, tulis kerangka HTML5 + `<link>` CSS Leaflet + `<style>#map { height: 100vh; }</style>` + `<div id="map"></div>` + `<script>` JS Leaflet.
2. Tulis `L.map('map').setView([-6.595, 106.806], 13)` dan `L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', { maxZoom: 19 }).addTo(map)`.
3. Tambahkan **1 poligon** (`L.polygon` atau `L.geoJSON`) dengan `color`, `fillColor`, `weight`, `fillOpacity`, dan `.bindPopup(...)`.
4. Tambahkan **2 titik** (`L.circleMarker` atau `L.geoJSON` dengan `pointToLayer`) dengan `radius`, `fillColor`, `color`, `weight`, `fillOpacity`, dan `.bindPopup(...)`.
5. Tambahkan `L.control.layers(baseMaps, overlayMaps).addTo(map)` dan `L.control.scale({ imperial: false }).addTo(map)`.
6. Buka di browser, tekan `F12` -> pastikan **0 error** di Console, poligon & titik tampil, popup muncul saat diklik, dan layer control berfungsi!
