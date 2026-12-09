# 📷 ESP32-CAM Smooth Dashboard

Antarmuka web *client-side* (single-file HTML) yang ringan, modern, dan responsif untuk memantau dan mengontrol **ESP32-CAM** dengan latensi rendah (*low-latency MJPEG streaming*).

Dirancang untuk berjalan langsung dari browser perangkat lokal (PC/Smartphone) tanpa membebani memori ESP32-CAM dengan *file web* yang berat.

## ✨ Fitur Utama

* **Low-Latency MJPEG Stream:** Menampilkan video secara *real-time* dari port `:81/stream` dengan fitur *auto-reconnect* otomatis jika koneksi terputus.

* **Zero-Backend / Single File:** Seluruh kode HTML, CSS, dan JavaScript digabung dalam satu file (`ESP32CAM.html`). Dapat dibuka langsung dari penyimpanan lokal maupun di-*host* di GitHub Pages / server lokal.

* **Kontrol Kamera Lengkap:**

  * Pengaturan **Resolusi** (QVGA `320×240`, CIF `400×296`, VGA `640×480`, SVGA `800×600`).

  * Pengaturan **Kompresi / Kualitas JPEG** (`10` hingga `28`) untuk menyesuaikan kelancaran *frame rate*.

  * **Flip Vertikal** dan **Mirror Horizontal** langsung pada sensor kamera.

  * **Rotasi Tampilan (0°, 90°, 180°, 270°)** secara *client-side* dengan penyesuaian skala otomatis.

  * Kontrol **Lampu Flash LED** (`ON/OFF`).

  * **Ambil Foto (Capture):** Mengunduh tangkapan gambar resolusi penuh langsung ke perangkat.

  * **Mode Layar Penuh (Fullscreen).**

* **Koneksi Fleksibel:** Mendukung akses melalui mDNS (`esp32cam.local`), mode Access Point (`192.168.4.1`), maupun IP lokal dari router. Alamat host otomatis tersimpan di `localStorage` browser.

* **Monitoring Status:** Menampilkan status koneksi, jumlah klien yang terhubung, nama SSID WiFi, dan alamat IP aktif.

## 🚀 Cara Penggunaan

1. **Unduh Repository / File**
   Clone repository ini atau unduh langsung file `ESP32CAM.html`.

   ```
   git clone https://github.com/username-anda/esp32cam-smooth-dashboard.git
   
   ```

2. **Buka di Browser**
   Klik dua kali file `ESP32CAM.html` untuk membukanya di browser (Chrome, Edge, Safari, atau Firefox).

3. **Hubungkan ke ESP32-CAM**

   * Pastikan perangkat Anda terhubung ke jaringan WiFi yang sama dengan ESP32-CAM (atau terhubung langsung ke Hotspot ESP32-CAM).

   * Masukkan alamat ESP32-CAM pada kolom **Alamat ESP32-CAM** (default: `esp32cam.local` atau `192.168.4.1`), lalu klik **Hubungkan**.

> **Catatan Keamanan Browser (Mixed Content):**
>
> Jika Anda menghosting file ini menggunakan HTTPS (misalnya melalui GitHub Pages), browser modern mungkin memblokir permintaan HTTP lokal ke ESP32-CAM. Untuk pengalaman terbaik, buka file `ESP32CAM.html` langsung secara lokal (`file://`) atau melalui server HTTP lokal.

## 🔌 Kebutuhan Endpoint Firmware ESP32-CAM

Agar dashboard ini berfungsi penuh, pastikan kode/firmware Arduino pada ESP32-CAM Anda menyediakan *endpoint* HTTP berikut:

| Method | Endpoint | Port | Fungsi | 
| ----- | ----- | ----- | ----- | 
| `GET` | `/stream` | `81` | Aliran video MJPEG (`multipart/x-mixed-replace`) | 
| `GET` | `/capture` | `80` | Mengambil satu *frame* gambar JPEG | 
| `GET` | `/control?var={var}&val={val}` | `80` | Mengubah parameter sensor (`framesize`, `quality`, `vflip`, `hmirror`) | 
| `GET` | `/flash?state={0|1}` | `80` | Menyalakan (`1`) atau mematikan (`0`) LED Flash | 
| `GET` | `/status` | `80` | Mengembalikan JSON status perangkat (lihat format di bawah) | 

### Contoh Respons JSON `/status`

Dashboard mengharapkan respons JSON seperti berikut dari endpoint `/status`:

```
{
  "ssid": "Nama_WiFi_Anda",
  "ip": "192.168.1.105",
  "clients": 1,
  "framesize": 5,
  "quality": 16,
  "vflip": 0,
  "hmirror": 0
}

```

*(Pastikan header `Access-Control-Allow-Origin: *` diaktifkan pada server HTTP ESP32-CAM agar permintaan `fetch()` dari file lokal tidak terkena blokir CORS).*

## 🛠️ Kustomisasi

Anda dapat dengan mudah memodifikasi tampilan atau opsi resolusi dengan mengedit file `ESP32CAM.html`:

* **Warna Tema:** Ubah variabel CSS di dalam tag `<style>` pada bagian `:root`.

* **Opsi Resolusi:** Tambahkan nilai `framesize` OV2640 lainnya (seperti `10` untuk XGA `1024×768` atau `11` untuk HD `1280×720`) pada elemen `<select id="resolution">`.

## 📄 Lisensi

Proyek ini bersifat *open-source* dan bebas digunakan maupun dimodifikasi untuk kebutuhan pribadi maupun komersial.