<p align="center">
  <img src="./docs/assets/cover.jpg" alt="AetherPulse Multipath Network Telemetry Banner" width="100%" />
</p>

<h1 align="center">AetherPulse</h1>

<p align="center">
  <strong>Dual Radio Stabilizer &amp; Edge Relay Architecture</strong><br />
  Riset terbuka, spesifikasi protokol, serta implementasi penstabil koneksi jaringan jalur ganda (WiFi dan seluler 4G/5G secara serentak) bagi klien Android Kotlin dan peladen perantara tepi berbasis Go serta Python.
</p>

<p align="center">
  <a href="#realitas-fisika-jaringan">Fisika Jaringan</a>
  &nbsp;&middot;&nbsp;
  <a href="#arsitektur-sistem">Arsitektur</a>
  &nbsp;&middot;&nbsp;
  <a href="#integrasi-depin-dan-pembayaran-mikro">Model DePIN</a>
  &nbsp;&middot;&nbsp;
  <a href="#panduan-menjalankan-server-dan-klien">Panduan Build</a>
  &nbsp;&middot;&nbsp;
  <a href="./LICENSE">Lisensi MIT</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-Kotlin%20VpnService-060E1F?style=flat-square&logo=kotlin&logoColor=22D3EE" alt="Kotlin Android" />
  <img src="https://img.shields.io/badge/Edge%20Relay-Go%20%26%20Python-060E1F?style=flat-square&logo=go&logoColor=818CF8" alt="Go and Python" />
  <img src="https://img.shields.io/badge/Algorithm-O(1)%20Bitmask%20Dedup-0D1E3F?style=flat-square&logoColor=22D3EE" alt="O(1) Deduplication" />
  <img src="https://img.shields.io/badge/License-MIT-22D3EE?style=flat-square" alt="Lisensi MIT" />
</p>

---

## Realitas Fisika Jaringan

Sebelum menjalankan implementasi, penting untuk memahami batasan hukum fisika transmisi data lintas benua:

1. **Batas Propagasi Kabel Serat Optik Bawah Laut:** Jarak rute kabel laut dari Jakarta menuju Eropa Utara (Helsinki, Finlandia) berkisar 15.900 kilometer dengan kecepatan perambatan cahaya di kaca silika sekitar 204.190 kilometer per detik. Batas waktu bolak balik fisik murni (*Round Trip Time*) berada pada kisaran 160 hingga 210 milidetik dan tidak dapat diturunkan di bawah batas propagasi elektromagnetik oleh algoritma perangkat lunak mana pun.

![Peta Topologi Rute Kabel Bawah Laut](./docs/assets/cable_route_map.svg)

2. **Dampak Ukuran Paket terhadap Latensi:** Memperkecil muatan paket game dari 156 byte ke 78 byte pada koneksi 20 Mbps hanya menghemat 0,03 milidetik waktu serialisasi, yang berfokus pada penghematan kuota, bukan pemangkasan jarak propagasi.
3. **Masalah Nyata yang Diselesaikan AetherPulse:** Sistem ini berfokus menghilangkan fluktuasi jeda (*jitter*) agar ping bertahan datar di batas terendah tanpa lonjakan ke 400 atau 900 milidetik, mencegah kehilangan paket udara lewat pengiriman paralel WiFi dan seluler serentak, serta melompati antrean kemacetan router (*bufferbloat*) melalui penandaan DSCP 46 (*Expedited Forwarding*).

![Grafik Telemetri Latensi dan Kestabilan](./docs/assets/latency_stability_chart.svg)

---

## Arsitektur Sistem

![Diagram Alur Arsitektur AetherPulse](./docs/assets/multipath_architecture_flowchart.svg)

