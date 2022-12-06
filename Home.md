# Climate Portable LoRa
### Proyek Tugas Akhir Magang [Divisi Elektrikal]
***

Alat ini dapat memungkinkan beberapa NODE mengirimkan hasil bacaan sensor pada MASTER dengan komunikasi Wireless [LoRa RFM95 — 915Mhz]

MASTER atau GATEWAY dapat mengirimkan nilai sensor dari NODE kepada MQTT melalui koneksi WiFi

MQTT akan dipanggil menggunakan NODE-RED untuk ditampilkan pada DASHBOARD

<a href="https://ibb.co/QjP9yH6"><img src="https://i.ibb.co/zHXsq2S/Sampel.png" alt="Sampel" border="0"></a>

Berikut prinsip kerja alat
* Slave 1 dan Slave 2 mengirimkan nilai sensor kepada master secara bergantian menggunakan komunikasi LoRa 
* Master menerima nilai sensor dari masing-masing slave
* Master meneruskan mengirimkan nilai bacaan sensor ke topic MQTT secara bergantian dengan koneksi internet melalui WiFi

Jarak Maksimal Transmisi data (Antena LoRa 915Mhz — 5dBi — 17,5cm)
* Dengan Hambatan (Hambatan beberapa rumah) = 150m
* Line Of Sight (Hambatan beberapa pohon) = 310m