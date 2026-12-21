# Sistem Monitoring Suhu dan Kelembapan Ruang Kelas Berbasis ESP32 dan ThingSpeak

Proyek IoT untuk memantau kondisi suhu dan kelembapan udara ruang kelas secara *real-time* menggunakan mikrokontroler **ESP32** dan sensor **DHT22**, disimulasikan dengan **Wokwi**. Data dikirim melalui protokol HTTP GET ke *cloud* **ThingSpeak**.

* **Penyusun:** Muhammad Abdul Jabbar (NIM: 2405101040 — Kelas 5C)
* **Mata Kuliah:** Internet of Things (TIF-2022) — Universitas PGRI Madiun
* **Dosen Pengampu:** Moch Yusuf Asyhari, S.Tr.Kom., M.Kom.
* **Tautan Simulasi Wokwi:** [https://wokwi.com](https://wokwi.com)

## Cara Kerja
1. ESP32 membaca nilai suhu (°C) dan kelembapan relatif (%) dari sensor digital DHT22 melalui **GPIO 4**.
2. Mikrokontroler terhubung ke jaringan Wi-Fi virtual `Wokwi-GUEST`.
3. Data dikirim setiap 16 detik menggunakan permintaan **HTTP GET** ke server `https://thingspeak.com` dengan parameter `field1` (Suhu) dan `field2` (Kelembapan).
4. Platform **ThingSpeak** (Channel ID: `3625221`) menerima data (status `HTTP 200`), menampilkannya dalam bentuk grafik *real-time*, dan menyimpannya ke dalam dataset (`feeds (2).csv`).

Contoh format URL dan data yang dikirimkan:
```text
http://thingspeak.com
```

## Koneksi Pin

| Sensor Pin (DHT22) | Pin ESP32 | Keterangan |
| :--- | :--- | :--- |
| VCC | 3V3 | Suplai daya sensor (3.3V) |
| SDA | GPIO 4 | Output data sinyal digital sensor ke ESP32 |
| NC | - | Tidak terhubung (*Not Connected*) |
| GND | GND | Ground / Tanah |

## Cara Menjalankan Simulasi
1. Buka [Wokwi](https://wokwi.com), lalu buat proyek **ESP32** baru (atau buka langsung proyek [iot.kelembapan suhu](https://wokwi.com)).
2. Ekstrak file `iot.zip` dari repositori ini, lalu salin isi `diagram.json` ke tab `diagram.json` Wokwi.
3. Salin isi `sketch.ino` ke tab `sketch.ino` Wokwi.
4. Tambahkan pustaka **DHT sensor library** (Adafruit) melalui tab **Library Manager**.
5. Klik tombol hijau **Play** (*Start the simulation*), lalu geser *slider* suhu dan kelembapan pada komponen DHT22 untuk melihat perubahan data di Serial Monitor dan grafik ThingSpeak.

## Hasil Pengujian (80 Entri Data)

| Parameter Sinyal | Minimum | Maksimum | Rata-Rata | Standar Deviasi |
| :--- | :--- | :--- | :--- | :--- |
| Suhu Udara (`field1`) | 11,20 °C | 36,70 °C | 28,01 °C | 3,21 °C |
| Kelembapan Relatif (`field2`) | 34,00 % | 64,00 % | 55,43 % | 6,52 °C |

## Teknologi
ESP32, sensor suhu dan kelembapan DHT22, Wokwi Simulator, protokol HTTP GET (`WiFi.h`, `HTTPClient.h`, `DHT.h`), dan ThingSpeak IoT Analytics.