| Komponen | Teknologi | Tanggung Jawab Teknis |
| :--- | :--- | :--- |
| Klien Android | Kotlin, `VpnService`, `ConnectivityManager` | Mengikat radio WiFi dan seluler secara bersamaan, menggandakan paket UDP game secara paralel, mengaktifkan *WiFi Full Low Latency Lock*, serta menandai lalu lintas DSCP 46 |
| Peladen Relai Tepi (Go) | Go, UDP Relay, XOR FEC, Bitmask Dedup | Menerima aliran paket ganda, menjalankan deduplikasi *Sliding Window Bitmask* berkecepatan konstan `O(1)`, memilih paket tercepat, dan meneruskan langsung ke peladen tujuan |
| Peladen Relai Prototipe (Python) | Python 3, `relay_server.py` | Implementasi referensi cepat untuk pengujian protokol, simulasi jitter, dan validasi deduplikasi |
| Makalah Riset | Markdown & Diagram SVG (`RESEARCH_PAPERS/`) | Dokumentasi ilmiah fisika jaringan, spesifikasi arsitektur, dan analisis desentralisasi DePIN |

---

## Integrasi DePIN dan Pembayaran Mikro

![Diagram Alur DePIN dan Pembayaran Mikro](./docs/assets/depin_settlement_flowchart.svg)

Riset ini turut memodelkan skema pengoperasian relai tepi terdesentralisasi:

1. **Kuota Mikro per Pertandingan:** Memanfaatkan kanal penyelesaian mikro di luar rantai utama (*off chain*) sehingga pengguna hanya membayar sesuai konsumsi nyata per sesi pertandingan tanpa langganan tetap.
2. **Bukti Kualitas Latensi Kriptografis:** Node relai dipantau secara independen dengan mekanisme pemotongan jaminan (*slashing*) otomatis apabila gagal memenuhi batas SLA kestabilan ping.
3. **Konektivitas Tahan CGNAT:** Memanfaatkan Kademlia DHT untuk membantu pembukaan jalur *UDP Hole Punching* tanpa bergantung pada server pusat tunggal.

---

## Struktur Direktori

```text
aetherpulse/
├── RESEARCH_PAPERS/
│   ├── NETWORK_PHYSICS_AND_LATENCY.md         # Analisis fisika kabel laut & RTT
│   ├── ARCHITECTURE_SPECIFICATION.md          # Spesifikasi protokol & paket biner
│   └── BLOCKCHAIN_P2P_DEPIN_ANALYSIS.md       # Model ekonomi mikro & Proof of Latency
├── android/                                   # Aplikasi klien Android (Kotlin + Gradle)
├── server/
│   ├── go/                                    # Edge relay produksi (Go + Dockerfile)
│   └── python/                                # Prototipe relay server (Python)
├── deploy/                                    # Docker Compose & skrip setup VPS Linux
├── docs/assets/                               # Cover banner & 4 diagram telemetri SVG
├── LICENSE                                    # Lisensi MIT
└── README.md                                  # Dokumentasi utama proyek
```

---

## Panduan Menjalankan Server dan Klien

### Menjalankan Edge Relay dengan Docker

```bash
git clone https://github.com/YerikhoArfensiasEffendi/aetherpulse.git
cd aetherpulse/deploy
docker compose up -d --build
```

### Menjalankan Prototipe Relay Python Secara Lokal

```bash
cd server/python
pip install -r requirements.txt
python3 relay_server.py
```

### Membangun Klien Android

Buka direktori `android/` menggunakan Android Studio (JDK 17 dan Android SDK terbaru), lalu jalankan sinkronisasi Gradle untuk membangun APK pengujian pada perangkat fisik.

---

## Pengembang dan Lisensi

Dirancang dan diteliti oleh **[Yerikho Arfensias Effendi](https://github.com/YerikhoArfensiasEffendi)**.

Proyek ini dirilis di bawah ketentuan **MIT License**. Keterangan lengkap tersedia pada berkas [LICENSE](./LICENSE).

Hak cipta &copy; 2026 **Yerikho Arfensias Effendi**.
