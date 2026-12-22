# Sistem Monitoring Suhu dan Kelembapan Ruang Kelas Berbasis ESP32, Protokol MQTT, dan Node-RED

Proyek Ujian Akhir Semester (UAS) untuk memantau kondisi suhu dan kelembapan udara ruang kelas secara *real-time* menggunakan mikrokontroler **ESP32** dan sensor **DHT22** yang disimulasikan melalui **Wokwi**. Data dikirim menggunakan protokol **MQTT** melalui broker **Eclipse Mosquitto** menuju **Node-RED** untuk pemantauan dan penyimpanan dataset otomatis ke format CSV.

* **Penyusun:** Muhammad Abdul Jabbar (NIM: 2405101040 — Kelas 5C)
* **Mata Kuliah:** Internet of Things (TIF-2022) — Universitas PGRI Madiun
* **Dosen Pengampu:** Moch Yusuf Asyhari, S.Tr.Kom., M.Kom.
* **Tautan Simulasi Wokwi:** [https://wokwi.com](https://wokwi.com)

## Cara Kerja
1. ESP32 membaca nilai suhu (°C) dan kelembapan relatif (%) dari sensor digital DHT22 melalui **GPIO 4**.
2. Mikrokontroler terhubung ke jaringan Wi-Fi virtual `Wokwi-GUEST` dan bertindak sebagai *MQTT Publisher* menggunakan pustaka `PubSubClient.h`.
3. Data dikirim setiap 5 detik dalam format **JSON** ke broker MQTT `test.mosquitto.org` (port `1883`) pada topik `unipma/iot/jabbar/ruangkelas`.
4. **Node-RED** bertindak sebagai *MQTT Subscriber* yang menerima data *real-time* pada panel Debug, mengonversinya melalui node `csv`, dan menyimpannya ke berkas `data_mqtt_uas.csv`.

Contoh muatan (*payload*) JSON yang dikirimkan:
```json
{"suhu":34.60,"kelembapan":61.50,"status":"Panas"}
```

## Koneksi Pin

| Sensor Pin (DHT22) | Pin ESP32 | Keterangan |
| :--- | :--- | :--- |
| VCC | 3V3 | Suplai daya sensor (3.3V) |
| SDA | GPIO 4 | Output data sinyal digital sensor ke ESP32 |
| NC | - | Tidak terhubung (*Not Connected*) |
| GND | GND | Ground / Tanah |

## Hasil Pengujian (24 Sampel Valid)

| Parameter Sinyal | Minimum | Maksimum | Rata-Rata | Standar Deviasi |
| :--- | :--- | :--- | :--- | :--- |
| Suhu Udara (°C) | 24,00 °C | 35,00 °C | 31,69 °C | 4,34 °C |
| Kelembapan Relatif (%) | 40,00 % | 64,50 % | 56,79 % | 7,33 % |
| Status Ruangan | Normal: 7 (29,2%) | Panas: 17 (70,8%) | Ambang: 28,00 °C | - |

## Teknologi
ESP32, sensor DHT22, Wokwi Simulator, protokol MQTT (`PubSubClient.h`), Eclipse Mosquitto Broker, dan Node-RED.
